---
id: "1.5"
title: "ffigen: wiązania z nagłówków"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "FFI dogłębnie: typy, struktury i ABI"
  - "FFI: pamięć i własność"
  - "Wywołania zwrotne z C do Darta"
---

# 1.5 ffigen: wiązania z nagłówków

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.1 FFI dogłębnie: typy, struktury i ABI](01-typy-struktury-abi.md), [1.2 FFI: pamięć i własność](02-pamiec-i-wlasnosc.md), [1.3 Wywołania zwrotne z C do Darta](03-wywolania-zwrotne.md)
- **Cele nauki:**
  1. Generować wiązania `dart:ffi` z nagłówka C za pomocą `ffigen` 23 skonfigurowanego **w Darcie** (`FfiGenerator`), a nie w przestarzałym YAML-u.
  2. Filtrować, zmieniać nazwy i dostrajać deklaracje przez wizytatory (`Visitor`): `isIncluded`, `name`, `isLeaf`, `varArgs`, `silenceWarning`.
  3. Czytać wygenerowany kod i ostrzeżenia generatora: wiedzieć, czego `ffigen` nie przetłumaczy (makra funkcyjne, pola bitowe, funkcje `inline`, wariadyczne bez podpowiedzi) i co robi z enumami.
  4. Podpiąć prawdziwą bibliotekę jednonagłówkową (`stb_image.h`) z jej makrami konfiguracyjnymi.
  5. Utrzymywać wiązania w zgodzie z nagłówkiem: regeneracja, test aktualności w CI.

---

W modułach 1.1–1.4 pisaliśmy wiązania ręcznie: dla każdej funkcji dwie sygnatury (C i Dart), dla każdej struktury klasa z adnotacjami. Przy kilku funkcjach to w porządku. Przy kilkudziesięciu — albo przy cudzym nagłówku, który się zmienia — ręczne wiązania stają się źródłem błędów, których kompilator nie wykryje (1.1, sekcja o niezgodnych sygnaturach). `ffigen` parsuje nagłówek **prawdziwym parserem C** (libclang) i generuje plik `.dart` z `@Native`, `Struct`, `Opaque`, enumami i stałymi. Ty piszesz tylko konfigurację.

> Wersje użyte w module: `ffigen: ^23.0.0` (23.0.0), `ffi: ^2.2.0` (2.2.0), Dart SDK 3.14.2.

> **Środowisko:** `ffigen` wymaga biblioteki libclang. Na macOS wystarcza ta z Xcode lub Command Line Tools, niczego nie trzeba instalować. Na Linuksie potrzebny jest pakiet `libclang-dev`. Sekcja 2 („Ten sam generator na Linuksie”) uruchamia generator w kontenerze `localhost/dart-linux` (obraz `dart:stable` z `clang` i `libclang-dev`, opisany w module [1.7](07-kompilacja-na-linuksa.md)). Biblioteki C dla przykładów kompiluje `clang` z Xcode.

---

## 1. Biblioteka, dla której generujemy wiązania

Zamiast biblioteki `grafika` z 1.1 weźmiemy mniejszą bibliotekę `obraz`. Celowo zawiera wszystko, co sprawia generatorom kłopot: nieprzezroczysty uchwyt, enum, flagi, makra (także funkcyjne), wskaźnik do funkcji, pole bitowe, zmienną globalną i funkcję wariadyczną.

```c
// plik: src/obraz.h
#pragma once
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

/// Wersja API — makro-stała, ffigen zamieni ją na stałą Darta.
#define OBR_WERSJA 3
#define OBR_MAX_BOK (1 << 14)
#define OBR_NAZWA "obraz"
/// Makro funkcyjne — ffigen go NIE przetłumaczy.
#define OBR_INDEKS(x, y, szer) ((y) * (szer) + (x))

/// Format pikseli.
typedef enum {
  OBR_RGBA8 = 0,
  OBR_GRAY8 = 1,
} obr_format;

/// Flagi do łączenia bitowym OR.
enum {
  OBR_FLAGA_ODWROC = 1 << 0,
  OBR_FLAGA_SZAROSC = 1 << 1,
};

typedef struct {
  uint8_t r, g, b, a;
} obr_kolor;

/// Nieprzezroczysty uchwyt: pola zna tylko biblioteka.
typedef struct obr_obraz obr_obraz;

/// Wywołanie zwrotne raportujące postęp (0..100).
typedef void (*obr_postep_fn)(int32_t procent, void *dane);

typedef struct {
  unsigned int wygladzanie : 1;  // pole bitowe
  unsigned int jakosc : 7;
} obr_opcje;

/// Licznik żywych obrazów (zmienna globalna).
extern int32_t obr_zywe;

obr_obraz *obr_utworz(uint32_t szer, uint32_t wys, obr_format format);
void obr_zwolnij(obr_obraz *obraz);
uint32_t obr_szerokosc(const obr_obraz *obraz);
uint8_t *obr_piksele(obr_obraz *obraz);
void obr_wypelnij(obr_obraz *obraz, obr_kolor kolor);
/// Przetwarza obraz wg [flagi], raportując postęp przez [postep].
int32_t obr_przetworz(obr_obraz *obraz, uint32_t flagi, obr_postep_fn postep,
                      void *dane);
void obr_ustaw_opcje(obr_opcje opcje);
/// Funkcja o zmiennej liczbie argumentów.
int obr_log(const char *format, ...);
```

```c
// plik: src/obraz.c
#include "obraz.h"
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>

struct obr_obraz {
  uint32_t szer, wys;
  obr_format format;
  uint8_t *piksele;
};

int32_t obr_zywe = 0;

static size_t bajty_na_piksel(obr_format f) { return f == OBR_RGBA8 ? 4 : 1; }

obr_obraz *obr_utworz(uint32_t szer, uint32_t wys, obr_format format) {
  if (szer == 0 || wys == 0 || szer > OBR_MAX_BOK || wys > OBR_MAX_BOK) return NULL;
  obr_obraz *o = malloc(sizeof *o);
  o->szer = szer;
  o->wys = wys;
  o->format = format;
  o->piksele = calloc((size_t)szer * wys, bajty_na_piksel(format));
  obr_zywe++;
  return o;
}

void obr_zwolnij(obr_obraz *o) {
  if (!o) return;
  free(o->piksele);
  free(o);
  obr_zywe--;
}

uint32_t obr_szerokosc(const obr_obraz *o) { return o->szer; }
uint8_t *obr_piksele(obr_obraz *o) { return o->piksele; }

void obr_wypelnij(obr_obraz *o, obr_kolor k) {
  size_t n = (size_t)o->szer * o->wys;
  for (size_t i = 0; i < n; i++) {
    if (o->format == OBR_RGBA8) {
      uint8_t *p = o->piksele + 4 * i;
      p[0] = k.r; p[1] = k.g; p[2] = k.b; p[3] = k.a;
    } else {
      o->piksele[i] = (uint8_t)((k.r * 77 + k.g * 150 + k.b * 29) >> 8);
    }
  }
}

int32_t obr_przetworz(obr_obraz *o, uint32_t flagi, obr_postep_fn postep, void *dane) {
  size_t n = (size_t)o->szer * o->wys * bajty_na_piksel(o->format);
  for (uint32_t y = 0; y < o->wys; y++) {
    uint8_t *wiersz = o->piksele + (size_t)y * o->szer * bajty_na_piksel(o->format);
    for (size_t i = 0; i < o->szer * bajty_na_piksel(o->format); i++)
      if (flagi & OBR_FLAGA_ODWROC) wiersz[i] = 255 - wiersz[i];
    if (postep) postep((int32_t)((y + 1) * 100 / o->wys), dane);
  }
  return (int32_t)n;
}

static obr_opcje opcje_biezace;
void obr_ustaw_opcje(obr_opcje opcje) { opcje_biezace = opcje; }

int obr_log(const char *format, ...) {
  va_list ap;
  va_start(ap, format);
  int n = vprintf(format, ap);
  va_end(ap);
  fflush(stdout);
  return n;
}
```

