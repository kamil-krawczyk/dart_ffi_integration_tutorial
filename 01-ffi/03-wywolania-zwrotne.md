---
id: "1.3"
title: "Wywołania zwrotne z C do Darta"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "FFI dogłębnie: typy, struktury i ABI"
  - "FFI: pamięć i własność"
  - "Isolate'y — prawdziwa równoległość"
---

# 1.3 Wywołania zwrotne z C do Darta

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.1 FFI dogłębnie: typy, struktury i ABI](01-typy-struktury-abi.md), [1.2 FFI: pamięć i własność](02-pamiec-i-wlasnosc.md), [8.4 Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)
- **Cele nauki:**
  1. Dobierać mechanizm wywołania zwrotnego (*callback*) do tego, **na którym wątku** C wywoła funkcję: `Pointer.fromFunction`, `NativeCallable.isolateLocal`, `NativeCallable.listener`.
  2. Rozumieć, co dzieje się z wyjątkiem rzuconym w callbacku i do czego służy `exceptionalReturn`.
  3. Zarządzać czasem życia callbacków: `close()`, `keepIsolateAlive`, ważność wskaźników przekazanych do callbacku asynchronicznego.
  4. Wysyłać zdarzenia i bufory z dowolnego wątku C wprost do `ReceivePort` przez `Dart_PostCObject` (`dart_api_dl.h`), także bez kopiowania.
  5. Wiedzieć, czego w Dart 3.14.2 (stable) **nie da się** zrobić: synchronicznego callbacku z obcego wątku (`isolateGroupBound` jest zablokowane).

---

Biblioteki graficzne co chwilę wołają kod klienta: dekoder obrazu raportuje postęp, rasteryzer pyta o kolor piksela, silnik fizyki zgłasza kolizje, a wątek renderujący informuje, że klatka jest gotowa. W C to po prostu wskaźnik do funkcji. W Darcie kluczowe jest pytanie: **na którym wątku C wywoła ten wskaźnik i czy czeka na wynik?**

Najkrótsza reguła: **C woła z wątku, który właśnie wykonuje wywołanie FFI z Darta → `isolateLocal`. C woła z własnego wątku → `listener` albo `Dart_PostCObject`.**

```mermaid
flowchart TD
    Q{"z którego wątku<br/>C woła funkcję Darta?"}
    Q -->|"z wątku isolate'u,<br/>w trakcie wywołania FFI z Darta"| S{"domknięcie albo<br/>zwolnienie przez close()?"}
    S -->|"tak"| IL["NativeCallable.isolateLocal"]
    S -->|"nie: funkcja statyczna,<br/>żyje do końca programu"| FF["Pointer.fromFunction"]
    Q -->|"z własnego wątku C"| A{"wystarczy void<br/>wykonane później w pętli zdarzeń?"}
    A -->|"tak"| LI["NativeCallable.listener"]
    A -->|"nie: C sam wysyła<br/>wiadomość do portu"| PC["Dart_PostCObject_DL"]
```

---

## 1. Biblioteka C dla przykładów

Mała biblioteka z czterema rodzajami wywołań zwrotnych: mapowanie bajtów z wynikiem, synchroniczny raport postępu, postęp z wątku w tle i wywołanie z nowego wątku, na które C czeka.

```c
// plik: src/zdarzenia.h
#pragma once
#include <stddef.h>
#include <stdint.h>

// Wywołanie zwrotne z wartością zwracaną: przekształca jeden bajt.
typedef uint8_t (*gr_mapa_fn)(uint8_t wartosc);
// Raport postępu: krok z ilu.
typedef void (*gr_postep_fn)(int32_t krok, int32_t z);
// Funkcja liczona na wskazanym wątku.
typedef int32_t (*gr_licz_fn)(int32_t x);

// Synchronicznie: woła `f` dla każdego bajtu, na wątku wywołującym.
void gr_mapuj(uint8_t *dane, size_t n, gr_mapa_fn f);

// Synchronicznie: przetwarza `kroki` wierszy, po każdym woła `postep`.
void gr_przetworz(int32_t kroki, gr_postep_fn postep);

// Asynchronicznie: uruchamia wątek, który `kroki` razy woła `postep`
// i kończy się. Funkcja wraca natychmiast.
void gr_przetworz_w_tle(int32_t kroki, int32_t przerwa_ms, gr_postep_fn postep);

// Woła `f(x)` na NOWYM wątku, czeka na jego koniec i zwraca wynik.
int32_t gr_licz_na_innym_watku(gr_licz_fn f, int32_t x);
```

```c
// plik: src/zdarzenia.c
#include "zdarzenia.h"

#include <pthread.h>
#include <stdlib.h>
#include <unistd.h>

void gr_mapuj(uint8_t *dane, size_t n, gr_mapa_fn f) {
  for (size_t i = 0; i < n; i++) dane[i] = f(dane[i]);
}

void gr_przetworz(int32_t kroki, gr_postep_fn postep) {
  for (int32_t i = 1; i <= kroki; i++) postep(i, kroki);
}

typedef struct {
  int32_t kroki, przerwa_ms;
  gr_postep_fn postep;
} zadanie_tla;

static void *watek_tla(void *arg) {
  zadanie_tla *z = arg;
  for (int32_t i = 1; i <= z->kroki; i++) {
    usleep((useconds_t)z->przerwa_ms * 1000);
    z->postep(i, z->kroki);
  }
  free(z);
  return NULL;
}

void gr_przetworz_w_tle(int32_t kroki, int32_t przerwa_ms, gr_postep_fn postep) {
  zadanie_tla *z = malloc(sizeof *z);
  z->kroki = kroki;
  z->przerwa_ms = przerwa_ms;
  z->postep = postep;
  pthread_t t;
  pthread_create(&t, NULL, watek_tla, z);
  pthread_detach(t);
}

typedef struct {
  gr_licz_fn f;
  int32_t x, wynik;
} zadanie_licz;

static void *watek_licz(void *arg) {
  zadanie_licz *z = arg;
  z->wynik = z->f(z->x);
  return NULL;
}

int32_t gr_licz_na_innym_watku(gr_licz_fn f, int32_t x) {
  zadanie_licz z = {f, x, 0};
  pthread_t t;
  pthread_create(&t, NULL, watek_licz, &z);
  pthread_join(t, NULL);
  return z.wynik;
}
```

