---
id: "0.1"
title: "W pigułce: architektura i decyzja"
difficulty: "advanced"
section: "00-start"
prerequisites:
  - "Isolate'y — prawdziwa równoległość"
  - "dart:io — procesy i gniazda"
  - "dart:ffi w skrócie"
---

# 0.1 W pigułce: architektura i decyzja

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [8.4 Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md), [10.4 dart:io](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md), [10.6 sekcja 7: dart:ffi w skrócie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md), [dart compile](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/02-dart-compile.md) i [dart build](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/03-dart-build.md) z samouczka CLI
- **Cele nauki:**
  1. Znać trzy sposoby łączenia backendu w Darcie z aplikacją graficzną: (A) Flutter w tym samym procesie, (B) natywny frontend + Dart jako osobny proces, (C) biblioteki natywne wołane z Darta przez FFI w obu wariantach.
  2. Wiedzieć, czego w Dart 3.14.2 **nie da się** zrobić, przede wszystkim skompilować Darta do biblioteki współdzielonej dla hosta w C, i skąd to wiadomo.
  3. Porównać warianty według opóźnienia, przepustowości, izolacji awarii, dystrybucji i debugowania, na liczbach zmierzonych w tym tutorialu.
  4. Zorganizować kod tak, żeby decyzję A/B można było odłożyć: czysty pakiet z logiką i cienkie adaptery.

---

## Najważniejsze w jednej tabeli

Chcesz, żeby Dart parsował pliki, liczył geometrię albo przetwarzał obrazy, a coś innego wyświetlało wynik. To „coś” może być aplikacją Flutter albo natywnym programem w C, C++ lub Swifcie. Od tego wyboru zależy, jak Dart i frontend się komunikują:

| Wariant | Gdzie żyje Dart | Komunikacja | Najważniejsza cecha |
|---------|-----------------|-------------|---------------------|
| **A**: frontend Flutter | ten sam proces, osobny isolate | porty isolate'ów, `TransferableTypedData` | brak serializacji, jeden język, jedna paczka |
| **B**: frontend natywny | osobny proces AOT (`dart build cli`) | potoki/gniazdo Unix + pamięć współdzielona | izolacja awarii, frontend w dowolnym języku |
| **C**: biblioteki natywne | w procesie Darta (w A lub B) | `dart:ffi` (`@Native`, haki budowania) | szybkość C tam, gdzie Dart nie wystarcza |

C nie jest alternatywą dla A i B, tylko dodatkiem do każdego z nich. W obu wariantach ciężki kod (filtry, kodeki, istniejące biblioteki) może być w C, wywoływany z Darta przez FFI i budowany hakiem budowania (moduł [1.6](../01-ffi/06-haki-budowania.md)).

Wariantu „host w C ładuje Darta jako bibliotekę `.dylib`/`.so` i woła jego funkcje” **w Dart 3.14.2 nie ma** jako wspieranej ścieżki. Sekcja 2 pokazuje, skąd to wiadomo i co dokładnie da się sprawdzić.

---

## 1. Trzy warianty w obrazkach

```
(A) Flutter                         (B) natywny frontend                    (C) FFI — w A i w B
┌─────────── proces ───────────┐    ┌──── proces hosta ────┐  ┌─ proces Darta ─┐   ┌──── proces Darta ────┐
│ isolate UI ◀── porty ──▶ isolate │    │ okno, renderer (C/  │◀▶│ backend AOT    │   │ Dart ──@Native──▶ C   │
│ (widżety)        backendu      │    │ C++/Swift)          │  │ (logika)       │   │      ◀─callback──     │
│        └── FFI ──▶ biblioteki C │    └─────────────────────┘  └────────────────┘   │ biblioteka z haka     │
└──────────────────────────────┘     gniazdo/potok + pamięć współdzielona            └──────────────────────┘
```

