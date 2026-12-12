---
id: "1.4"
title: "Wątki, isolate'y i FFI"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "FFI: pamięć i własność"
  - "Wywołania zwrotne z C do Darta"
  - "Isolate'y — prawdziwa równoległość"
---

# 1.4 Wątki, isolate'y i FFI

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.2 FFI: pamięć i własność](02-pamiec-i-wlasnosc.md), [1.3 Wywołania zwrotne z C do Darta](03-wywolania-zwrotne.md), [8.4 Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)
- **Cele nauki:**
  1. Rozumieć, że wywołanie FFI jest synchroniczne i blokuje pętlę zdarzeń isolate'u. Umieć przenieść je do `Isolate.run` albo długożyjącego workera.
  2. Wiedzieć, co isolate'y współdzielą w świecie C: bibliotekę, jej zmienne globalne, stertę `malloc`. Wiedzieć też, czego **nie** współdzielą.
  3. Przekazywać bufory natywne między isolate'ami (`Pointer` lub adres jako `int`) z jasnym kontraktem: kto zwalnia i kiedy.
  4. Wybierać między równoległością w C (pthread) a równoległością na isolate'ach.
  5. Znać koszt `isLeaf` przy długich wywołaniach i pułapkę wątkowo-zależnych API C (*thread affinity*).

---

Isolate'y Darta nie współdzielą sterty **Darta**. Proces jest jednak jeden. Biblioteka C załadowana raz jest widoczna we wszystkich isolate'ach, jej zmienne globalne istnieją w jednym egzemplarzu, a pamięć z `malloc` jest wspólna. Przez FFI wracają więc wszystkie problemy klasycznej wielowątkowości, których Dart chroni cię na swojej stercie.

---

## 1. Biblioteka C dla przykładów

```c
// plik: src/watki.h
#pragma once
#include <stddef.h>
#include <stdint.h>

// Symulacja blokującego wywołania (czekanie na dysk, GPU, dekoder sprzętowy).
void gr_czekaj_ms(int32_t ms);

// Licznik globalny biblioteki — JEDEN na cały proces.
void gr_licznik_zeruj(void);
int64_t gr_licznik(void);
void gr_licznik_dodaj(int32_t ile);         // bez synchronizacji (błąd!)
void gr_licznik_dodaj_atomowo(int32_t ile); // __atomic

// Biblioteka wielowątkowa: rozjaśnia bufor, dzieląc go na `watki` pasów.
void gr_rozjasnij_rownolegle(uint8_t *px, size_t n, int32_t delta, int32_t watki);
// To samo na jednym wątku (dla porównania i dla pasów liczonych w isolate'ach).
void gr_rozjasnij(uint8_t *px, size_t n, int32_t delta);
```

```c
// plik: src/watki.c
#include "watki.h"

#include <pthread.h>
#include <unistd.h>

void gr_czekaj_ms(int32_t ms) { usleep((useconds_t)ms * 1000); }

static int64_t licznik = 0;

void gr_licznik_zeruj(void) { licznik = 0; }
int64_t gr_licznik(void) { return __atomic_load_n(&licznik, __ATOMIC_SEQ_CST); }

void gr_licznik_dodaj(int32_t ile) {
  for (int32_t i = 0; i < ile; i++) {
    // volatile: kompilator nie zwinie pętli do jednego dodawania
    *(volatile int64_t *)&licznik += 1;
  }
}

void gr_licznik_dodaj_atomowo(int32_t ile) {
  for (int32_t i = 0; i < ile; i++) __atomic_fetch_add(&licznik, 1, __ATOMIC_RELAXED);
}

void gr_rozjasnij(uint8_t *px, size_t n, int32_t delta) {
  for (size_t i = 0; i < n; i++) {
    int32_t v = px[i] + delta;
    px[i] = (uint8_t)(v > 255 ? 255 : (v < 0 ? 0 : v));
  }
}

typedef struct {
  uint8_t *px;
  size_t n;
  int32_t delta;
} pas;

static void *watek_pasa(void *arg) {
  pas *p = arg;
  gr_rozjasnij(p->px, p->n, p->delta);
  return NULL;
}

void gr_rozjasnij_rownolegle(uint8_t *px, size_t n, int32_t delta, int32_t watki) {
  pthread_t t[64];
  pas pasy[64];
  if (watki > 64) watki = 64;
  size_t na_watek = (n + watki - 1) / watki;
  for (int32_t i = 0; i < watki; i++) {
    size_t od = (size_t)i * na_watek;
    size_t ile = od >= n ? 0 : (n - od < na_watek ? n - od : na_watek);
    pasy[i] = (pas){px + od, ile, delta};
    pthread_create(&t[i], NULL, watek_pasa, &pasy[i]);
  }
  for (int32_t i = 0; i < watki; i++) pthread_join(t[i], NULL);
}
```

```console
$ clang -shared -O2 -Wall -o libwatki.dylib src/watki.c
```