```console
$ clang -shared -O2 -Wall -o libzdarzenia.dylib src/zdarzenia.c
$ nm -gU libzdarzenia.dylib
0000000000000524 T _gr_licz_na_innym_watku
00000000000003c0 T _gr_mapuj
0000000000000404 T _gr_przetworz
0000000000000450 T _gr_przetworz_w_tle
```

Wiązania w stylu `@Native` z modułu [1.1](01-typy-struktury-abi.md). Typ wskaźnika do funkcji C to `Pointer<NativeFunction<SygnaturaC>>`, a sygnatury warto nazwać aliasami — powtarzają się w wiązaniach i przy tworzeniu callbacków:

```dart
// plik: lib/zdarzenia.dart
import 'dart:ffi';

typedef GrMapaC = Uint8 Function(Uint8 wartosc);
typedef GrPostepC = Void Function(Int32 krok, Int32 z);
typedef GrLiczC = Int32 Function(Int32 x);

@Native<Void Function(Pointer<Uint8>, Size, Pointer<NativeFunction<GrMapaC>>)>(
    symbol: 'gr_mapuj')
external void grMapuj(
    Pointer<Uint8> dane, int n, Pointer<NativeFunction<GrMapaC>> f);

@Native<Void Function(Int32, Pointer<NativeFunction<GrPostepC>>)>(
    symbol: 'gr_przetworz')
external void grPrzetworz(int kroki, Pointer<NativeFunction<GrPostepC>> postep);

@Native<Void Function(Int32, Int32, Pointer<NativeFunction<GrPostepC>>)>(
    symbol: 'gr_przetworz_w_tle')
external void grPrzetworzWTle(
    int kroki, int przerwaMs, Pointer<NativeFunction<GrPostepC>> postep);

@Native<Int32 Function(Pointer<NativeFunction<GrLiczC>>, Int32)>(
    symbol: 'gr_licz_na_innym_watku')
external int grLiczNaInnymWatku(Pointer<NativeFunction<GrLiczC>> f, int x);
```

Pakiet nazywa się `zwrotne` (zależność: `ffi: ^2.2.0`). Bibliotekę ładujemy ręcznie `DynamicLibrary.open`, a `@Native` znajduje symbole przez zapasowe wyszukiwanie w procesie ([1.1, sekcja 3](01-typy-struktury-abi.md)). Hak budowania pojawi się w [1.6](06-haki-budowania.md).

---

## 2. `Pointer.fromFunction` — najstarszy i najprostszy

`Pointer.fromFunction<T>(f, exceptionalReturn)` tworzy natywną trampolinę dla **funkcji statycznej lub najwyższego poziomu**. Nie trzeba jej zwalniać, ale też nie można: istnieje do końca życia isolate'u.

```dart
// plik: bin/from_function.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:zwrotne/zdarzenia.dart';

// Pointer.fromFunction przyjmuje tylko funkcję statyczną lub najwyższego poziomu.
int odwroc(int v) => 255 - v;

int zawiedz(int v) {
  if (v == 13) throw StateError('pechowa trzynastka');
  return v + 1;
}

Pointer<NativeFunction<GrMapaC>> wskOdwroc() =>
    Pointer.fromFunction<GrMapaC>(odwroc, 0);

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final dane = calloc<Uint8>(4);
  dane.asTypedList(4).setAll(0, [0, 13, 100, 255]);

  grMapuj(dane, 4, wskOdwroc());
  print('odwrócone: ${dane.asTypedList(4)}');

  // Wyjątek nie przechodzi przez C — callback zwraca exceptionalReturn (99).
  dane.asTypedList(4).setAll(0, [0, 13, 100, 254]);
  grMapuj(dane, 4, Pointer.fromFunction<GrMapaC>(zawiedz, 99));
  print('z wyjątkiem: ${dane.asTypedList(4)}');

  // Trampolina jest tworzona raz na MIEJSCE wywołania fromFunction.
  print('to samo miejsce: ${wskOdwroc() == wskOdwroc()}');
  print('inne miejsce:    ${wskOdwroc() == Pointer.fromFunction<GrMapaC>(odwroc, 0)}');
  calloc.free(dane);
}
// Oczekiwane wyjście:
// odwrócone: [255, 242, 155, 0]
// z wyjątkiem: [1, 99, 101, 255]
// to samo miejsce: true
// inne miejsce:    false
```

Trzy obserwacje:

- **Wyjątek nie może przejść przez ramki C** (C nie zna wyjątków Darta, a odwijanie stosu przez kod C zniszczyłoby jego stan). Dlatego VM łapie wyjątek i zwraca C wartość `exceptionalReturn`. Wyjątek znika **po cichu**: nic nie trafia na stderr. Jeśli błąd ma być widoczny, złap go sam w callbacku i zapisz.
- `exceptionalReturn` jest **obowiązkowy** dla callbacków zwracających wartość i **zabroniony** dla `void`. Oba błędy wykrywa kompilator (CFE) przy `dart run`:

```console
$ dart run bin/t2.dart
bin/t2.dart:5:11: Error: Expected an exceptional return value for a native callback returning 'int'.
  Pointer.fromFunction<GrMapaC>(zly);
          ^
$ dart run bin/t3.dart
bin/t3.dart:5:11: Error: Exceptional return value cannot be provided for a native callback returning 'void'.
  Pointer.fromFunction<GrPostepC>(zly, 0);
          ^
```

- Porównywanie wskaźników callbacków (np. żeby „wyrejestrować” callback w bibliotece C, która przechowuje listę obserwatorów) działa tylko wtedy, gdy pochodzą z tego samego miejsca w kodzie. Trzymaj wskaźnik w zmiennej.

Domknięcie zamiast funkcji statycznej to błąd kompilacji. Co ciekawe, **nie zgłasza go `dart analyze`**, dopiero kompilator przy `dart run`/`dart compile`:

```dart
// plik: bin/t1.dart
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

void main() {
  final k = 7;
  int dodajK(int v) => v + k;
  // ❌ BŁĄD KOMPILACJI
  final p = Pointer.fromFunction<GrMapaC>(dodajK, 0);
  print(p);
}
```

```console
$ dart analyze bin/t1.dart
Analyzing t1.dart...
No issues found!
$ dart run bin/t1.dart
bin/t1.dart:10:43: Error: fromFunction expects a static function as parameter. dart:ffi only supports calling static Dart functions from native code. Closures and tear-offs are not supported because they can capture context.
  final p = Pointer.fromFunction<GrMapaC>(dodajK, 0);
                                          ^
```