- **A** (moduły [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md), [1.4](../01-ffi/04-watki-i-isolatey.md)): backend to długożyjący isolate. Wyniki wracają do UI przez port. Piksele zamieniasz na `ui.Image`. Natywny renderer można też podłączyć przez `Texture` albo Flutter GPU, ale ten tutorial tylko o tym wspomina.
- **B** (moduły [2.1](../02-osobny-proces/01-backend-jako-proces.md)–[2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md), [4.1](../04-projekt/01-projekt-koncowy.md)): host uruchamia backend jako proces potomny i nadzoruje go. Sterowanie idzie małymi komunikatami, a duże dane przez pamięć współdzieloną.
- **C** (moduły [1.1](../01-ffi/01-typy-struktury-abi.md)–[1.7](../01-ffi/07-kompilacja-na-linuksa.md)): typy, pamięć, callbacki, wątki, `ffigen`, haki budowania, budowanie dla Linuksa.

Że isolate to ten sam proces, a backend w wariancie B to inny, widać od razu (ćwiczenie 1). Ma to konsekwencje dla izolacji awarii i dla tego, co wolno współdzielić.

---

## 2. Czego nie ma: Dart jako biblioteka dla hosta C

Narzędzie `dart` w 3.14.2 nie ma trybu wyjścia „biblioteka współdzielona z eksportowanymi funkcjami”:

```console
$ dart --version
Dart SDK version: 3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
$ dart compile --help
Compile Dart to various formats.

Usage: dart compile <subcommand> [arguments]
-h, --help    Print this usage information.

Available subcommands:
  js             Compile Dart to JavaScript.
  jit-snapshot   Compile Dart to a JIT snapshot.
  kernel         Compile Dart to a kernel snapshot.
  exe            Compile Dart to a self-contained executable.
  aot-snapshot   Compile Dart to an AOT snapshot.
  wasm           Compile Dart to a WebAssembly/WasmGC module.

Run "dart help" to see global options.
$ dart build --help
Build a Dart application including code assets.

Usage: dart build <subcommand> [arguments]
-h, --help    Print this usage information.

Available subcommands:
  cli   Build a Dart application with a command line interface (CLI).

Run "dart help" to see global options.
```

Nie ma też żadnej adnotacji typu „eksportuj tę funkcję do C”. `@Native` działa w drugą stronę (Dart woła C), a `NativeCallable` tworzy wskaźnik do funkcji Darta tylko w **działającym** isolate'cie, który sam musiał wcześniej wywołać C (moduł [1.3](../01-ffi/03-wywolania-zwrotne.md)). Sprawdźmy jeszcze, co daje się załadować przez `dlopen`:

```console
$ dart compile aot-snapshot bin/backend_linie.dart -o backend_linie.aot
Generated: /sciezka/start/backend_linie.aot
$ file backend_linie.aot
backend_linie.aot: Mach-O 64-bit dynamically linked shared library arm64
$ nm -gU backend_linie.aot
000000000005c000 S _kDartSnapshotData
0000000000004000 T _kDartSnapshotText
```

Snapshot AOT **jest** na macOS formalnie biblioteką Mach-O, ale eksportuje tylko dane snapshotu, a nie Twoje funkcje. Do uruchomienia potrzebuje maszyny wirtualnej, którą w SDK dostarcza **program** `dartaotruntime`:

```console
$ $SDK/bin/dartaotruntime backend_linie.aot <<< "5 6"   # SDK=/opt/homebrew/share/flutter/bin/cache/dart-sdk
n=2 min=5.0 max=6.0 srednia=5.50
```

`dartaotruntime` eksportuje funkcje API osadzania (`Dart_Initialize`, `Dart_CreateIsolateGroup`, `Dart_RunLoop`, łącznie 316 symboli `Dart_*` z `include/dart_api.h`), a SDK nie zawiera żadnej biblioteki `libdart.dylib`/`.a`. Osadzenie VM w hoście (embedding) wymaga więc zbudowania Dart SDK ze źródeł i samodzielnego napisania embeddera. Nie ma do tego dokumentacji dla użytkowników ani gwarancji stabilności API. Tutorial tej drogi **nie** weryfikował i jej nie poleca. Flutter ma własne, udokumentowane *embedder API* dla silnika Fluttera, ale to wariant A w innym przebraniu, również poza zakresem.