```dart
// plik: lib/watki.dart
import 'dart:ffi';

@Native<Void Function(Int32)>(symbol: 'gr_czekaj_ms')
external void grCzekajMs(int ms);

// Ta sama funkcja C, ale zadeklarowana jako leaf — tylko do eksperymentu z sekcji 6.
@Native<Void Function(Int32)>(symbol: 'gr_czekaj_ms', isLeaf: true)
external void grCzekajMsLeaf(int ms);

@Native<Void Function()>(symbol: 'gr_licznik_zeruj')
external void grLicznikZeruj();

@Native<Int64 Function()>(symbol: 'gr_licznik')
external int grLicznik();

@Native<Void Function(Int32)>(symbol: 'gr_licznik_dodaj')
external void grLicznikDodaj(int ile);

@Native<Void Function(Int32)>(symbol: 'gr_licznik_dodaj_atomowo')
external void grLicznikDodajAtomowo(int ile);

@Native<Void Function(Pointer<Uint8>, Size, Int32)>(symbol: 'gr_rozjasnij')
external void grRozjasnij(Pointer<Uint8> px, int n, int delta);

@Native<Void Function(Pointer<Uint8>, Size, Int32, Int32)>(
    symbol: 'gr_rozjasnij_rownolegle')
external void grRozjasnijRownolegle(
    Pointer<Uint8> px, int n, int delta, int watki);
```

Pakiet nazywa się `watki` (zależność `ffi: ^2.2.0`). Jak w poprzednich modułach bibliotekę ładujemy przez `DynamicLibrary.open`, a `@Native` znajduje symbole w procesie.

---

## 2. Blokujące wywołanie C zatrzymuje pętlę zdarzeń

Wywołanie FFI to zwykłe wywołanie funkcji: wątek isolate'u wchodzi do C i wraca dopiero wtedy, gdy C skończy. W tym czasie isolate nie obsłuży timera, odpowiedzi z gniazda ani (we Flutterze) klatki. Słowo `async` przy funkcji Darta niczego tu nie zmienia ([8.4, sekcja 1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)).

```dart
// plik: bin/blokada.dart
import 'dart:async';
import 'dart:ffi';
import 'dart:isolate';

import 'package:watki/watki.dart';

Future<void> zmierz(String opis, Future<void> Function() praca) async {
  var tiki = 0;
  final timer =
      Timer.periodic(const Duration(milliseconds: 10), (_) => tiki++);
  final sw = Stopwatch()..start();
  await praca();
  timer.cancel();
  print('$opis: ${sw.elapsedMilliseconds} ms, tików timera: $tiki');
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');

  // 1. Wywołanie FFI jest synchroniczne — pętla zdarzeń stoi.
  await zmierz('w głównym isolate\'cie', () async => grCzekajMs(300));

  // 2. To samo w Isolate.run — główny isolate obsługuje timery.
  //    Biblioteki nie otwieramy ponownie: jest już załadowana do procesu.
  await zmierz('w Isolate.run', () => Isolate.run(() => grCzekajMs(300)));
}
// Przykładowe wyjście (zależy od maszyny):
// w głównym isolate'cie: 305 ms, tików timera: 0
// w Isolate.run: 306 ms, tików timera: 30
```

Zero tików w pierwszym wierszu to nie „opóźnione” tiki. Timer okresowy nie nadrabia straconych okresów, więc te zdarzenia po prostu przepadły.

Kiedy przenosić wywołanie do innego isolate'u? Reguła z interfejsów graficznych: **wszystko, co może trwać dłużej niż ułamek klatki** (kilka ms przy 60 Hz). Dotyczy to dekodowania obrazów, triangulacji, budowania struktur przyspieszających, I/O w bibliotece C i czekania na GPU. Krótkie wywołania (ustawienie parametru, odczyt stanu) zostaw w głównym isolate'cie: `Isolate.run` sam kosztuje dziesiątki mikrosekund.

Domknięcie przekazane do `Isolate.run` przechwyciło tu tylko `int`. Funkcja `grCzekajMs` jest `external` z `@Native`, więc w nowym isolate'cie rozwiązuje symbol sama, w tym samym procesie. Biblioteka otwarta w `main` **jest już załadowana**: `dlopen` działa na poziomie procesu, nie isolate'u.

---

## 3. Co isolate'y współdzielą: bibliotekę i jej globalne

```dart
// plik: bin/licznik.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:watki/watki.dart';

const isolatow = 4;
const naIsolate = 2000000;

Future<int> policz(void Function(int) dodaj) async {
  grLicznikZeruj();
  await Future.wait([
    for (var i = 0; i < isolatow; i++) Isolate.run(() => dodaj(naIsolate)),
  ]);
  return grLicznik();
}

Future<void> main() async {
  final a = DynamicLibrary.open('./libwatki.dylib');
  final b = DynamicLibrary.open('./libwatki.dylib');
  print('ten sam uchwyt dlopen: ${a.handle == b.handle}');

  print('oczekiwane:     ${isolatow * naIsolate}');
  print('bez synchr.:    ${await policz(grLicznikDodaj)}');
  print('atomowo:        ${await policz(grLicznikDodajAtomowo)}');
}
// Przykładowe wyjście (zależy od maszyny):
// ten sam uchwyt dlopen: true
// oczekiwane:     8000000
// bez synchr.:    3772227
// atomowo:        8000000
```