> **Pułapka:** zielony `dart analyze` w CI nie gwarantuje, że wiązania FFI się skompilują. Dodaj do CI przynajmniej `dart compile kernel` albo uruchomienie testów, które dotykają kodu z callbackami.

Gdy callback potrzebuje stanu, `fromFunction` zmusza do zmiennych globalnych. To nie skaluje się do dwóch równoczesnych operacji. Odpowiedzią jest `NativeCallable`.

---

## 3. `NativeCallable.isolateLocal` — domknięcia i jawny czas życia

`NativeCallable<T>.isolateLocal(f, exceptionalReturn: ...)` (od Dart 3.1) przyjmuje **dowolną** funkcję: domknięcie, tear-off metody instancji. W zamian trzeba go zamknąć przez `close()`.

```dart
// plik: bin/isolate_local.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:zwrotne/zdarzenia.dart';

class Postep {
  final String nazwa;
  final kroki = <int>[];
  Postep(this.nazwa);

  void zglos(int krok, int z) {
    kroki.add(krok);
    if (krok == z) print('$nazwa: gotowe ($z/$z)');
  }
}

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');

  // Tear-off metody instancji przechwytuje `this` — fromFunction tego nie potrafi.
  final postep = Postep('rozmycie');
  final cb = NativeCallable<GrPostepC>.isolateLocal(postep.zglos);
  grPrzetworz(5, cb.nativeFunction);
  print('kroki widziane w Darcie: ${postep.kroki}');
  cb.close();

  // Domknięcie ze stanem, wartością zwracaną i exceptionalReturn.
  var wywolan = 0;
  final mapa = NativeCallable<GrMapaC>.isolateLocal((int v) {
    wywolan++;
    if (v > 250) throw RangeError('za jasno');
    return v ~/ 2;
  }, exceptionalReturn: 255);

  using((arena) {
    final dane = arena<Uint8>(4);
    dane.asTypedList(4).setAll(0, [10, 100, 200, 251]);
    grMapuj(dane, 4, mapa.nativeFunction);
    print('wynik: ${dane.asTypedList(4)}, wywołań: $wywolan');
  });
  mapa.close();
  mapa.close(); // drugie close jest ignorowane
  print('zamknięte');
}
// Oczekiwane wyjście:
// rozmycie: gotowe (5/5)
// kroki widziane w Darcie: [1, 2, 3, 4, 5]
// wynik: [5, 50, 100, 255], wywołań: 4
// zamknięte
```

Callback jest wykonywany **synchronicznie, wewnątrz** wywołania `grPrzetworz`: gdy `grPrzetworz` wraca, wszystkie kroki są już na liście. Stos wygląda tak: Dart → C → Dart → C → Dart. To ten sam wątek i ten sam isolate.

### Czas życia: `close()` i `keepIsolateAlive`

`NativeCallable` domyślnie **trzyma isolate przy życiu**, jak otwarty `ReceivePort`. Zapomniane `close()` to program, który nie kończy się po `main`:

```dart
// plik: bin/wisi.dart
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

void main(List<String> args) {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final cb = NativeCallable<GrPostepC>.isolateLocal((int k, int z) {});
  grPrzetworz(1, cb.nativeFunction);
  if (args.contains('--nie-trzymaj')) cb.keepIsolateAlive = false;
  print('koniec main, keepIsolateAlive=${cb.keepIsolateAlive}');
  // brak cb.close()
}
```

```console
$ dart compile exe bin/wisi.dart -o wisi
Generated: /sciezka/zwrotne/wisi
$ timeout 3 ./wisi; echo "kod: $?"
koniec main, keepIsolateAlive=true
kod: 124
$ timeout 3 ./wisi --nie-trzymaj; echo "kod: $?"
koniec main, keepIsolateAlive=false
kod: 0
```

Kod 124 oznacza, że `timeout` musiał zabić proces po 3 sekundach. `keepIsolateAlive = false` przydaje się dla callbacków „na całe życie programu” (np. logger biblioteki C), ale **nie zwalnia** zasobów. Po `close()` wywołanie `nativeFunction` z C to zachowanie niezdefiniowane. Zamykaj więc callback dopiero wtedy, gdy C na pewno go już nie wywoła. Zwykle jest to powrót z funkcji synchronicznej albo wyrejestrowanie (`gr_ustaw_logger(NULL)`).

> **W aplikacji graficznej:** callbacki per-piksel (`gr_mapuj`) to antywzorzec wydajnościowy. Każde przejście C → Dart kosztuje dziesiątki nanosekund (pomiary w [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)), a klatka Full HD ma 2 miliony pikseli. Callback ma sens na poziomie wiersza, kafelka lub zdarzenia. Operacje per-piksel rób w C albo w czystym Darcie na `Uint8List`.

---

## 4. Obcy wątek wywołuje `isolateLocal` → abort

Isolate może być wykonywany tylko przez jeden wątek naraz, a kod Darta wymaga, żeby ten wątek „wszedł” do isolate'u. Gdy biblioteka wywoła callback `isolateLocal` ze **swojego** wątku (pula wątków dekodera, wątek audio, wątek renderera), VM nie ma do czego wejść i kończy proces:

```dart
// plik: bin/obcy_watek.dart
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final f = NativeCallable<GrLiczC>.isolateLocal((int x) => x * 2,
      exceptionalReturn: -1);
  print('przed');
  print(grLiczNaInnymWatku(f.nativeFunction, 21)); // C woła f z NOWEGO wątku
  print('po');
  f.close();
}
```

```console
$ dart run bin/obcy_watek.dart; echo "kod: $?"
przed
../../runtime/vm/runtime_entry.cc: 6169: error: Cannot invoke native callback outside an isolate.
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
pid=62142, thread=14851, isolate_group=(nil)(0x0), isolate=(nil)(0x0)
...
  pc 0x0000000108774588 fp 0x000000017011afc0 watek_licz+0x1c
kod: 134
```

To nie jest wyjątek, tylko `abort()` (kod 134 = SIGABRT). Nie da się go złapać. Ostatnia ramka C na stosie (`watek_licz`) wskazuje winowajcę. To samo dotyczy `Pointer.fromFunction`.