> **Pułapka:** nagłówki `dart_api_dl.h`/`dart_native_api.h` z katalogu `include` SDK nie służą do osadzania. To API „dynamicznie łączone” dla bibliotek C, które są **wołane z Darta** i chcą np. wysłać wiadomość do `ReceivePort` (`Dart_PostCObject_DL`, moduł [1.3](../01-ffi/03-wywolania-zwrotne.md)). Inicjuje je kod Darta przez `NativeApi.initializeApiDLData`.

Wniosek: przy natywnym frontendzie Dart jest **procesem**. Nie przeszkadza to tak bardzo, jak się wydaje, bo duże dane i tak idą przez pamięć współdzieloną (moduł [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md)).

---

## 3. Kryteria wyboru na zmierzonych liczbach

Wszystkie liczby pochodzą z uruchomień w tym tutorialu (macOS arm64, Apple Silicon, programy AOT). Traktuj je jako rząd wielkości.

| Kryterium | A: Flutter (isolate) | B: proces + IPC | C: FFI (w A lub B) |
|-----------|---------------------|-----------------|--------------------|
| **opóźnienie wywołania** | wiadomość przez port, `Isolate.run` dla małej klatki ≈ 0,15 ms ([3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)) | komunikat przez potok/gniazdo: dziesiątki µs + wybudzenie procesu; start backendu AOT ≈ 20 ms ([3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)) | leaf ≈ 3 ns, non-leaf ≈ 8 ns, callback C→Dart ≈ 23 ns ([3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)) |
| **przepustowość (klatka 8 MiB)** | `TransferableTypedData` bez kopii; jedna kopia z pamięci natywnej (≈ 0,2 ms / 8 MiB) | gniazdo Unix 8 MiB tam i z powrotem 2,5–5 ms (po strojeniu buforów), potok podobnie lub wolniej ([2.1](../02-osobny-proces/01-backend-jako-proces.md)); pamięć współdzielona: koszt transportu niezależny od rozmiaru ([2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md)) | wskaźnik do tej samej pamięci, `asTypedList` bez kopii ([1.2](../01-ffi/02-pamiec-i-wlasnosc.md)) |
| **izolacja awarii** | wyjątek w isolate'cie — tak; crash w C — **nie**, ginie aplikacja | crash backendu (także w C) nie zabija okna; host restartuje ([2.1](../02-osobny-proces/01-backend-jako-proces.md), [4.1](../04-projekt/01-projekt-koncowy.md)) | crash w C zabija cały proces Darta, `try`/`catch` nie pomaga ([3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)) |
| **dystrybucja** | jedna paczka; `flutter build` pakuje biblioteki z haków jako frameworki ([3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)); paczkę dla Linuksa buduje się na Linuksie | host + katalog `bundle/` z `dart build cli` (exe ≈ 6 MB + `lib/`) ([1.6](../01-ffi/06-haki-budowania.md)); paczkę dla Linuksa można zbudować na Macu ([1.7](../01-ffi/07-kompilacja-na-linuksa.md)) | hak budowania kompiluje C na maszynie budującej; gotowe `.dylib` linkuj z `-headerpad_max_install_names` |
| **debugowanie** | DevTools/VM Service od ręki (debug/profile) | VM Service tylko w JIT: host deweloperski uruchamia `dart run --enable-vm-service`; w AOT tylko logi, `lldb`/`gdb`, Timeline ([3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)) | `lldb` działa na programach AOT, nie na `dart` z SDK; ASan przez `DYLD_INSERT_LIBRARIES` na AOT, na Linuksie przez `LD_PRELOAD` ([1.2](../01-ffi/02-pamiec-i-wlasnosc.md)) |
| **języki zespołu** | Dart wszędzie | frontend w C/C++/Swift, backend w Darcie | C po stronie bibliotek |