Wnioski:

- **Jedna kopia biblioteki na proces.** Drugie `DynamicLibrary.open` zwraca ten sam uchwyt (`dlopen` liczy referencje). Otwieranie biblioteki w każdym isolate'cie jest dozwolone i tanie, ale niczego nie izoluje.
- **Zmienne globalne C to wspólny stan.** Cztery isolate'y wywołujące niesynchronizowany kod C to cztery wątki ścigające się o tę samą komórkę pamięci. Zgubiliśmy ponad połowę inkrementacji. Model „isolate'y = brak wyścigów” kończy się na granicy FFI.
- Naprawa należy do **C**: `__atomic`/`<stdatomic.h>` dla prostych liczników, `pthread_mutex_t` dla złożonych struktur. Po stronie Darta nie ma muteksu działającego między isolate'ami, a w `dart:ffi` (3.14.2) nie ma atomowych operacji na `Pointer`. Jeśli potrzebujesz atomiku na pamięci natywnej, wystaw go jako małą funkcję C (najlepiej `isLeaf: true`). Ten wzorzec wraca w [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md).

> **Pułapka:** biblioteka „niebezpieczna wątkowo” (*not thread-safe*) w dokumentacji C oznacza: **nie wywołuj jej równolegle z kilku isolate'ów**. Najprostsze rozwiązanie to jeden isolate-właściciel biblioteki (worker z ćwiczenia 4), do którego pozostałe wysyłają zlecenia.

> **W aplikacji graficznej:** to samo dotyczy globalnych stanów typu „aktualny kontekst”, „ostatni błąd” (`gr_last_error()`), pamięci podręcznej glifów czy alokatora puli. Jeśli backend obliczeniowy uruchamia kilka workerów, sprawdź, które funkcje biblioteki trzymają stan globalny.

---

## 4. Bufory natywne między isolate'ami

Isolate'y nie współdzielą sterty Darta, ale **pamięć natywna jest wspólna**. Dlatego duży bufor (klatka, siatka) najlepiej trzymać po stronie C/`malloc`. Między isolate'ami przekazujesz tylko jego adres, bez kopiowania megabajtów przez porty.

### Co da się wysłać

Moduł [10.6 samouczka języka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md) uprasza sprawę, pisząc, że `Pointer` nie może przejść między isolate'ami. Według dokumentacji `SendPort.send` w SDK 3.14.2, w obrębie **jednej grupy isolate'ów** (`Isolate.spawn`, `Isolate.run`) wysłać można prawie wszystko. Wyjątki to obiekty z zasobami natywnymi: `DynamicLibrary`, `Finalizable`, `Finalizer`, `NativeFinalizer`, `ReceivePort`, `Socket` i podobne. Sam `Pointer` to tylko adres, więc **przechodzi**:

```dart
// plik: bin/wysylanie.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';

final class Obraz implements Finalizable {
  final Pointer<Uint8> px;
  Obraz(this.px);
}

// Komunikat ma kolejne linie ze „ścieżką” do winnego pola — tu wystarczy pierwsza.
String pierwszaLinia(ArgumentError e) => '${e.message}'.split('\n').first;

Future<void> main() async {
  final p = calloc<Int32>()..value = 7;
  print('Pointer w Isolate.run: ${await Isolate.run(() => p.value)}');

  final lib = DynamicLibrary.process();
  try {
    await Isolate.run(() => lib.providesSymbol('malloc'));
  } on ArgumentError catch (e) {
    print('DynamicLibrary: ${pierwszaLinia(e)}');
  }

  final obraz = Obraz(p.cast());
  try {
    await Isolate.run(() => obraz.px.address);
  } on ArgumentError catch (e) {
    print('Finalizable: ${pierwszaLinia(e)}');
  }
  calloc.free(p);
}
// Oczekiwane wyjście:
// Pointer w Isolate.run: 7
// DynamicLibrary: Illegal argument in isolate message: (object is a DynamicLibrary)
// Finalizable: Illegal argument in isolate message: object is unsendable - Library:'file:///sciezka/watki/bin/wysylanie.dart' Class: Obraz (see restrictions listed at `SendPort.send()` documentation for more information)
```

Do isolate'u utworzonego przez `Isolate.spawnUri` (inna grupa, inny kod) przechodzą tylko typy podstawowe. Wtedy wysyłaj adres jako `int` i odtwarzaj go przez `Pointer.fromAddress`. Adres jako `int` jest też najczytelniejszym zapisem intencji: „przekazuję **pożyczkę** pamięci, nie własność”.