Projekt to zwykły pakiet (`dart create -t package obraz_ffi`) z zależnościami:

```console
$ dart pub add ffi dev:ffigen
$ grep -A3 "^dependencies\|^dev_dependencies" pubspec.yaml
dependencies:
  ffi: ^2.2.0
  path: ^1.9.0

dev_dependencies:
  ffigen: ^23.0.0
  lints: ^6.0.0
  test: ^1.25.6
```

`ffigen` jest zależnością **deweloperską**: potrzebujesz go tylko do wygenerowania pliku. Program korzysta potem wyłącznie z `dart:ffi` i (opcjonalnie) `package:ffi`. Wygenerowany plik commitujesz razem z kodem — użytkownik pakietu nie potrzebuje libclanga.

---

## 2. Konfiguracja w Darcie: `FfiGenerator`

Do wersji 19 `ffigen` konfigurowało się sekcją `ffigen:` w `pubspec.yaml` albo plikiem `ffigen.yaml`. W wersji 23 YAML nadal działa, ale generator wypisuje przy nim ostrzeżenie (sekcja 8). Zalecany sposób to **skrypt w Darcie** — zwykle `tool/ffigen.dart` — który tworzy `FfiGenerator` i wywołuje `generate()`.

```dart
// plik: tool/ffigen.dart
import 'dart:io';

import 'package:ffigen/ffigen.dart';

bool nasze(String nazwa) => nazwa.toLowerCase().startsWith('obr_');

void main() async {
  final pakiet = Platform.script.resolve('../');
  await FfiGenerator(
    input: Input(entryPoints: [pakiet.resolve('src/obraz.h')]),
    output: Output(
      dart: DartOutput(path: pakiet.resolve('lib/src/obraz.g.dart')),
      preamble: '// ignore_for_file: type=lint',
    ),
    visitors: [
      // 1. Filtr: deklaracje najwyższego poziomu są domyślnie WYŁĄCZONE.
      Visitor(
        func: (f) => f.isIncluded = nasze(f.originalName),
        struct: (s) => s.isIncluded = nasze(s.originalName),
        enumClass: (e) => e.isIncluded = nasze(e.originalName),
        unnamedEnumConstant: (c) => c.isIncluded = nasze(c.originalName),
        macroConstant: (m) => m.isIncluded = nasze(m.originalName),
        global: (g) => g.isIncluded = nasze(g.originalName),
        typealias: (t) {
          if (t.originalName == 'obr_postep_fn') {
            t.isIncluded = TypealiasInclude.always;
          }
        },
      ),
      // 2. Dostrajanie pojedynczych funkcji i typów.
      Visitor(
        func: (f) {
          // Krótkie, nieblokujące, bez wywołań zwrotnych → leaf.
          if (['obr_szerokosc', 'obr_piksele'].contains(f.originalName)) {
            f.isLeaf = true;
          }
          if (f.originalName == 'obr_log') {
            f.varArgs = [
              VarArgFunction(postfix: '_int', types: ['int']),
              VarArgFunction(postfix: '_str_dbl', types: ['char*', 'double']),
            ];
          }
        },
        // Wiemy, że clang na naszych platformach daje enumowi 4 bajty.
        enumClass: (e) => e.silenceWarning = true,
      ),
    ],
  ).generate();
}
```

Najważniejsze elementy:

- **`Input`** — `entryPoints` to lista nagłówków (adresy `Uri`, bez globów). `include` filtruje nagłówki dołączane przez `#include` (sekcja 6). `compilerOptions` to flagi dla clanga, a `appendCompilerOptions` decyduje, czy **dopisać** je do domyślnych, czy je **zastąpić** (ćwiczenie 2).
- **`Output`** — `DartOutput(path:)` to plik wynikowy. `preamble` trafia na początek pliku. `style` wybiera rodzaj wiązań (sekcja 5). `commentType` steruje kopiowaniem komentarzy z nagłówka. `format: true` (domyślnie) przepuszcza wynik przez `dart format`.
- **`visitors`** — lista wizytatorów wykonywanych **po kolei** na drzewie deklaracji. Węzeł ma `originalName` (nazwa w C), `name` (nazwa w Darcie, do zmiany) i `isIncluded`. Funkcje mają dodatkowo `isLeaf`, `varArgs` i `exposeSymbolAddress`, enumy `style` i `silenceWarning`, struktury `pack`.

> **Pułapka:** w `ffigen` 23 deklaracje najwyższego poziomu są **domyślnie wyłączone**. Wizytator, który tylko zmienia nazwy, nie włącza niczego. Wynik to plik z samym nagłówkiem i importem. Typy potrzebne włączonym funkcjom (tu `obr_format`, `obr_obraz`) generator dołącza sam, nawet jeśli ich nie włączyłeś.

Uruchomienie to zwykłe `dart run`:

```console
$ dart run tool/ffigen.dart
[INFO]   : Input Headers: [file:///sciezka/obraz_ffi/src/obraz.h]
[WARNING]: No definition found for declaration -(Cursor) spelling: obr_obraz, kind: 2, kindSpelling: StructDecl, type: 105, typeSpelling: struct obr_obraz, usr: c:@S@obr_obraz
[WARNING]: No definition found for declaration -(Cursor) spelling: obr_obraz, kind: 2, kindSpelling: StructDecl, type: 105, typeSpelling: struct obr_obraz, usr: c:@S@obr_obraz
[WARNING]: Removed All Struct Members from obr_opcje(obr_opcje), Bit Field members not supported.
[WARNING]: Skipped Function 'obr_ustaw_opcje', Incomplete struct pass/return by value not supported.
[INFO]   : Finished, Bindings generated in /sciezka/obraz_ffi/lib/src/obraz.g.dart
```

Ostrzeżenia czytaj zawsze. Tu są trzy różne sprawy:

1. „No definition found … `obr_obraz`” — oczekiwane: to nieprzezroczysty uchwyt, definicja jest tylko w `obraz.c`. Wygenerowana zostanie klasa `Opaque`.
2. „Bit Field members not supported” — `obr_opcje` ma pola bitowe, więc generator zamienia ją w `Opaque` (bez pól).
3. „Skipped Function `obr_ustaw_opcje`” — skutek punktu 2: struktury `Opaque` nie da się przekazać przez wartość, więc funkcja **znika** z wiązań. Jeśli jej potrzebujesz, zmień API w C, np. na `void obr_ustaw_opcje(uint32_t wygladzanie, uint32_t jakosc)`.