Jak czytać tę tabelę:

- **Interaktywny edytor, UI bogate w kontrolki, jeden zespół Dartowy** → A. Pakiet z logiką trzymaj jednak bez importu Fluttera (sekcja 4).
- **Istniejący natywny renderer lub silnik gry, wymagania twardego czasu rzeczywistego, kod C, któremu nie ufasz** (parsery cudzych formatów) → B. Izolacja awarii jest tu cechą architektury, a nie dodatkiem.
- **Wąskie gardło obliczeniowe** w A albo w B → C. Najpierw zmierz (moduł [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)), bo Dart AOT bywa szybszy, niż się zakłada, a każde przejście przez FFI i każda biblioteka C to koszt utrzymania.

> **W aplikacji graficznej:** przy 60 klatkach/s masz 16,7 ms na klatkę. W A wywołanie FFI i wysłanie wyniku przez port to ułamek milisekundy. W B samo przesłanie 8 MiB gniazdem w obie strony zajmuje 2,5–5 ms, czyli do 30% budżetu. Dlatego w B strumień klatek idzie przez pamięć współdzieloną, a gniazdem tylko indeksy buforów.

---

## 4. Jak odłożyć decyzję: logika bez transportu

Obie drogi łączy jedna zasada: logika jest w czystym pakiecie Darta, który nie wie, kto go wywołuje. Przykład w miniaturze, rozwinięty w [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md) i [4.1](../04-projekt/01-projekt-koncowy.md):

```dart
// plik: lib/logika.dart
/// Czysta logika: bez I/O, bez Fluttera, bez wiedzy o transporcie.
library;

List<double> parsujLiczby(String linia) => [
      for (final s in linia.trim().split(RegExp(r'\s+')))
        if (s.isNotEmpty) double.parse(s),
    ];

({int n, double min, double max, double srednia}) statystyki(List<double> xs) {
  if (xs.isEmpty) throw const FormatException('brak liczb');
  var suma = 0.0;
  for (final x in xs) {
    suma += x;
  }
  return (
    n: xs.length,
    min: xs.reduce((a, b) => a < b ? a : b),
    max: xs.reduce((a, b) => a > b ? a : b),
    srednia: suma / xs.length,
  );
}

String formatuj(({int n, double min, double max, double srednia}) s) =>
    'n=${s.n} min=${s.min} max=${s.max} srednia=${s.srednia.toStringAsFixed(2)}';
```

Adapter dla wariantu B to kilka linii: linie na stdin, wyniki na stdout, logi na stderr (moduł [2.1](../02-osobny-proces/01-backend-jako-proces.md) zastąpi linie tekstu ramkami binarnymi):

```dart
// plik: bin/backend_linie.dart
import 'dart:convert';
import 'dart:io';

import 'package:start/logika.dart';

/// Adapter procesowy: linie z stdin → wyniki na stdout, logi na stderr.
Future<void> main() async {
  await for (final linia
      in stdin.transform(utf8.decoder).transform(const LineSplitter())) {
    try {
      stdout.writeln(formatuj(statystyki(parsujLiczby(linia))));
    } on FormatException catch (e) {
      stderr.writeln('[backend] zła linia: ${e.message}');
      stdout.writeln('BLAD');
    }
  }
}
```

```console
$ dart compile exe bin/backend_linie.dart -o backend_linie
Generated: /sciezka/start/backend_linie
$ printf '1 2 3 4\n\n10 -5 x\n' | ./backend_linie
n=4 min=1.0 max=4.0 srednia=2.50
[backend] zła linia: brak liczb
BLAD
[backend] zła linia: Invalid double
BLAD
```