### Kontrakt: właściciel zwalnia po zakończeniu wszystkich pożyczek

Przykład dzieli klatkę 4K na pasy liczone w czterech isolate'ach i porównuje to z biblioteką C, która sama tworzy wątki:

```dart
// plik: bin/pasy.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

const szer = 3840, wys = 2160, n = szer * wys * 4; // klatka 4K RGBA

/// Każdy isolate dostaje tylko liczby: adres początku pasa i jego długość.
Future<void> rozjasnijWIsolateach(Pointer<Uint8> px, int delta, int ile) {
  final naPas = (n / ile).ceil();
  return Future.wait([
    for (var i = 0; i < ile; i++)
      () {
        final adres = px.address + i * naPas; // int — zawsze da się wysłać
        final dlugosc = i == ile - 1 ? n - i * naPas : naPas;
        return Isolate.run(() =>
            grRozjasnij(Pointer<Uint8>.fromAddress(adres), dlugosc, delta));
      }(),
  ]);
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final px = calloc<Uint8>(n); // właściciel: main — zwalnia po zakończeniu WSZYSTKICH pasów
  try {
    final sw = Stopwatch()..start();
    grRozjasnij(px, n, 1);
    print('1 wątek C:           ${sw.elapsedMicroseconds} µs');

    sw.reset();
    grRozjasnijRownolegle(px, n, 1, 4);
    print('4 wątki C (pthread): ${sw.elapsedMicroseconds} µs');

    sw.reset();
    await rozjasnijWIsolateach(px, 1, 4);
    print('4 isolate\'y:         ${sw.elapsedMicroseconds} µs');

    final widok = px.asTypedList(n);
    print('piksel 0: ${widok[0]}, ostatni: ${widok[n - 1]}');
  } finally {
    calloc.free(px);
  }
}
```

```console
$ dart compile exe bin/pasy.dart -o pasy
Generated: /sciezka/watki/pasy
$ ./pasy
1 wątek C:           6525 µs
4 wątki C (pthread): 2543 µs
4 isolate'y:         4250 µs
piksel 0: 3, ostatni: 3
$ ./pasy
1 wątek C:           9515 µs
4 wątki C (pthread): 2450 µs
4 isolate'y:         2246 µs
piksel 0: 3, ostatni: 3
```

Liczby bardzo się wahają. Pierwszy przebieg płaci za pierwsze dotknięcie stron świeżo zaalokowanej pamięci, a start isolate'ów raz trafia w ciepłą, raz w zimną pulę wątków VM. Ogólny obraz jest jednak stały:

- Dla krótkich operacji na pikselach **wątki w C** są przewidywalniejsze. Nie płacą za tworzenie isolate'u (dziesiątki µs i własna sterta) i nie przechodzą przez porty.
- Isolate'y opłacają się, gdy w workerze działa **dużo kodu Darta** (parsowanie, logika, budowanie siatek), a FFI to tylko część pracy.
- W obu wariantach `free` następuje dopiero po `await` na **wszystkich** zadaniach. Zwolnienie wcześniej, np. w `finally` funkcji, która nie czekała na workery, to użycie po zwolnieniu w innym isolate'cie. Ten błąd nie zawsze się wysypuje, czasem tylko psuje piksele.

> **Pułapka:** pasy liczone równolegle nie mogą się nakładać. Dwa wątki piszące do tych samych bajtów to wyścig o dane, mimo że „w Darcie nie ma wyścigów”. Przy filtrach z sąsiedztwem (rozmycie) każdy pas czyta zakładkę sąsiada, ale pisze tylko do swojego zakresu, najlepiej do **osobnego** bufora wyjściowego.

---

## 5. Isolate to nie wątek: migracja i API przywiązane do wątku

Isolate'y wykonuje pula wątków VM. Kolejne tury pętli zdarzeń tego samego isolate'u mogą trafić na **różne** wątki systemowe:

```dart
// plik: bin/watek_isolatu.dart
import 'dart:ffi';
import 'dart:isolate';

// pthread_self z libc — już załadowanej do procesu.
@Native<IntPtr Function()>(symbol: 'pthread_self')
external int pthreadSelf();

/// Ile różnych wątków systemowych wykonało kod tego isolate'u w 50 turach.
Future<int> ileWatkow() async {
  final watki = <int>{};
  for (var i = 0; i < 50; i++) {
    watki.add(pthreadSelf());
    await Future<void>.delayed(const Duration(milliseconds: 2));
  }
  return watki.length;
}

Future<void> main() async {
  print('main: ${await ileWatkow()}');
  final wyniki = await Future.wait(
      [for (var i = 0; i < 8; i++) Isolate.run(ileWatkow)]);
  print('8 workerów: $wyniki');
}
// Przykładowe wyjście (zależy od maszyny):
// main: 1
// 8 workerów: [4, 4, 4, 4, 3, 4, 4, 3]
```