> **Pułapka:** generator kończy się kodem wyjścia 0 nawet przy komunikatach `[SEVERE]` (sprawdzone dla ostrzeżenia o enumach, sekcja 4). Skrypt w CI, który sprawdza tylko kod wyjścia, nie zauważy problemu. Ostrzeżenia trzeba czytać albo filtrować samodzielnie, np. podając własny `Logger` do `generate(logger: ...)`.

### Ten sam generator na Linuksie

Wiązania generuje się raz i trzyma w repozytorium, więc nie trzeba uruchamiać `ffigen` na każdym systemie. Warto jednak sprawdzić, czy nagłówek parsuje się na Linuksie tak samo, bo libclang widzi tam inne nagłówki systemowe. W kontenerze z Dartem i `libclang-dev` (moduł [1.7](07-kompilacja-na-linuksa.md), sekcja 1) generator działa bez zmian w konfiguracji. Katalog pakietu montujemy tylko do odczytu, a wynik porównujemy z plikiem wygenerowanym na Macu:

```console
$ podman run --rm -v "$PWD":/src:ro,Z localhost/dart-linux sh -c '
    cp -r /src /w && cd /w && rm -rf .dart_tool
    dart pub get >/dev/null && dart run tool/ffigen.dart
    diff /src/lib/src/obraz.g.dart lib/src/obraz.g.dart && echo "obraz.g.dart: identyczny z wersją z macOS"'
[INFO]   : Input Headers: [file:///w/src/obraz.h]
[WARNING]: Removed All Struct Members from max_align_t(max_align_t), struct member has an unsupported type.
[WARNING]: No definition found for declaration -(Cursor) spelling: obr_obraz, kind: 2, kindSpelling: StructDecl, type: 105, typeSpelling: struct obr_obraz, usr: c:@S@obr_obraz
[WARNING]: No definition found for declaration -(Cursor) spelling: obr_obraz, kind: 2, kindSpelling: StructDecl, type: 105, typeSpelling: struct obr_obraz, usr: c:@S@obr_obraz
[WARNING]: Removed All Struct Members from obr_opcje(obr_opcje), Bit Field members not supported.
[WARNING]: Skipped Function 'obr_ustaw_opcje', Incomplete struct pass/return by value not supported.
[INFO]   : Finished, Bindings generated in /w/lib/src/obraz.g.dart
obraz.g.dart: identyczny z wersją z macOS
```

Plik wynikowy jest identyczny bajt po bajcie. Doszło jedno ostrzeżenie: o `max_align_t` z nagłówka `stddef.h` z glibc, którego wizytator i tak nie włącza. Nagłówek `obraz.h` używa tylko typów o stałej szerokości (`uint32_t`, `uint8_t`), więc nic w nim nie zależy od systemu. Gdyby używał `long` albo `char`, `ffigen` wygenerowałby `ffi.Long`/`ffi.Char` (tak jak `ffi.Char` dla `char *` w `stb_image.h`, sekcja 6), czyli typy zależne od ABI, i wiązania nadal byłyby wspólne. Różnice pojawiają się dopiero przy nagłówkach z `#ifdef __APPLE__` / `#ifdef __linux__`. Taki nagłówek daje na każdym systemie inne wiązania i trzeba wtedy generować osobne pliki (albo osobne `compilerOptions` z `-D...`).

---

## 3. Co wyszło: wygenerowany plik

Cały wynik ma 132 linie. Oto jego najciekawsze fragmenty, dosłownie.

Funkcje to `@Native` z zewnętrzną (`external`) deklaracją. Funkcje oznaczone w wizytatorze jako leaf dostały `isLeaf: true`:

```dart
@ffi.Native<ffi.Pointer<ffi.Uint8> Function(ffi.Pointer<obr_obraz>)>(
  isLeaf: true,
)
external ffi.Pointer<ffi.Uint8> obr_piksele(ffi.Pointer<obr_obraz> obraz);
```

Funkcja przyjmująca enum dostaje **dwie** deklaracje: prywatną, natywną (z `int`) i publiczne opakowanie przyjmujące enum Darta:

```dart
@ffi.Native<
  ffi.Pointer<obr_obraz> Function(ffi.Uint32, ffi.Uint32, ffi.UnsignedInt)
>(symbol: 'obr_utworz')
external ffi.Pointer<obr_obraz> _obr_utworz(int szer, int wys, int format);

ffi.Pointer<obr_obraz> obr_utworz(int szer, int wys, obr_format format) {
  return _obr_utworz(szer, wys, format.value);
}
```

Funkcja wariadyczna powstała dwa razy — raz dla każdego wpisu w `varArgs`. Obie wskazują ten sam symbol `obr_log`:

```dart
/// Funkcja o zmiennej liczbie argumentów.
@ffi.Native<ffi.Int Function(ffi.Pointer<ffi.Char>, ffi.VarArgs<(ffi.Int,)>)>(
  symbol: 'obr_log',
)
external int obr_log_int(ffi.Pointer<ffi.Char> format, int va);
```

Zmienna globalna, makra i anonimowy enum:

```dart
/// Licznik żywych obrazów (zmienna globalna).
@ffi.Native<ffi.Int32>()
external int obr_zywe;

const int OBR_FLAGA_ODWROC = 1;

const int OBR_FLAGA_SZAROSC = 2;

const int OBR_MAX_BOK = 16384;

const String OBR_NAZWA = 'obraz';

const int OBR_WERSJA = 3;
```

Makro `OBR_MAX_BOK` zostało **obliczone** (`1 << 14` → `16384`). Makro funkcyjne `OBR_INDEKS` nie pojawiło się wcale — i generator nic o tym nie mówi.

Enum, struktura z pomocnikiem `$allocate`, typy nieprzezroczyste i alias wskaźnika do funkcji:

```dart
/// Format pikseli.
enum obr_format {
  OBR_RGBA8(0),
  OBR_GRAY8(1);

  final int value;
  const obr_format(this.value);

  static obr_format fromValue(int value) => switch (value) {
    0 => OBR_RGBA8,
    1 => OBR_GRAY8,
    _ => throw ArgumentError('Unknown value for obr_format: $value'),
  };
}

final class obr_kolor extends ffi.Struct {
  @ffi.Uint8()
  external int r;

  @ffi.Uint8()
  external int g;

  @ffi.Uint8()
  external int b;

  @ffi.Uint8()
  external int a;

  static ffi.Pointer<obr_kolor> $allocate(
    ffi.Allocator $allocator, {
    required int r,
    required int g,
    required int b,
    required int a,
  }) => $allocator<obr_kolor>()
    ..ref.r = r
    ..ref.g = g
    ..ref.b = b
    ..ref.a = a;
}

/// Nieprzezroczysty uchwyt: pola zna tylko biblioteka.
final class obr_obraz extends ffi.Opaque {}

final class obr_opcje extends ffi.Opaque {}

/// Wywołanie zwrotne raportujące postęp (0..100).
typedef obr_postep_fn =
    ffi.Pointer<
      ffi.NativeFunction<
        ffi.Void Function(ffi.Int32 procent, ffi.Pointer<ffi.Void> dane)
      >
    >;
```