Adapter dla wariantu A to `Isolate.run(() => statystyki(...))` albo długożyjący worker. Oba adaptery testuje ten sam zestaw testów (ćwiczenie 4).

---

## 5. Mapa tutorialu

| Sekcja | Moduły | Dla wariantu |
|--------|--------|--------------|
| 1. FFI dogłębnie | [1.1](../01-ffi/01-typy-struktury-abi.md) typy i ABI (z różnicami macOS/Linux), [1.2](../01-ffi/02-pamiec-i-wlasnosc.md) pamięć, [1.3](../01-ffi/03-wywolania-zwrotne.md) callbacki, [1.4](../01-ffi/04-watki-i-isolatey.md) wątki, [1.5](../01-ffi/05-ffigen.md) ffigen, [1.6](../01-ffi/06-haki-budowania.md) haki, [1.7](../01-ffi/07-kompilacja-na-linuksa.md) Linux z Maca | C (w A i B); 1.7 także B |
| 2. Osobny proces | [2.1](../02-osobny-proces/01-backend-jako-proces.md) proces i protokół, [2.2](../02-osobny-proces/02-formaty-wymiany.md) formaty, [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) pamięć współdzielona | B |
| 3. Flutter i diagnostyka | [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md) Flutter, [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) debugowanie i profilowanie | A, wszystkie |
| 4. Projekt | [4.1](../04-projekt/01-projekt-koncowy.md) host w C + backend AOT + FFI + shm, wpięcie do Fluttera | B i A |

Jeśli już wiesz, że frontend będzie we Flutterze, możesz po sekcji 1 przejść od razu do 3.1. Sekcję 2 warto jednak przeczytać choćby po to, żeby wiedzieć, ile kosztuje alternatywa.

---

## Podsumowanie

1. Trzy klocki: A (Flutter, isolate w tym samym procesie), B (natywny frontend, Dart jako proces AOT), C (FFI do bibliotek C, w A i w B).
2. Dart 3.14.2 nie kompiluje się do biblioteki współdzielonej dla hosta w C. `dart compile` ma tylko `exe`, `aot-snapshot`, `jit-snapshot`, `kernel`, `js` i `wasm`. Snapshot AOT eksportuje tylko dane i wymaga VM (`dartaotruntime`). Osadzanie VM to niewspierana droga przez budowanie SDK ze źródeł.
3. FFI kosztuje nanosekundy, porty isolate'ów ułamki milisekundy, IPC dziesiątki mikrosekund plus koszt kopiowania. Pamięć współdzielona usuwa koszt kopiowania w B.
4. Crash w C zabija proces. Tylko B izoluje go od okna.
5. Decyzję A/B odkładasz, trzymając logikę w czystym pakiecie Darta z cienkimi adapterami. Każdy adapter testujesz tym samym zestawem testów.

---

## Ćwiczenia

### Ćwiczenie 1: Ten sam proces czy nie? (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'dart:ffi';
import 'dart:io';
import 'dart:isolate';

@Native<Int32 Function()>(symbol: 'getpid', isLeaf: true)
external int getpidC();