> **Pułapka:** dokumentacja biblioteki C nie zawsze mówi, z którego wątku przychodzą callbacki. Wiele bibliotek (dekodery wideo, API audio, sterowniki wejścia) woła „czasem tak, czasem tak”. Jeśli nie masz pewności, używaj `listener` — działa z każdego wątku, także z wątku isolate'u.

---

## 5. `NativeCallable.listener` — zdarzenia z dowolnego wątku

`listener` nie wykonuje funkcji Darta od razu. Wywołanie z C pakuje argumenty w wiadomość i wysyła ją do isolate'u, który utworzył callable. Funkcja Darta wykona się w pętli zdarzeń, gdy isolate będzie wolny. Dlatego dozwolone są tylko funkcje zwracające `void`, a C nie czeka.

```dart
// plik: bin/listener.dart
import 'dart:async';
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

Future<void> przetworzWTle(int kroki, void Function(int, int) naPostep) {
  final gotowe = Completer<void>();
  late final NativeCallable<GrPostepC> cb;
  cb = NativeCallable<GrPostepC>.listener((int krok, int z) {
    naPostep(krok, z);
    if (krok == z) {
      cb.close(); // wolno zamknąć wewnątrz callbacku
      gotowe.complete();
    }
  });
  grPrzetworzWTle(kroki, 20, cb.nativeFunction);
  return gotowe.future;
}

Future<void> main() async {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final sw = Stopwatch()..start();
  final praca = przetworzWTle(4, (k, z) => print('postęp $k/$z'));
  print('C wróciło od razu, isolate jest wolny');
  // Pętla zdarzeń działa: timer tyka w trakcie pracy wątku C.
  final t = Timer.periodic(
      const Duration(milliseconds: 30), (_) => print('  tik'));
  await praca;
  t.cancel();
  print('koniec po ${sw.elapsedMilliseconds} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// C wróciło od razu, isolate jest wolny
// postęp 1/4
//   tik
// postęp 2/4
//   tik
// postęp 3/4
//   tik
// postęp 4/4
// koniec po 105 ms
```

Wzorzec „`Completer` + `close()` w ostatnim wywołaniu” zamienia asynchroniczne API C w zwykłe `Future`. Ostatnie wywołanie musi dać się rozpoznać (tu `krok == z`). Jeśli biblioteka tego nie zapewnia, dodaj w C osobny callback „zakończono”.

Funkcja zwracająca wartość jest odrzucana już przez analizator:

```dart
// plik: bin/t4.dart
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

void main() {
  // ❌ BŁĄD KOMPILACJI
  final cb = NativeCallable<GrLiczC>.listener((int x) => x * 2);
  cb.close();
}
```

```console
$ dart analyze bin/t4.dart
Analyzing t4.dart...

  error - t4.dart:8:47 - The return type of the function passed to 'NativeCallable.listener' must be 'void' rather than 'Int32'. Try changing the return type to 'void'. - must_return_void

1 issue found.
```

### Czego `listener` nie gwarantuje

1. **Natychmiastowości.** Nawet wywołany z wątku isolate'u (wewnątrz synchronicznego wywołania FFI) `listener` wykona się dopiero po powrocie do pętli zdarzeń. Sprawdzisz to w ćwiczeniu 1.
2. **Ważności wskaźników.** Do Darta trafiają *wartości* argumentów. Dla `Pointer` jest to adres, nie dane. Jeśli C przekaże wskaźnik do bufora na stosie albo zwolni go zaraz po wywołaniu, Dart odczyta śmieci albo spowoduje SIGSEGV (ćwiczenie 2). Kontrakt musi przekazywać **własność**: C alokuje, a Dart zwalnia funkcją z tej samej biblioteki ([1.2](02-pamiec-i-wlasnosc.md)).
3. **Przeciwciśnienia (*backpressure*).** Kolejka wiadomości isolate'u nie ma limitu. Wątek C produkujący 10 000 zdarzeń na sekundę zapcha pamięć, jeśli Dart nie nadąża. Łącz zdarzenia w C (np. „postęp co 1%”, a nie „co wiersz”).

> **W aplikacji graficznej:** we Flutterze główny isolate to wątek UI. Wywołania `listener` konkurują z budowaniem klatek, więc 60 zdarzeń na sekundę jest w porządku, a 60 000 już nie. Szczegóły w [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md).

---

## 6. `NativeCallable.isolateGroupBound` — synchronicznie z obcego wątku? Jeszcze nie

SDK 3.14.2 zawiera trzeci konstruktor, `NativeCallable.isolateGroupBound`. Ma pozwolić wątkowi C wywołać Darta **synchronicznie i dostać wynik**, z dowolnego wątku. Ceną jest ograniczenie: callback i `exceptionalReturn` muszą być „trywialnie współdzielone” (*trivially shareable*) i nie mogą korzystać z niewspółdzielonego stanu statycznego. Dokumentacja w `dart:ffi` oznacza go jako eksperymentalny. W praktyce, na kanale stable, nie da się go uruchomić:

```dart
// plik: bin/group_bound.dart
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

int podwoj(int x) => x * 2;

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final f = NativeCallable<GrLiczC>.isolateGroupBound(podwoj,
      exceptionalReturn: -1);
  // Wątek C wywołuje Darta SYNCHRONICZNIE i dostaje wynik.
  print('z innego wątku: ${grLiczNaInnymWatku(f.nativeFunction, 21)}');
  f.close();
}
```

```console
$ dart run bin/group_bound.dart
../../runtime/lib/ffi.cc: 169: error: Encountered shared data api when functionality is disabled. Pass --experimental-shared-data
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
...
$ dart --experimental-shared-data run bin/group_bound.dart
../../runtime/vm/flags.cc: 115: error: Shared memory multithreading in only available for experimentation in dev or main
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
...
$ dart run --experimental-shared-data bin/group_bound.dart
Could not find an option named "--experimental-shared-data".
```

Program kompiluje się i przechodzi analizę, ale **zabija proces** (`abort`) w chwili utworzenia callable'a, także po `dart compile exe`. Flaga VM jest akceptowana tylko w wersjach dev/main SDK. Nie projektuj więc architektury pod ten mechanizm. Gdy C potrzebuje *synchronicznej* odpowiedzi z Darta z obcego wątku, dostępne dziś wzorce to:

- odwrócić zależność: Dart przekazuje do C **dane** (tablice, parametry) zamiast funkcji;
- wątek C blokuje się na własnym semaforze/zmiennej warunkowej, wysyła żądanie przez `listener`/`Dart_PostCObject`, a Dart odpowiada wywołaniem funkcji C (`gr_odpowiedz(id, wynik)`), która budzi wątek. Uwaga na zakleszczenie: jeśli isolate Darta w tym czasie czeka synchronicznie na ten sam wątek C, nikt nie odpowie.

---

## 7. `Dart_PostCObject` — wiadomości do `ReceivePort` wprost z C

`listener` przekazuje do Darta argumenty funkcji, czyli liczby i wskaźniki. Biblioteka C może jednak zbudować **obiekt Darta**: listę, napis, `Uint8List`, a nawet `Uint8List` owijającą pamięć C **bez kopiowania**. Potem wysyła go na dowolny `SendPort`. Służy do tego API „dynamicznie linkowane” (`dart_api_dl`) z SDK:

```console
$ ls /sciezka/dart-sdk/include
dart_api.h
dart_api_dl.c
dart_api_dl.h
dart_native_api.h
dart_tools_api.h
dart_version.h
internal
```

(We Flutterze SDK Darta leży w `<flutter>/bin/cache/dart-sdk`). Plik `dart_api_dl.c` kompilujesz **razem ze swoją biblioteką**. Nie linkujesz z niczym z VM: przy starcie Dart przekazuje tablicę wskaźników do funkcji (`NativeApi.initializeApiDLData`), a `Dart_InitializeApiDL` wypełnia nimi zmienne `Dart_PostCObject_DL` itd. Dzięki temu ta sama biblioteka działa z `dart run`, z programem AOT i z Flutterem.

```c
// plik: src/render_port.c
#include <pthread.h>
#include <stdatomic.h>
#include <stdlib.h>
#include <unistd.h>

#include "dart_api_dl.h"  // z <sdk>/include, razem z dart_api_dl.c

static atomic_int zwolnione = 0;

intptr_t gr_port_init(void *dane_api) { return Dart_InitializeApiDL(dane_api); }
int32_t gr_port_zwolnione(void) { return atomic_load(&zwolnione); }

// Wywoływane przez VM, gdy Uint8List z danymi zewnętrznymi przestanie żyć.
static void zwolnij_piksele(void *dane_izolatu, void *peer) {
  free(peer);
  atomic_fetch_add(&zwolnione, 1);
}

typedef struct {
  Dart_Port_DL port;
  int32_t szer, wys;
} zadanie;

static void wyslij_postep(Dart_Port_DL port, int32_t wiersz, int32_t z) {
  Dart_CObject k = {.type = Dart_CObject_kInt32, .value.as_int32 = wiersz};
  Dart_CObject n = {.type = Dart_CObject_kInt32, .value.as_int32 = z};
  Dart_CObject *elementy[] = {&k, &n};
  Dart_CObject tab = {.type = Dart_CObject_kArray,
                      .value.as_array = {.length = 2, .values = elementy}};
  Dart_PostCObject_DL(port, &tab);  // kopiuje graf — `tab` może zniknąć zaraz potem
}

static void *watek(void *arg) {
  zadanie *z = arg;
  size_t n = (size_t)z->szer * z->wys * 4;
  uint8_t *px = malloc(n);
  for (int32_t y = 0; y < z->wys; y++) {
    for (int32_t x = 0; x < z->szer; x++) {
      uint8_t *p = px + ((size_t)y * z->szer + x) * 4;
      p[0] = (uint8_t)x; p[1] = (uint8_t)y; p[2] = 128; p[3] = 255;
    }
    if ((y + 1) % (z->wys / 4) == 0) {
      usleep(10000);
      wyslij_postep(z->port, y + 1, z->wys);
    }
  }
  // Wynik bez kopiowania: VM owija `px` w Uint8List i woła finalizer po GC.
  Dart_CObject wynik = {.type = Dart_CObject_kExternalTypedData};
  wynik.value.as_external_typed_data.type = Dart_TypedData_kUint8;
  wynik.value.as_external_typed_data.length = (intptr_t)n;
  wynik.value.as_external_typed_data.data = px;
  wynik.value.as_external_typed_data.peer = px;
  wynik.value.as_external_typed_data.callback = zwolnij_piksele;
  if (!Dart_PostCObject_DL(z->port, &wynik)) free(px);  // port zamknięty
  free(z);
  return NULL;
}

void gr_renderuj_w_tle(int64_t port, int32_t szer, int32_t wys) {
  zadanie *z = malloc(sizeof *z);
  *z = (zadanie){port, szer, wys};
  pthread_t t;
  pthread_create(&t, NULL, watek, z);
  pthread_detach(t);
}
```

```console
$ SDK=/sciezka/dart-sdk/include
$ clang -shared -O2 -Wall -I$SDK -o librender.dylib src/render_port.c $SDK/dart_api_dl.c
$ nm -gU librender.dylib | grep gr_
0000000000000540 T _gr_port_init
0000000000000544 T _gr_port_zwolnione
0000000000000554 T _gr_renderuj_w_tle
```

Po stronie Darta port to po prostu `int`: `sendPort.nativePort`. Odbiór to zwykły `ReceivePort`, a wzorce z [rozdziału 7 samouczka języka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md) ładnie rozróżniają rodzaje wiadomości:

```dart
// plik: lib/render.dart
import 'dart:ffi';

@Native<IntPtr Function(Pointer<Void>)>(symbol: 'gr_port_init')
external int grPortInit(Pointer<Void> daneApi);

@Native<Int32 Function()>(symbol: 'gr_port_zwolnione')
external int grPortZwolnione();

@Native<Void Function(Int64, Int32, Int32)>(symbol: 'gr_renderuj_w_tle')
external void grRenderujWTle(int port, int szer, int wys);
```