W tym pomiarze główny isolate programu `dart` został na jednym wątku, ale workery skakały między trzema–pięcioma. Nie jest to gwarancja w żadną stronę. We Flutterze główny isolate działa na stałym wątku UI (szczegóły w [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)).

Konsekwencje dla FFI:

- **Wątkowo-zależne API C** psują się w workerach. Chodzi o kontekst OpenGL „bieżący dla wątku” (`CGLSetCurrentContext`, `eglMakeCurrent`), `errno` czytane w osobnym wywołaniu FFI, zmienne `thread_local` biblioteki i niektóre API okienkowe, które muszą działać na wątku głównym procesu. Ustawienie kontekstu w jednym wywołaniu FFI nie gwarantuje, że następne wywołanie z tego samego isolate'u trafi na ten sam wątek.
- Rozwiązaniem jest **własny wątek C** będący właścicielem takiego zasobu: biblioteka uruchamia pthread z kolejką poleceń. Dart wrzuca polecenia (krótkie wywołania FFI), a wyniki wracają przez `NativeCallable.listener` lub `Dart_PostCObject` ([1.3](03-wywolania-zwrotne.md)).
- Pojedyncze wywołanie FFI zawsze wykonuje się w całości na jednym wątku, więc `errno` odczytane **wewnątrz** tej samej funkcji C jest bezpieczne.

> **W aplikacji graficznej:** właśnie dlatego natywny renderer (GL/Metal/Vulkan) prawie zawsze ma własny wątek renderujący w C/C++. Dart przez FFI tylko przygotowuje dane: bufory wierzchołków, tekstury, listy poleceń. Nie „trzyma kontekstu”.

---

## 6. `isLeaf` a długie wywołania: GC całej grupy czeka

Z [1.2](02-pamiec-i-wlasnosc.md) znasz `isLeaf: true` jako tańsze wywołanie, wymagane m.in. przez `.address` na typed data. Dokumentacja `dart:ffi` ostrzega: wątek w wywołaniu leaf nie współpracuje z runtime'em. Jeśli inny isolate **z tej samej grupy** potrzebuje synchronizacji wszystkich wątków (np. GC), musi czekać, aż wywołanie leaf się skończy. Pomiar:

```dart
// plik: bin/leaf_gc.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:watki/watki.dart';

/// Alokuje przez ~1 s i zwraca najdłuższą przerwę między kolejnymi iteracjami.
int najdluzszaPrzerwaMs() {
  final sw = Stopwatch()..start();
  var ostatnio = 0, maks = 0;
  var smieci = <List<int>>[];
  while (sw.elapsedMilliseconds < 1000) {
    smieci.add(List<int>.filled(1000, 0)); // dużo krótkotrwałych obiektów → częste GC
    if (smieci.length > 1000) smieci = [];
    final teraz = sw.elapsedMilliseconds;
    if (teraz - ostatnio > maks) maks = teraz - ostatnio;
    ostatnio = teraz;
  }
  return maks;
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  for (final leaf in [false, true]) {
    final drugi = Isolate.run(() {
      for (var i = 0; i < 4; i++) {
        leaf ? grCzekajMsLeaf(200) : grCzekajMs(200);
      }
    });
    final maks = najdluzszaPrzerwaMs();
    await drugi;
    print('${leaf ? 'leaf    ' : 'zwykłe  '} wywołanie w drugim isolate\'cie: '
        'najdłuższa przerwa w main = $maks ms');
  }
}
```

```console
$ dart compile exe bin/leaf_gc.dart -o leaf_gc
Generated: /sciezka/watki/leaf_gc
$ ./leaf_gc
zwykłe   wywołanie w drugim isolate'cie: najdłuższa przerwa w main = 1 ms
leaf     wywołanie w drugim isolate'cie: najdłuższa przerwa w main = 202 ms
$ ./leaf_gc
zwykłe   wywołanie w drugim isolate'cie: najdłuższa przerwa w main = 3 ms
leaf     wywołanie w drugim isolate'cie: najdłuższa przerwa w main = 203 ms
```

Główny isolate **nie woła** żadnej funkcji C, a i tak zamiera na 200 ms, czyli dokładnie na czas jednego wywołania leaf w workerze. To ten sam mechanizm, który w aplikacji Flutter zamienia „worker w tle” w gubienie klatek na wątku UI.

Reguła: `isLeaf: true` tylko dla funkcji **krótkich i nieblokujących** (mikrosekundy): arytmetyka na buforze, odczyt pola, atomik. Nigdy dla I/O, czekania na muteks, `usleep`, dekodowania całego obrazu ani niczego, co może wywołać callback do Darta (to jest wprost zabronione).

---

## 7. Podsumowanie decyzji: gdzie wykonać wywołanie C