Future<void> main(List<String> args) async {
  if (args.contains('dziecko')) {
    stdout.write(getpidC());
    return;
  }
  final wMain = getpidC();
  final wIsolacie = await Isolate.run(getpidC);
  final wProcesie = int.parse(
    (await Process.run(Platform.resolvedExecutable, [Platform.script.toFilePath(), 'dziecko']))
        .stdout as String,
  );
  print('isolate: ${wIsolacie == wMain}');
  print('proces:  ${wProcesie == wMain}');
  print('dart:io pid: ${pid == wMain}');
}
```

Co wypisze program uruchomiony przez `dart run bin/cw1.dart`, a co po `dart compile exe`?

<details><summary>Odpowiedź</summary>

W obu przypadkach:

```
isolate: true
proces:  false
dart:io pid: true
```

`getpid` z libc przez FFI zwraca to samo, co `pid` z `dart:io`. Isolate z `Isolate.run` działa w **tym samym procesie** (wariant A): wspólna przestrzeń adresowa, wspólne biblioteki natywne, ale też wspólny los przy crashu w C. Proces z `Process.run` ma inny PID (wariant B): osobna pamięć, a komunikacja przez potoki. `getpidC` mogło trafić do `Isolate.run` jako tear-off funkcji najwyższego poziomu, bo nic nie przechwytuje. Warto też zauważyć, że `@Native` dla symbolu z libc nie wymaga `DynamicLibrary.open` ani haka (wyszukiwanie w procesie, moduł [1.1](../01-ffi/01-typy-struktury-abi.md)).

</details>

### Ćwiczenie 2: Plan „Dart jako wtyczka” (Znajdź błąd)

Zespół zaplanował: „Kompilujemy backend przez `dart compile exe` (albo `aot-snapshot`), a host w C ładuje go przez `dlopen` i woła `dlsym(h, "statystyki")`”. Prototyp:

```c
// plik: dlopen_test.c
#include <dlfcn.h>
#include <stdio.h>

int main(int argc, char **argv) {
  void *h = dlopen(argv[1], RTLD_NOW);
  if (!h) {
    printf("dlopen: %s\n", dlerror());
    return 1;
  }
  printf("załadowano, main = %p\n", dlsym(h, "main"));
  return 0;
}
```

```console
$ clang -o dlopen_test dlopen_test.c
$ ./dlopen_test ./backend_linie
dlopen: dlopen(./backend_linie, 0x0002): tried: './backend_linie' (chained fixups, seg_count exceeds number of segments), '/System/Volumes/Preboot/Cryptexes/OS./backend_linie' (no such file), '/usr/lib/./backend_linie' (no such file, not in dyld cache), './backend_linie' (chained fixups, seg_count exceeds number of segments), '/sciezka/start/backend_linie' (chained fixups, seg_count exceeds number of segments), '/System/Volumes/Preboot/Cryptexes/OS/sciezka/start/backend_linie' (no such file), '/sciezka/start/backend_linie' (chained fixups, seg_count exceeds number of segments)
$ ./dlopen_test ./backend_linie.aot
załadowano, main = 0x0
```

Co jest nie tak z planem i co zrobić zamiast niego?

<details><summary>Odpowiedź</summary>

- `dart compile exe` daje **program**: runtime z doklejonym snapshotem. To nie jest biblioteka i `dlopen` go odrzuca.
- `aot-snapshot` ładuje się przez `dlopen` (na macOS to Mach-O typu „shared library”), ale eksportuje tylko `_kDartSnapshotData` i `_kDartSnapshotText` (sekcja 2). Funkcji Darta nie ma w tablicy symboli, a nawet gdyby były, kod AOT Darta wymaga zainicjalizowanej VM, isolate'u i GC. Nie da się go wywołać jak funkcji C.
- Wspierana droga dla natywnego hosta to wariant B: backend jako proces potomny (`posix_spawn`), protokół przez gniazdo albo potoki, duże dane przez pamięć współdzieloną. Gotowy wzór jest w [4.1](../04-projekt/01-projekt-koncowy.md).
- Jeśli koniecznie potrzebujesz biblioteki ładowanej przez hosta, ta biblioteka musi być w C/C++/Ruście. Dart może jej wtedy *używać* przez FFI (wariant C), ale nie może nią *być*.

</details>

### Ćwiczenie 3: Logika przyklejona do stdin (Przepisz idiomatycznie)

```dart
// plik: bin/cw3_przed.dart
import 'dart:io';

