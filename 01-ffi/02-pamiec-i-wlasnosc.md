---
id: "1.2"
title: "FFI: pamięć i własność"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "FFI dogłębnie: typy, struktury i ABI"
---

# 1.2 FFI: pamięć i własność

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.1 FFI dogłębnie: typy, struktury i ABI](01-typy-struktury-abi.md), [typowane listy i widoki](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Projektować i czytać API C pod kątem własności pamięci: kto alokuje, kto zwalnia, jak długo ważny jest wskaźnik.
  2. Sprzątać pamięć natywną deterministycznie przez `Arena`/`using`/`withZoneArena`, także przy wyjątkach i w kodzie asynchronicznym.
  3. Wiązać czas życia zasobów C z obiektami Darta przez `NativeFinalizer` i `Finalizable`, a buforów — przez `asTypedList(finalizer:)`.
  4. Przekazywać `Uint8List` do C bez kopiowania (`.address` w wywołaniach leaf) i rozumieć, dlaczego działa to tylko tam.
  5. Wykrywać wycieki i błędy pamięci: licznik w bibliotece, `leaks` z macOS, AddressSanitizer na macOS i na Linuksie.

> **Środowisko:** biblioteki buduje `clang` z Xcode Command Line Tools, który ma też środowisko ASan (`libclang_rt.asan_osx_dynamic.dylib`). `leaks` jest częścią macOS. Wariant linuksowy z sekcji 7 (ASan i LeakSanitizer z `gcc`) działa w kontenerze `localhost/ffi-linux` (Debian 12 z `gcc` i `gdb`, `Containerfile` w module [1.7](07-kompilacja-na-linuksa.md)), a program Darta powstaje na Macu przez `dart compile exe --target-os linux`.

---

Dart ma odśmiecacz (GC), C — nie. Na granicy FFI to ty decydujesz, która strona jest właścicielem każdego bajtu. GC Darta **nic nie wie** o pamięci zaalokowanej przez `malloc` — `Pointer` to tylko liczba. Z drugiej strony sterta Darta jest **ruchoma**: GC przenosi obiekty, więc C nie może trzymać wskaźnika do `Uint8List` na stercie Darta.

Złota zasada: **pamięć zwalnia ta strona i ten alokator, który ją przydzielił**, a każdy wskaźnik zwracany z C ma w dokumentacji zapisane, czy jest „twój”, czy „pożyczony”.

---

## 1. Biblioteka z czterema wzorcami własności

Ta biblioteka celowo pokazuje cztery typowe kontrakty, z którymi spotkasz się w bibliotekach graficznych (dekodery obrazów, rasteryzery, silniki fizyki). Dodatkowo liczy swoje żywe alokacje — to najprostszy i najbardziej niezawodny detektor wycieków.

```c
// plik: src/obraz.h
#pragma once
#include <stddef.h>
#include <stdint.h>

// Nieprzezroczysty uchwyt: Dart nie zna pól, zna tylko wskaźnik.
typedef struct gr_obraz gr_obraz;

// --- Wzorzec A: biblioteka alokuje, biblioteka zwalnia (create/destroy) ---
gr_obraz *gr_obraz_utworz(uint32_t szer, uint32_t wys);
void gr_obraz_zniszcz(gr_obraz *o);
uint32_t gr_obraz_szer(const gr_obraz *o);
uint32_t gr_obraz_wys(const gr_obraz *o);
void gr_obraz_wypelnij(gr_obraz *o, uint32_t rgba);

// --- Wzorzec B: pożyczony wskaźnik do wnętrza obiektu ---
// Ważny tak długo, jak żyje `o`. NIE zwalniać.
uint8_t *gr_obraz_piksele(gr_obraz *o);

// --- Wzorzec C: biblioteka alokuje bufor, wywołujący oddaje go do gr_zwolnij ---
uint8_t *gr_gradient(uint32_t szer, uint32_t wys);
void gr_zwolnij(void *p);

// --- Wzorzec D: wywołujący alokuje, biblioteka tylko pisze/czyta ---
void gr_negatyw(uint8_t *piksele, size_t n);
uint64_t gr_suma_bajtow(const uint8_t *dane, size_t n);

// Diagnostyka: ile alokacji biblioteki jest wciąż żywych.
int64_t gr_zywe_alokacje(void);
```

```c
// plik: src/obraz.c
#include "obraz.h"
#include <stdatomic.h>
#include <stdlib.h>

struct gr_obraz {
  uint32_t szer, wys;
  uint8_t *piksele;  // RGBA8, szer * wys * 4 bajtów
};

static atomic_llong zywe = 0;

static void *alokuj(size_t n) {
  void *p = malloc(n);
  if (p) atomic_fetch_add(&zywe, 1);
  return p;
}

void gr_zwolnij(void *p) {
  if (!p) return;
  atomic_fetch_sub(&zywe, 1);
  free(p);
}

gr_obraz *gr_obraz_utworz(uint32_t szer, uint32_t wys) {
  gr_obraz *o = alokuj(sizeof *o);
  if (!o) return NULL;
  o->szer = szer;
  o->wys = wys;
  o->piksele = alokuj((size_t)szer * wys * 4);
  if (!o->piksele) { gr_zwolnij(o); return NULL; }
  return o;
}

void gr_obraz_zniszcz(gr_obraz *o) {
  if (!o) return;
  gr_zwolnij(o->piksele);
  gr_zwolnij(o);
}

uint32_t gr_obraz_szer(const gr_obraz *o) { return o->szer; }
uint32_t gr_obraz_wys(const gr_obraz *o) { return o->wys; }

void gr_obraz_wypelnij(gr_obraz *o, uint32_t rgba) {
  size_t n = (size_t)o->szer * o->wys;
  for (size_t i = 0; i < n; i++) {
    o->piksele[i * 4 + 0] = (rgba >> 24) & 0xff;
    o->piksele[i * 4 + 1] = (rgba >> 16) & 0xff;
    o->piksele[i * 4 + 2] = (rgba >> 8) & 0xff;
    o->piksele[i * 4 + 3] = rgba & 0xff;
  }
}

uint8_t *gr_obraz_piksele(gr_obraz *o) { return o->piksele; }

uint8_t *gr_gradient(uint32_t szer, uint32_t wys) {
  uint8_t *p = alokuj((size_t)szer * wys * 4);
  if (!p) return NULL;
  for (uint32_t y = 0; y < wys; y++)
    for (uint32_t x = 0; x < szer; x++) {
      uint8_t *px = p + ((size_t)y * szer + x) * 4;
      px[0] = (uint8_t)(x * 255 / (szer > 1 ? szer - 1 : 1));
      px[1] = (uint8_t)(y * 255 / (wys > 1 ? wys - 1 : 1));
      px[2] = 0;
      px[3] = 255;
    }
  return p;
}

void gr_negatyw(uint8_t *piksele, size_t n) {
  for (size_t i = 0; i < n; i++)
    if (i % 4 != 3) piksele[i] = 255 - piksele[i];
}

uint64_t gr_suma_bajtow(const uint8_t *dane, size_t n) {
  uint64_t s = 0;
  for (size_t i = 0; i < n; i++) s += dane[i];
  return s;
}

int64_t gr_zywe_alokacje(void) { return atomic_load(&zywe); }
```

```console
$ clang -shared -O2 -Wall -o libobraz.dylib src/obraz.c
```

Wiązania (pakiet `obraz_ffi`, zależność `ffi: ^2.2.0`). `Opaque` to typ dla struktur, których pól Dart nie powinien znać — można go używać tylko jako `Pointer<GrObraz>`:

```dart
// plik: lib/obraz.dart
import 'dart:ffi';

/// Nieprzezroczysty typ: tylko jako `Pointer<GrObraz>`.
final class GrObraz extends Opaque {}

@Native<Pointer<GrObraz> Function(Uint32, Uint32)>(symbol: 'gr_obraz_utworz')
external Pointer<GrObraz> grObrazUtworz(int szer, int wys);

@Native<Void Function(Pointer<GrObraz>)>(symbol: 'gr_obraz_zniszcz')
external void grObrazZniszcz(Pointer<GrObraz> o);

@Native<Uint32 Function(Pointer<GrObraz>)>(symbol: 'gr_obraz_szer', isLeaf: true)
external int grObrazSzer(Pointer<GrObraz> o);

@Native<Uint32 Function(Pointer<GrObraz>)>(symbol: 'gr_obraz_wys', isLeaf: true)
external int grObrazWys(Pointer<GrObraz> o);

@Native<Void Function(Pointer<GrObraz>, Uint32)>(symbol: 'gr_obraz_wypelnij')
external void grObrazWypelnij(Pointer<GrObraz> o, int rgba);

@Native<Pointer<Uint8> Function(Pointer<GrObraz>)>(
    symbol: 'gr_obraz_piksele', isLeaf: true)
external Pointer<Uint8> grObrazPiksele(Pointer<GrObraz> o);

@Native<Pointer<Uint8> Function(Uint32, Uint32)>(symbol: 'gr_gradient')
external Pointer<Uint8> grGradient(int szer, int wys);

@Native<Void Function(Pointer<Void>)>(symbol: 'gr_zwolnij')
external void grZwolnij(Pointer<Void> p);

@Native<Void Function(Pointer<Uint8>, Size)>(symbol: 'gr_negatyw')
external void grNegatyw(Pointer<Uint8> piksele, int n);

@Native<Void Function(Pointer<Uint8>, Size)>(
    symbol: 'gr_negatyw', isLeaf: true)
external void grNegatywLeaf(Pointer<Uint8> piksele, int n);

@Native<Uint64 Function(Pointer<Uint8>, Size)>(
    symbol: 'gr_suma_bajtow', isLeaf: true)
external int grSumaBajtow(Pointer<Uint8> dane, int n);

@Native<Int64 Function()>(symbol: 'gr_zywe_alokacje', isLeaf: true)
external int grZyweAlokacje();
```

Ten sam symbol może mieć kilka wiązań — `grNegatyw` i `grNegatywLeaf` różnią się tylko flagą `isLeaf` (różnicę zobaczysz w sekcji 5). Jak w [1.1](01-typy-struktury-abi.md), bibliotekę ładujemy na razie przez `DynamicLibrary.open`; w [1.6](06-haki-budowania.md) zastąpi to hak budowania.

---

## 2. Cztery kontrakty w praktyce

```dart
// plik: bin/wzorce.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

void main() {
  DynamicLibrary.open('./libobraz.dylib');

  // A: create/destroy — kto utworzył (biblioteka), ten niszczy (biblioteka).
  final o = grObrazUtworz(4, 2);
  grObrazWypelnij(o, 0x336699FF);
  print('A: ${grObrazSzer(o)}x${grObrazWys(o)}, żywe: ${grZyweAlokacje()}');

  // B: pożyczony wskaźnik — widok na piksele obrazu, bez kopiowania.
  final px = grObrazPiksele(o).asTypedList(4 * 2 * 4);
  print('B: pierwszy piksel ${px.sublist(0, 4)}');
  grObrazZniszcz(o); // od tej chwili `px` wskazuje zwolnioną pamięć!
  print('A po zniszczeniu, żywe: ${grZyweAlokacje()}');

  // C: biblioteka alokuje bufor, oddajemy go JEJ funkcją zwalniającą.
  final g = grGradient(3, 1);
  print('C: ${g.asTypedList(12)}');
  grZwolnij(g.cast());

  // D: my alokujemy, biblioteka tylko pisze.
  final bufor = calloc<Uint8>(8);
  bufor.asTypedList(8).setAll(0, [10, 20, 30, 40, 0, 128, 255, 7]);
  grNegatyw(bufor, 8);
  print('D: ${bufor.asTypedList(8)}');
  calloc.free(bufor);
  print('na koniec żywe: ${grZyweAlokacje()}');
}
// Oczekiwane wyjście:
// A: 4x2, żywe: 2
// B: pierwszy piksel [51, 102, 153, 255]
// A po zniszczeniu, żywe: 0
// C: [0, 0, 0, 255, 127, 0, 0, 255, 255, 0, 0, 255]
// D: [245, 235, 225, 40, 255, 127, 0, 7]
// na koniec żywe: 0
```

| Wzorzec | Kto alokuje | Kto zwalnia | Typowe w | Ryzyko |
|---------|-------------|-------------|----------|--------|
| A: uchwyt + `destroy` | biblioteka | biblioteka (`*_zniszcz`) | kontekst renderera, dekoder, siatka | zapomniane `destroy`, podwójne `destroy` |
| B: wskaźnik pożyczony | biblioteka (część obiektu) | nikt osobno | `gr_obraz_piksele`, `sqlite3_column_text` | użycie po zniszczeniu właściciela |
| C: bufor zwracany | biblioteka | wywołujący, ale funkcją biblioteki | `stbi_load` + `stbi_image_free` | zwolnienie złym alokatorem |
| D: bufor wywołującego | wywołujący | wywołujący | `gr_negatyw`, `memcpy`-podobne | za mały bufor (przepełnienie w C) |

> **Pułapka:** w wzorcu C kusi `malloc.free(g)` z `package:ffi`. Z biblioteką z tego modułu na macOS i Linuksie to „zadziała”, bo `malloc` z `package:ffi` i `malloc` w bibliotece to ten sam systemowy alokator. To jednak przypadek, a nie kontrakt. Biblioteka C może mieć własny alokator (pulę, arenę, `mimalloc` wkompilowany statycznie) albo dodawać nagłówek przed zwracanym blokiem, a wtedy systemowe `free` zniszczy stertę. Zwalniaj **zawsze** funkcją z biblioteki, która pamięć przydzieliła.

> **W aplikacji graficznej:** wzorzec D jest najtańszy, gdy bufor jest **długowieczny** — np. bufor klatki alokowany raz przy zmianie rozmiaru okna i używany w każdej klatce. Wzorce A i C pasują do zasobów o niezależnym czasie życia (tekstury, siatki, wyniki dekodowania).

### `calloc` czy `malloc`?

Oba alokatory z `package:ffi` implementują interfejs `Allocator` i dają `Pointer<T>`. `calloc` zeruje pamięć, `malloc` — nie (zawartość jest przypadkowa). Zerowanie kosztuje, ale chroni przed czytaniem śmieci z pól, których zapomniałeś ustawić. Zasada praktyczna: `calloc` dla struktur i małych buforów, `malloc` dla dużych buforów, które i tak w całości nadpiszesz (`setAll`, `memcpy`). Pamięć zwalniasz tym samym alokatorem: `calloc.free` / `malloc.free`.

---

## 3. `Arena`, `using`, `withZoneArena` — deterministyczne sprzątanie

`try`/`finally` z kilkoma `free` szybko staje się nieczytelne i łatwo w nim pomylić kolejność. `Arena` z `package:ffi` zbiera alokacje i zasoby, a `releaseAll()` zwalnia je wszystkie. Funkcja `using` tworzy arenę, uruchamia obliczenie i zwalnia arenę na końcu — także przy wyjątku, a dla obliczeń zwracających `Future` — po jego zakończeniu.

```dart
// plik: bin/arena.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

/// Suma kontrolna obrazu po negatywie — wszystko, co natywne, sprząta arena.
int sumaNegatywu(Uint8List rgba, {bool rzuc = false}) {
  return using((arena) {
    // 1. Pamięć z areny (domyślnie przez calloc) — zwolniona na końcu `using`.
    final bufor = arena<Uint8>(rgba.length);
    bufor.asTypedList(rgba.length).setAll(0, rgba);

    // 2. Zasób z własnym destruktorem C — zarejestrowany w tej samej arenie.
    final o = arena.using(grObrazUtworz(1, 1), grObrazZniszcz);
    grObrazWypelnij(o, 0);

    print('  w środku: żywe alokacje biblioteki = ${grZyweAlokacje()}');
    if (rzuc) throw StateError('coś poszło nie tak');
    grNegatyw(bufor, rgba.length);
    return grSumaBajtow(bufor, rgba.length);
  });
}

Future<int> sumaAsync(Uint8List rgba) => using((arena) async {
      final bufor = arena<Uint8>(rgba.length);
      bufor.asTypedList(rgba.length).setAll(0, rgba);
      await Future<void>.delayed(Duration.zero); // arena żyje do końca Future
      return grSumaBajtow(bufor, rgba.length);
    });

Future<void> main() async {
  DynamicLibrary.open('./libobraz.dylib');
  final dane = Uint8List.fromList([0, 0, 0, 255, 255, 255, 255, 255]);

  print('suma: ${sumaNegatywu(dane)}');
  print('po using: żywe = ${grZyweAlokacje()}');
  try {
    sumaNegatywu(dane, rzuc: true);
  } on StateError catch (e) {
    print('wyjątek: ${e.message}; żywe = ${grZyweAlokacje()}');
  }
  print('async: ${await sumaAsync(dane)}');

  // withZoneArena: arena dostępna w strefie bez przekazywania parametru.
  final n = withZoneArena(() => pomocnikWStrefie('zażółć'));
  print('strefa: $n bajtów');
}

int pomocnikWStrefie(String s) {
  final p = s.toNativeUtf8(allocator: zoneArena);
  return p.length;
}
// Oczekiwane wyjście:
//   w środku: żywe alokacje biblioteki = 2
// suma: 1275
// po using: żywe = 0
//   w środku: żywe alokacje biblioteki = 2
// wyjątek: coś poszło nie tak; żywe = 0
// async: 1275
// strefa: 10 bajtów
```

Co warto wiedzieć o `Arena` (z kodu źródłowego `package:ffi` 2.2.0):

- `arena<T>(n)` to skrót `arena.allocate` — `Arena` sama jest `Allocator`em, więc można ją podać wszędzie tam, gdzie API przyjmuje `allocator:` (np. `toNativeUtf8(allocator: arena)`).
- `arena.free(p)` **nic nie robi** — zwalnia dopiero `releaseAll`.
- Przy `releaseAll` najpierw wołane są callbacki z `using`/`onReleaseAll` w **odwrotnej** kolejności rejestracji (jak destruktory w C++), potem zwalniana jest pamięć.
- `withZoneArena` + `zoneArena` przekazują arenę przez [strefę](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/03-dart-async.md) — wygodne, gdy pomocnicze funkcje alokują głęboko w stosie wywołań.
- Ani `using`, ani `withZoneArena` **nie** posprzątają, jeśli isolate zostanie zabity (`Isolate.kill`).

> **Pułapka:** `using((arena) async { ... })` zwalnia pamięć po zakończeniu `Future`, ale jeśli wewnątrz uruchomisz zadanie „w tle” bez `await` (np. `unawaited(...)`), arena zostanie zwolniona, zanim ono się skończy. Wszystko, co używa pamięci z areny, musi być zawarte w zwracanym `Future`.

---

## 4. `NativeFinalizer` i `Finalizable` — zasób z czasem życia obiektu Darta

Arena pasuje do zasobów o zasięgu jednego wywołania. Tekstura, obraz czy kontekst renderera żyją dłużej i mają naturalnego właściciela w Darcie — obiekt. Wzorzec jest zawsze ten sam:

1. jawna metoda `zwolnij()` (`dispose`, `close`) — **główny** mechanizm;
2. `NativeFinalizer` jako siatka bezpieczeństwa: gdy obiekt stanie się nieosiągalny, VM wywoła funkcję C z tokenem;
3. `implements Finalizable`, żeby kompilator nie uznał obiektu za martwy w trakcie wywołania używającego jego wskaźnika.

```dart
// plik: lib/obraz_obiekt.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'obraz.dart';

/// Obraz RGBA żyjący w pamięci biblioteki C.
///
/// Zwalniany jawnie przez [zwolnij] albo — awaryjnie — przez GC.
class Obraz implements Finalizable {
  static final _finalizer = NativeFinalizer(
    Native.addressOf<NativeFunction<Void Function(Pointer<GrObraz>)>>(
      grObrazZniszcz,
    ).cast(),
  );

  Pointer<GrObraz> _uchwyt;
  final int szer, wys;

  Obraz._(this._uchwyt, this.szer, this.wys);

  factory Obraz(int szer, int wys) {
    final u = grObrazUtworz(szer, wys);
    if (u == nullptr) throw StateError('brak pamięci na obraz ${szer}x$wys');
    final o = Obraz._(u, szer, wys);
    // externalSize podpowiada GC, ile natywnej pamięci trzyma ten mały obiekt.
    _finalizer.attach(o, u.cast(), detach: o, externalSize: szer * wys * 4);
    return o;
  }

  void wypelnij(int rgba) => grObrazWypelnij(_sprawdz(), rgba);

  /// Kopia pikseli na stertę Darta — bezpieczna po [zwolnij].
  Uint8List kopiaPikseli() => Uint8List.fromList(
    grObrazPiksele(_sprawdz()).asTypedList(szer * wys * 4),
  );

  void zwolnij() {
    if (_uchwyt == nullptr) return;
    _finalizer.detach(this);
    grObrazZniszcz(_uchwyt);
    _uchwyt = nullptr;
  }

  Pointer<GrObraz> _sprawdz() {
    if (_uchwyt == nullptr) throw StateError('obraz już zwolniony');
    return _uchwyt;
  }
}
```

Kilka szczegółów, które łatwo przeoczyć:

- Funkcja finalizera musi mieć typ C `void f(void *token)`. `gr_obraz_zniszcz` przyjmuje `gr_obraz *` — to zgodne w ABI, więc rzutujemy wskaźnik funkcji przez `.cast()`. Adres funkcji `@Native` daje `Native.addressOf`.
- Finalizer musi być osiągalny (stąd `static final`) — finalizer zebrany przez GC nie wywoła niczego.
- `detach` w `zwolnij()` zapobiega podwójnemu zwolnieniu: bez niego GC wywołałby `gr_obraz_zniszcz` drugi raz na już zwolnionym wskaźniku.
- `externalSize` mówi GC: „ten 40-bajtowy obiekt trzyma 16 KiB pamięci natywnej”. Bez tego GC nie widzi presji pamięci i może bardzo długo nie sprzątać.
- Callback finalizera może się wykonać na **dowolnym wątku**, bez bieżącego isolate'a — nie może wołać Darta. Od Dart 3.14 `NativeFinalizer` ma getter `callback`, zwracający wskaźnik funkcji, z którym go utworzono.

```dart
// plik: bin/finalizer.dart
import 'dart:ffi';

import 'package:obraz_ffi/obraz.dart';
import 'package:obraz_ffi/obraz_obiekt.dart';

void utworzIZapomnij(int ile) {
  for (var i = 0; i < ile; i++) {
    Obraz(64, 64).wypelnij(0xFF0000FF); // nikt nie woła zwolnij()
  }
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');

  // 1. Ścieżka zalecana: jawne zwolnienie.
  final o = Obraz(2, 2)..wypelnij(0x11223344);
  print('piksel: ${o.kopiaPikseli().sublist(0, 4)}, żywe: ${grZyweAlokacje()}');
  o.zwolnij();
  o.zwolnij(); // idempotentne
  print('po zwolnij(): żywe = ${grZyweAlokacje()}');
  try {
    o.wypelnij(0);
  } on StateError catch (e) {
    print('użycie po zwolnieniu: ${e.message}');
  }

  // 2. Ścieżka awaryjna: obiekty porzucone — sprzątnie je GC + finalizer.
  utworzIZapomnij(1000);
  final tuz = grZyweAlokacje();
  // Generujemy śmieci, żeby GC miał powód się uruchomić.
  var smieci = <List<int>>[];
  for (var i = 0; i < 200 && grZyweAlokacje() > 0; i++) {
    smieci = [for (var j = 0; j < 10000; j++) List.filled(8, j)];
  }
  print('tuż po pętli żywe: $tuz; po pracy GC: ${grZyweAlokacje()} '
      '(${smieci.length})');
}
// Przykładowe wyjście (zależy od maszyny):
// piksel: [17, 34, 51, 68], żywe: 2
// po zwolnij(): żywe = 0
// użycie po zwolnieniu: obraz już zwolniony
// tuż po pętli żywe: 218; po pracy GC: 0 (10000)
```

Z 1000 porzuconych obrazów (2000 alokacji C) już w trakcie pętli żyło tylko ~218 — to efekt `externalSize`: GC „widział” 16 MiB pamięci natywnej i uruchamiał się częściej. W kolejnym uruchomieniu wynik był inny (220), bo moment pracy GC nie jest deterministyczny.

> **Pułapka:** `NativeFinalizer` gwarantuje wywołanie najpóźniej przy zamknięciu grupy isolate'ów, ale **nie** przy `exit()` ani crashu procesu. Nie używaj go do zapisu plików, zwalniania blokad międzyprocesowych czy wysyłania komunikatów — tylko do zwalniania pamięci i uchwytów, które system i tak odbierze po śmierci procesu.

> **W aplikacji graficznej:** obiekty z dużą pamięcią natywną (tekstury, bufory klatek) zawsze zwalniaj jawnie, np. w `dispose()` widżetu lub przy wymianie sceny. Finalizer ratuje przed wyciekiem, ale nie przed szczytowym zużyciem pamięci: GC może zwlekać, a w tym czasie trzymasz setki megabajtów pikseli.

---

## 5. Bufory pikseli: `asTypedList` z finalizerem

Widok `asTypedList(n)` z [1.1](01-typy-struktury-abi.md) to zwykła `Uint8List` bez kopiowania, ale nie przedłuża życia pamięci. Od Dart 3.1 `asTypedList` przyjmuje `finalizer:` i `token:` — wtedy **sama lista** staje się właścicielem bufora: gdy ona i wszystkie jej widoki (np. `sublistView`) staną się nieosiągalne, VM wywoła `finalizer(token)`. Domyślnym tokenem jest sam wskaźnik.

```dart
// plik: bin/widok_finalizer.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:obraz_ffi/obraz.dart';

/// Gradient policzony w C, oddany Dartowi jako zwykła Uint8List — bez kopii.
/// Pamięć zwolni gr_zwolnij, gdy lista (i wszystkie jej widoki) staną się
/// nieosiągalne.
Uint8List gradient(int szer, int wys) {
  final p = grGradient(szer, wys);
  if (p == nullptr) throw StateError('brak pamięci');
  return p.asTypedList(
    szer * wys * 4,
    finalizer: Native.addressOf<NativeFunction<Void Function(Pointer<Void>)>>(
      grZwolnij,
    ),
    // token domyślnie = sam wskaźnik; tu podajemy go jawnie dla czytelności
    token: p.cast(),
  );
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');

  final g = gradient(3, 1);
  print('${g.runtimeType} ${g.length} B: $g');
  final zielony = Uint8List.sublistView(g, 4, 8); // widok trzyma bufor przy życiu
  print('drugi piksel: $zielony, żywe: ${grZyweAlokacje()}');

  // Tysiąc porzuconych obrazów po 64 KiB: GC odda je do C przez gr_zwolnij.
  for (var i = 0; i < 1000; i++) {
    gradient(128, 128);
  }
  var smieci = <List<int>>[];
  for (var i = 0; i < 200 && grZyweAlokacje() > 1; i++) {
    smieci = [for (var j = 0; j < 10000; j++) List.filled(8, j)];
  }
  print('po GC żywe: ${grZyweAlokacje()} (${smieci.length}), '
      'nasz gradient nadal: ${g.sublist(0, 4)}');
}
// Przykładowe wyjście (zależy od maszyny):
// Uint8List 12 B: [0, 0, 0, 255, 127, 0, 0, 255, 255, 0, 0, 255]
// drugi piksel: [127, 0, 0, 255], żywe: 1
// po GC żywe: 4 (10000), nasz gradient nadal: [0, 0, 0, 255]
```

Po 200 rundach generowania śmieci przeżyło kilka buforów (4–5 w różnych uruchomieniach) — trafiły do starszej generacji sterty i czekają na pełne odśmiecanie. To kolejny argument za jawnym zwalnianiem dużych buforów.

Token nie musi być tym samym wskaźnikiem co dane. W ćwiczeniu 2 widok na piksele `gr_obraz` dostaje jako token **uchwyt obrazu**, a jako finalizer — `gr_obraz_zniszcz`; lista staje się wtedy właścicielem całego obiektu C.

> **W aplikacji graficznej:** to jest właściwy sposób na „dekoder w C, piksele w Darcie”: `Uint8List` z finalizerem można przekazać dalej jak każdą inną listę — do `ui.decodeImageFromPixels` we Flutterze ([3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)), do zapisu pliku, do innej funkcji C przez `.address`. Uwaga przy wysyłaniu do innego isolate'a: zwykłe `send` **skopiuje** zawartość do nowej listy na stercie odbiorcy ([1.4](04-watki-i-isolatey.md)).

---

## 6. `Uint8List` z Darta do C: kopia czy `.address`?

Dane wyprodukowane w Darcie (parser, generator siatki) leżą na **stercie Darta**. GC Darta jest przenoszący: młoda generacja jest kopiowana przy każdym odśmiecaniu, starsza może być kompaktowana. Adres `Uint8List` z chwili X może być nieaktualny w chwili X+1. Dlatego `dart:ffi` nie ma operacji „przypnij obiekt” (*pin*) i C nigdy nie może **zachować** wskaźnika do danych Darta.

Są dwie poprawne drogi:

1. **Kopia** do pamięci natywnej (`malloc` + `setAll`) — działa zawsze, także dla wywołań nie-leaf, asynchronicznych i gdy C zachowuje wskaźnik.
2. **`.address`** (od Dart 3.5) — rozszerzenie na `Uint8List`, `Float32List` itd. (a także `Struct`, `Union`, `Array`), dozwolone **wyłącznie jako cały argument wywołania funkcji `@Native(isLeaf: true)`**. Działa, bo wątek w wywołaniu leaf nie współpracuje z VM: GC nie może się w tym czasie wykonać (inne isolate'y z grupy na niego poczekają), więc obiekt się nie przesunie.

Analizator egzekwuje te ograniczenia:

```dart
// plik: bin/adres_zle.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:obraz_ffi/obraz.dart';

typedef SumaC = Uint64 Function(Pointer<Uint8>, Size);

void main() {
  final dane = Uint8List(16);
  // 1. Funkcja @Native, ale NIE leaf:
  grNegatyw(dane.address, dane.length); // ❌ BŁĄD KOMPILACJI
  // 2. Adres zapisany do zmiennej:
  final p = dane.address; // ❌ BŁĄD KOMPILACJI
  grSumaBajtow(p, dane.length);
  // 3. Leaf przez asFunction zamiast @Native:
  final suma = DynamicLibrary.open('./libobraz.dylib')
      .lookupFunction<SumaC, int Function(Pointer<Uint8>, int)>(
          'gr_suma_bajtow', isLeaf: true);
  suma(dane.address, dane.length); // ❌ BŁĄD KOMPILACJI
}
// dart analyze:
// error - adres_zle.dart:12:18 - The '.address' expression can only be used as argument to a leaf native external call. - address_position
// error - adres_zle.dart:14:18 - The '.address' expression can only be used as argument to a leaf native external call. - address_position
// error - adres_zle.dart:20:13 - The '.address' expression can only be used as argument to a leaf native external call. - address_position
```

Trzeci przypadek jest ważny: `.address` **nie** działa z `lookupFunction(..., isLeaf: true)` ani `asFunction(isLeaf: true)` — tylko z funkcją zadeklarowaną przez `@Native(isLeaf: true)`. To jeden z argumentów za `@Native`.

Ile kosztuje kopia? Pomiar na buforze jednej klatki Full HD RGBA (~7,9 MiB), program skompilowany AOT, najlepszy z 5 serii:

```dart
// plik: bin/kopia_vs_adres.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

const rozmiar = 1920 * 1080 * 4; // jedna klatka Full HD RGBA, ~7,9 MiB

/// Wariant 1: kopia do świeżo zaalokowanej pamięci natywnej.
int sumaKopia(Uint8List piksele) {
  final p = malloc<Uint8>(piksele.length);
  try {
    p.asTypedList(piksele.length).setAll(0, piksele); // Dart -> C
    return grSumaBajtow(p, piksele.length);
  } finally {
    malloc.free(p);
  }
}

/// Wariant 2: adres danych Darta wprost do funkcji leaf — zero kopii.
int sumaAdres(Uint8List piksele) =>
    grSumaBajtow(piksele.address, piksele.length);

/// Najlepszy z 5 pomiarów po 50 wywołań, w ms na wywołanie.
double zmierz(int Function() f) {
  var najlepszy = double.infinity;
  for (var runda = 0; runda < 5; runda++) {
    final sw = Stopwatch()..start();
    for (var i = 0; i < 50; i++) {
      f();
    }
    final t = sw.elapsedMicroseconds / 50 / 1000;
    if (t < najlepszy) najlepszy = t;
  }
  return najlepszy;
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  final dart = Uint8List(rozmiar)..fillRange(0, rozmiar, 1);
  final natywny = malloc<Uint8>(rozmiar);
  natywny.asTypedList(rozmiar).fillRange(0, rozmiar, 1);

  final tKopia = zmierz(() => sumaKopia(dart));
  final tAdres = zmierz(() => sumaAdres(dart));
  // Wariant 3: dane od początku żyją w pamięci natywnej, Dart ma tylko widok.
  final tNatywny = zmierz(() => grSumaBajtow(natywny, rozmiar));

  print('kopia + suma:      ${tKopia.toStringAsFixed(3)} ms');
  print('.address + suma:   ${tAdres.toStringAsFixed(3)} ms');
  print('natywny + suma:    ${tNatywny.toStringAsFixed(3)} ms');
  print('kontrola: ${sumaKopia(dart)} ${sumaAdres(dart)}');
  malloc.free(natywny);
}
```

```console
$ dart compile exe bin/kopia_vs_adres.dart -o kva
Generated: /sciezka/obraz_ffi/kva
$ ./kva
kopia + suma:      1.233 ms
.address + suma:   1.051 ms
natywny + suma:    0.937 ms
kontrola: 8294400 8294400
$ ./kva
kopia + suma:      1.328 ms
.address + suma:   1.016 ms
natywny + suma:    1.031 ms
kontrola: 8294400 8294400
```

(Wyniki zależą od maszyny; tu MacBook z Apple Silicon, w tle pracowały inne procesy). Kopia 8 MiB kosztuje rzędu 0,2–0,3 ms plus alokację — przy jednym wywołaniu na klatkę to mało, przy dziesiątkach buforów na klatkę albo pracy na granicy budżetu 16 ms — dużo. Różnica między `.address` a buforem natywnym mieści się w szumie pomiaru.

Jak wybierać:

| Sytuacja | Wybór |
|----------|-------|
| krótka, synchroniczna funkcja C, nie zachowuje wskaźnika | `.address` + `@Native(isLeaf: true)` |
| funkcja C długa (ms), blokująca lub wołająca Darta | kopia albo bufor natywny od początku (leaf blokuje GC całej grupy isolate'ów) |
| C zachowuje wskaźnik na później / używa go z innego wątku | **tylko** pamięć natywna |
| duży bufor wypełniany wielokrotnie (klatki) | bufor natywny + widok `asTypedList`, alokowany raz |

> **Pułapka:** „leaf” to obietnica złożona VM: funkcja jest krótka, nie blokuje i nie woła Darta. Długa funkcja leaf (np. dekodowanie dużego obrazu) wstrzymuje GC **wszystkich** isolate'ów grupy, bo czekają one na wątek, który nie współpracuje z VM. Wywołanie zwrotne do Darta z funkcji leaf to crash.

---

## 7. Wykrywanie wycieków i błędów pamięci

### Licznik w bibliotece

Najprostsze i najpewniejsze narzędzie to licznik żywych alokacji, który widziałeś już we wszystkich przykładach (`gr_zywe_alokacje`). Dobrze współpracuje z testami jednostkowymi — patrz ćwiczenie 4. Jeśli biblioteka nie jest twoja, możesz zrobić to samo po stronie Darta: owiń jej funkcje `create`/`destroy` i licz wywołania.

### `leaks` z macOS

Narzędzie `leaks` (część Xcode Command Line Tools) skanuje pamięć procesu i zgłasza bloki `malloc`, do których nie prowadzi żaden wskaźnik. Działa z programem skompilowanym AOT, uruchomionym przez `leaks --atExit --`:

```dart
// plik: bin/wyciek.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  // Błąd 1: obraz bez gr_obraz_zniszcz.
  final o = grObrazUtworz(16, 16);
  grObrazWypelnij(o, 0);
  // Błąd 2: napis z toNativeUtf8 bez free.
  final s = 'wyciek'.toNativeUtf8();
  print('żywe alokacje biblioteki: ${grZyweAlokacje()}, napis ma ${s.length} B');
}
```

```console
$ dart compile exe bin/wyciek.dart -o wyciek
Generated: /sciezka/obraz_ffi/wyciek
$ leaks --atExit -- ./wyciek
żywe alokacje biblioteki: 2, napis ma 6 B
Process 28534 is not debuggable. Due to security restrictions, leaks can only show or save contents of readonly memory of restricted processes.
...
Process 28534: 2108 nodes malloced for 284 KB
Process 28534: 3 leaks for 1328 total leaked bytes.

STACK OF 1 INSTANCE OF 'ROOT LEAK: <malloc in gr_obraz_utworz>':
...
1   libobraz.dylib                        0x1052b44dc gr_obraz_utworz + 32
0   libsystem_malloc.dylib                0x19783c89c _malloc_zone_malloc_instrumented_or_legacy + 152
====
    2 (1.28K) ROOT LEAK: <malloc in gr_obraz_utworz 0x7998c1c240> [32]
       1 (1.25K) <malloc in gr_obraz_utworz 0x7998cac000> [1280]

STACK OF 1 INSTANCE OF 'ROOT LEAK: malloc[16]':
...
$ echo $?
1
```

(Wyjście skrócone; stosy mają po ~20 ramek). Znalezione: struktura `gr_obraz` (32 B) z pikselami (1280 B ≈ 16·16·4, zaokrąglone przez alokator) oraz 16-bajtowy blok napisu. Ramki Darta wyglądają jak `???` albo adresy wewnątrz pliku wykonywalnego — `leaks` nie zna symboli kodu AOT, ale ramka z biblioteki C wskazuje miejsce alokacji. Kod wyjścia 1 przy wycieku (0 bez wycieków) pozwala użyć `leaks` w CI.

> **Pułapka:** `leaks` szuka bloków **nieosiągalnych**. Wskaźnik schowany w żywym obiekcie Darta (np. w liście „otwartych obrazów”, której nikt nie czyści) jest dla niego osiągalny — to wyciek logiczny, który wykryje tylko licznik.

### AddressSanitizer (ASan)

ASan wykrywa przepełnienia bufora, użycie po zwolnieniu i podwójne zwolnienie **w kodzie C** w chwili, gdy do nich dochodzi. Bibliotekę kompiluje się z `-fsanitize=address`:

```c
// plik: src/blad_pamieci.c
#include <stdint.h>
#include <stdlib.h>

// Klasyczny błąd o jeden: pisze n+1 bajtów do bufora n-bajtowego.
void gr_wyczysc(uint8_t *bufor, size_t n) {
  for (size_t i = 0; i <= n; i++) bufor[i] = 0;
}

uint8_t *gr_bufor(size_t n) { return malloc(n); }
```

```dart
// plik: bin/asan.dart
import 'dart:ffi';
import 'dart:io';

@Native<Pointer<Uint8> Function(Size)>(symbol: 'gr_bufor')
external Pointer<Uint8> grBufor(int n);

@Native<Void Function(Pointer<Uint8>, Size)>(symbol: 'gr_wyczysc')
external void grWyczysc(Pointer<Uint8> bufor, int n);

void main() {
  DynamicLibrary.open(
      Platform.isMacOS ? './libblad_asan.dylib' : './libblad_asan.so');
  final b = grBufor(16);
  grWyczysc(b, 16);
  print('przeżyłem');
}
```

Na macOS jest jednak haczyk, który sprawdziliśmy eksperymentalnie. Biblioteka z ASan zależy od środowiska uruchomieniowego `libclang_rt.asan_osx_dynamic.dylib`, a system **nie pozwala** załadować go przez `dlopen` w trakcie działania programu:

```console
$ clang -shared -g -O1 -fsanitize=address -fno-omit-frame-pointer -o libblad_asan.dylib src/blad_pamieci.c
$ dart run bin/asan.dart
Unhandled exception:
Invalid argument(s): Failed to load dynamic library './libblad_asan.dylib': dlopen(./libblad_asan.dylib, 0x0001): Library not loaded: @rpath/libclang_rt.asan_osx_dynamic.dylib
  ... (code signature in <...> '/Applications/Xcode.app/.../libclang_rt.asan_osx_dynamic.dylib' not valid for use in process: Sanitizer load violates platform policy) ...
```

Środowisko ASan trzeba wstrzyknąć przy starcie procesu przez `DYLD_INSERT_LIBRARIES`. To też nie działa z `dart run`: `dart` z Fluttera jest skryptem powłoki, a sama binarka `dart` z SDK jest podpisana z *hardened runtime* (`codesign -dv` pokazuje `flags=0x10000(runtime)`) i dyld odrzuca wstrzyknięcie z tym samym komunikatem „Sanitizer load violates platform policy”. Działa natomiast program skompilowany AOT — `dart compile exe` podpisuje go tylko *ad hoc*:

```console
$ dart compile exe bin/asan.dart -o asan_exe
Generated: /sciezka/obraz_ffi/asan_exe
$ DYLD_INSERT_LIBRARIES=$(clang -print-file-name=libclang_rt.asan_osx_dynamic.dylib) ./asan_exe
=================================================================
==29523==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x60200000b060 at pc 0x000103aaafbc bp 0x00016d636490 sp 0x00016d636468
WRITE of size 17 at 0x60200000b060 thread T3
    #0 0x000103aaafb8 in __asan_memset+0x1e0 (libclang_rt.asan_osx_dynamic.dylib:arm64e+0x3efb8)
    #1 0x0001059cc55c in gr_wyczysc blad_pamieci.c:7
    #2 0x00010395d45c  (<unknown module>)
    ...
0x60200000b060 is located 0 bytes after 16-byte region [0x60200000b050,0x60200000b060)
allocated by thread T3 here:
    #0 0x000103aad274 in malloc+0x78 (libclang_rt.asan_osx_dynamic.dylib:arm64e+0x41274)
    ...
SUMMARY: AddressSanitizer: heap-buffer-overflow blad_pamieci.c:7 in gr_wyczysc
==29656==ABORTING
$ echo $?
134
```

ASan wskazał dokładną linię w C (`blad_pamieci.c:7`) i rozmiar zapisu (17 bajtów do 16-bajtowego bufora — clang zamienił pętlę na `memset`). Ramki Darta są `<unknown module>`, co nie przeszkadza: błąd jest po stronie C.

Ograniczenia, które warto znać:

- ASan kontroluje tylko kod skompilowany z `-fsanitize=address`. Gdyby Dart zapisał poza bufor przez `Pointer` (np. `p[16] = 0` na 16-bajtowym buforze z `malloc`), ASan tego nie zobaczy — zapis nie przechodzi przez instrumentowany kod. Za to `malloc`/`free` są przechwytywane globalnie, więc podwójne `free` z Darta zostanie wykryte.
- `dart build cli` i `dart compile exe` mają w 3.14.2 opcję `--target-sanitizer`, ale jedyną dostępną wartością jest `none` (komunikat pomocy: „Sanitizers are not offered with single-file executables”). Sanitizera dla samego kodu Darta nie ma.

### ASan i LeakSanitizer na Linuksie

Na Linuksie nie ma podpisów kodu ani *hardened runtime*, więc tych przeszkód brak. Jest za to inny wymóg: środowisko ASan musi być **pierwszą** biblioteką w procesie, a program Darta nie jest z nim linkowany. Program AOT dla Linuksa powstaje na Macu, a biblioteka z ASan w kontenerze `localhost/ffi-linux`, przez `gcc` z Debiana. `asan.dart` wybiera już nazwę pliku zależnie od systemu (`.so` na Linuksie), więc kod jest ten sam:

```console
$ dart compile exe --target-os linux --target-arch arm64 -o linux/asan_exe bin/asan.dart
Generated: /sciezka/obraz_ffi/linux/asan_exe
$ cp src/blad_pamieci.c linux/
$ podman run --rm -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c '
    gcc -shared -fPIC -g -O1 -fsanitize=address -fno-omit-frame-pointer -o libblad_asan.so blad_pamieci.c
    ./asan_exe; echo "kod: $?"'
==7==ASan runtime does not come first in initial library list; you should either link runtime to your application or manually preload it with LD_PRELOAD.
kod: 1
```

Środowisko ASan wstrzykuje się więc przez `LD_PRELOAD`. Samo środowisko nie wystarczy:

```console
$ podman run --rm -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c '
    LD_PRELOAD=$(gcc -print-file-name=libasan.so) ./asan_exe'
Unhandled exception:
Invalid argument(s): Couldn't resolve native function 'gr_bufor' in 'file:///sciezka/obraz_ffi/bin/asan.dart' : No asset with id 'file:///sciezka/obraz_ffi/bin/asan.dart' found. No available native assets. Attempted to fallback to process lookup. ./asan_exe: undefined symbol: gr_bufor.
...
```

To nie jest błąd ASan, tylko różnica z modułu [1.1](01-typy-struktury-abi.md) (sekcja 10): na Linuksie `DynamicLibrary.open` otwiera bibliotekę lokalnie, więc fallback `@Native` jej symboli nie widzi. Najprościej dołożyć do `LD_PRELOAD` samą bibliotekę: biblioteki z `LD_PRELOAD` są widoczne globalnie, a `DynamicLibrary.open` w programie dostaje wtedy uchwyt już załadowanego pliku.

```console
$ podman run --rm -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c '
    LD_PRELOAD="$(gcc -print-file-name=libasan.so) ./libblad_asan.so" ./asan_exe; echo "kod: $?"'
=================================================================
==16==ERROR: AddressSanitizer: heap-buffer-overflow on address 0xffffb5800f40 at pc 0xffffb8c5077c bp 0xffffb2dfdd40 sp 0xffffb2dfdd58
WRITE of size 1 at 0xffffb5800f40 thread T2
    #0 0xffffb8c50778 in gr_wyczysc /w/blad_pamieci.c:7
    #1 0xffffb81ec450  (/w/asan_exe+0x5dd450)
    ...
0xffffb5800f40 is located 0 bytes to the right of 16-byte region [0xffffb5800f30,0xffffb5800f40)
allocated by thread T2 here:
    #0 0xffffb8d2b734 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cpp:69
    #1 0xffffb8c50784 in gr_bufor /w/blad_pamieci.c:10
    ...
Thread T2 created by T0 (dart:asan_exe) here:
    #0 0xffffb8cca234 in __interceptor_pthread_create ../../../../src/libsanitizer/asan/asan_interceptors.cpp:207
    ...
    #5 0xaaaacf2de288 in Dart_RunLoop (/w/asan_exe+0x4de288)
    ...
SUMMARY: AddressSanitizer: heap-buffer-overflow /w/blad_pamieci.c:7 in gr_wyczysc
...
==16==ABORTING
kod: 1
```

(Wyjście skrócone.) Różnice względem macOS: `gcc` nie zamienił pętli na `memset`, więc ASan zgłasza zapis 1 bajtu (17. z kolei), a nie 17 bajtów naraz. Kod wyjścia to 1, bo na Linuksie ASan kończy proces przez `exit`, a nie przez `abort`. Ramki Darta są adresami wewnątrz `asan_exe`, a jedyna nazwana ramka z programu to `Dart_RunLoop` z kodu VM.

Na Linuksie ASan zawiera **LeakSanitizer**, który przy końcu procesu zgłasza wycieki, czyli odpowiednik `leaks`. Program `wyciek.dart` (z nazwą biblioteki wybieraną tak jak w `asan.dart`) i biblioteka `obraz.c` zbudowana z `-fsanitize=address`:

```console
$ podman run --rm -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c '
    gcc -shared -fPIC -g -O1 -fsanitize=address -fno-omit-frame-pointer -o libobraz.so obraz.c
    LD_PRELOAD="$(gcc -print-file-name=libasan.so) ./libobraz.so" ./wyciek; echo "kod: $?"'
żywe alokacje biblioteki: 2, napis ma 6 B

=================================================================
==8==ERROR: LeakSanitizer: detected memory leaks

Direct leak of 16 byte(s) in 1 object(s) allocated from:
    #0 0xffffb3ddb734 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cpp:69
    #1 0xffffb3d00cc0 in alokuj /w/obraz.c:14
    #2 0xffffb3d00d44 in gr_obraz_utworz /w/obraz.c:26
    ...
Direct leak of 7 byte(s) in 1 object(s) allocated from:
    #0 0xffffb3ddb734 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cpp:69
    ...
Indirect leak of 1024 byte(s) in 1 object(s) allocated from:
    ...
SUMMARY: AddressSanitizer: 1047 byte(s) leaked in 3 allocation(s).
kod: 1
```

LeakSanitizer znalazł te same trzy bloki co `leaks`: strukturę obrazu (16 B), jej piksele (1024 B = 16·16·4, „pośrednio”, bo wskaźnik do nich leży w wycieku) i napis z `toNativeUtf8` (7 B z `\0`). Ten ostatni nie pochodzi z biblioteki z ASan. Został wykryty, bo środowisko ASan przechwytuje `malloc` w całym procesie, także wołane przez `package:ffi`. Kod wyjścia 1 nadaje się do CI tak samo jak w `leaks`.

Debugowanie crashy w C (lldb) i profilowanie granicy FFI to temat modułu [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md).

## Ściągawka

| Sytuacja | Narzędzie w Darcie | Na co uważać |
|----------|--------------------|--------------|
| krótkotrwała pamięć na czas jednego wywołania | `using((arena) { ... })` | `Arena` zwalnia też przy wyjątku; `using` z `async` czeka na `Future` |
| zasób C z funkcją niszczącą (`*_create`/`*_destroy`) | `arena.using(zasob, zniszcz)` albo klasa + `NativeFinalizer` | finalizer to siatka bezpieczeństwa, nie główny mechanizm |
| bufor z C oglądany w Darcie jako `Uint8List` | `ptr.asTypedList(n, finalizer:, token:)` | widok **bez** finalizera nie przedłuża życia pamięci |
| `Uint8List` z Darta potrzebny w C | kopia do `malloc` albo `lista.address` w **leaf** `@Native` | `.address` nie działa z `asFunction` ani poza argumentem |
| pamięć zwracana z C | funkcja zwalniająca **z tej samej biblioteki** | biblioteka może mieć własny alokator; `malloc.free` z `package:ffi` to systemowe `free` |
| wycieki | licznik w C, `leaks --atExit` (macOS), ASan/LSan | na macOS tylko z programem AOT, nie z `dart run`; na Linuksie przez `LD_PRELOAD` |

---

## Podsumowanie

1. Każdy wskaźnik na granicy FFI ma właściciela. Cztery kontrakty: uchwyt + `destroy`, wskaźnik pożyczony, bufor zwracany do zwolnienia funkcją biblioteki, bufor wywołującego.
2. Pamięć zwalnia ten alokator, który ją przydzielił; nie zwalniaj pamięci biblioteki C przez `malloc.free` z `package:ffi`, nawet jeśli dziś „działa”.
3. `using`/`Arena` sprząta deterministycznie, także przy wyjątku i po `Future`; `arena.using(zasob, zniszcz)` obejmuje też zasoby z własnym destruktorem. Callbacki wykonują się w odwrotnej kolejności.
4. Długowieczne zasoby: klasa `implements Finalizable` z jawnym `zwolnij()` + `NativeFinalizer` (z `detach` i `externalSize`) jako siatka bezpieczeństwa.
5. `asTypedList(n, finalizer:, token:)` czyni listę Darta właścicielem bufora C — zero kopii i automatyczne zwolnienie.
6. Sterta Darta jest ruchoma, więc nie ma pinowania. Jedyny wyjątek: `lista.address` jako argument funkcji `@Native(isLeaf: true)` — nie działa z `asFunction`, ani zapisany do zmiennej.
7. Kopia 8 MiB kosztuje ~0,2–0,3 ms; ważniejsze niż kopia jest to, czy C zachowuje wskaźnik i czy funkcja jest krótka.
8. Wycieki: licznik w bibliotece (testy), `leaks --atExit` (macOS, programy AOT, kod wyjścia 1 przy wycieku), LeakSanitizer na Linuksie. Błędy pamięci w C: ASan przez `DYLD_INSERT_LIBRARIES` z programem AOT na macOS (nie z `dart run`), a na Linuksie przez `LD_PRELOAD` środowiska ASan **i** samej biblioteki.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność sprzątania (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

void main() {
  final wynik = using((arena) {
    arena.using('A', (x) => print('zwalniam $x'));
    arena.onReleaseAll(() => print('onReleaseAll'));
    arena.using('B', (x) => print('zwalniam $x'));
    print('koniec obliczeń');
    return 42;
  });
  print('wynik: $wynik');

  final arena = Arena();
  arena.releaseAll();
  try {
    arena<Uint8>();
  } on StateError catch (e) {
    print(e.message);
  }
}
```

<details><summary>Odpowiedź</summary>

```
koniec obliczeń
zwalniam B
onReleaseAll
zwalniam A
wynik: 42
Arena no longer in use, `releaseAll(reuse: false)` was called.
```

- Callbacki z `using` i `onReleaseAll` trafiają na jedną listę i są wykonywane od końca — jak destruktory w C++. Zasób zarejestrowany później może zależeć od wcześniejszego, więc musi zniknąć pierwszy.
- `releaseAll()` bez `reuse: true` „zamyka” arenę; kolejna alokacja rzuca `StateError`. `arena<Uint8>()` to wywołanie `call` z rozszerzenia `AllocatorAlloc` — dlatego potrzebny jest import `dart:ffi` (bez niego kompilator nie zna typu `Uint8` ani rozszerzenia).

</details>

### Ćwiczenie 2: Dwa obrazy, te same piksele (Znajdź błąd)

```dart
// plik: bin/cw2.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:obraz_ffi/obraz.dart';

Uint8List wyrenderuj(int szer, int wys, int rgba) {
  final o = grObrazUtworz(szer, wys);
  try {
    grObrazWypelnij(o, rgba);
    return grObrazPiksele(o).asTypedList(szer * wys * 4);
  } finally {
    grObrazZniszcz(o);
  }
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  final a = wyrenderuj(64, 64, 0xFF0000FF);
  final b = wyrenderuj(64, 64, 0x00FF00FF);
  print('a: ${a.sublist(0, 4)}  b: ${b.sublist(0, 4)}');
}
// Przykładowe wyjście (zachowanie niezdefiniowane):
// a: [8, 181, 161, 84]  b: [8, 181, 161, 84]
```

Oczekiwano `[255, 0, 0, 255]` i `[0, 255, 0, 255]`. Co jest nie tak? Napraw tak, żeby nie kopiować pikseli.

<details><summary>Odpowiedź</summary>

`gr_obraz_piksele` zwraca wskaźnik **pożyczony** (wzorzec B) — ważny, dopóki żyje obraz. `finally` niszczy obraz przed powrotem z funkcji, więc zwracany widok wskazuje zwolnioną pamięć. Alokator użył jej ponownie dla drugiego obrazu (stąd `a` i `b` wyglądają tak samo), a potem nadpisał własnymi metadanymi (stąd śmieci). To klasyczne *use-after-free*; ASan z sekcji 7 zgłosiłby je przy pierwszym odczycie, gdyby odczyt szedł przez kod C.

Najprostsza poprawka to kopia (`Uint8List.fromList(...)` przed zniszczeniem). Bez kopiowania: niech lista będzie **właścicielem obrazu** — finalizerem jest `gr_obraz_zniszcz`, a tokenem uchwyt obrazu, a nie wskaźnik pikseli:

```dart
// plik: bin/cw2_poprawione.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:obraz_ffi/obraz.dart';

/// Widok, który jest WŁAŚCICIELEM obrazu: gdy lista zniknie,
/// finalizer wywoła gr_obraz_zniszcz(o) — piksele żyją dokładnie tak długo
/// jak lista i jej widoki.
Uint8List wyrenderuj(int szer, int wys, int rgba) {
  final o = grObrazUtworz(szer, wys);
  if (o == nullptr) throw StateError('brak pamięci');
  grObrazWypelnij(o, rgba);
  return grObrazPiksele(o).asTypedList(
    szer * wys * 4,
    finalizer:
        Native.addressOf<NativeFunction<Void Function(Pointer<GrObraz>)>>(
          grObrazZniszcz,
        ).cast(),
    token: o.cast(), // finalizer dostanie uchwyt obrazu, nie wskaźnik pikseli
  );
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  final a = wyrenderuj(64, 64, 0xFF0000FF);
  final b = wyrenderuj(64, 64, 0x00FF00FF);
  print('a: ${a.sublist(0, 4)}  b: ${b.sublist(0, 4)}  '
      'żywe: ${grZyweAlokacje()}');
}
// Oczekiwane wyjście:
// a: [255, 0, 0, 255]  b: [0, 255, 0, 255]  żywe: 4
```

Cztery żywe alokacje (dwa obrazy po strukturze i pikselach) zostaną zwolnione, gdy `a` i `b` staną się nieosiągalne.

</details>

### Ćwiczenie 3: Trzy `free` w `finally` (Przepisz idiomatycznie)

```dart
// plik: bin/cw3_przed.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

int sumaKontrolna(List<int> paleta, String nazwa) {
  final o = grObrazUtworz(2, 2);
  final bufor = calloc<Uint8>(paleta.length);
  final napis = nazwa.toNativeUtf8();
  try {
    for (var i = 0; i < paleta.length; i++) {
      bufor[i] = paleta[i];
    }
    grObrazWypelnij(o, 0x01010101);
    final px = grObrazPiksele(o);
    return grSumaBajtow(bufor, paleta.length) +
        grSumaBajtow(px, 16) +
        napis.length;
  } finally {
    malloc.free(napis);
    calloc.free(bufor);
    grObrazZniszcz(o);
  }
}

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  print(sumaKontrolna([1, 2, 3], 'abc'));
  print('żywe: ${grZyweAlokacje()}');
}
// Oczekiwane wyjście:
// 25
// żywe: 0
```

Poza rozwlekłością kod ma ukrytą wadę: jeśli `calloc` albo `toNativeUtf8` rzuci wyjątek (np. brak pamięci), obraz `o` wycieknie, bo alokacje są przed `try`. Przepisz z użyciem areny. Dodatkowo: czy paletę w ogóle trzeba kopiować?

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3_po.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';

int sumaKontrolna(List<int> paleta, String nazwa) => using((arena) {
      final o = arena.using(grObrazUtworz(2, 2), grObrazZniszcz);
      final bufor = arena<Uint8>(paleta.length);
      bufor.asTypedList(paleta.length).setAll(0, paleta);
      final napis = nazwa.toNativeUtf8(allocator: arena);

      grObrazWypelnij(o, 0x01010101);
      return grSumaBajtow(bufor, paleta.length) +
          grSumaBajtow(grObrazPiksele(o), 16) +
          napis.length;
    });

/// Wariant bez żadnej alokacji natywnej dla palety: leaf + `.address`.
int sumaPalety(Uint8List paleta) => grSumaBajtow(paleta.address, paleta.length);

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  print(sumaKontrolna([1, 2, 3], 'abc'));
  print(sumaPalety(Uint8List.fromList([1, 2, 3])));
  print('żywe: ${grZyweAlokacje()}');
}
// Oczekiwane wyjście:
// 25
// 6
// żywe: 0
```

- Każdy zasób trafia do areny w chwili utworzenia, więc wyjątek w dowolnym miejscu zwalnia wszystko, co już powstało.
- `toNativeUtf8(allocator: arena)` — napis też należy do areny; nie trzeba pamiętać, że domyślnym alokatorem jest `malloc`.
- `setAll` przez widok zamiast pętli `bufor[i] = ...` — szybsze i krótsze.
- Ponieważ `gr_suma_bajtow` jest funkcją leaf i nie zachowuje wskaźnika, paletę w postaci `Uint8List` można przekazać przez `.address` bez żadnej kopii.

</details>

### Ćwiczenie 4: Test, który łapie wycieki (Zadanie)

Napisz pomocniczą funkcję `expectBezWyciekow(void Function() akcja)` dla `package:test`, która porównuje `gr_zywe_alokacje()` przed i po akcji, oraz zestaw testów: `Obraz.zwolnij` oddaje całą pamięć, arena sprząta przy wyjątku, `gr_obraz_utworz` alokuje dokładnie dwa bloki, a `gr_negatyw` przez `.address` nie alokuje nic w C. Pokaż też, jak wygląda porażka testu dla zapomnianego `zwolnij()`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: test/wycieki_test.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/obraz.dart';
import 'package:obraz_ffi/obraz_obiekt.dart';
import 'package:test/test.dart';

/// Uruchamia [akcja] i sprawdza, że licznik żywych alokacji biblioteki C
/// wrócił do stanu sprzed wywołania.
void expectBezWyciekow(void Function() akcja, {String? powod}) {
  final przed = grZyweAlokacje();
  akcja();
  expect(grZyweAlokacje(), przed,
      reason: powod ?? 'biblioteka C ma więcej żywych alokacji niż przed testem');
}

void main() {
  setUpAll(() => DynamicLibrary.open('./libobraz.dylib'));

  test('Obraz.zwolnij oddaje całą pamięć', () {
    expectBezWyciekow(() {
      final o = Obraz(32, 32)..wypelnij(0xFFFFFFFF);
      expect(o.kopiaPikseli().first, 255);
      o.zwolnij();
    });
  });

  test('arena sprząta także przy wyjątku', () {
    expectBezWyciekow(() {
      expect(
        () => using((arena) {
          arena.using(grObrazUtworz(8, 8), grObrazZniszcz);
          throw StateError('awaria w środku');
        }),
        throwsStateError,
      );
    });
  });

  test('wykrywa zapomniane gr_obraz_zniszcz', () {
    late Pointer<GrObraz> zgubiony;
    final przed = grZyweAlokacje();
    zgubiony = grObrazUtworz(4, 4);
    expect(grZyweAlokacje() - przed, 2, reason: 'struktura + piksele');
    grObrazZniszcz(zgubiony); // sprzątamy, żeby nie psuć innych testów
  });

  test('gr_negatyw przez .address nie alokuje w C', () {
    expectBezWyciekow(() {
      final px = Uint8List.fromList([0, 100, 200, 255]);
      grNegatywLeaf(px.address, px.length);
      expect(px, [255, 155, 55, 255]);
    });
  });
}
```

```console
$ dart test
+4: All tests passed!
```

Ten sam pomocnik z akcją `Obraz(32, 32).wypelnij(0);` (bez `zwolnij()`):

```console
$ dart test test/zly_test.dart
+0 -1: zapomniane zwolnij() [E]
  Expected: <0>
    Actual: <2>
  biblioteka C ma więcej żywych alokacji niż przed testem
  
  package:matcher          expect
  test/zly_test.dart 9:3   expectBezWyciekow
  test/zly_test.dart 16:5  main.<fn>
  
+0 -1: Some tests failed.
```

- Test jest deterministyczny, bo nie polega na GC: finalizer porzuconego `Obraz` mógłby się wykonać w trakcie testu albo nie, ale zaraz po akcji obiekt na pewno nie został jeszcze sprzątnięty.
- Licznik w bibliotece testuje **wycieki logiczne** (np. obraz trzymany w zapomnianej mapie), których nie widzi `leaks`.
- Testy uruchamiane przez `dart test` biegną w osobnym isolate'cie, ale w tym samym procesie co biblioteka — licznik jest współdzielony przez wszystkie testy w pliku, dlatego każdy test mierzy różnicę, a nie wartość bezwzględną.

</details>

---

**Następny moduł:** [1.3 Wywołania zwrotne z C do Darta](03-wywolania-zwrotne.md)
**Poprzedni moduł:** [1.1 FFI dogłębnie: typy, struktury i ABI](01-typy-struktury-abi.md)