| Sytuacja | Rozwiązanie |
|----------|-------------|
| krótkie (< ~1 ms), rzadkie wywołanie | bezpośrednio w bieżącym isolate'cie |
| krótkie, gorące wywołanie na buforze | `@Native(isLeaf: true)`, także `.address` ([1.2](02-pamiec-i-wlasnosc.md)) |
| długie, jednorazowe zadanie | `Isolate.run(() => grFunkcja(...))` |
| strumień zadań dla tej samej biblioteki / biblioteka niebezpieczna wątkowo | długożyjący worker-właściciel (ćwiczenie 4) |
| równoległe przetwarzanie pikseli | wątki w C (`gr_*_rownolegle`), wołane z jednego workera |
| API przywiązane do wątku (GL, okna) | własny wątek C + kolejka poleceń + `listener`/`Dart_PostCObject` |
| duże dane między isolate'ami | bufor natywny + `Pointer`/adres; większe kopie Darta przez `TransferableTypedData`/`Isolate.exit` ([8.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)) |

## Ściągawka

| Zagadnienie | Jak jest | Na co uważać |
|-------------|----------|--------------|
| wywołanie FFI | synchroniczne, w wątku isolate'u | 300 ms w C = 300 ms martwej pętli zdarzeń (timery, I/O, klatki UI) |
| biblioteka w drugim isolate'cie | już załadowana do procesu; `@Native` działa bez ponownego `open` | `DynamicLibrary` **nie da się** wysłać przez port |
| zmienne globalne C | **jedna kopia na proces** | wyścigi między isolate'ami jak między wątkami; potrzebne atomiki/muteksy w C |
| `Pointer` przez `SendPort`/`Isolate.run` | w 3.14.2 **dozwolony** w obrębie grupy isolate'ów (to tylko adres) | kto zwalnia? zwolnienie przed końcem pracy workera = użycie po zwolnieniu |
| obiekt `Finalizable` (z `NativeFinalizer`) | **nie da się** wysłać | domknięcie w `Isolate.run` przechwytujące taki obiekt → błąd |
| `isLeaf: true` | szybsze wywołanie | długie wywołanie leaf wstrzymuje GC **całej grupy** isolate'ów |
| wątek systemowy isolate'u | workery **migrują** między wątkami puli VM | API C przywiązane do wątku (konteksty GL, TLS) psują się |
| równoległość | isolate'y albo wątki w C | dla operacji na pikselach wątki C są zwykle tańsze i prostsze |

---

## Podsumowanie

1. Wywołanie FFI jest synchroniczne: blokuje wątek isolate'u razem z jego pętlą zdarzeń. Długie wywołania przenosi się do `Isolate.run` albo do workera.
2. Biblioteka C jest ładowana raz na proces. `@Native` działa w każdym isolate'cie bez ponownego `open`, a kolejne `DynamicLibrary.open` zwracają ten sam uchwyt.
3. Zmienne globalne C są wspólne dla wszystkich isolate'ów. Wywołania z kilku isolate'ów to zwykła wielowątkowość, a synchronizację (atomiki, muteksy) zapewnia C.
4. W obrębie grupy isolate'ów `Pointer` można wysłać przez port lub przechwycić w `Isolate.run`. `DynamicLibrary` i obiektów `Finalizable` nie można. Między grupami wysyłaj adres jako `int`.
5. Pamięć natywna pożyczona workerom zwalnia właściciel, i to dopiero po zakończeniu wszystkich pożyczek.
6. Do operacji na pikselach wątki C są zwykle tańsze niż isolate'y. Isolate'y opłacają się przy dużej ilości kodu Darta w workerze.
7. Workery migrują między wątkami systemowymi. API przywiązane do wątku wymagają własnego wątku C.
8. Długie wywołanie `isLeaf` wstrzymuje GC całej grupy isolate'ów: w pomiarze główny isolate zamierał na cały czas wywołania leaf w workerze.

---

## Ćwiczenia

### Ćwiczenie 1: Timer i dwa wywołania (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'dart:async';
import 'dart:ffi';
import 'dart:isolate';

import 'package:watki/watki.dart';

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  Timer(Duration.zero, () => print('timer'));
  print('przed');
  grCzekajMs(50);
  print('po');
  await Isolate.run(() => grCzekajMs(50));
  print('koniec');
}
```

<details><summary>Odpowiedź</summary>

```
przed
po
timer
koniec
```

Timer jest gotowy „od razu”, ale `main` wykonuje się synchronicznie aż do pierwszego `await`, włącznie z 50 ms w C. Dopiero `await Isolate.run(...)` oddaje sterowanie pętli zdarzeń. Wtedy wykonuje się timer, a 50 ms w workerze płynie równolegle.

</details>

### Ćwiczenie 2: Obraz, którego nie da się wysłać (Znajdź błąd)

```dart
// plik: bin/cw2.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

final _zwolnij = NativeFinalizer(calloc.nativeFree);