Komentarze `///` z nagłówka przeszły do Darta. To dobry powód, by dokumentować API **w nagłówku C**: dokumentacja trafi wtedy do podpowiedzi edytora po obu stronach.

---

## 4. Użycie wiązań

Na razie bibliotekę kompilujemy ręcznie i ładujemy przez `DynamicLibrary.open`. Dzięki zapasowemu wyszukiwaniu symboli w procesie (1.1, sekcja 3) `@Native` bez haka budowania wtedy działa. W module [1.6](06-haki-budowania.md) zastąpimy to hakiem.

```console
$ clang -shared -O2 -o libobraz.dylib src/obraz.c
```

```dart
// plik: bin/demo.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/src/obraz.g.dart';

void main() {
  DynamicLibrary.open('./libobraz.dylib'); // do czasu haka budowania (1.6)
  print('$OBR_NAZWA v$OBR_WERSJA, maks. bok $OBR_MAX_BOK');

  final obraz = obr_utworz(4, 2, obr_format.OBR_RGBA8);
  print('żywe obrazy: $obr_zywe, szerokość: ${obr_szerokosc(obraz)}');

  using((arena) {
    final kolor = obr_kolor.$allocate(arena, r: 10, g: 20, b: 30, a: 255);
    obr_wypelnij(obraz, kolor.ref); // struktura przez wartość
  });

  final postep = NativeCallable<Void Function(Int32, Pointer<Void>)>.isolateLocal(
    (int procent, Pointer<Void> _) => print('postęp: $procent%'),
  );
  final bajty = obr_przetworz(
      obraz, OBR_FLAGA_ODWROC, postep.nativeFunction, nullptr);
  postep.close();

  final piksele = obr_piksele(obraz).asTypedList(bajty);
  print('przetworzono $bajty B, pierwszy piksel: ${piksele.sublist(0, 4)}');

  using((arena) {
    obr_log_int('liczba z Darta: %d\n'.toNativeUtf8(allocator: arena).cast(), 42);
    obr_log_str_dbl('%s = %.2f\n'.toNativeUtf8(allocator: arena).cast(),
        'pi'.toNativeUtf8(allocator: arena).cast(), 3.14159);
  });

  obr_zwolnij(obraz);
  print('żywe obrazy: $obr_zywe');
}
// Oczekiwane wyjście:
// obraz v3, maks. bok 16384
// żywe obrazy: 1, szerokość: 4
// postęp: 50%
// postęp: 100%
// przetworzono 32 B, pierwszy piksel: [245, 235, 225, 0]
// liczba z Darta: 42
// pi = 3.14
// żywe obrazy: 0
```

Kilka obserwacji:

- `obr_zywe` czytamy jak zwykłą zmienną Darta, a każdy odczyt idzie prosto do pamięci biblioteki.
- `obr_kolor.$allocate` alokuje strukturę od razu z polami. Przez wartość przekazujemy `kolor.ref` (1.1, sekcja 6).
- `char *` w C to `Pointer<Char>` w wiązaniach, a `toNativeUtf8()` zwraca `Pointer<Utf8>`. Stąd `.cast()`. To typowy szew między `ffigen` a `package:ffi`.
- Wywołanie zwrotne dostało typ z `obr_postep_fn`. `NativeCallable` i jego zamykanie omówiliśmy w [1.3](03-wywolania-zwrotne.md).

> **W aplikacji graficznej:** wygenerowane wiązania **nie są** API, które pokazujesz reszcie aplikacji. Nazwy w stylu C, gołe wskaźniki i brak sprzątania to warstwa najniższa. Nad nią stawiasz ręcznie napisaną klasę `Obraz` z `NativeFinalizer`, `Uint8List`-widokami i wyjątkami (1.2), a plik `.g.dart` trzymasz w `lib/src/` i nie eksportujesz.

---

## 5. Dwa style wiązań: `@Native` albo klasa z `DynamicLibrary`

Domyślny styl to `NativeExternalBindings` — funkcje najwyższego poziomu z `@Native`. Alternatywą jest `DynamicLibraryBindings`: generator tworzy klasę, która dostaje `DynamicLibrary` w konstruktorze i leniwie wyszukuje symbole.

```dart
    output: Output(
      dart: DartOutput(path: pakiet.resolve('lib/src/obraz_dl.g.dart')),
      preamble: '// ignore_for_file: type=lint',
      style: DynamicLibraryBindings(wrapperName: 'ObrazBindings'),
    ),
```

Fragment wyniku:

```dart
class ObrazBindings {
  /// Holds the symbol lookup function.
  final ffi.Pointer<T> Function<T extends ffi.NativeType>(String symbolName)
  _lookup;

  /// The symbols are looked up in [dynamicLibrary].
  ObrazBindings(ffi.DynamicLibrary dynamicLibrary)
    : _lookup = dynamicLibrary.lookup;

  /// The symbols are looked up with [lookup].
  ObrazBindings.fromLookup(
    ffi.Pointer<T> Function<T extends ffi.NativeType>(String symbolName) lookup,
  ) : _lookup = lookup;
```

| Kryterium | `NativeExternalBindings` (`@Native`) | `DynamicLibraryBindings` |
|-----------|--------------------------------------|--------------------------|
| skąd biblioteka | identyfikator zasobu (asset id) albo symbole procesu | dowolny `DynamicLibrary` wybrany w czasie działania |
| współpraca z hakami budowania (1.6) | bezpośrednia | trzeba samemu podać `DynamicLibrary` (np. `DynamicLibrary.codeAsset`) |
| `isLeaf` + `.address` na typed data (1.2) | tak | nie — `.address` działa tylko z leaf `@Native` |
| kilka wersji biblioteki naraz (np. wtyczki) | nie | tak — po jednej instancji klasy na bibliotekę |
| narzut wywołania | najniższy (symbol rozwiązywany raz) | wyszukanie przy pierwszym użyciu, potem podobnie |

Dla backendu aplikacji graficznej wybieraj `@Native`. Klasę z `DynamicLibrary` zostaw na przypadki, gdy bibliotekę wskazuje użytkownik w czasie działania (wtyczki, sterowniki).

Styl `@Native` przyjmuje też `assetId`: `NativeExternalBindings(assetId: 'package:obraz/libobraz')`. Generator dopisuje wtedy na początku pliku `@ffi.DefaultAsset('package:obraz/libobraz')` i `library;`. Użyjemy tego w [1.6](06-haki-budowania.md).

---

## 6. Prawdziwy nagłówek: `stb_image.h`

`stb_image.h` to popularny dekoder PNG/JPEG/BMP/… w jednym nagłówku (domena publiczna). Ma 7812 linii (v2.34). Implementację włącza makro `STB_IMAGE_IMPLEMENTATION` w **jednym** pliku `.c`, a inne makra (`STBI_NO_STDIO`, `STBI_ONLY_PNG`…) zmieniają zestaw funkcji. To typowe dla bibliotek single-header i trzeba to uwzględnić w konfiguracji generatora.

```console
$ mkdir -p third_party
$ curl -sSLo third_party/stb_image.h https://raw.githubusercontent.com/nothings/stb/master/stb_image.h
$ head -1 third_party/stb_image.h
/* stb_image - v2.34 - public domain image loader - http://nothings.org/stb
```