```dart
// plik: bin/port.dart
import 'dart:ffi';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:port/render.dart';

Future<Uint8List> renderuj(int szer, int wys) async {
  final port = ReceivePort('render');
  grRenderujWTle(port.sendPort.nativePort, szer, wys);
  await for (final msg in port) {
    switch (msg) {
      case [int wiersz, int z]:
        print('postęp: $wiersz/$z');
      case Uint8List piksele:
        port.close();
        return piksele;
    }
  }
  throw StateError('port zamknięty bez wyniku');
}

Future<void> main() async {
  DynamicLibrary.open('./librender.dylib');
  // Raz na proces: przekazuje do C tablicę wskaźników do funkcji Dart_*.
  final kod = grPortInit(NativeApi.initializeApiDLData);
  print('Dart_InitializeApiDL: $kod');

  final px = await renderuj(256, 64);
  print('otrzymano ${px.length} B (${px.runtimeType}), piksel(5,3): '
      '${px.sublist((3 * 256 + 5) * 4, (3 * 256 + 5) * 4 + 4)}');
  print('zwolnione przez finalizer: ${grPortZwolnione()}');
}
// Oczekiwane wyjście:
// Dart_InitializeApiDL: 0
// postęp: 16/64
// postęp: 32/64
// postęp: 48/64
// postęp: 64/64
// otrzymano 65536 B (Uint8List), piksel(5,3): [5, 3, 128, 255]
// zwolnione przez finalizer: 0
```

(Ten przykład to osobny pakiet o nazwie `port` z tą samą zależnością `ffi`).

Na co zwrócić uwagę:

- `Dart_InitializeApiDL` zwraca 0 przy sukcesie, a niezerową wartość, gdy główne wersje API (`DART_API_DL_MAJOR_VERSION`) się nie zgadzają. Nagłówki muszą pochodzić z SDK, **którym uruchamiasz** program (albo z wersji zgodnej co do wersji głównej). Wywołaj inicjalizację raz, zanim jakikolwiek wątek C użyje `*_DL`.
- `Dart_CObject_kArray`, `kString`, `kTypedData` są **kopiowane** w chwili wysłania. Struktury `Dart_CObject` mogą leżeć na stosie wątku C.
- `Dart_CObject_kExternalTypedData` **nie kopiuje**. VM tworzy `Uint8List` nad pamięcią `px` i wywoła `callback(peer)`, gdy GC uzna listę za nieosiągalną. Licznik `zwolnione` wynosi 0, bo w chwili wypisania lista wciąż żyje. Kiedy finalizer zadziała, decyduje GC, więc tej liczby nie da się przewidzieć w przykładzie.
- Gdy `Dart_PostCObject_DL` zwraca `false` (port zamknięty, isolate zakończony), własność danych zewnętrznych zostaje **po stronie C**. Stąd `free(px)` w tej gałęzi.
- Odbiorca może być **dowolnym** isolate'em: wystarczy przekazać do C `nativePort` jego `ReceivePort`. To prosty sposób na wysyłanie wyników prosto do workera, z pominięciem głównego isolate'u.

### `listener` czy `Dart_PostCObject`?

| Kryterium | `NativeCallable.listener` | `Dart_PostCObject_DL` |
|-----------|---------------------------|------------------------|
| Co dociera do Darta | argumenty funkcji (liczby, wskaźniki, struktury) | dowolny graf: listy, napisy, typed data |
| Bufor bez kopiowania | tylko jako `Pointer` + ręczny kontrakt zwalniania | `ExternalTypedData` z finalizerem |
| Budowanie biblioteki | bez dodatków | `dart_api_dl.c` + nagłówki SDK, inicjalizacja |
| Zależność od wersji VM | brak | wersja główna API DL musi się zgadzać |
| Biblioteka „obca” (nie znasz jej kodu) | tak, wystarczy wskaźnik do funkcji | nie, C musi znać `Dart_CObject` |
| Docelowy odbiorca | isolate, który utworzył callable | dowolny `SendPort` |

Dla bibliotek pisanych przez ciebie, z dużymi buforami wyników, `Dart_PostCObject` jest wygodniejszy i tańszy. Do podpięcia się pod istniejące API z callbackami wystarcza `listener`.

> **W aplikacji graficznej:** `ExternalTypedData` to naturalny sposób oddania gotowej klatki z wątku renderującego C do Darta, bez kopii i bez ręcznego `free`. We Flutterze taki `Uint8List` może trafić prosto do `ui.ImmutableBuffer`/`decodeImageFromPixels` ([3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)).

## Ściągawka

| Mechanizm | Kto może wywołać | Wynik dla C | Domknięcia | Na co uważać |
|-----------|------------------|-------------|------------|--------------|
| `Pointer.fromFunction<T>(f, exc)` | tylko wątek isolate'u, w trakcie wywołania FFI | synchroniczny | **nie** (tylko funkcje statyczne) | brak `close` — żyje wiecznie; błąd kompilacji dla domknięcia |
| `NativeCallable<T>.isolateLocal(f, exceptionalReturn:)` | tylko wątek isolate'u | synchroniczny | tak | obcy wątek → **abort procesu**; trzyma isolate przy życiu do `close()` |
| `NativeCallable<T>.listener(f)` | **dowolny** wątek | brak (tylko `void`) | tak | wykonuje się **później**, w pętli zdarzeń; wskaźniki muszą być wtedy jeszcze ważne |
| `NativeCallable<T>.isolateGroupBound(f)` | dowolny wątek, synchronicznie | synchroniczny | tylko „trywialnie współdzielone” | w 3.14.2 stable **nie działa** — wymaga `--experimental-shared-data`, a ta flaga jest odrzucana poza kanałem dev |
| `Dart_PostCObject_DL(port, obiekt)` (C) | dowolny wątek | `bool` „przyjęto do kolejki” | — | wymaga `dart_api_dl.c` w bibliotece i inicjalizacji z Darta |

---

## Podsumowanie

1. Wybór mechanizmu zależy od wątku, który woła callback. Wątek isolate'u w trakcie wywołania FFI: `fromFunction`/`isolateLocal`. Własny wątek biblioteki: `listener` albo `Dart_PostCObject`.
2. Wyjątek w callbacku synchronicznym nie przechodzi przez C. Zostaje po cichu zamieniony na `exceptionalReturn`, obowiązkowy dla funkcji niezwracających `void`.
3. `Pointer.fromFunction` przyjmuje tylko funkcje statyczne i żyje wiecznie. Błąd „closure” wykrywa dopiero kompilator, nie `dart analyze`.
4. `NativeCallable` trzeba zamknąć (`close()`). Do tego czasu trzyma isolate przy życiu, a wywołanie po `close()` to zachowanie niezdefiniowane.
5. Callback `isolateLocal` wywołany z obcego wątku kończy proces `abort()`. Nie da się tego złapać.
6. `listener` jest asynchroniczny, tylko `void`, bez przeciwciśnienia. Wskaźniki w argumentach muszą żyć do chwili wykonania callbacku w Darcie.
7. `isolateGroupBound` istnieje w API, ale w 3.14.2 stable przerywa proces: flaga `--experimental-shared-data` działa tylko w SDK dev/main.
8. `Dart_PostCObject_DL` (z `dart_api_dl.c` wkompilowanym w bibliotekę) wysyła dowolny graf obiektów na dowolny port. `ExternalTypedData` oddaje bufor bez kopiowania, z finalizerem po stronie C.