final class Obraz implements Finalizable {
  final Pointer<Uint8> px;
  final int n;
  Obraz(this.n) : px = calloc<Uint8>(n) {
    _zwolnij.attach(this, px.cast(), detach: this);
  }
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final obraz = Obraz(1 << 20);
  await Isolate.run(() => grRozjasnij(obraz.px, obraz.n, 10));
  print('piksel 0: ${obraz.px[0]}');
}
```

```console
$ dart run bin/cw2.dart
Unhandled exception:
Invalid argument(s): Illegal argument in isolate message: object is unsendable - Library:'file:///sciezka/watki/bin/cw2.dart' Class: Obraz (see restrictions listed at `SendPort.send()` documentation for more information)
 <- field obraz in main.<anonymous closure> (from file:///sciezka/watki/bin/cw2.dart)
 <- computation in Instance of '_RemoteRunner<void>' (from dart:isolate)
```

Dlaczego? Jak to naprawić tak, żeby finalizer **nie** zwolnił pikseli, zanim worker skończy?

<details><summary>Odpowiedź</summary>

Domknięcie przechwytuje zmienną `obraz`, czyli obiekt `Finalizable`. Takich obiektów nie da się wysłać do innego isolate'u: finalizer jest przypisany do isolate'u właściciela. Ślad błędu (`<- field obraz in main.<anonymous closure>`) wskazuje dokładnie, które pole domknięcia przeszkadza.

Naprawa ma dwa kroki. Do domknięcia trafiają tylko `Pointer` i `int` (lokalne kopie pól). Obiekt `Obraz` musi pozostać osiągalny w isolate'cie-właścicielu, dopóki worker pracuje. Dokumentacja `Finalizable` gwarantuje, że `this` w metodzie klasy `Finalizable` żyje do końca metody, także przez `await`. Wystarczy więc zrobić z tego metodę:

```dart
// plik: bin/cw2_fix.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

final _zwolnij = NativeFinalizer(calloc.nativeFree);

final class Obraz implements Finalizable {
  final Pointer<Uint8> px;
  final int n;
  Obraz(this.n) : px = calloc<Uint8>(n) {
    _zwolnij.attach(this, px.cast(), detach: this);
  }

  /// Przetwarza piksele w innym isolate'cie. Do domknięcia trafiają tylko
  /// `Pointer` i `int` — a `this` (Finalizable) żyje do końca tej metody,
  /// więc finalizer nie zwolni pamięci, zanim worker skończy.
  Future<void> rozjasnijWTle(int delta) async {
    final px = this.px, n = this.n;
    await Isolate.run(() => grRozjasnij(px, n, delta));
  }
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final obraz = Obraz(1 << 20);
  await obraz.rozjasnijWTle(10);
  print('piksel 0: ${obraz.px[0]}');
}
// Oczekiwane wyjście:
// piksel 0: 10
```

Wersja „tylko skopiuj `px` do zmiennej lokalnej w `main`” też by zadziałała, bo `obraz` jest używany po `await`. Wystarczy jednak, że ktoś usunie ostatni `print`, a GC może sprzątnąć obraz w trakcie pracy workera. Metoda na klasie `Finalizable` ujmuje tę gwarancję w kodzie.

</details>

### Ćwiczenie 3: Isolate na każdy wiersz (Przepisz idiomatycznie)

Kod ma „zrównoleglić” rozjaśnianie klatki Full HD, tworząc isolate na każdy z 1080 wierszy:

```dart
// plik: bin/cw3_przed.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

const szer = 1920, wys = 1080, krok = szer * 4;

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final px = calloc<Uint8>(krok * wys);
  final sw = Stopwatch()..start();
  // „Żeby było równolegle”: jeden isolate na każdy wiersz.
  await Future.wait([
    for (var y = 0; y < wys; y++)
      Isolate.run(() => grRozjasnij(px + y * krok, krok, 5)),
  ]);
  print('wiersze w isolate\'ach: ${sw.elapsedMilliseconds} ms, '
      'piksel: ${px[krok * wys - 1]}');
  calloc.free(px);
}
// Przykładowe wyjście (zależy od maszyny, AOT):
// wiersze w isolate'ach: 25 ms, piksel: 5
```

Przepisz tak, żeby pętla zdarzeń `main` pozostała wolna, równoległość dawała biblioteka C, a bufor był zwalniany także przy błędzie.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3_po.dart
import 'dart:ffi';
import 'dart:io';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

const szer = 1920, wys = 1080, krok = szer * 4;

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final px = calloc<Uint8>(krok * wys);
  try {
    final sw = Stopwatch()..start();
    // Jeden isolate, żeby nie blokować pętli zdarzeń; równoległość daje C.
    await Isolate.run(() => grRozjasnijRownolegle(
        px, krok * wys, 5, Platform.numberOfProcessors));
    print('C z pulą wątków w jednym isolate\'cie: ${sw.elapsedMilliseconds} ms, '
        'piksel: ${px[krok * wys - 1]}');
  } finally {
    calloc.free(px);
  }
}
// Przykładowe wyjście (zależy od maszyny, AOT):
// C z pulą wątków w jednym isolate'cie: 1 ms, piksel: 5
```