```c
// plik: src/stb_impl.c
#define STB_IMAGE_IMPLEMENTATION
#define STBI_NO_STDIO
#include "../third_party/stb_image.h"
```

`STBI_NO_STDIO` wyłącza funkcje operujące na `FILE*` (`stbi_load(nazwa_pliku, ...)`). Plik i tak wczytamy w Darcie, a do C przekażemy bajty.

```dart
// plik: tool/ffigen_stb.dart
import 'dart:io';

import 'package:ffigen/ffigen.dart';

const potrzebne = {
  'stbi_load_from_memory',
  'stbi_info_from_memory',
  'stbi_image_free',
  'stbi_failure_reason',
};

void main() async {
  final pakiet = Platform.script.resolve('../');
  await FfiGenerator(
    input: Input(
      entryPoints: [pakiet.resolve('third_party/stb_image.h')],
      // Te same makra co przy kompilacji biblioteki (src/stb_impl.c)!
      compilerOptions: ['-DSTBI_NO_STDIO'],
      appendCompilerOptions: true,
      // Deklaracje tylko z tego nagłówka (bez stdlib.h itp.) — i bez ostrzeżeń o nich.
      include: (naglowek) => naglowek.path.endsWith('stb_image.h'),
    ),
    output: Output(
      dart: DartOutput(path: pakiet.resolve('lib/src/stb_image.g.dart')),
      preamble: '// ignore_for_file: type=lint',
    ),
    visitors: [
      Visitor(
        func: (f) {
          f.isIncluded = potrzebne.contains(f.originalName);
          // stbi_load_from_memory → loadFromMemory (bez prefiksu, camelCase)
          f.name = _camel(f.originalName.replaceFirst('stbi_', ''));
        },
        param: (p) => p.name = _camel(p.name),
      ),
    ],
  ).generate();
}

String _camel(String s) {
  final czesci = s.split('_').where((c) => c.isNotEmpty).toList();
  return czesci.first +
      czesci.skip(1).map((c) => c[0].toUpperCase() + c.substring(1)).join();
}
```

```console
$ dart run tool/ffigen_stb.dart
[INFO]   : Input Headers: [file:///sciezka/obraz_ffi/third_party/stb_image.h]
[INFO]   : Finished, Bindings generated in /sciezka/obraz_ffi/lib/src/stb_image.g.dart
```

Bez filtra `include` ten sam generator wypisuje 18 ostrzeżeń o deklaracjach z nagłówków systemowych, których wcale nie chcemy. Na przykład:

```console
[WARNING]: Removed All Struct Members from __darwin_arm_neon_state64(__darwin_arm_neon_state64), struct member has an unsupported type.
[WARNING]: Skipped Function '_OSSwapInt16', inline functions are not supported.
[WARNING]: Skipped Function 'qsort_b', function has unsupported return type or parameter type.
```

Wynik (bez zmian w pliku `.g.dart`) jest ten sam. Filtr usuwa szum, w którym łatwo przeoczyć ostrzeżenie dotyczące twojego kodu. Fragment wygenerowanego pliku:

```dart
@ffi.Native<ffi.Void Function(ffi.Pointer<ffi.Void>)>(symbol: 'stbi_image_free')
external void imageFree(ffi.Pointer<ffi.Void> retvalFromStbiLoad);

/// /////////////////////////////////
@ffi.Native<
  ffi.Pointer<ffi.UnsignedChar> Function(
    ffi.Pointer<ffi.UnsignedChar>,
    ffi.Int,
    ffi.Pointer<ffi.Int>,
    ffi.Pointer<ffi.Int>,
    ffi.Pointer<ffi.Int>,
    ffi.Int,
  )
>(symbol: 'stbi_load_from_memory')
external ffi.Pointer<ffi.UnsignedChar> loadFromMemory(
  ffi.Pointer<ffi.UnsignedChar> buffer,
  int len,
  ffi.Pointer<ffi.Int> x,
  ffi.Pointer<ffi.Int> y,
  ffi.Pointer<ffi.Int> channelsInFile,
  int desiredChannels,
);
```

Zmiana nazw zadziałała i dla funkcji (`symbol:` zachowuje nazwę w C), i dla parametrów. Komentarz `/// ////…` to linia ozdobna z nagłówka stb, którą generator potraktował jak dokumentację. Jeśli przeszkadza, ustaw `commentType: CommentType.none()` w `Output`.

Biblioteka i program:

```console
$ clang -shared -O2 -o libstb.dylib src/stb_impl.c
```

Do testu potrzebny jest dowolny mały PNG. Tu `maly.png` to obraz RGBA 3×2, w którym piksel (x, y) ma wartość `[100·x, 200·y, 50, 255]`.

```dart
// plik: bin/stb_demo.dart
import 'dart:ffi';
import 'dart:io';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:obraz_ffi/src/stb_image.g.dart' as stbi;

/// Dekoduje PNG/JPEG/... do RGBA8. Zwraca kopię pikseli w stercie Darta.
({int szer, int wys, Uint8List rgba}) dekoduj(Uint8List plik) {
  return using((arena) {
    final wejscie = arena<UnsignedChar>(plik.length);
    wejscie.cast<Uint8>().asTypedList(plik.length).setAll(0, plik);
    final x = arena<Int>(), y = arena<Int>(), kanaly = arena<Int>();

    final piksele = stbi.loadFromMemory(wejscie, plik.length, x, y, kanaly, 4);
    if (piksele == nullptr) {
      throw FormatException(stbi.failureReason().cast<Utf8>().toDartString());
    }
    try {
      final n = x.value * y.value * 4;
      return (
        szer: x.value,
        wys: y.value,
        rgba: Uint8List.fromList(piksele.cast<Uint8>().asTypedList(n)),
      );
    } finally {
      stbi.imageFree(piksele.cast()); // pamięć stb zwalnia stb
    }
  });
}

void main() {
  DynamicLibrary.open('./libstb.dylib');
  final obraz = dekoduj(File('maly.png').readAsBytesSync());
  print('${obraz.szer}x${obraz.wys}, ${obraz.rgba.length} B');
  print('piksel (2,1): ${obraz.rgba.sublist((1 * 3 + 2) * 4, (1 * 3 + 2) * 4 + 4)}');

  try {
    dekoduj(Uint8List.fromList([1, 2, 3, 4]));
  } on FormatException catch (e) {
    print('błąd stb: ${e.message}');
  }
}
// Oczekiwane wyjście:
// 3x2, 24 B
// piksel (2,1): [200, 200, 50, 255]
// błąd stb: unknown image type
```

Kontrakt własności jest tu wzorcowy dla 1.2: **bufor wejściowy** alokuje i zwalnia Dart (`Arena`), a **piksele wynikowe** alokuje stb i zwalnia je `stbi_image_free` w `finally`. Kopia `Uint8List.fromList` oddziela czas życia wyniku od pamięci C. Jeśli dekodujesz duże obrazy i kopia boli, użyj `asTypedList(n, finalizer: ...)` z finalizerem wskazującym `stbi_image_free` (1.2, sekcja 5).

