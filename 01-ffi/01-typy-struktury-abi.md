---
id: "1.1"
title: "FFI dogłębnie: typy, struktury i ABI"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "W pigułce: architektura i decyzja"
  - "dart:math i dart:typed_data (sekcja 7: dart:ffi w skrócie)"
---

# 1.1 FFI dogłębnie: typy, struktury i ABI

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [0.1 W pigułce: architektura i decyzja](../00-start/01-w-pigulce-i-decyzja.md), [dart:ffi w skrócie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md) (sekcja 7: `getpid`, `Struct`, `@Packed`, `calloc`), [typowane listy](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Zbudować własną bibliotekę C clangiem i wywołać ją z Darta na dwa sposoby: `DynamicLibrary.open` + `lookupFunction` oraz `@Native`.
  2. Dobierać typy natywne (`Int32`, `Float`, `Bool`, `Size`, `Long`…) tak, by sygnatura Darta dokładnie odpowiadała nagłówkowi C.
  3. Przekazywać struktury przez wartość i przez wskaźnik, używać tablic w strukturach (`@Array`) i unii (`Union`).
  4. Przenosić napisy UTF-8 w obie strony i wiedzieć, kto jest właścicielem pamięci napisu.
  5. Rozumieć wyrównanie pól, `@Packed`, `sizeOf` i różnice ABI między platformami — i sprawdzać je, zamiast zgadywać.
  6. Znać różnice między macOS a Linuksem, które dotykają FFI: nazwy i wyszukiwanie bibliotek, widoczność symboli, `char`, stałe systemowe.

> **Środowisko:** biblioteki dla macOS buduje `clang` z Xcode Command Line Tools, symbole pokazuje `nm`. Sekcja 10 (Linux) używa dodatkowo `zig cc` z `nix-shell -p zig` do kompilacji C dla Linuksa, `dart compile exe --target-os linux` oraz kontenera `podman run --platform linux/arm64 docker.io/library/debian:bookworm`. Szczegóły tej konfiguracji opisuje moduł [1.7](07-kompilacja-na-linuksa.md).

---

Moduł [dart:ffi w skrócie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md) pokazał `getpid` z biblioteki systemowej. Tu budujemy **własną** bibliotekę — zalążek natywnej części aplikacji graficznej (punkty, prostokąty, wierzchołki z kolorem) — i przechodzimy przez wszystko, co trzeba wiedzieć, żeby wiązania były poprawne. FFI nie sprawdza nagłówka C: kompilator Darta ufa temu, co zadeklarujesz. Błąd w sygnaturze nie da błędu kompilacji, tylko złe liczby albo crash.

---

## 1. Biblioteka C dla przykładów

Przez cały moduł używamy jednej biblioteki `grafika`. Nagłówek jest jedynym źródłem prawdy — wiązania Darta będziemy pisać ręcznie na jego podstawie (w module [1.5](05-ffigen.md) wygeneruje je za nas `ffigen`).

```c
// plik: src/grafika.h
#pragma once
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef struct { float x, y; } gr_punkt;
typedef struct { gr_punkt min, max; } gr_prostokat;

typedef struct {
  float poz[3];       // tablica wewnątrz struktury
  uint8_t kolor[4];   // RGBA
} gr_wierzcholek;

typedef enum { GR_INT = 0, GR_FLOAT = 1 } gr_rodzaj;

typedef union {
  int32_t i;
  float f;
} gr_wartosc;

typedef struct {
  uint8_t flagi;      // 1 bajt
  double waga;        // 8 bajtów, wyrównanie 8
  uint16_t id;        // 2 bajty
} gr_naglowek;

int32_t gr_dodaj(int32_t a, int32_t b);
double gr_srednia(const float *dane, size_t n);
bool gr_czy_pusty(gr_prostokat p);
float gr_pole(gr_prostokat p);
gr_prostokat gr_otoczka(gr_punkt a, gr_punkt b);
void gr_przesun(gr_prostokat *p, float dx, float dy);
void gr_rozjasnij(gr_wierzcholek *w, size_t n, uint8_t o_ile);
float gr_jako_float(gr_wartosc w, gr_rodzaj rodzaj);
const char *gr_nazwa(void);
size_t gr_dlugosc_utf8(const char *tekst);
long gr_rozmiar_long(void);
```

```c
// plik: src/grafika.c
#include "grafika.h"
#include <string.h>

int32_t gr_dodaj(int32_t a, int32_t b) { return a + b; }

double gr_srednia(const float *dane, size_t n) {
  if (n == 0) return 0.0;
  double suma = 0.0;
  for (size_t i = 0; i < n; i++) suma += dane[i];
  return suma / (double)n;
}

bool gr_czy_pusty(gr_prostokat p) {
  return p.max.x <= p.min.x || p.max.y <= p.min.y;
}

float gr_pole(gr_prostokat p) {
  if (gr_czy_pusty(p)) return 0.0f;
  return (p.max.x - p.min.x) * (p.max.y - p.min.y);
}

gr_prostokat gr_otoczka(gr_punkt a, gr_punkt b) {
  gr_prostokat r;
  r.min.x = a.x < b.x ? a.x : b.x;
  r.min.y = a.y < b.y ? a.y : b.y;
  r.max.x = a.x > b.x ? a.x : b.x;
  r.max.y = a.y > b.y ? a.y : b.y;
  return r;
}

void gr_przesun(gr_prostokat *p, float dx, float dy) {
  p->min.x += dx; p->max.x += dx;
  p->min.y += dy; p->max.y += dy;
}

void gr_rozjasnij(gr_wierzcholek *w, size_t n, uint8_t o_ile) {
  for (size_t i = 0; i < n; i++)
    for (int k = 0; k < 3; k++) {  // kanał alfa zostawiamy
      unsigned v = w[i].kolor[k] + o_ile;
      w[i].kolor[k] = v > 255 ? 255 : (uint8_t)v;
    }
}

float gr_jako_float(gr_wartosc w, gr_rodzaj rodzaj) {
  return rodzaj == GR_INT ? (float)w.i : w.f;
}

const char *gr_nazwa(void) { return "grafika 1.0 — żółć"; }

size_t gr_dlugosc_utf8(const char *tekst) { return strlen(tekst); }

long gr_rozmiar_long(void) { return (long)sizeof(long); }
```

Kompilacja do biblioteki współdzielonej na macOS to jedna komenda clanga. `nm -gU` pokazuje eksportowane symbole (na macOS z wiodącym podkreślnikiem — to konwencja Mach-O, w Darcie podajesz nazwę **bez** `_`).

```console
$ clang -shared -O2 -Wall -o libgrafika.dylib src/grafika.c
$ file libgrafika.dylib
libgrafika.dylib: Mach-O 64-bit dynamically linked shared library arm64
$ nm -gU libgrafika.dylib
0000000000000568 T _gr_czy_pusty
000000000000064c T _gr_dlugosc_utf8
0000000000000410 T _gr_dodaj
000000000000062c T _gr_jako_float
0000000000000640 T _gr_nazwa
000000000000059c T _gr_otoczka
000000000000057c T _gr_pole
00000000000005c0 T _gr_przesun
00000000000005d8 T _gr_rozjasnij
0000000000000650 T _gr_rozmiar_long
0000000000000418 T _gr_srednia
```

Przykłady Darta leżą w pakiecie `grafika_ffi` (utworzonym przez `dart create -t console`, z zależnością `ffi: ^2.2.0` dodaną przez `dart pub add ffi`), a `libgrafika.dylib` — w katalogu głównym pakietu. Wszystkie programy uruchamiamy z tego katalogu.

> Na Linuksie biblioteka nazywa się `libgrafika.so`, kompiluje się ją z `-shared -fPIC`, a symbole są bez podkreślnika. Wersję linuksową tej samej biblioteki budujemy i sprawdzamy w sekcji 10. Przenośne budowanie dla obu systemów załatwia hak budowania z modułu [1.6](06-haki-budowania.md).

---

## 2. Sposób pierwszy: `DynamicLibrary.open` + `lookupFunction`

Klasyczne wiązanie składa się z dwóch typów funkcyjnych: **natywnego** (typy z `dart:ffi`, opisują ABI) i **Darta** (typy, które widzi twój kod). `lookupFunction` szuka symbolu (`dlsym`) i tworzy z niego funkcję Darta.

```dart
// plik: bin/lookup.dart
import 'dart:ffi';

// Para typów: sygnatura natywna (typy C) i sygnatura Darta.
typedef GrDodajC = Int32 Function(Int32, Int32);
typedef GrDodajDart = int Function(int, int);

void main() {
  final lib = DynamicLibrary.open('./libgrafika.dylib');
  final grDodaj = lib.lookupFunction<GrDodajC, GrDodajDart>('gr_dodaj');
  print(grDodaj(40, 2));
  print(grDodaj(0x7fffffff, 1)); // przepełnienie po stronie C
  print(lib.providesSymbol('gr_dodaj'));
  print(lib.providesSymbol('gr_brak'));
  try {
    lib.lookup<NativeFunction<GrDodajC>>('gr_brak');
  } on ArgumentError catch (e) {
    print(e.message);
  }
}
// Przykładowe wyjście (zależy od maszyny):
// 42
// -2147483648
// true
// false
// Failed to lookup symbol 'gr_brak': dlsym(0x3970eb690, gr_brak): symbol not found
```

Dwie rzeczy warte zapamiętania:

- `int` w Darcie ma 64 bity, ale funkcja C liczy na `int32_t` — przepełnienie dzieje się **w C**, a wynik wraca jako ujemny `int`. FFI obcina i rozszerza znak zgodnie z typem natywnym.
- Brak symbolu to `ArgumentError` w chwili `lookup`, nie przy ładowaniu biblioteki. Przy dużych wiązaniach warto sprawdzić `providesSymbol` na starcie, zamiast dowiadywać się o brakującej funkcji w środku sesji użytkownika.

> **Pułapka:** `DynamicLibrary.open('./libgrafika.dylib')` szuka pliku względem **bieżącego katalogu procesu**, a nie skryptu. Ten sam program uruchomiony z innego katalogu kończy się długim komunikatem dyld:
>
> ```console
> $ cd /tmp && dart run /sciezka/grafika_ffi/bin/lookup.dart
> Unhandled exception:
> Invalid argument(s): Failed to load dynamic library './libgrafika.dylib': dlopen(./libgrafika.dylib, 0x0001): tried: './libgrafika.dylib' (no such file), ...
> ```
>
> Lista „tried:” jest bardzo przydatna przy diagnozie — pokazuje, gdzie dyld faktycznie szukał.

Rozwiązanie na etapie eksperymentów: ścieżka względem skryptu albo ze zmiennej środowiskowej.

```dart
// plik: bin/sciezka.dart
import 'dart:ffi';
import 'dart:io';

import 'package:grafika_ffi/grafika.dart';

DynamicLibrary otworzGrafike() {
  // Najpierw zmienna środowiskowa (wygodna w testach i CI),
  // potem ścieżka względem skryptu, a nie bieżącego katalogu.
  final zEnv = Platform.environment['GRAFIKA_LIB'];
  final sciezka =
      zEnv ?? Platform.script.resolve('../libgrafika.dylib').toFilePath();
  return DynamicLibrary.open(sciezka);
}

void main() {
  otworzGrafike();
  print('gr_dodaj z katalogu ${Directory.current.path}: ${grDodaj(1, 2)}');
}
// Przykładowe wyjście (zależy od maszyny), uruchomione z /tmp:
// gr_dodaj z katalogu /private/tmp: 3
```

W programie skompilowanym AOT `Platform.script` wskazuje plik wykonywalny, więc ta sztuczka i tak przestaje być przenośna. Docelowe rozwiązanie — biblioteka dołączana przez hak budowania i wyszukiwana po identyfikatorze zasobu — opisuje moduł [1.6](06-haki-budowania.md). (`grDodaj` pochodzi tu z `lib/grafika.dart` z następnej sekcji).

---

## 3. Sposób drugi: `@Native` i identyfikator zasobu

`@Native` deklaruje funkcję Darta jako `external` i podpina ją pod symbol natywny bez ręcznego `lookupFunction`. To dziś zalecany styl — tak wyglądają też wiązania generowane przez `ffigen`. Zbierzmy wszystkie wiązania w jednej bibliotece pakietu:

```dart
// plik: lib/grafika.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

final class GrPunkt extends Struct {
  @Float()
  external double x;
  @Float()
  external double y;

  @override
  String toString() => '($x, $y)';
}

final class GrProstokat extends Struct {
  external GrPunkt min; // struktura zagnieżdżona przez wartość
  external GrPunkt max;

  @override
  String toString() => '[$min..$max]';
}

final class GrWierzcholek extends Struct {
  @Array(3)
  external Array<Float> poz;
  @Array(4)
  external Array<Uint8> kolor;
}

final class GrWartosc extends Union {
  @Int32()
  external int i;
  @Float()
  external double f;
}

final class GrNaglowek extends Struct {
  @Uint8()
  external int flagi;
  @Double()
  external double waga;
  @Uint16()
  external int id;
}

@Packed(1)
final class GrNaglowekPacked extends Struct {
  @Uint8()
  external int flagi;
  @Double()
  external double waga;
  @Uint16()
  external int id;
}

@Native<Int32 Function(Int32, Int32)>(symbol: 'gr_dodaj')
external int grDodaj(int a, int b);

@Native<Double Function(Pointer<Float>, Size)>(symbol: 'gr_srednia')
external double grSrednia(Pointer<Float> dane, int n);

@Native<Bool Function(GrProstokat)>(symbol: 'gr_czy_pusty')
external bool grCzyPusty(GrProstokat p);

@Native<Float Function(GrProstokat)>(symbol: 'gr_pole')
external double grPole(GrProstokat p);

@Native<GrProstokat Function(GrPunkt, GrPunkt)>(symbol: 'gr_otoczka')
external GrProstokat grOtoczka(GrPunkt a, GrPunkt b);

@Native<Void Function(Pointer<GrProstokat>, Float, Float)>(symbol: 'gr_przesun')
external void grPrzesun(Pointer<GrProstokat> p, double dx, double dy);

@Native<Void Function(Pointer<GrWierzcholek>, Size, Uint8)>(
    symbol: 'gr_rozjasnij')
external void grRozjasnij(Pointer<GrWierzcholek> w, int n, int oIle);

@Native<Float Function(GrWartosc, Int)>(symbol: 'gr_jako_float')
external double grJakoFloat(GrWartosc w, int rodzaj);

@Native<Pointer<Utf8> Function()>(symbol: 'gr_nazwa')
external Pointer<Utf8> grNazwa();

@Native<Size Function(Pointer<Utf8>)>(symbol: 'gr_dlugosc_utf8')
external int grDlugoscUtf8(Pointer<Utf8> tekst);

@Native<Long Function()>(symbol: 'gr_rozmiar_long')
external int grRozmiarLong();
```

Typ Darta jest tu wyprowadzany z typu natywnego, a niezgodność wychwytuje analizator i kompilator (sygnatury w `lookupFunction` też są sprawdzane, ale tylko względem siebie — nigdy względem nagłówka C):

```dart
// plik: bin/zly_typ.dart
import 'dart:ffi';

@Native<Int32 Function(Int32, Int32)>(symbol: 'gr_dodaj')
external double grDodaj(int a, int b); // ❌ BŁĄD KOMPILACJI
// dart analyze:
// error - zly_typ.dart:5:17 - The type 'Int32 Function(Int32, Int32)' must be a subtype of 'double Function(int, int)' for 'Native'. Try changing one or both of the type arguments. - must_be_a_subtype
```

Enum C (`gr_rodzaj`) przekazujemy jako `Int` — w C jest to po prostu `int`.

### Skąd `@Native` wie, w której bibliotece szukać?

Każda funkcja `@Native` ma **identyfikator zasobu** (*asset id*). Domyślnie jest to URI biblioteki Darta, w której stoi deklaracja — tu `package:grafika_ffi/grafika.dart`. Można go zmienić dla całego pliku adnotacją `@DefaultAsset('...')` na deklaracji `library` albo dla pojedynczej funkcji parametrem `assetId:`. Mapę „identyfikator → plik `.dylib`” dostarcza hak budowania (moduł [1.6](06-haki-budowania.md)). Bez haka mapa jest pusta i środowisko uruchomieniowe próbuje ostatniej deski ratunku: `dlsym(RTLD_DEFAULT, ...)`, czyli przeszukania symboli **już załadowanych** do procesu.

```dart
// plik: bin/bez_open.dart
import 'package:grafika_ffi/grafika.dart';

void main() {
  try {
    print(grDodaj(2, 3));
  } on ArgumentError catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// Couldn't resolve native function 'gr_dodaj' in 'package:grafika_ffi/grafika.dart' : No asset with id 'package:grafika_ffi/grafika.dart' found. No available native assets. Attempted to fallback to process lookup. dlsym(RTLD_DEFAULT, gr_dodaj): symbol not found.
```

Na macOS wystarczy jednak wcześniej załadować bibliotekę przez `DynamicLibrary.open` — jej symbole trafiają do globalnej przestrzeni procesu i fallback je znajduje (na Linuksie **nie**, patrz sekcja 10):

```dart
// plik: bin/native.dart
import 'dart:ffi';

import 'package:grafika_ffi/grafika.dart';

void main() {
  DynamicLibrary.open('./libgrafika.dylib'); // tylko po to, by załadować symbole
  print(grDodaj(2, 3));
}
// Oczekiwane wyjście:
// 5
```

To wygodne na etapie nauki (i tak robimy w tym module na macOS), ale **nie** jest mechanizmem docelowym: dwie biblioteki z tym samym symbolem dadzą niejednoznaczność, a rozwiązanie symbolu następuje leniwie, przy pierwszym wywołaniu. Docelowo: hak budowania + `@Native` bez żadnego `open`.

| Kryterium | `lookupFunction` | `@Native` |
|-----------|------------------|-----------|
| Wybór biblioteki | ręcznie, ścieżką | identyfikator zasobu (hak budowania) |
| Moment rozwiązania symbolu | przy `lookup` | leniwie, przy pierwszym wywołaniu |
| `isLeaf` | `asFunction(isLeaf: true)` | `@Native(isLeaf: true)` |
| `.address` z typowanych list (moduł [1.2](02-pamiec-i-wlasnosc.md)) | nie | tak (tylko leaf) |
| Adres funkcji jako wskaźnik | wynik `lookup` | `Native.addressOf(funkcja)` |
| Biblioteka wybierana w czasie działania (wtyczki) | tak | nie |

---

## 4. Typy liczbowe i ABI

Typy natywne dzielą się na dwie grupy:

- **o stałej szerokości:** `Int8`…`Int64`, `Uint8`…`Uint64`, `Float`, `Double`, `Bool` — tak samo na każdej platformie;
- **zależne od ABI** (`AbiSpecificInteger`): `Int`, `Long`, `LongLong`, `Short`, `Char`, `Size`, `IntPtr`, `UintPtr`, `WChar` — ich szerokość zależy od pary system/architektura, tak jak w C.

W źródłach SDK (`lib/ffi/c_type.dart`) widać mapowanie każdego z tych typów na typ o stałej szerokości dla każdego `Abi`. `Long` to `Int64()` na wszystkich 64-bitowych celach macOS i Linuksa, ale już `Char` to `Int8()` na `Abi.macosArm64` i `Abi.linuxX64`, a `Uint8()` na `Abi.linuxArm64`, bo tak definiują `char` ABI tych platform (sprawdzone uruchomieniem w sekcji 10). Jeśli nagłówek używa `long` albo `char`, użyj `Long` i `Char`, nie `Int64` i `Int8`: inaczej wiązanie będzie poprawne na jednej platformie i błędne na innej.

Własne typy zależne od platformy (np. `typedef` z nagłówka, który na różnych systemach ma inną szerokość) definiujesz sam:

```dart
// plik: bin/abi.dart
import 'dart:ffi';

// Własny typ całkowity zależny od ABI — np. typedef z nagłówka,
// który na różnych platformach ma różną szerokość.
@AbiSpecificIntegerMapping({
  Abi.macosArm64: Uint32(),
  Abi.macosX64: Uint32(),
  Abi.linuxArm64: Uint32(),
  Abi.linuxX64: Uint32(),
})
final class GrIndeks extends AbiSpecificInteger {
  const GrIndeks();
}

// Ta sama funkcja C (int32_t gr_dodaj(int32_t, int32_t)) z błędną sygnaturą.
typedef ZlaC = Uint32 Function(Int32, Int32);
typedef ZlaDart = int Function(int, int);
typedef DobraC = Int32 Function(Int32, Int32);

void main() {
  print('GrIndeks na ${Abi.current()}: ${sizeOf<GrIndeks>()} B');
  final lib = DynamicLibrary.open('./libgrafika.dylib');
  final dobra = lib.lookupFunction<DobraC, ZlaDart>('gr_dodaj');
  final zla = lib.lookupFunction<ZlaC, ZlaDart>('gr_dodaj');
  print('Int32:  ${dobra(-5, 2)}');
  print('Uint32: ${zla(-5, 2)}');
}
// Oczekiwane wyjście:
// GrIndeks na macos_arm64: 4 B
// Int32:  -3
// Uint32: 4294967293
```

Druga linia to typowy objaw niezgodnej sygnatury: kompilator nie ma jak tego wykryć (zna tylko deklarację Darta), więc ten sam wzorzec bitów zostaje zinterpretowany jako liczba bez znaku. Gorzej, gdy pomylisz `Float` z `Double` lub liczbę argumentów — wtedy dostajesz śmieci z rejestrów albo crash.

> **Pułapka:** `Float` po stronie Darta to `double`, ale każdy zapis jest zaokrąglany do 32 bitów. `0.1` zapisane w polu `@Float()` i odczytane z powrotem to `0.10000000149011612`. Nie porównuj wyników z C operatorem `==` na wartościach dziesiętnych.

> **W aplikacji graficznej:** współrzędne wierzchołków i macierze GPU to prawie zawsze `float`. Licz w Darcie na `double`, ale testy jednostkowe porównujące wyniki z biblioteką C pisz z tolerancją (`closeTo` z `package:test`).

---

## 5. Wskaźniki

`Pointer<T>` to adres plus statyczny typ elementu. Operator `[]`, `value` i `+` działają jak w C, a `asTypedList` daje widok Darta na tę samą pamięć — bez kopiowania.

```dart
// plik: bin/wskazniki.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

void main() {
  DynamicLibrary.open('./libgrafika.dylib');

  final dane = calloc<Float>(4);
  for (var i = 0; i < 4; i++) {
    dane[i] = i * 1.5; // operator []= zapisuje element i
  }
  print('średnia: ${grSrednia(dane, 4)}');

  // Arytmetyka wskaźników uwzględnia rozmiar typu (jak w C).
  final drugi = dane + 1;
  print('różnica adresów: ${drugi.address - dane.address} B, '
      'drugi.value=${drugi.value}');
  print('średnia z 3 ostatnich: ${grSrednia(drugi, 3)}');

  // Widok Darta na tę samą pamięć — bez kopiowania.
  final widok = dane.asTypedList(4);
  widok[0] = 100;
  print('dane[0] po zapisie przez widok: ${dane[0]}');

  // Wskaźnik pusty i rzutowanie.
  print('nullptr: ${nullptr.address}, '
      'bajty pierwszego floata: ${dane.cast<Uint8>().asTypedList(4)}');
  calloc.free(dane);
}
// Oczekiwane wyjście:
// średnia: 2.25
// różnica adresów: 4 B, drugi.value=1.5
// średnia z 3 ostatnich: 3.0
// dane[0] po zapisie przez widok: 100.0
// nullptr: 0, bajty pierwszego floata: [0, 0, 200, 66]
```

`[0, 0, 200, 66]` to `100.0f` (`0x42C80000`) zapisane little-endian — kolejność bajtów hosta, tak jak w widokach z [dart:typed_data](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md).

> **Pułapka:** widok z `asTypedList` nie przedłuża życia pamięci. Po `calloc.free(dane)` lista `widok` nadal „działa”, ale czyta zwolnioną pamięć. Jak związać czas życia widoku z pamięcią natywną — moduł [1.2](02-pamiec-i-wlasnosc.md).

---

## 6. Struktury: przez wartość i przez wskaźnik

Klasa dziedzicząca po `Struct` nie przechowuje pól sama — jest **widokiem** na bajty o układzie zgodnym z C. Te bajty mogą leżeć w pamięci natywnej (`Pointer<GrPunkt>.ref`) albo na stercie Darta (struktura zwrócona przez wartość lub utworzona przez `Struct.create`).

```dart
// plik: bin/struktury.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

void main() {
  DynamicLibrary.open('./libgrafika.dylib');

  // 1. Struktura przez wartość: tworzymy ją w pamięci natywnej, a `.ref`
  //    daje widok Darta na te bajty.
  final a = calloc<GrPunkt>()..ref.x = 1..ref.y = 5;
  final b = calloc<GrPunkt>()..ref.x = 4..ref.y = 2;
  final GrProstokat r = grOtoczka(a.ref, b.ref); // zwrot przez wartość
  print('otoczka: $r, pole: ${grPole(r)}, pusty: ${grCzyPusty(r)}');

  // 2. Struktura przez wskaźnik: C modyfikuje pamięć, którą widzimy.
  final p = calloc<GrProstokat>();
  p.ref.min.x = 0;
  p.ref.min.y = 0;
  p.ref.max.x = 2;
  p.ref.max.y = 3;
  grPrzesun(p, 10, 20);
  print('po przesunięciu: ${p.ref}');

  // 3. Struktura zwrócona przez wartość żyje na stercie Darta — to kopia.
  r.min.x = -100;
  print('zmieniona kopia: $r, oryginały: ${a.ref} ${b.ref}');

  // 4. Struktury bez natywnego wskaźnika: Struct.create (Dart 3.4+).
  final c = Struct.create<GrPunkt>()..x = 7..y = 7;
  print('pole otoczki (7,7)-(1,5): ${grPole(grOtoczka(c, a.ref))}');

  calloc
    ..free(a)
    ..free(b)
    ..free(p);
}
// Oczekiwane wyjście:
// otoczka: [(1.0, 2.0)..(4.0, 5.0)], pole: 9.0, pusty: false
// po przesunięciu: [(10.0, 20.0)..(12.0, 23.0)]
// zmieniona kopia: [(-100.0, 2.0)..(4.0, 5.0)], oryginały: (1.0, 5.0) (4.0, 2.0)
// pole otoczki (7,7)-(1,5): 12.0
```

Reguły, które z tego wynikają:

1. **Przez wartość** (`GrProstokat` w sygnaturze) — FFI kopiuje bajty do rejestrów/stosu według ABI (na arm64 mała struktura z samych `float` trafia do rejestrów zmiennoprzecinkowych). Zmiany w C nie wracają do Darta.
2. **Przez wskaźnik** (`Pointer<GrProstokat>`) — C pracuje na tej samej pamięci. Pamięć musi być natywna: `Struct.create` tworzy strukturę na stercie Darta, której adresu nie da się przekazać (wyjątek dla wywołań leaf — moduł [1.2](02-pamiec-i-wlasnosc.md)).
3. `Struct.create<T>()` jest najtańszym sposobem przygotowania małego argumentu przez wartość: nic nie trzeba zwalniać.

> **W aplikacji graficznej:** API typu „przekaż `gr_prostokat` przez wartość” jest wygodne dla pojedynczych wywołań (test trafienia, przycinanie). Dla tysięcy obiektów na klatkę zawsze projektuj funkcje przyjmujące **tablicę** struktur (`const gr_prostokat *tab, size_t n`) — koszt przejścia granicy FFI płacisz raz, nie tysiąc razy (pomiary w module [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)).

---

## 7. Tablice w strukturach i unie

Pole tablicowe stałej długości deklaruje się adnotacją `@Array(n)` (dla wielowymiarowych `@Array(n, m)`) i typem `Array<T>`. `Pointer<Struct>` obsługuje indeksowanie, więc tablica struktur wygląda prawie jak w C.

```dart
// plik: bin/tablice.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

void main() {
  DynamicLibrary.open('./libgrafika.dylib');

  const n = 2;
  final w = calloc<GrWierzcholek>(n); // tablica struktur, wyzerowana
  for (var i = 0; i < n; i++) {
    final v = w[i]; // widok na i-ty element (Dart 3.x: operator [] na Pointer<Struct>)
    v.poz[0] = i.toDouble();
    v.poz[1] = 0.1;
    v.kolor[0] = 250;
    v.kolor[1] = 100;
    v.kolor[3] = 255;
  }
  grRozjasnij(w, n, 10);
  for (var i = 0; i < n; i++) {
    final v = w[i];
    print('poz=${v.poz.elements} kolor=${v.kolor.elements}');
  }
  print('Array to nie List: ${w[0].kolor.runtimeType}');

  // Unia: oba pola dzielą te same 4 bajty.
  final u = Union.create<GrWartosc>();
  u.f = 1.0;
  print('bity 1.0f: 0x${u.i.toRadixString(16)}');
  print('jako float (GR_FLOAT): ${grJakoFloat(u, 1)}');
  u.i = 42;
  print('jako float (GR_INT):   ${grJakoFloat(u, 0)}');
  calloc.free(w);
}
// Oczekiwane wyjście:
// poz=[0.0, 0.10000000149011612, 0.0] kolor=[255, 110, 10, 255]
// poz=[1.0, 0.10000000149011612, 0.0] kolor=[255, 110, 10, 255]
// Array to nie List: Array<Uint8>
// bity 1.0f: 0x3f800000
// jako float (GR_FLOAT): 1.0
// jako float (GR_INT):   42.0
```

- `Array<T>` ma tylko `[]`, `[]=` i (od Dart 3.8) getter `elements` — widok typu `List`, przez który zapis także trafia do pamięci struktury.
- Unię tworzy się przez `Union.create`. Pomyłka daje czytelny błąd kompilacji:

```dart
// plik: bin/zla_unia.dart
import 'dart:ffi';

import 'package:grafika_ffi/grafika.dart';

void main() {
  final u = Struct.create<GrWartosc>(); // ❌ BŁĄD KOMPILACJI
  print(u.i);
}
// dart analyze:
// error - zla_unia.dart:7:27 - 'GrWartosc' doesn't conform to the bound 'Struct' of the type parameter 'T'. Try using a type that is or is a subclass of 'Struct'. - type_argument_not_matching_bounds
// dart run:
// bin/zla_unia.dart:7:20: Error: Type argument 'GrWartosc' doesn't conform to the bound 'Struct' of the type variable 'T' on 'Struct.create'.
```

- Rodzaj aktywnego pola unii (tu `gr_rodzaj`) przekazuj osobno — C go nie przechowuje, Dart tym bardziej.

---

## 8. Napisy UTF-8

`package:ffi` daje typ `Utf8` (bajt w napisie zakończonym zerem) i dwie konwersje:

- `String.toNativeUtf8()` — **alokuje** (domyślnie `malloc`) kopię w UTF-8 zakończoną `\0`; zwalniasz ty.
- `Pointer<Utf8>.toDartString()` — kopiuje bajty do nowego `String`; wskaźnik zostaje tam, gdzie był.

```dart
// plik: bin/napisy.dart
import 'dart:convert';
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

void main() {
  DynamicLibrary.open('./libgrafika.dylib');

  // C -> Dart: wskaźnik na statyczny napis w bibliotece. NIE zwalniamy go.
  final nazwa = grNazwa().toDartString();
  print('$nazwa (${nazwa.length} jednostek UTF-16)');

  // Dart -> C: toNativeUtf8 alokuje (malloc) kopię zakończoną zerem.
  const tekst = 'zażółć';
  final p = tekst.toNativeUtf8();
  print('strlen w C: ${grDlugoscUtf8(p)}, '
      'utf8.encode: ${utf8.encode(tekst).length}, '
      'String.length: ${tekst.length}, '
      'Utf8.length: ${p.length}');
  malloc.free(p);

  // Bufor z osadzonym zerem: C widzi tylko do pierwszego \0.
  final z0 = 'ab\u0000cd'.toNativeUtf8();
  print('z \\0 w środku: strlen=${grDlugoscUtf8(z0)}, '
      'toDartString=${z0.toDartString().length} znaki');
  malloc.free(z0);
}
// Oczekiwane wyjście:
// grafika 1.0 — żółć (18 jednostek UTF-16)
// strlen w C: 10, utf8.encode: 10, String.length: 6, Utf8.length: 10
// z \0 w środku: strlen=2, toDartString=2 znaki
```

Długość w C to **bajty UTF-8**, w Darcie — jednostki UTF-16 ([napisy i Unicode](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/01-basics/04-strings.md)). Przekazując długość bufora do C, licz bajty (`Utf8.length` albo `utf8.encode`), nie `String.length`.

> **Pułapka:** to, czy napis zwrócony z C trzeba zwolnić, wynika **wyłącznie z dokumentacji API C**. `gr_nazwa` zwraca stałą z segmentu danych biblioteki — wywołanie `free` na nim to crash. Funkcja typu `char *gr_opis(...)` zwracająca `malloc` wymaga zwolnienia przez funkcję **z tej samej biblioteki** (`gr_zwolnij_napis`). Konwencje własności omawia moduł [1.2](02-pamiec-i-wlasnosc.md).

Napisy binarne (z `\0` w środku, np. nazwy z pliku zasobów) przekazuj jako `Pointer<Uint8>` + długość, nie jako `Utf8`.

---

## 9. Wyrównanie, `@Packed` i `sizeOf` — sprawdź, nie zgaduj

Kompilator C wstawia dopełnienie (*padding*) tak, by każde pole leżało pod adresem podzielnym przez jego wyrównanie, a rozmiar struktury był wielokrotnością największego wyrównania. `dart:ffi` stosuje te same reguły ABI danej platformy. Najpewniejszy test to mały program w C, który wypisze faktyczny układ:

```c
// plik: src/uklad.c
#include <stddef.h>
#include <stdio.h>
#include "grafika.h"

typedef struct __attribute__((packed)) {
  uint8_t flagi;
  double waga;
  uint16_t id;
} gr_naglowek_packed;

int main(void) {
  printf("gr_punkt:       sizeof=%zu\n", sizeof(gr_punkt));
  printf("gr_prostokat:   sizeof=%zu\n", sizeof(gr_prostokat));
  printf("gr_wierzcholek: sizeof=%zu kolor@%zu\n", sizeof(gr_wierzcholek),
         offsetof(gr_wierzcholek, kolor));
  printf("gr_wartosc:     sizeof=%zu\n", sizeof(gr_wartosc));
  printf("gr_naglowek:    sizeof=%zu waga@%zu id@%zu\n", sizeof(gr_naglowek),
         offsetof(gr_naglowek, waga), offsetof(gr_naglowek, id));
  printf("packed:         sizeof=%zu waga@%zu id@%zu\n",
         sizeof(gr_naglowek_packed), offsetof(gr_naglowek_packed, waga),
         offsetof(gr_naglowek_packed, id));
  printf("long=%zu size_t=%zu wchar_t=%zu bool=%zu\n", sizeof(long),
         sizeof(size_t), sizeof(wchar_t), sizeof(bool));
  return 0;
}
```

```console
$ clang -Wall -o uklad src/uklad.c && ./uklad
gr_punkt:       sizeof=8
gr_prostokat:   sizeof=16
gr_wierzcholek: sizeof=16 kolor@12
gr_wartosc:     sizeof=4
gr_naglowek:    sizeof=24 waga@8 id@16
packed:         sizeof=11 waga@1 id@9
long=8 size_t=8 wchar_t=4 bool=1
```

Ta sama informacja po stronie Darta. `dart:ffi` nie ma `offsetof`, więc offset pola ustalamy, zapisując znacznik i szukając go w bajtach struktury:

```dart
// plik: bin/uklad.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

/// Pozycja pierwszego bajtu 0xAB w [rozmiar] bajtach pod [p].
int znajdzZnacznik(Pointer<NativeType> p, int rozmiar) =>
    p.cast<Uint8>().asTypedList(rozmiar).indexOf(0xAB);

void main() {
  print('Abi.current(): ${Abi.current()}');
  print('GrPunkt=${sizeOf<GrPunkt>()} GrProstokat=${sizeOf<GrProstokat>()} '
      'GrWierzcholek=${sizeOf<GrWierzcholek>()} GrWartosc=${sizeOf<GrWartosc>()}');
  print('GrNaglowek=${sizeOf<GrNaglowek>()} '
      'GrNaglowekPacked=${sizeOf<GrNaglowekPacked>()}');
  print('Long=${sizeOf<Long>()} Size=${sizeOf<Size>()} WChar=${sizeOf<WChar>()} '
      'IntPtr=${sizeOf<IntPtr>()} Bool=${sizeOf<Bool>()} '
      'Pointer=${sizeOf<Pointer>()}');

  final n = calloc<GrNaglowek>()..ref.id = 0xAB;
  final np = calloc<GrNaglowekPacked>()..ref.id = 0xAB;
  print('id@${znajdzZnacznik(n, sizeOf<GrNaglowek>())} '
      'packed id@${znajdzZnacznik(np, sizeOf<GrNaglowekPacked>())}');
  calloc
    ..free(n)
    ..free(np);
}
// Oczekiwane wyjście:
// Abi.current(): macos_arm64
// GrPunkt=8 GrProstokat=16 GrWierzcholek=16 GrWartosc=4
// GrNaglowek=24 GrNaglowekPacked=11
// Long=8 Size=8 WChar=4 IntPtr=8 Bool=1 Pointer=8
// id@16 packed id@9
```

Liczby zgadzają się z C co do bajta. `gr_naglowek` ma 24 bajty zamiast 11 „użytecznych”: 7 bajtów dopełnienia po `flagi` (bo `double` wymaga wyrównania 8) i 6 na końcu (rozmiar musi być wielokrotnością 8). Kolejność pól od największego do najmniejszego zmniejszyłaby go do 16.

> **Pułapka:** `sizeOf<T>()` i `.ref` wymagają **konkretnego** typu w czasie kompilacji. Próba napisania funkcji generycznej `int f<T extends Struct>(Pointer<T> p) => sizeOf<T>();` kończy się błędem analizatora `The type arguments to 'sizeOf' must be known at compile time, so they can't be type parameters.` (`non_constant_type_argument`), a kompilatora — `Error: Expected type 'T' to be a valid and instantiated subtype of 'NativeType'.` Dlatego `znajdzZnacznik` przyjmuje rozmiar jako parametr.

`@Packed(1)` stosuj **tylko** wtedy, gdy struktura w C też jest spakowana (`__attribute__((packed))`, `#pragma pack`). Typowe przypadki: nagłówki formatów plików (BMP, TGA) i protokołów. Dostęp do niewyrównanych pól jest na arm64 dozwolony, ale wolniejszy; na niektórych innych architekturach — niedozwolony.

> **W aplikacji graficznej:** układ wierzchołka (`gr_wierzcholek`: 12 B pozycji + 4 B koloru = 16 B, bez dopełnienia) to dokładnie to, co podasz potem jako *stride* w opisie bufora wierzchołków GPU. Gdy Dart przygotowuje bufor, a natywny renderer go konsumuje, porównanie `sizeOf` z `sizeof` warto mieć w teście jednostkowym — zmiana pola po jednej stronie zostanie wyłapana od razu.

### ABI w szerszym sensie

`Abi.current()` zwraca parę system/architektura, dla której skompilowano bieżący program (`macos_arm64`, `linux_arm64`, `linux_x64`, `android_arm64`…). Od ABI zależą: szerokość typów z sekcji 4, układ struktur, sposób przekazywania struktur przez wartość (rejestry vs pamięć) i konwencja wywołań. `dart:ffi` obsługuje to wszystko sam — pod warunkiem, że deklaracje Darta wiernie odwzorowują nagłówek. Dlatego dla bibliotek z więcej niż kilkoma funkcjami opłaca się generator (`ffigen`, moduł [1.5](05-ffigen.md)), który czyta nagłówek tym samym parserem co clang.

Te same programy `uklad.c` i `bin/uklad.dart` uruchomione na Linuksie dają identyczny układ struktur. Gdzie Linux się różni, pokazuje następna sekcja.

---

## 10. macOS i Linux: różnice w jednym miejscu

Backend ma działać na macOS i na Linuksie (arm64 i x86_64). Większość tego, co pokazuje ten moduł, jest na obu systemach taka sama: typy o stałej szerokości, `long` i `size_t` (8 B), układ struktur, napisy. Różnice są jednak takie, że niezgodność wychodzi dopiero w czasie działania. Poniższa tabela zbiera je w jednym miejscu, a pozostałe moduły do niej odsyłają.

Kolumnę „Linux” sprawdzono w kontenerze Podman Linux arm64 (Debian 12, glibc 2.36, jądro 7.2). Wiersze z dopiskiem „x86_64” sprawdzono też w kontenerze `linux/amd64`, uruchomionym na Macu przez emulację. Jak zbudować bibliotekę i program dla Linuksa na Macu, opisuje moduł [1.7](07-kompilacja-na-linuksa.md).

| Temat | macOS (arm64) | Linux | Gdzie więcej |
|-------|---------------|-------|--------------|
| plik biblioteki | `libx.dylib` (Mach-O), `clang -shared` | `libx.so` (ELF), `-shared -fPIC` | niżej, [1.7](07-kompilacja-na-linuksa.md) |
| symbole w bibliotece | `nm -gU`: `_gr_dodaj` (z podkreślnikiem) | `nm -D --defined-only`: `gr_dodaj` | w Darcie zawsze bez `_` |
| `DynamicLibrary.open('libx...')` (sama nazwa) | `DYLD_LIBRARY_PATH`, `LC_RPATH` programu, bieżący katalog | `LD_LIBRARY_PATH`, `RPATH`/`RUNPATH` programu, `ld.so.cache`, katalogi systemowe; **bez** bieżącego katalogu | niżej |
| `DynamicLibrary.open('./libx...')` | bieżący katalog, a potem też `LC_RPATH` programu | tylko bieżący katalog | niżej |
| rpath programu z `dart compile exe` | `LC_RPATH @loader_path/.` (oraz dwa inne) | `RPATH $ORIGIN/` | biblioteka obok pliku wykonywalnego znajduje się po samej nazwie |
| biblioteka z haka w `bundle/lib` | nazwa instalacyjna `@rpath/lib/libx.dylib` | `RUNPATH $ORIGIN` w `.so` | [1.6](06-haki-budowania.md), [1.7](07-kompilacja-na-linuksa.md) |
| `@Native` bez haka po `DynamicLibrary.open` | działa: symbole są widoczne globalnie | **nie działa**: `undefined symbol`, biblioteka jest otwarta lokalnie | niżej |
| `RTLD_GLOBAL` w `<dlfcn.h>` | `0x8` | `0x100` | niżej |
| `char` (`Char`) | ze znakiem | arm64: **bez znaku**; x86_64: ze znakiem | `Char`, nie `Int8` |
| `wchar_t` (`WChar`) | 4 B, ze znakiem | arm64: 4 B **bez znaku**; x86_64: 4 B ze znakiem | |
| `long`, `size_t`, wskaźnik, układ struktur | 8 B, 8 B, 8 B; sekcja 9 | to samo (arm64 i x86_64) | sekcja 9 |
| argumenty wariadyczne | arm64: na stosie | w rejestrach | brak `VarArgs` psuje wynik na macOS, na Linuksie błąd się ukrywa: [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) |
| `O_CREAT`, `O_EXCL` | `0x200`, `0x800` | `0x40`, `0x80` | [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) |
| `errno` przez FFI | `__error()` | `__errno_location()` | [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) |
| pamięć współdzielona POSIX | brak widocznego systemu plików; nazwa ≤ 31 znaków; `ftruncate` tylko raz | pliki w `/dev/shm` (w kontenerze domyślnie 64 MB); nazwa ≤ 255 znaków bez ukośnika; `ftruncate` wielokrotnie | [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) |
| `shm_open` a `-lrt` | w `libSystem` | w libc od glibc 2.34; `-lrt` niepotrzebne. Program AOT z Darta 3.14 i tak wymaga glibc ≥ 2.34 | [1.7](07-kompilacja-na-linuksa.md) |
| rozmiar strony | 16 KiB | 4 KiB w kontenerze; na arm64 zależy od konfiguracji jądra | `sysconf(_SC_PAGESIZE)`, [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) |
| `SO_SNDBUF`/`SO_RCVBUF` | `0x1001`/`0x1002`; gniazdo Unix domyślnie 8 KiB | `7`/`8`; domyślnie 208 KiB, jądro podwaja ustawioną wartość | [2.1](../02-osobny-proces/01-backend-jako-proces.md) |
| `sun_path` (ścieżka gniazda Unix) | 104 B | 108 B | [2.1](../02-osobny-proces/01-backend-jako-proces.md) |
| debugger, profiler, ASan | `lldb`, Instruments/`sample`, `DYLD_INSERT_LIBRARIES` | `gdb`, `perf`, `LD_PRELOAD` | [1.2](02-pamiec-i-wlasnosc.md), [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) |

Program, który sprawdza wiersze dotyczące typów i ładowania biblioteki, wybiera nazwę pliku zależnie od systemu:

```dart
// plik: bin/platforma.dart
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

final nazwa = Platform.isMacOS ? 'libgrafika.dylib' : 'libgrafika.so';

void main() {
  print('Abi.current(): ${Abi.current()}');
  print(
    'Long=${sizeOf<Long>()} WChar=${sizeOf<WChar>()} Size=${sizeOf<Size>()}',
  );
  final c = calloc<Char>()..value = 200;
  final w = calloc<WChar>()..value = -1;
  print('Char ← 200: ${c.value}, WChar ← -1: ${w.value}');
  calloc
    ..free(c)
    ..free(w);
  for (final s in [nazwa, './$nazwa']) {
    try {
      DynamicLibrary.open(s);
      print('open("$s"): OK');
    } on ArgumentError catch (e) {
      print('open("$s"): ${e.message}');
    }
  }
  try {
    print('@Native po open: gr_rozmiar_long() = ${grRozmiarLong()}');
  } on ArgumentError catch (e) {
    print('@Native po open: ${e.message}');
  }
}
```

Na macOS:

```console
$ dart run bin/platforma.dart
Abi.current(): macos_arm64
Long=8 WChar=4 Size=8
Char ← 200: -56, WChar ← -1: -1
open("libgrafika.dylib"): OK
open("./libgrafika.dylib"): OK
@Native po open: gr_rozmiar_long() = 8
```

Dla Linuksa biblioteka i program powstają na Macu. Bibliotekę kompiluje `zig cc`, a program `dart compile exe` z opcją `--target-os linux` (moduł [1.7](07-kompilacja-na-linuksa.md)). Oba pliki trafiają do katalogu `linux/`, który kontener widzi jako `/w`:

```console
$ nix-shell -p zig --run 'zig cc -target aarch64-linux-gnu -shared -fPIC -O2 -Wall -o linux/libgrafika.so src/grafika.c
    zig cc -target aarch64-linux-gnu -Wall -o linux/uklad src/uklad.c'
$ dart compile exe --target-os linux --target-arch arm64 -o linux/platforma bin/platforma.dart
Generated: /sciezka/grafika_ffi/linux/platforma
$ podman run --rm --platform linux/arm64 -v "$PWD/linux":/w:Z -w /w docker.io/library/debian:bookworm ./uklad
gr_punkt:       sizeof=8
gr_prostokat:   sizeof=16
gr_wierzcholek: sizeof=16 kolor@12
gr_wartosc:     sizeof=4
gr_naglowek:    sizeof=24 waga@8 id@16
packed:         sizeof=11 waga@1 id@9
long=8 size_t=8 wchar_t=4 bool=1
$ podman run --rm --platform linux/arm64 -v "$PWD/linux":/w:Z -w /w docker.io/library/debian:bookworm ./platforma
Abi.current(): linux_arm64
Long=8 WChar=4 Size=8
Char ← 200: 200, WChar ← -1: 4294967295
open("libgrafika.so"): OK
open("./libgrafika.so"): OK
@Native po open: Couldn't resolve native function 'gr_rozmiar_long' in 'package:grafika_ffi/grafika.dart' : No asset with id 'package:grafika_ffi/grafika.dart' found. No available native assets. Attempted to fallback to process lookup. ./platforma: undefined symbol: gr_rozmiar_long.
```

Ten sam program dla x86_64 (`--target-arch x64`, biblioteka z `zig cc -target x86_64-linux-gnu`, kontener z `--platform linux/amd64`):

```console
$ podman run --rm --platform linux/amd64 -v "$PWD/linux64":/w:Z -w /w docker.io/library/debian:bookworm ./platforma
Abi.current(): linux_x64
Long=8 WChar=4 Size=8
Char ← 200: -56, WChar ← -1: -1
open("libgrafika.so"): OK
open("./libgrafika.so"): OK
@Native po open: Couldn't resolve native function 'gr_rozmiar_long' in 'package:grafika_ffi/grafika.dart' : No asset with id 'package:grafika_ffi/grafika.dart' found. No available native assets. Attempted to fallback to process lookup. ./platforma: undefined symbol: gr_rozmiar_long.
```

Trzy obserwacje:

- **`Char` naprawdę zależy od platformy.** Ta sama wartość 200 zapisana do `Char` wraca jako −56 na macOS i Linuksie x86_64, a jako 200 na Linuksie arm64. Tak samo `WChar`. Jeśli nagłówek C używa `char` do przenoszenia **liczb** (np. przesunięcia −128…127), wiązanie `Char` zachowa się tak jak kompilator C na danej platformie. Wiązanie `Int8` zachowa się inaczej niż C na Linuksie arm64. Do liczb w C lepiej używać `int8_t`/`uint8_t`.
- **Fallback `@Native` na Linuksie nie widzi bibliotek z `DynamicLibrary.open`.** Na macOS `dlopen` domyślnie udostępnia symbole globalnie, a na Linuksie lokalnie (`RTLD_LOCAL`). Wyszukiwanie w procesie (`dlsym(RTLD_DEFAULT, ...)`) ich więc nie znajduje. Sztuczka z sekcji 3 („załaduj bibliotekę, a `@Native` znajdzie symbole”) działa tylko na macOS. Na Linuksie zostają trzy wyjścia: hak budowania (moduł [1.6](06-haki-budowania.md), zalecane), `lookupFunction` na zwróconym obiekcie `DynamicLibrary` albo załadowanie biblioteki z `RTLD_GLOBAL`. To ostatnie zrobisz przez `LD_PRELOAD=./libx.so` przy starcie albo przez własne wywołanie `dlopen` (niżej).
- **Ścieżki wyszukiwania się różnią.** Oba `open` zadziałały w kontenerze, bo program leży w tym samym katalogu co biblioteka, a program AOT ma `RPATH $ORIGIN/`. Po przeniesieniu programu sama nazwa przestaje wystarczać, bo Linux nie szuka w bieżącym katalogu. Pomaga `LD_LIBRARY_PATH`:

```console
$ podman run --rm --platform linux/arm64 -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c '
    readelf -d platforma | grep PATH; nm -D --defined-only libgrafika.so | head -3
    mkdir /tmp/inny && cp platforma /tmp/inny/ && cd /tmp/inny
    ./platforma | grep "open(\"libgrafika"
    LD_LIBRARY_PATH=/w ./platforma | grep "open(\"libgrafika"'
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN/]
0000000000010728 T gr_czy_pusty
0000000000010810 T gr_dlugosc_utf8
000000000001067c T gr_dodaj
open("libgrafika.so"): Failed to load dynamic library 'libgrafika.so': libgrafika.so: cannot open shared object file: No such file or directory
open("libgrafika.so"): OK
```

(`localhost/ffi-linux` to Debian 12 z `gcc`, `gdb`, `binutils` i `perf`, zbudowany z czteroliniowego `Containerfile` z modułu [1.7](07-kompilacja-na-linuksa.md).) Na macOS dyld przy samej nazwie, a nawet przy `./`, próbuje też ścieżek `LC_RPATH` programu i bieżącego katalogu. Widać to w pełnej liście „tried:” w komunikacie błędu dyld. Program, który na Macu „po prostu działa” z dowolnego katalogu, na Linuksie może więc nie znaleźć biblioteki.

Jeśli bez haka potrzebujesz `@Native` z biblioteką ładowaną w czasie działania, otwórz ją z `RTLD_GLOBAL`. Wartość tej stałej też zależy od systemu:

```dart
// plik: bin/globalnie.dart
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart';

typedef DlopenC = Pointer<Void> Function(Pointer<Utf8>, Int);
typedef DlopenDart = Pointer<Void> Function(Pointer<Utf8>, int);

void main() {
  final nazwa = Platform.isMacOS ? './libgrafika.dylib' : './libgrafika.so';
  final dlopen = DynamicLibrary.process()
      .lookupFunction<DlopenC, DlopenDart>('dlopen');
  const rtldNow = 0x2; // tak samo na macOS i Linuksie
  final rtldGlobal = Platform.isMacOS ? 0x8 : 0x100; // <dlfcn.h>: różne!
  final s = nazwa.toNativeUtf8();
  final uchwyt = dlopen(s, rtldNow | rtldGlobal);
  malloc.free(s);
  print('dlopen(RTLD_GLOBAL): ${uchwyt == nullptr ? 'błąd' : 'OK'}');
  print('grDodaj przez fallback @Native: ${grDodaj(2, 3)}');
}
// Oczekiwane wyjście:
// dlopen(RTLD_GLOBAL): OK
// grDodaj przez fallback @Native: 5
```

```console
$ dart compile exe --target-os linux --target-arch arm64 -o linux/globalnie bin/globalnie.dart
Generated: /sciezka/grafika_ffi/linux/globalnie
$ podman run --rm --platform linux/arm64 -v "$PWD/linux":/w:Z -w /w docker.io/library/debian:bookworm ./globalnie
dlopen(RTLD_GLOBAL): OK
grDodaj przez fallback @Native: 5
```

Na obu systemach wynik jest ten sam. To jednak obejście do eksperymentów. W pakiecie użyj haka: wtedy `@Native` szuka symboli w konkretnym zasobie, a nie w globalnej przestrzeni procesu, i problem znika na obu systemach.

> **Pułapka:** program, który działa na Macu, nie jest jeszcze przetestowany dla Linuksa. Znak `char`, wariadyczne `shm_open` bez `VarArgs` i fallback `@Native` po `DynamicLibrary.open` to trzy błędy, które na jednym systemie nie dają żadnego objawu, a na drugim psują wynik albo kończą program wyjątkiem. Uruchamiaj testy na obu systemach. Na Macu wystarczy do tego kontener (moduł [1.7](07-kompilacja-na-linuksa.md)).

## Ściągawka

| Konstrukcja C | W Dart (`dart:ffi`) | Na co uważać |
|---------------|---------------------|--------------|
| `void *dlopen(...)` | `DynamicLibrary.open(sciezka)` | ścieżka względna liczy się od **bieżącego katalogu**, nie od skryptu |
| deklaracja funkcji | `lookupFunction<C, Dart>('sym')` albo `@Native<C>()` + `external` | typy C muszą się zgadzać z nagłówkiem — nikt tego nie sprawdzi |
| `int32_t`, `uint8_t`, `float`, `double` | `Int32`, `Uint8`, `Float`, `Double` | po stronie Darta to `int`/`double` — `Float` traci precyzję |
| `int`, `long`, `size_t`, `wchar_t`, `char` | `Int`, `Long`, `Size`, `WChar`, `Char` (`AbiSpecificInteger`) | `char` jest na Linuksie arm64 **bez znaku**, na macOS ze znakiem (sekcja 10) |
| `bool` | `Bool` | po stronie Darta `bool` |
| `T *` | `Pointer<T>` | arytmetyka uwzględnia rozmiar `T`, jak w C |
| `struct` | `final class X extends Struct` | przez wartość = kopia; przez wskaźnik = widok na pamięć |
| `float poz[3]` w strukturze | `@Array(3) external Array<Float> poz;` | `Array` to nie `List`; `.elements` daje widok-listę |
| `union` | `final class X extends Union` | `Union.create`, nie `Struct.create` |
| `char *` (UTF-8) | `Pointer<Utf8>` + `toNativeUtf8()`/`toDartString()` | `toNativeUtf8` alokuje — trzeba zwolnić |
| `__attribute__((packed))` | `@Packed(1)` | tylko gdy C też jest spakowane |
| `sizeof`, `offsetof` | `sizeOf<T>()`; offsetu brak w API | porównuj z programem w C, nie z intuicją |

---

## Podsumowanie

1. Bibliotekę C budujesz `clang -shared`, eksportowane symbole sprawdzasz `nm -gU` (na macOS z podkreślnikiem, w Darcie bez).
2. `DynamicLibrary.open` + `lookupFunction` daje pełną kontrolę nad tym, *którą* bibliotekę ładujesz; ścieżka względna liczy się od bieżącego katalogu.
3. `@Native` to zalecany styl: typ Darta jest sprawdzany względem typu natywnego, symbol rozwiązywany przy pierwszym wywołaniu po identyfikatorze zasobu (domyślnie URI biblioteki). Bez haka budowania działa tylko fallback `dlsym(RTLD_DEFAULT)`.
4. Nikt nie sprawdza zgodności z nagłówkiem C: `Uint32` zamiast `Int32` daje 4294967293 zamiast −3, `Double` zamiast `Float` — śmieci.
5. Typy `Int`, `Long`, `Size`, `WChar` zależą od ABI; nie zastępuj ich typami o stałej szerokości. Własne typy zależne od platformy definiujesz przez `@AbiSpecificIntegerMapping`.
6. Struktura przez wartość to kopia; przez wskaźnik — współdzielona pamięć natywna. `Struct.create`/`Union.create` tworzą struktury na stercie Darta.
7. `@Array(n)` + `Array<T>` odwzorowuje tablice w strukturach; `.elements` daje widok-listę.
8. `toNativeUtf8` alokuje i trzeba zwolnić; długości w C to bajty UTF-8. Własność napisów zwracanych z C wynika z dokumentacji API.
9. Układ struktur sprawdzaj programem w C (`sizeof`/`offsetof`) i porównuj z `sizeOf` w Darcie; `@Packed` tylko dla struktur spakowanych w C.
10. macOS i Linux różnią się w szczegółach, które nie dają błędu kompilacji: `char` bez znaku na Linuksie arm64, stałe systemowe, ścieżki wyszukiwania bibliotek, a przede wszystkim fallback `@Native`, który na Linuksie nie widzi bibliotek otwartych przez `DynamicLibrary.open`. Tabela w sekcji 10 zbiera te różnice.

---

## Ćwiczenia

### Ćwiczenie 1: Ile bajtów? (Przewidź wynik)

Co wypisze program (macOS arm64)?

```dart
// plik: bin/cw1.dart
import 'dart:ffi';

final class A extends Struct {
  @Uint8()
  external int a;
  @Uint32()
  external int b;
  @Uint8()
  external int c;
}

final class B extends Struct {
  @Uint32()
  external int b;
  @Uint8()
  external int a;
  @Uint8()
  external int c;
}

final class C extends Union {
  @Array(3)
  external Array<Uint8> rgb;
  @Uint16()
  external int x;
}

@Packed(1)
final class D extends Struct {
  @Uint8()
  external int a;
  @Uint32()
  external int b;
  @Uint8()
  external int c;
}

void main() {
  print('${sizeOf<A>()} ${sizeOf<B>()} ${sizeOf<C>()} ${sizeOf<D>()}');
}
```

<details><summary>Odpowiedź</summary>

```
12 8 4 6
```

- `A`: `a` (1) + 3 B dopełnienia + `b` (4) + `c` (1) + 3 B dopełnienia na końcu = 12.
- `B`: te same pola posortowane malejąco: 4 + 1 + 1 = 6, zaokrąglone do wielokrotności wyrównania 4 → 8.
- `C`: unia ma rozmiar największego pola (3 B), zaokrąglony do największego wyrównania (2, z `Uint16`) → 4.
- `D`: spakowana, bez dopełnienia: 1 + 4 + 1 = 6.

</details>

### Ćwiczenie 2: Średnia jest dwa razy za mała (Znajdź błąd)

```dart
// plik: bin/cw2.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

// C: double gr_srednia(const float *dane, size_t n);
@Native<Double Function(Pointer<Double>, Size)>(symbol: 'gr_srednia')
external double grSrednia(Pointer<Double> dane, int n);

void main() {
  DynamicLibrary.open('./libgrafika.dylib');
  final dane = calloc<Double>(4);
  for (var i = 0; i < 4; i++) {
    dane[i] = 2.0;
  }
  print(grSrednia(dane, 4)); // oczekiwano 2.0
  calloc.free(dane);
}
// Oczekiwane wyjście:
// 1.0
```

Dlaczego `1.0`, a nie `2.0`, i dlaczego ani analizator, ani program tego nie zgłosiły?

<details><summary>Odpowiedź</summary>

C oczekuje tablicy `float` (4 B na element), a Dart podaje tablicę `double` (8 B). `2.0` jako `double` to bity `0x4000000000000000`; czytane jako dwa `float` little-endian dają `0.0` i `2.0`. C czyta więc pierwsze 16 bajtów jako `[0.0, 2.0, 0.0, 2.0]` i liczy średnią `1.0`. Dart nie zna nagłówka C — sprawdza tylko, czy `double Function(Pointer<Double>, int)` pasuje do `Double Function(Pointer<Double>, Size)`, a to się zgadza.

Poprawka: typ wskaźnika musi odpowiadać nagłówkowi.

```dart
// plik: bin/cw2_poprawione.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

@Native<Double Function(Pointer<Float>, Size)>(symbol: 'gr_srednia')
external double grSrednia(Pointer<Float> dane, int n);

void main() {
  DynamicLibrary.open('./libgrafika.dylib');
  final dane = calloc<Float>(4);
  for (var i = 0; i < 4; i++) {
    dane[i] = 2.0;
  }
  print(grSrednia(dane, 4));
  calloc.free(dane);
}
// Oczekiwane wyjście:
// 2.0
```

Na dłuższą metę takie błędy eliminuje generowanie wiązań z nagłówka ([1.5](05-ffigen.md)).

</details>

### Ćwiczenie 3: Mniej ceremonii (Przepisz idiomatycznie)

Kod działa, ale ma zbędne typedefy, ścieżkę ładowania wymieszaną z logiką i wyciek dwóch alokacji:

```dart
// plik: bin/cw3_przed.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart' show GrPunkt, GrProstokat;

typedef OtoczkaC = GrProstokat Function(GrPunkt, GrPunkt);
typedef OtoczkaDart = GrProstokat Function(GrPunkt, GrPunkt);
typedef PoleC = Float Function(GrProstokat);
typedef PoleDart = double Function(GrProstokat);

void main() {
  final lib = DynamicLibrary.open('./libgrafika.dylib');
  final otoczka = lib.lookupFunction<OtoczkaC, OtoczkaDart>('gr_otoczka');
  final pole = lib.lookupFunction<PoleC, PoleDart>('gr_pole');

  final a = calloc<GrPunkt>();
  a.ref.x = 0;
  a.ref.y = 0;
  final b = calloc<GrPunkt>();
  b.ref.x = 3;
  b.ref.y = 2;
  print(pole(otoczka(a.ref, b.ref)));
}
// Oczekiwane wyjście:
// 6.0
```

Przepisz na `@Native` i struktury tworzone bez pamięci natywnej.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3_po.dart
import 'dart:ffi';

import 'package:grafika_ffi/grafika.dart' show GrPunkt, GrProstokat;

@Native<GrProstokat Function(GrPunkt, GrPunkt)>(symbol: 'gr_otoczka')
external GrProstokat grOtoczka(GrPunkt a, GrPunkt b);

@Native<Float Function(GrProstokat)>(symbol: 'gr_pole', isLeaf: true)
external double grPole(GrProstokat p);

GrPunkt punkt(double x, double y) => Struct.create<GrPunkt>()
  ..x = x
  ..y = y;

void main() {
  DynamicLibrary.open('./libgrafika.dylib');
  print(grPole(grOtoczka(punkt(0, 0), punkt(3, 2))));
}
// Oczekiwane wyjście:
// 6.0
```

- Struktury przekazywane **przez wartość** nie muszą leżeć w pamięci natywnej — `Struct.create` tworzy je na stercie Darta, więc nie ma czego zwalniać.
- `gr_pole` jest krótka i nie woła Darta, więc można ją oznaczyć `isLeaf: true` (tańsze wywołanie; szczegóły w [1.2](02-pamiec-i-wlasnosc.md) i [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)).
- `DynamicLibrary.open` zostaje tylko jako tymczasowy sposób załadowania symboli — w [1.6](06-haki-budowania.md) zniknie.

</details>

### Ćwiczenie 4: Suma prostokątów (Zadanie)

Dopisz w C funkcję

```c
bool gr_suma(const gr_prostokat *tab, size_t n, gr_prostokat *wynik);
```

która zapisuje w `*wynik` najmniejszy prostokąt obejmujący wszystkie **niepuste** prostokąty z tablicy i zwraca `false`, jeśli żadnego takiego nie było. Po stronie Darta napisz funkcję `sumaProstokatow(List<Prost> lista)` przyjmującą rekordy `({double x0, double y0, double x1, double y1})` i zwracającą rekord albo `null`. Pamięć natywna nie może wyciec nawet przy wyjątku.

<details><summary>Rozwiązanie referencyjne</summary>

```c
// plik: src/suma.c
#include "grafika.h"

// Najmniejszy prostokąt zawierający wszystkie niepuste prostokąty z tablicy.
// Zwraca false, gdy żaden nie jest niepusty.
bool gr_suma(const gr_prostokat *tab, size_t n, gr_prostokat *wynik) {
  bool jest = false;
  for (size_t i = 0; i < n; i++) {
    gr_prostokat p = tab[i];
    if (p.max.x <= p.min.x || p.max.y <= p.min.y) continue;
    if (!jest) { *wynik = p; jest = true; continue; }
    if (p.min.x < wynik->min.x) wynik->min.x = p.min.x;
    if (p.min.y < wynik->min.y) wynik->min.y = p.min.y;
    if (p.max.x > wynik->max.x) wynik->max.x = p.max.x;
    if (p.max.y > wynik->max.y) wynik->max.y = p.max.y;
  }
  return jest;
}
```

```console
$ clang -shared -O2 -Wall -o libsuma.dylib src/suma.c
```

```dart
// plik: bin/cw4.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';
import 'package:grafika_ffi/grafika.dart' show GrProstokat;

@Native<Bool Function(Pointer<GrProstokat>, Size, Pointer<GrProstokat>)>(
    symbol: 'gr_suma')
external bool _grSuma(Pointer<GrProstokat> tab, int n, Pointer<GrProstokat> w);

typedef Prost = ({double x0, double y0, double x1, double y1});

Prost? sumaProstokatow(List<Prost> lista) {
  // Jedna alokacja na tablicę wejściową + jedna na wynik.
  final tab = calloc<GrProstokat>(lista.length);
  final wynik = calloc<GrProstokat>();
  try {
    for (final (i, p) in lista.indexed) {
      final r = tab[i];
      r.min.x = p.x0;
      r.min.y = p.y0;
      r.max.x = p.x1;
      r.max.y = p.y1;
    }
    if (!_grSuma(tab, lista.length, wynik)) return null;
    final w = wynik.ref;
    return (x0: w.min.x, y0: w.min.y, x1: w.max.x, y1: w.max.y);
  } finally {
    calloc
      ..free(tab)
      ..free(wynik);
  }
}

void main() {
  DynamicLibrary.open('./libsuma.dylib');
  print(sumaProstokatow([
    (x0: 0, y0: 0, x1: 2, y1: 2),
    (x0: 5, y0: 5, x1: 5, y1: 9), // pusty — pomijany
    (x0: -1, y0: 1, x1: 1, y1: 4),
  ]));
  print(sumaProstokatow([]));
}
// Oczekiwane wyjście:
// (x0: -1.0, x1: 2.0, y0: 0.0, y1: 4.0)
// null
```

- Wynik przez parametr wyjściowy (`gr_prostokat *wynik`) + `bool` to typowy wzorzec C dla „może nie być wyniku” — po stronie Darta zamienia się naturalnie w typ nullable.
- Rekord wyjściowy jest kopią: po `free` nie trzymamy żadnej referencji do pamięci natywnej. Wygodniejszy zapis `try`/`finally` przez `Arena` pokazuje moduł [1.2](02-pamiec-i-wlasnosc.md).
- Pola rekordu nazwanego są wypisywane alfabetycznie — stąd kolejność `x0, x1, y0, y1`.

</details>

---

**Następny moduł:** [1.2 FFI: pamięć i własność](02-pamiec-i-wlasnosc.md)
**Poprzedni moduł:** [0.1 W pigułce: architektura i decyzja](../00-start/01-w-pigulce-i-decyzja.md)