1080 isolate'ów to 1080 stert, uruchomień i wiadomości. Sama praca na wierszu (7,5 KB) trwa mikrosekundy, więc koszt organizacji przytłacza obliczenia: 25 ms wobec ok. 1 ms. Zasada z [8.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md) („nie twórz isolate'a na element”) obowiązuje w FFI tak samo. Jeśli biblioteka C nie ma wariantu równoległego, podziel pracę na `Platform.numberOfProcessors` pasów (sekcja 4), a nie na wiersze.

</details>

### Ćwiczenie 4: Worker-właściciel biblioteki (Zadanie)

Napisz klasę `WorkerFfi` z długożyjącym isolate'em, który jako jedyny wywołuje bibliotekę C. Zlecenia wykonuje po kolei, a wyniki zwraca jako `Future` (z obsługą błędu). API: `static Future<WorkerFfi> start()`, `Future<void> rozjasnij(Pointer<Uint8> px, int n, int delta)`, `Future<void> zamknij()`. Zadbaj o to, żeby bufory były zwalniane dopiero po zakończeniu pracy workera i żeby program sam się kończył.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
import 'dart:async';
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';
import 'package:watki/watki.dart';

/// Długożyjący worker FFI: zadania wykonywane po kolei w jednym isolate'cie.
class WorkerFfi {
  final SendPort _zadania;
  final ReceivePort _wyniki;
  final _oczekujace = <int, Completer<void>>{};
  var _nastepneId = 0;

  WorkerFfi._(this._zadania, this._wyniki, Stream<Object?> s) {
    s.listen((msg) {
      final (int id, String? blad) = msg as (int, String?);
      final c = _oczekujace.remove(id)!;
      blad == null ? c.complete() : c.completeError(StateError(blad));
    });
  }

  static Future<WorkerFfi> start() async {
    final wyniki = ReceivePort('wyniki FFI');
    await Isolate.spawn(_petla, wyniki.sendPort);
    final strumien = wyniki.asBroadcastStream();
    final zadania = await strumien.first as SendPort; // uścisk dłoni
    return WorkerFfi._(zadania, wyniki, strumien);
  }

  /// `px` musi pozostać ważny, dopóki zwrócony Future się nie zakończy.
  Future<void> rozjasnij(Pointer<Uint8> px, int n, int delta) {
    final id = _nastepneId++;
    final c = _oczekujace[id] = Completer<void>();
    _zadania.send((id, px, n, delta)); // Pointer jest wysyłalny w obrębie grupy
    return c.future;
  }

  Future<void> zamknij() async {
    await Future.wait([for (final c in _oczekujace.values) c.future]);
    _zadania.send(null); // znacznik końca — worker zamyka swój port
    _wyniki.close();
  }

  static void _petla(SendPort wyniki) {
    final zadania = ReceivePort('zadania FFI');
    wyniki.send(zadania.sendPort);
    zadania.listen((msg) {
      if (msg == null) {
        zadania.close(); // brak otwartych portów → isolate kończy się sam
        return;
      }
      final (int id, Pointer<Uint8> px, int n, int delta) =
          msg as (int, Pointer<Uint8>, int, int);
      try {
        grRozjasnij(px, n, delta);
        wyniki.send((id, null));
      } catch (e) {
        wyniki.send((id, '$e'));
      }
    });
  }
}

Future<void> main() async {
  DynamicLibrary.open('./libwatki.dylib');
  final worker = await WorkerFfi.start();
  const n = 1920 * 1080 * 4;
  final klatki = [for (var i = 0; i < 3; i++) calloc<Uint8>(n)];
  try {
    await Future.wait([
      for (var i = 0; i < klatki.length; i++)
        worker.rozjasnij(klatki[i], n, 10 * (i + 1)),
    ]);
    print('klatki: ${[for (final k in klatki) k[n - 1]]}');
  } finally {
    await worker.zamknij();
    klatki.forEach(calloc.free); // dopiero gdy worker na pewno skończył
  }
  print('worker zamknięty');
}
// Oczekiwane wyjście:
// klatki: [10, 20, 30]
// worker zamknięty
```

- Rekordy z `Pointer` przechodzą przez port, bo worker jest w tej samej grupie (`Isolate.spawn`).
- Worker nie zamyka się przez `kill`, tylko przez znacznik końca: zamyka swój `ReceivePort`, a isolate bez otwartych portów kończy się sam. Program kończy się, gdy `main` zamknie też `_wyniki`.
- `zamknij()` czeka na wszystkie zlecenia, więc `free` w `finally` jest bezpieczne nawet wtedy, gdy któreś zlecenie zakończyło się błędem.
- Kolejność jest zachowana, bo worker obsługuje wiadomości po kolei. To daje bezpieczeństwo wątkowe bibliotece, która sama go nie zapewnia.

</details>

---

**Następny moduł:** [1.5 ffigen: wiązania z nagłówków](05-ffigen.md)
**Poprzedni moduł:** [1.3 Wywołania zwrotne z C do Darta](03-wywolania-zwrotne.md)