> **Pułapka:** makra konfiguracyjne muszą być **takie same** przy generowaniu i przy kompilacji. Jeśli wygenerujesz wiązania bez `-DSTBI_NO_STDIO`, w pliku pojawi się `stbi_load(char const *filename, ...)`, a w skompilowanej bibliotece tego symbolu nie będzie. Błąd wyjdzie dopiero przy pierwszym wywołaniu: „Couldn't resolve native function…”.

---

## 7. Czego `ffigen` nie zrobi

Podsumowanie ograniczeń, które pokazały się w tym module (wszystkie sprawdzone na `ffigen` 23.0.0):

| Konstrukcja C | Zachowanie | Co z tym zrobić |
|---------------|------------|-----------------|
| makro funkcyjne `#define F(x) ...` | pominięte **bez ostrzeżenia** | przepisz w Darcie albo zrób z niego funkcję w C |
| makro-wyrażenie `#define A (B * 2)` | obliczone do stałej | OK — ale tylko dla wyrażeń stałych |
| pole bitowe | struktura → `Opaque`, ostrzeżenie | zmień API na zwykłe pola/parametry |
| struktura `Opaque` przez wartość | funkcja pominięta, ostrzeżenie | przekazuj wskaźnik |
| `static inline` | pominięte, ostrzeżenie | dodaj w `.c` zwykłą funkcję-opakowanie |
| funkcja wariadyczna | bez `varArgs` — tylko stałe argumenty | podaj `VarArgFunction` dla każdego zestawu typów |
| enum jako typ parametru/pola | `[SEVERE]` o rozmiarze enuma | `silenceWarning = true`, jeśli znasz kompilator; bezpieczniej `uint32_t` w API |
| bloki Apple (`^`), `long double` | pominięte (`qsort_b`, `strtold`) | nie używaj w API dla Darta |
| C++ | parsowany jest tylko C (README pakietu); jest eksperymentalna opcja `cpp: Cpp()` | API dla Darta wystawiaj jako `extern "C"` |

Komunikat o enumach w całości (gdy usuniesz `silenceWarning`):

```console
[SEVERE] : The integer type used for enums is implementation-defined. FFIgen tries to mimic the integer sizes chosen by the most common compilers for the various OS and architecture combinations. To prevent any crashes, remove the enums from your API surface. To rely on the (unsafe!) mimicking, you can silence this warning by setting node.silenceWarning = true in a Visitor(enumClass: ...). Affected enums:
	obr_format
```

> **W aplikacji graficznej:** projektując bibliotekę C dla backendu w Darcie, myśl o niej jak o **ABI dla FFI**: typy o stałym rozmiarze (`uint32_t` zamiast enuma i `int`), uchwyty nieprzezroczyste, bufory jako `(wskaźnik, długość)`, brak pól bitowych, `inline` i makr funkcyjnych w nagłówku publicznym. Wtedy `ffigen` wygeneruje wszystko bez ostrzeżeń, a ten sam nagłówek posłuży hostowi w C, Swifcie czy Ruście.

---

## 8. Aktualizacja wiązań i YAML

Zasady utrzymania:

1. Wygenerowany plik **commitujesz**. Program nie zależy wtedy od libclanga, a w recenzji kodu widać, co zmieniło się w API.
2. Po każdej zmianie nagłówka uruchamiasz `dart run tool/ffigen.dart`. Generator jest deterministyczny: dwa przebiegi bez zmian w nagłówku dają identyczny plik.

   ```console
   $ cp lib/src/obraz.g.dart /tmp/ob.g && dart run tool/ffigen.dart >/dev/null 2>&1 && cmp /tmp/ob.g lib/src/obraz.g.dart && echo identyczne
   identyczne
   ```

3. W CI sprawdzasz, czy plik w repozytorium odpowiada nagłówkowi. Najprościej: regeneracja i `git diff --exit-code lib/src/`. Wersję niezależną od gita pokazuje ćwiczenie 4.
4. Aktualizując sam `ffigen` (zmiana major), spodziewaj się zmian w wygenerowanym kodzie. Przejrzyj diff, zanim go zatwierdzisz.

Stary format YAML nadal działa, ale generator ostrzega:

```console
$ dart run ffigen --config ffigen.yaml
[INFO]   : Running in Directory: '/sciezka/obraz_ffi'
[WARNING]: Prefer adding Key 'name' to your config.
[WARNING]: Prefer adding Key 'description' to your config.
[WARNING]: The YAML configuration format is deprecated and will be removed in a future release. Please migrate to the programmatic Dart generator API. See skills/ffigen-migrate-yaml-to-dart for migration instructions.
```

Ta minimalna konfiguracja YAML (`functions: include: ['obr_.*']`) wygenerowała dodatkowo kilkadziesiąt prywatnych stałych z makr systemowych (`_DARWIN_FEATURE_64_BIT_INODE`, `__DARWIN_C_LEVEL`…). W YAML-u makra, inaczej niż w API Darta, są domyślnie włączone. Przy migracji porównaj więc wynik starej i nowej konfiguracji.

## Ściągawka

| Element nagłówka C | Co generuje `ffigen` 23 | Na co uważać |
|--------------------|-------------------------|--------------|
| funkcja | `@ffi.Native<...>() external ...` (domyślnie) albo klasa z `DynamicLibrary` | deklaracje są domyślnie **wyłączone** — trzeba je włączyć wizytatorem |
| `typedef struct {...} x;` | `final class x extends ffi.Struct` + `$allocate` | nazwy zostają w stylu C, chyba że je zmienisz |
| `typedef struct x x;` (bez definicji) | `final class x extends ffi.Opaque` | ostrzeżenie „No definition found” jest tu oczekiwane |
| `typedef enum {...} x;` | `enum x` + opakowanie funkcji przyjmującej enum | rozmiar enuma w C zależy od kompilatora → komunikat `SEVERE` |
| anonimowy `enum { A = 1 }` | `const int A = 1;` | dobre na flagi bitowe |
| `#define N 3`, `#define S "x"` | `const int N = 3;`, `const String S = 'x';` | makra **funkcyjne** znikają bez śladu |
| `extern int32_t g;` | `@ffi.Native<ffi.Int32>() external int g;` | odczyt i zapis prosto do pamięci C |
| wskaźnik do funkcji | `typedef ... = Pointer<NativeFunction<...>>` | wywołania zwrotne tworzysz sam (1.3) |
| funkcja wariadyczna `(...)` | nic, dopóki nie podasz `varArgs` | każdy zestaw typów to osobna funkcja w Darcie |
| pole bitowe `: 1` | struktura staje się `Opaque` | funkcje biorące ją przez wartość są pomijane |
| `static inline` | pomijane | nie ma symbolu w bibliotece |
| konfiguracja | `tool/ffigen.dart` z `FfiGenerator` | YAML działa, ale jest **przestarzały** |

---

## Podsumowanie