void main() {
  String? linia;
  while ((linia = stdin.readLineSync()) != null) {
    final czesci = linia!.trim().split(' ');
    var suma = 0.0, mn = double.infinity, mx = -double.infinity;
    for (final c in czesci) {
      final x = double.parse(c); // wyjątek zabija cały backend
      suma += x;
      if (x < mn) mn = x;
      if (x > mx) mx = x;
    }
    print('n=${czesci.length} min=$mn max=$mx '
        'srednia=${(suma / czesci.length).toStringAsFixed(2)}');
  }
}
```

```console
$ printf '1 2 3 4\n10 -5 x\n7\n' | dart run bin/cw3_przed.dart
n=4 min=1.0 max=4.0 srednia=2.50
Unhandled exception:
FormatException: Invalid double
...
```

Przepisz program tak, żeby logikę dało się użyć we Flutterze i w procesie, a zła linia nie zabijała backendu.

<details><summary>Rozwiązanie referencyjne</summary>

To dokładnie podział z sekcji 4: `lib/logika.dart` (czyste funkcje `parsujLiczby`, `statystyki` zwracające rekord, `formatuj`) i `bin/backend_linie.dart` (adapter: `stdin` → `stdout`, błędy formatu jako odpowiedź `BLAD` i log na stderr). Wyjście jest pokazane w sekcji 4: po złej linii backend działa dalej.

Co się zmieniło i dlaczego:

- `print` → `stdout.writeln` dla wyników i `stderr.writeln` dla logów, bo w wariancie B stdout jest kanałem protokołu (2.1).
- Wynik to rekord `({int n, double min, double max, double srednia})`, a nie gotowy napis. Flutter może go wyświetlić po swojemu, adapter procesowy go formatuje.
- Błąd danych wejściowych staje się odpowiedzią, a nie końcem procesu. W wariancie B koniec procesu oznaczałby restart przez hosta i utratę stanu.
- `stdin.readLineSync` blokuje isolate. Adapter używa strumienia (`stdin.transform(...)`), więc backend może równolegle obsługiwać np. sygnały i timery.

</details>

### Ćwiczenie 4: Jeden zestaw testów, dwa warianty (Zadanie)

Napisz testy dla `logika.dart`, które sprawdzają logikę bezpośrednio, w isolate'cie (adapter wariantu A) i przez proces z adapterem liniowym (wariant B).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: test/logika_test.dart
import 'dart:convert';
import 'dart:io';
import 'dart:isolate';

import 'package:start/logika.dart';
import 'package:test/test.dart';

void main() {
  test('statystyki z linii', () {
    expect(formatuj(statystyki(parsujLiczby(' 1 2  3 4 '))),
        'n=4 min=1.0 max=4.0 srednia=2.50');
  });

  test('pusta linia i śmieci to FormatException', () {
    expect(() => statystyki(parsujLiczby('')), throwsFormatException);
    expect(() => parsujLiczby('10 -5 x'), throwsFormatException);
  });

  test('wariant A: ta sama logika w isolate (jak we Flutterze)', () async {
    final s = await Isolate.run(() => statystyki(parsujLiczby('2 4 6')));
    expect(s.srednia, 4.0);
  });

  test('wariant B: ta sama logika za procesem (adapter linii)', () async {
    final p = await Process.start(
        Platform.resolvedExecutable, ['run', 'bin/backend_linie.dart']);
    p.stdin.writeln('2 4 6');
    await p.stdin.close();
    expect(await p.stdout.transform(utf8.decoder).join(),
        'n=3 min=2.0 max=6.0 srednia=4.00\n');
    expect(await p.exitCode, 0);
  });
}
```

```console
$ dart test
+4: All tests passed!
```

Test procesowy uruchamia adapter przez `Platform.resolvedExecutable run`, czyli tym samym `dart`, którym biegną testy, w trybie JIT. Na CI warto dodać wariant z binarką AOT, zbudowaną wcześniej przez `dart compile exe` albo `dart build cli`, bo w produkcji host uruchamia właśnie ją.

</details>

---

**Następny moduł:** [1.1 FFI dogłębnie: typy, struktury i ABI](../01-ffi/01-typy-struktury-abi.md)