---

## Ćwiczenia

### Ćwiczenie 1: Kto pierwszy? (Przewidź wynik)

Oba callbacki są wywoływane przez `gr_przetworz` **na wątku isolate'u**. W jakiej kolejności pojawią się linie?

```dart
// plik: bin/cw1.dart
import 'dart:async';
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

Future<void> main() async {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final gotowe = Completer<void>();
  final cb = NativeCallable<GrPostepC>.listener((int k, int z) {
    print('listener $k/$z');
    if (k == z) gotowe.complete();
  });
  final lokalny = NativeCallable<GrPostepC>.isolateLocal((int k, int z) {
    print('lokalny $k/$z');
  });

  grPrzetworz(2, cb.nativeFunction); // ten sam wątek co isolate!
  grPrzetworz(2, lokalny.nativeFunction);
  print('po wywołaniach');
  await gotowe.future;
  print('koniec');
  cb.close();
  lokalny.close();
}
```

<details><summary>Odpowiedź</summary>

```
lokalny 1/2
lokalny 2/2
po wywołaniach
listener 1/2
listener 2/2
koniec
```

`listener` **zawsze** tylko wysyła wiadomość, nawet gdy C wywołuje go z wątku isolate'u. Wiadomości czekają w kolejce, aż `main` dojdzie do `await`. `isolateLocal` wykonuje się od razu, wewnątrz drugiego `grPrzetworz`. Kolejność wywołań w kodzie (listener pierwszy) nie ma znaczenia.

</details>

### Ćwiczenie 2: Log, który się wywraca (Znajdź błąd)

Biblioteka loguje z wątku roboczego. Program czasem wypisuje śmieci, a w tym uruchomieniu kończy się SIGSEGV. Dlaczego? Popraw kontrakt po obu stronach.

```c
// plik: src/log.c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef void (*gr_log_fn)(const char *tekst);

static void *watek_logu(void *arg) {
  gr_log_fn log = (gr_log_fn)arg;
  for (int i = 1; i <= 3; i++) {
    char bufor[64];
    snprintf(bufor, sizeof bufor, "kafelek %d gotowy", i);
    log(bufor);  // bufor żyje tylko do końca tej iteracji
  }
  return NULL;
}

void gr_loguj_w_tle(gr_log_fn log) {
  pthread_t t;
  pthread_create(&t, NULL, watek_logu, (void *)log);
  pthread_join(t, NULL);  // czeka na wątek, ale NIE na wykonanie callbacków w Darcie
}
```

```dart
// plik: bin/cw2.dart
import 'dart:async';
import 'dart:ffi';

import 'package:ffi/ffi.dart';

typedef GrLogC = Void Function(Pointer<Utf8>);

@Native<Void Function(Pointer<NativeFunction<GrLogC>>)>(symbol: 'gr_loguj_w_tle')
external void grLogujWTle(Pointer<NativeFunction<GrLogC>> log);

Future<void> main() async {
  DynamicLibrary.open('./liblog.dylib');
  var ile = 0;
  final gotowe = Completer<void>();
  final cb = NativeCallable<GrLogC>.listener((Pointer<Utf8> tekst) {
    print('log: ${tekst.toDartString()}');
    if (++ile == 3) gotowe.complete();
  });
  grLogujWTle(cb.nativeFunction);
  await gotowe.future;
  cb.close();
}
// Przykładowe wyjście (zachowanie niezdefiniowane):
// ===== CRASH =====
// si_signo=Segmentation fault: 11(11), si_code=SEGV_ACCERR(2), si_addr=0x16dd7ef68
// ...
//   pc 0x0000000110b31ee0 fp 0x000000016dcf2378 [Unoptimized] Utf8Pointer|toDartString+0x2f0
//   pc 0x0000000110b31a20 fp 0x000000016dcf23c0 [Unoptimized] main.<anonymous closure>.<anonymous closure>+0x100
```

<details><summary>Odpowiedź</summary>

`listener` przekazuje do Darta tylko **adres** `bufor`. Funkcja Darta wykona się dopiero wtedy, gdy `main` odda sterowanie pętli zdarzeń. Wtedy wątek C już się zakończył, a jego stos został zwolniony (`SEGV_ACCERR` pod adresem stosu). `pthread_join` niczego nie zmienia: czeka na wątek C, a nie na kolejkę wiadomości isolate'u.

Poprawka: wskaźnik musi przenosić **własność**. C alokuje kopię, a Dart ją zwalnia funkcją z tej samej biblioteki ([1.2](02-pamiec-i-wlasnosc.md)):

```c
// plik: src/log.c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef void (*gr_log_fn)(char *tekst);

// Odbiorca komunikatu zwalnia go tą funkcją.
void gr_log_zwolnij(char *tekst) { free(tekst); }

static void *watek_logu(void *arg) {
  gr_log_fn log = (gr_log_fn)arg;
  for (int i = 1; i <= 3; i++) {
    char bufor[64];
    snprintf(bufor, sizeof bufor, "kafelek %d gotowy", i);
    log(strdup(bufor));  // własność przechodzi na odbiorcę
  }
  return NULL;
}

void gr_loguj_w_tle(gr_log_fn log) {
  pthread_t t;
  pthread_create(&t, NULL, watek_logu, (void *)log);
  pthread_join(t, NULL);
}
```

```dart
// plik: bin/cw2.dart
import 'dart:async';
import 'dart:ffi';

import 'package:ffi/ffi.dart';

typedef GrLogC = Void Function(Pointer<Utf8>);

@Native<Void Function(Pointer<NativeFunction<GrLogC>>)>(symbol: 'gr_loguj_w_tle')
external void grLogujWTle(Pointer<NativeFunction<GrLogC>> log);

@Native<Void Function(Pointer<Utf8>)>(symbol: 'gr_log_zwolnij')
external void grLogZwolnij(Pointer<Utf8> tekst);

Future<void> main() async {
  DynamicLibrary.open('./liblog.dylib');
  var ile = 0;
  final gotowe = Completer<void>();
  final cb = NativeCallable<GrLogC>.listener((Pointer<Utf8> tekst) {
    try {
      print('log: ${tekst.toDartString()}');
    } finally {
      grLogZwolnij(tekst); // odbiorca jest właścicielem
    }
    if (++ile == 3) gotowe.complete();
  });
  grLogujWTle(cb.nativeFunction);
  await gotowe.future;
  cb.close();
}
// Oczekiwane wyjście:
// log: kafelek 1 gotowy
// log: kafelek 2 gotowy
// log: kafelek 3 gotowy
```