1. `ffigen` 23 konfiguruje się skryptem Darta (`tool/ffigen.dart` z `FfiGenerator`); YAML jest przestarzały i ostrzega przy każdym uruchomieniu.
2. Deklaracje najwyższego poziomu są domyślnie wyłączone — włączasz je wizytatorem (`isIncluded`), tam też zmieniasz nazwy, ustawiasz `isLeaf` i `varArgs`.
3. Domyślny styl to `@Native`; `NativeExternalBindings(assetId:)` dopisuje `@DefaultAsset`, co łączy wiązania z hakiem budowania (1.6). `DynamicLibraryBindings` zostaw na biblioteki wybierane w czasie działania.
4. Generator pomija makra funkcyjne (po cichu), pola bitowe, funkcje `inline` i struktury `Opaque` przez wartość; enumy oznacza jako `SEVERE`. Kod wyjścia jest 0 mimo `SEVERE` — czytaj ostrzeżenia.
5. Przy cudzych nagłówkach przekaż generatorowi te same makra co kompilatorowi, dopisuj je (`appendCompilerOptions: true`) i ogranicz deklaracje filtrem `include`.
6. Wiązania commitujesz i sprawdzasz ich aktualność w CI; nad nimi piszesz ręcznie idiomatyczną warstwę Darta.

---

## Ćwiczenia

### Ćwiczenie 1: Które makra przeżyją? (Przewidź wynik)

Nagłówek `makra.h` i generator, który włącza **wszystkie** makra i zmienne globalne:

```c
// plik: cw/makra.h
#define SKALA 2.5
#define PODWOJNA (SKALA * 2)
#define KANALY 4u
#define MASKA (1 << 3) | 1
#define KWADRAT(x) ((x) * (x))
#define PUSTE
static const int STALA = 7;
```

```dart
// plik: cw/gen_makra.dart
import 'dart:io';
import 'package:ffigen/ffigen.dart';

void main() async {
  final p = Platform.script.resolve('./');
  await FfiGenerator(
    input: Input(entryPoints: [p.resolve('makra.h')]),
    output: Output(dart: DartOutput(path: p.resolve('makra.g.dart'))),
    visitors: [
      Visitor(
        macroConstant: (m) => m.isIncluded = true,
        global: (g) => g.isIncluded = true,
      ),
    ],
  ).generate();
}
```

Jakie deklaracje Darta (z typami i wartościami) znajdą się w `makra.g.dart`?

<details><summary>Odpowiedź</summary>

Po nagłówku i imporcie plik zawiera (dosłownie, w kolejności alfabetycznej):

```dart
const int KANALY = 4;

const int MASKA = 9;

const double PODWOJNA = 5.0;

const double SKALA = 2.5;

const int STALA = 7;
```

- `PODWOJNA` i `MASKA` zostały **obliczone**: generator ewaluuje makra, które są wyrażeniami stałymi. Typ wynika z wartości (`double` dla `5.0`). Sufiks `u` w `4u` znika.
- `KWADRAT(x)` — makro funkcyjne — zniknęło bez ostrzeżenia. `PUSTE` nie ma wartości, więc też go nie ma.
- `static const int STALA` nie jest symbolem w bibliotece (ma wiązanie wewnętrzne), ale ma inicjalizator, więc generator zamienił go na stałą Darta.

Wniosek: makra z publicznego nagłówka trafiają do Darta, tylko jeśli są stałymi. Logikę z makr funkcyjnych trzeba przepisać.

</details>

### Ćwiczenie 2: stdlib.h nie istnieje (Znajdź błąd)

Ktoś chciał przekazać generatorowi `-DSTBI_NO_STDIO` i napisał:

```dart
    input: Input(
      entryPoints: [pakiet.resolve('third_party/stb_image.h')],
      compilerOptions: ['-DSTBI_NO_STDIO'],
    ),
```

Generowanie kończy się tak:

```console
$ dart run tool/ffigen_stb.dart
[INFO]   : Input Headers: [file:///sciezka/obraz_ffi/third_party/stb_image.h]
[SEVERE] : Header /sciezka/obraz_ffi/third_party/stb_image.h: Total errors/warnings: 1.
[SEVERE] :     /sciezka/obraz_ffi/third_party/stb_image.h:428:10: fatal error: 'stdlib.h' file not found [Lexical or Preprocessor Issue]
[WARNING]: The compiler found warnings/errors in source files.
[WARNING]: This will likely generate invalid bindings.
[SEVERE] : Skipped generating bindings due to errors in source files. See https://github.com/dart-lang/native/blob/main/pkgs/ffigen/doc/errors.md.
Unhandled exception:
HeaderParserException: Skipped generating bindings due to errors in source files.
```

Dlaczego nie ma `stdlib.h`, skoro bez `compilerOptions` wszystko działało?

<details><summary>Odpowiedź</summary>

`compilerOptions` domyślnie **zastępuje** opcje kompilatora, które `ffigen` dobiera sam. Na macOS wśród nich są ścieżki do SDK systemu (`-isysroot …`), dzięki którym clang znajduje `stdlib.h`. Po zastąpieniu zostaje samo `-DSTBI_NO_STDIO`, a clang nie zna nagłówków systemowych.

Poprawka: dopisz opcje do domyślnych.

```dart
    input: Input(
      entryPoints: [pakiet.resolve('third_party/stb_image.h')],
      compilerOptions: ['-DSTBI_NO_STDIO'],
      appendCompilerOptions: true,
    ),
```

Tym razem generator kończy się wyjątkiem (`HeaderParserException`) i niezerowym kodem wyjścia, bo błąd jest w parsowaniu, a nie w tłumaczeniu deklaracji. Ten przypadek CI wykryje sam.

</details>

### Ćwiczenie 3: Koniec z ręcznym `lookupFunction` (Przepisz idiomatycznie)

Moduł aplikacji ma ręczne wiązania czterech funkcji `obraz.h`, z nazwami bez prefiksu `obr_`:

```dart
final _lib = DynamicLibrary.open('./libobraz.dylib');
final utworz = _lib.lookupFunction<
    Pointer<Void> Function(Uint32, Uint32, Int32),
    Pointer<Void> Function(int, int, int)>('obr_utworz');
final zwolnij = _lib.lookupFunction<Void Function(Pointer<Void>),
    void Function(Pointer<Void>)>('obr_zwolnij');
final szerokosc = _lib.lookupFunction<Uint32 Function(Pointer<Void>),
    int Function(Pointer<Void>)>('obr_szerokosc');
final piksele = _lib.lookupFunction<Pointer<Uint8> Function(Pointer<Void>),
    Pointer<Uint8> Function(Pointer<Void>)>('obr_piksele');
```

Przepisz to na konfigurację `ffigen`: te same cztery funkcje i te same nazwy w Darcie, uchwyt jako typ `Obraz` (nie `Pointer<Void>`), enum formatu jako `FormatPikseli`, `isLeaf` dla dwóch funkcji „pobierających”, bez komentarzy z nagłówka. (Przy okazji: ręczna wersja ma błąd typu — który?)

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: tool/ffigen.dart
import 'dart:io';

import 'package:ffigen/ffigen.dart';

const potrzebne = {'obr_utworz', 'obr_zwolnij', 'obr_szerokosc', 'obr_piksele'};

/// obr_utworz → utworz, obr_obraz → Obraz
String bezPrefiksu(String s) => s.replaceFirst('obr_', '');