Alternatywa bez ręcznego zwalniania to `Dart_PostCObject_DL` z `Dart_CObject_kString`: napis zostaje skopiowany w chwili wysłania, więc bufor na stosie wystarcza.

</details>

### Ćwiczenie 3: Globalny stan w callbacku (Przepisz idiomatycznie)

Funkcja progowania obrazu przekazuje stan przez zmienne globalne, bo `fromFunction` nie przyjmuje domknięć. Dwa równoległe wywołania (np. z `async` przeplatanym z innym kodem, który też ustawia `_prog`) zepsułyby wynik. Przepisz ją na `NativeCallable.isolateLocal` ze stanem lokalnym i gwarantowanym `close()`.

```dart
// plik: bin/cw3_przed.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:zwrotne/zdarzenia.dart';

// Stan „przemycany” przez zmienne globalne, bo fromFunction nie przyjmie domknięcia.
int _prog = 0;
int _ileJasnych = 0;

int _progujGlobalnie(int v) {
  if (v >= _prog) {
    _ileJasnych++;
    return 255;
  }
  return 0;
}

int progujBufor(Pointer<Uint8> dane, int n, int prog) {
  _prog = prog;
  _ileJasnych = 0;
  grMapuj(dane, n, Pointer.fromFunction<GrMapaC>(_progujGlobalnie, 0));
  return _ileJasnych;
}

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');
  final dane = calloc<Uint8>(5);
  dane.asTypedList(5).setAll(0, [10, 130, 128, 200, 90]);
  print('jasnych: ${progujBufor(dane, 5, 128)}, bufor: ${dane.asTypedList(5)}');
  calloc.free(dane);
}
// Oczekiwane wyjście:
// jasnych: 3, bufor: [0, 255, 255, 255, 0]
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3_po.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:zwrotne/zdarzenia.dart';

int progujBufor(Pointer<Uint8> dane, int n, int prog) {
  var ileJasnych = 0; // stan lokalny, nie globalny
  final f = NativeCallable<GrMapaC>.isolateLocal((int v) {
    if (v < prog) return 0;
    ileJasnych++;
    return 255;
  }, exceptionalReturn: 0);
  try {
    grMapuj(dane, n, f.nativeFunction);
  } finally {
    f.close(); // C nie trzyma wskaźnika po powrocie z gr_mapuj
  }
  return ileJasnych;
}

void main() {
  DynamicLibrary.open('./libzdarzenia.dylib');
  using((arena) {
    final dane = arena<Uint8>(5);
    dane.asTypedList(5).setAll(0, [10, 130, 128, 200, 90]);
    print('jasnych: ${progujBufor(dane, 5, 128)}, bufor: ${dane.asTypedList(5)}');
  });
}
// Oczekiwane wyjście:
// jasnych: 3, bufor: [0, 255, 255, 255, 0]
```

- Stan żyje w domknięciu, więc każde wywołanie `progujBufor` ma własny.
- `try`/`finally` zamyka callable także wtedy, gdy wywołanie C rzuci (np. `ArgumentError` przy brakującym symbolu). Zamknięcie zaraz po powrocie jest bezpieczne, bo `gr_mapuj` jest synchroniczne i nie przechowuje `f`.
- Pamięć bufora sprząta `using` ([1.2](02-pamiec-i-wlasnosc.md)).
- W prawdziwym kodzie progowanie i tak należy zrobić w C albo w Darcie na `Uint8List`, bez callbacku per piksel. Ten przykład ćwiczy sam mechanizm.

</details>

### Ćwiczenie 4: Postęp jako `Stream` (Zadanie)

Napisz `Stream<int> postepWTle(int kroki)`, który uruchamia `gr_przetworz_w_tle` dopiero przy subskrypcji (`onListen`), emituje postęp w procentach i zamyka się po ostatnim kroku. Callable ma żyć dokładnie tyle, ile praca C, a program ma się sam zakończyć.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
import 'dart:async';
import 'dart:ffi';

import 'package:zwrotne/zdarzenia.dart';

/// Postęp pracy wątku C jako strumień. Callable żyje dokładnie tyle co strumień.
Stream<int> postepWTle(int kroki, {int przerwaMs = 5}) {
  late final StreamController<int> kontroler;
  late final NativeCallable<GrPostepC> cb;
  kontroler = StreamController<int>(onListen: () {
    cb = NativeCallable<GrPostepC>.listener((int krok, int z) {
      if (kontroler.isClosed) return;
      kontroler.add(krok * 100 ~/ z);
      if (krok == z) {
        cb.close();
        kontroler.close();
      }
    });
    grPrzetworzWTle(kroki, przerwaMs, cb.nativeFunction);
  });
  return kontroler.stream;
}

Future<void> main() async {
  DynamicLibrary.open('./libzdarzenia.dylib');
  await for (final procent in postepWTle(4)) {
    print('$procent%');
  }
  print('strumień zamknięty, proces może się zakończyć');
}
// Oczekiwane wyjście:
// 25%
// 50%
// 75%
// 100%
// strumień zamknięty, proces może się zakończyć
```

Celowo **nie** ma `onCancel`, który zamykałby `cb`. Gdy subskrybent zrezygnuje wcześniej, wątek C nadal pracuje i wywoła wskaźnik. Zamknięcie callable'a w `onCancel` byłoby zachowaniem niezdefiniowanym. Prawidłowe anulowanie wymaga wsparcia biblioteki C: funkcji `gr_anuluj(zadanie)`, po której C gwarantuje brak dalszych wywołań (np. potwierdzeniem w ostatnim callbacku). Dopiero wtedy wolno zamknąć callable.

</details>

---

**Następny moduł:** [1.4 Wątki, isolate'y i FFI](04-watki-i-isolatey.md)
**Poprzedni moduł:** [1.2 FFI: pamięć i własność](02-pamiec-i-wlasnosc.md)