void main() async {
  final pakiet = Platform.script.resolve('../');
  await FfiGenerator(
    input: Input(entryPoints: [pakiet.resolve('src/obraz.h')]),
    output: Output(
      dart: DartOutput(path: pakiet.resolve('cw3/obraz.g.dart')),
      preamble: '// ignore_for_file: type=lint',
      commentType: const CommentType.none(),
    ),
    visitors: [
      Visitor(
        func: (f) {
          f.isIncluded = potrzebne.contains(f.originalName);
          f.name = bezPrefiksu(f.originalName);
          f.isLeaf = f.originalName != 'obr_utworz' && f.originalName != 'obr_zwolnij';
        },
        struct: (s) {
          if (s.originalName == 'obr_obraz') s.name = 'Obraz';
        },
        enumClass: (e) {
          e.name = 'FormatPikseli';
          e.silenceWarning = true;
        },
      ),
    ],
  ).generate();
}
```

Wygenerowany plik (bez nagłówka):

```dart
@ffi.Native<ffi.Pointer<ffi.Uint8> Function(ffi.Pointer<Obraz>)>(
  symbol: 'obr_piksele',
  isLeaf: true,
)
external ffi.Pointer<ffi.Uint8> piksele(ffi.Pointer<Obraz> obraz);

@ffi.Native<ffi.Uint32 Function(ffi.Pointer<Obraz>)>(
  symbol: 'obr_szerokosc',
  isLeaf: true,
)
external int szerokosc(ffi.Pointer<Obraz> obraz);

@ffi.Native<
  ffi.Pointer<Obraz> Function(ffi.Uint32, ffi.Uint32, ffi.UnsignedInt)
>(symbol: 'obr_utworz')
external ffi.Pointer<Obraz> _utworz(int szer, int wys, int format);

ffi.Pointer<Obraz> utworz(int szer, int wys, FormatPikseli format) {
  return _utworz(szer, wys, format.value);
}

@ffi.Native<ffi.Void Function(ffi.Pointer<Obraz>)>(symbol: 'obr_zwolnij')
external void zwolnij(ffi.Pointer<Obraz> obraz);

enum FormatPikseli {
  OBR_RGBA8(0),
  OBR_GRAY8(1);

  final int value;
  const FormatPikseli(this.value);

  static FormatPikseli fromValue(int value) => switch (value) {
    0 => FormatPikseli.OBR_RGBA8,
    1 => FormatPikseli.OBR_GRAY8,
    _ => throw ArgumentError('Unknown value for FormatPikseli: $value'),
  };
}

final class Obraz extends ffi.Opaque {}
```

Użycie (biblioteka załadowana jak w sekcji 4):

```dart
// plik: bin/main.dart
import 'dart:ffi';

import 'package:obraz_ffi/src/cw3.g.dart';

void main() {
  DynamicLibrary.open('./libobraz.dylib');
  final o = utworz(640, 480, FormatPikseli.OBR_RGBA8);
  print('szerokość: ${szerokosc(o)}, pierwszy bajt: ${piksele(o).value}');
  zwolnij(o);
}
// Oczekiwane wyjście:
// szerokość: 640, pierwszy bajt: 0
```

- Typ `Obraz` (klasa `Opaque`) nie pozwoli pomylić uchwytu obrazu z innym `Pointer<Void>`.
- `enumClass` i `struct` nie musiały być włączane: generator dołączył je jako zależności włączonych funkcji, a wizytator i tak zmienił im nazwy.
- Błąd w wersji ręcznej: parametr `format` zadeklarowano jako `Int32`, a w C to enum, który generator mapuje na `UnsignedInt`. Na arm64 i x64 oba mają 4 bajty, więc „działało” — ale to właśnie ten rodzaj rozjazdu, którego ręczne wiązania nie wykrywają.

</details>

### Ćwiczenie 4: Test aktualności wiązań (Zadanie)

Napisz test `dart test`, który kończy się błędem, gdy ktoś zmienił `src/obraz.h`, ale nie zregenerował `lib/src/obraz.g.dart`. Nie używaj gita. Podpowiedź: niech `tool/ffigen.dart` przyjmuje opcjonalną ścieżkę wyjścia.

<details><summary>Rozwiązanie referencyjne</summary>

Zmiana na początku `tool/ffigen.dart` (reszta bez zmian, z wyjątkiem `DartOutput(path: wyjscie)`):

```dart
void main(List<String> args) async {
  final pakiet = Platform.script.resolve('../');
  // Opcjonalny argument: inna ścieżka wyjścia (używana przez test aktualności).
  final wyjscie = args.isEmpty
      ? pakiet.resolve('lib/src/obraz.g.dart')
      : Uri.file(args.single);
  await FfiGenerator(
    input: Input(entryPoints: [pakiet.resolve('src/obraz.h')]),
    output: Output(
      dart: DartOutput(path: wyjscie),
      preamble: '// ignore_for_file: type=lint',
    ),
```

Test:

```dart
// plik: test/wiazania_aktualne_test.dart
import 'dart:io';

import 'package:test/test.dart';

void main() {
  test('lib/src/obraz.g.dart odpowiada src/obraz.h', () async {
    final tmp = await Directory.systemTemp.createTemp('ffigen');
    addTearDown(() => tmp.delete(recursive: true));
    final swiezy = '${tmp.path}/obraz.g.dart';

    final wynik = await Process.run(
        Platform.resolvedExecutable, ['run', 'tool/ffigen.dart', swiezy]);
    expect(wynik.exitCode, 0, reason: '${wynik.stdout}${wynik.stderr}');

    expect(File(swiezy).readAsStringSync(),
        File('lib/src/obraz.g.dart').readAsStringSync(),
        reason: 'Wiązania są nieaktualne: uruchom `dart run tool/ffigen.dart`.');
  }, timeout: const Timeout(Duration(minutes: 2)));
}
```

Gdy wiązania są aktualne:

```console
$ dart test test/wiazania_aktualne_test.dart
+1: All tests passed!
```

Po dopisaniu do nagłówka `void obr_wyczysc(obr_obraz *obraz);` bez regeneracji (fragment wyjścia):

```console
$ dart test test/wiazania_aktualne_test.dart
...
     Which: is different.
            Expected: ... obr_obraz>, obr_kolo ...
              Actual: ... obr_obraz>)>()\nexte ...
                                    ^
             Differ at offset 1772
  Wiązania są nieaktualne: uruchom `dart run tool/ffigen.dart`.
  package:matcher                        expect
  test/wiazania_aktualne_test.dart 16:5  main.<fn>
+0 -1: Some tests failed.
```

- `Platform.resolvedExecutable` to ten sam `dart`, który uruchomił testy — bez zgadywania `PATH`.
- Nowa funkcja trafiła do świeżego pliku automatycznie, bo filtr w generatorze działa po prefiksie `obr_`. To zaleta (nic nie trzeba dopisywać), ale i ryzyko: każda nowa funkcja z prefiksem staje się częścią wiązań.
- Test potrzebuje libclanga, więc w CI uruchamiaj go na maszynie z LLVM/Xcode. Dla innych zadań CI możesz go wyłączyć tagiem (`@Tags(['ffigen'])` + `dart_test.yaml`).

</details>

---

**Następny moduł:** [1.6 Native assets i haki budowania](06-haki-budowania.md)
**Poprzedni moduł:** [1.4 Wątki, isolate'y i FFI](04-watki-i-isolatey.md)
