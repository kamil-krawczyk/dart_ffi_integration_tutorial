---
id: "4.1"
title: "Projekt końcowy"
difficulty: "advanced"
section: "04-projekt"
prerequisites:
  - "Native assets i haki budowania"
  - "Dart jako osobny proces backendu"
  - "Pamięć współdzielona między procesami"
  - "Wariant Flutter: backend w procesie aplikacji"
---

# 4.1 Projekt końcowy: host w C + backend Darta przez pamięć współdzieloną

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.6 Native assets i haki budowania](../01-ffi/06-haki-budowania.md), [2.1 Dart jako osobny proces backendu](../02-osobny-proces/01-backend-jako-proces.md), [2.3 Pamięć współdzielona między procesami](../02-osobny-proces/03-pamiec-wspoldzielona.md), [3.1 Wariant Flutter](../03-flutter-i-diagnostyka/01-wariant-flutter.md), [3.2 Debugowanie i profilowanie](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)
- **Cele nauki:**
  1. Złożyć kompletny wariant B z modułu [0.1](../00-start/01-w-pigulce-i-decyzja.md): natywny host w C, który uruchamia i nadzoruje backend Darta skompilowany AOT.
  2. Przesyłać klatki przez pamięć współdzieloną, a sterować nimi małymi komunikatami po gnieździe Unix, z podwójnym buforowaniem.
  3. W backendzie łączyć kod C (FFI, biblioteka zbudowana hakiem) z logiką w czystym Darcie, pracując **wprost na pamięci hosta**.
  4. Zweryfikować wynik bit po bicie, przetestować awarię i restart, a na koniec wpiąć ten sam pakiet do Fluttera (wariant A).
  5. Zbudować tę samą paczkę dla Linuksa na Macu i uruchomić ją w kontenerze.

> **Środowisko:** na macOS `clang` z Xcode Command Line Tools (host i hak), Dart 3.14.2, Flutter 3.50.2 (sekcja 7), `sips` do podglądu wyniku. Paczka dla Linuksa (sekcja 6) powstaje na Macu przez `dart build cli --target-os linux` i `zig cc` z `nix-shell -p zig`, a uruchamia się w kontenerze `podman run --platform linux/arm64 docker.io/library/debian:bookworm` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)).

---

Projekt składa elementy z całego tutorialu w działający system:

```
┌──────────────────────── host (C) ───────────────────────┐        ┌──────── backend (Dart AOT, bundle/) ─────────┐
│ renderuje klatki testowe 1280×720 RGBA                  │        │ Segment.otworz(shm): nagłówek jako Struct     │
│ shm_open + mmap: nagłówek + 2 bufory                    │◀══════▶│ ten sam segment, bez kopiowania               │
│ posix_spawn(backend, shm, gniazdo)                      │        │ ServerSocket.bind(gniazdo unix)               │
│ connect(gniazdo) ── przetworz{bufor, seq, promień} ────▶│        │ rozmyj(): C przez FFI (libfiltry.dylib z haka)│
│                 ◀─ gotowe{bufor, seq, jasność·100} ─────│        │ jasnoscX100(): czysty Dart na Uint32List      │
│ weryfikacja: ta sama operacja w C, memcmp               │        │ logi → stderr                                 │
│ nadzór: EOF → waitpid → restart z odczekaniem           │        │ zamknij → destroy, odmapuj, koniec            │
└─────────────────────────────────────────────────────────┘        └───────────────────────────────────────────────┘
```

| Element | Gdzie omówiony | W projekcie |
|---------|----------------|-------------|
| biblioteka C + hak budowania | [1.6](../01-ffi/06-haki-budowania.md) | `silnik_obrazu/hook/build.dart`, `libfiltry.dylib` w `bundle/lib` |
| `@Native` bez `DynamicLibrary.open` | [1.1](../01-ffi/01-typy-struktury-abi.md), [1.6](../01-ffi/06-haki-budowania.md) | `filtry_ffi.dart`, domyślny `assetId` |
| długie wywołanie C ≠ leaf | [1.4](../01-ffi/04-watki-i-isolatey.md) | `fl_rozmyj` bez `isLeaf` |
| proces AOT, gniazdo Unix, nadzór | [2.1](../02-osobny-proces/01-backend-jako-proces.md) | `host.c`: `posix_spawn`, `connect`, `waitpid`, restart |
| własny format binarny | [2.2](../02-osobny-proces/02-formaty-wymiany.md) | komunikat 16 B little-endian |
| pamięć współdzielona, podwójne buforowanie | [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) | segment `/grf-<pid>`, najwyżej 2 klatki w drodze |
| logi, diagnostyka | [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) | stderr z czasem monotonicznym |
| wariant Flutter | [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md) | sekcja 6 i ćwiczenie 4 |

Polecenia i wyjścia w tym module pochodzą z uruchomienia na macOS arm64 (Dart 3.14.2, Apple clang 21). Wyjątkiem jest podsekcja „Ta sama paczka dla Linuksa” w sekcji 6: tamte programy uruchomiono w kontenerze Podman z Linuksem arm64 (Debian 12) oraz, przez emulację, x86_64.

---

## 1. Struktura

```
projekt/
  build.sh
  silnik_obrazu/                 # pakiet Darta: logika + FFI + backend
    pubspec.yaml
    hook/build.dart
    src/filtry.h, filtry.c       # biblioteka C (także dla hosta: wzorzec)
    lib/silnik_obrazu.dart       # API niezależne od transportu
    lib/src/filtry_ffi.dart      # @Native
    lib/src/protokol.dart        # komunikaty sterujące
    lib/src/segment.dart         # segment shm jako Struct + widoki
    lib/src/posix.dart           # wiązania shm/mmap — z modułu 2.3
    lib/src/wspolna_pamiec.dart  # opakowanie segmentu — z modułu 2.3
    bin/backend.dart
    test/silnik_obrazu_test.dart
  host/
    wspolne.h                    # kontrakt binarny host ↔ backend
    host.c
```

`posix.dart` i `wspolna_pamiec.dart` są **dosłownie** plikami z modułu [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) (zmienił się tylko komentarz `// plik:`), więc ich tu nie powtarzamy.

```yaml
# plik: silnik_obrazu/pubspec.yaml
name: silnik_obrazu
publish_to: none
environment:
  sdk: ^3.14.2
dependencies:
  code_assets: ^2.2.0
  ffi: ^2.2.0
  hooks: ^2.2.0
  native_toolchain_c: ^0.19.6
dev_dependencies:
  test: ^1.34.0
```

---

## 2. Biblioteka C i hak

Rozmycie pudełkowe w dwóch przebiegach (poziomym i pionowym) to typowa operacja „za ciężka dla Darta w pętli klatki”, a przy tym łatwa do sprawdzenia. Biblioteka pracuje **w miejscu** na buforze, którego nie posiada (kontrakt z [1.2](../01-ffi/02-pamiec-i-wlasnosc.md): wywołujący alokuje i zwalnia), więc nadaje się do pracy na segmencie hosta.

```c
// plik: silnik_obrazu/src/filtry.h
#pragma once
#include <stdint.h>

// Rozmycie pudełkowe RGBA8 w miejscu (dwa przebiegi: poziomy i pionowy).
// Zwraca 0 albo -1, gdy brak pamięci na bufor pomocniczy.
int32_t fl_rozmyj(uint8_t *rgba, int32_t szer, int32_t wys, int32_t promien);

// Średnia jasność (0..255) * 100, liczona całkowitoliczbowo.
uint32_t fl_jasnosc_x100(const uint8_t *rgba, int32_t szer, int32_t wys);
```

```c
// plik: silnik_obrazu/src/filtry.c
#include "filtry.h"
#include <stdlib.h>
#include <string.h>

// Jeden przebieg rozmycia wzdłuż linii o długości n i kroku `krok` (w pikselach).
static void przebieg(const uint8_t *we, uint8_t *wy, int32_t n, int32_t krok,
                     int32_t r) {
  for (int32_t i = 0; i < n; i++) {
    uint32_t suma[4] = {0, 0, 0, 0}, ile = 0;
    for (int32_t k = i - r; k <= i + r; k++) {
      if (k < 0 || k >= n) continue;
      const uint8_t *p = we + (size_t)k * krok * 4;
      for (int c = 0; c < 4; c++) suma[c] += p[c];
      ile++;
    }
    uint8_t *q = wy + (size_t)i * krok * 4;
    for (int c = 0; c < 4; c++) q[c] = (uint8_t)(suma[c] / ile);
  }
}

int32_t fl_rozmyj(uint8_t *rgba, int32_t szer, int32_t wys, int32_t promien) {
  size_t bajty = (size_t)szer * wys * 4;
  uint8_t *tmp = malloc(bajty);
  if (!tmp) return -1;
  for (int32_t y = 0; y < wys; y++)  // poziomo: rgba → tmp
    przebieg(rgba + (size_t)y * szer * 4, tmp + (size_t)y * szer * 4, szer, 1, promien);
  for (int32_t x = 0; x < szer; x++)  // pionowo: tmp → rgba
    przebieg(tmp + (size_t)x * 4, rgba + (size_t)x * 4, wys, szer, promien);
  free(tmp);
  return 0;
}

uint32_t fl_jasnosc_x100(const uint8_t *rgba, int32_t szer, int32_t wys) {
  uint64_t suma = 0;
  size_t n = (size_t)szer * wys;
  for (size_t i = 0; i < n; i++) {
    const uint8_t *p = rgba + i * 4;
    suma += (p[0] * 299u + p[1] * 587u + p[2] * 114u);  // * 1000
  }
  return (uint32_t)(suma / n / 10);
}
```

```dart
// plik: silnik_obrazu/hook/build.dart
import 'package:code_assets/code_assets.dart';
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    if (!input.config.buildCodeAssets) return;
    await CBuilder.library(
      name: 'filtry',
      assetName: 'src/filtry_ffi.dart', // = URI pliku z @Native → bez assetId
      sources: ['src/filtry.c'],
      includes: ['src'],
      frameworks: [], // czyste C, bez Foundation (1.6)
      flags: ['-Wall', '-Wextra'],
    ).run(input: input, output: output);
  });
}
```

```dart
// plik: silnik_obrazu/lib/src/filtry_ffi.dart
import 'dart:ffi';

// Rozmycie trwa milisekundy → NIE isLeaf (1.4, 3.1).
@Native<Int32 Function(Pointer<Uint8>, Int32, Int32, Int32)>(
  symbol: 'fl_rozmyj',
)
external int flRozmyj(Pointer<Uint8> rgba, int szer, int wys, int promien);

@Native<Uint32 Function(Pointer<Uint8>, Int32, Int32)>(
  symbol: 'fl_jasnosc_x100',
)
external int flJasnoscX100(Pointer<Uint8> rgba, int szer, int wys);
```

Host linkuje **ten sam** `filtry.c` statycznie, żeby mieć wzorzec do weryfikacji. Dzięki temu test end-to-end porównuje bajt po bajcie wynik ścieżki „host → shm → backend Darta → FFI → shm → host” z bezpośrednim wywołaniem w C.

---

## 3. Kontrakt: segment i komunikat

Segment ma układ z 2.3 (nagłówek `GRF1`, bufory od 4096). Gniazdem idą tylko 16-bajtowe komunikaty:

```c
// plik: host/wspolne.h
// Kontrakt host ↔ backend: układ segmentu (jak w 2.3) i komunikat sterujący.
#pragma once
#include <stdint.h>

#define WSP_MAGIA 0x31465247u /* "GRF1" w little-endian */
#define WSP_WERSJA 1u
#define WSP_DANE_OD 4096u

typedef struct {
  uint32_t magia, wersja;
  uint32_t szer, wys;
  uint32_t liczba_buforow;
  uint32_t rozmiar_bufora;
  uint32_t seq[2];
} wsp_naglowek;

/* Komunikat po gnieździe: 16 B little-endian (== Komunikat w Darcie). */
enum { PR_PRZETWORZ = 1, PR_GOTOWE = 2, PR_BLAD = 3, PR_ZAMKNIJ = 4 };
typedef struct {
  uint32_t typ, indeks, seq, arg; /* arg: promień w żądaniu, jasność*100 w odpowiedzi */
} pr_komunikat;
```

Po stronie Darta komunikat to klasa z kodowaniem i parserem odpornym na dzielenie strumienia (zasada z [2.1](../02-osobny-proces/01-backend-jako-proces.md). Przy 16-bajtowych komunikatach prosty `BytesBuilder` wystarcza):

```dart
// plik: silnik_obrazu/lib/src/protokol.dart
import 'dart:typed_data';

/// Komunikat sterujący: 4 × uint32 little-endian = 16 B (== pr_komunikat w C).
/// Dane obrazu NIGDY nie idą gniazdem — tylko indeks bufora w segmencie.
enum Typ { nieznany, przetworz, gotowe, blad, zamknij } // indeks = kod w C

final class Komunikat {
  const Komunikat(this.typ, this.indeks, this.seq, this.arg);
  static const rozmiar = 16;
  final Typ typ;
  final int indeks, seq, arg;

  factory Komunikat.zBajtow(Uint8List b, int od) {
    final d = ByteData.sublistView(b, od, od + rozmiar);
    int u(int i) => d.getUint32(i * 4, Endian.little);
    final t = u(0);
    if (t < 1 || t >= Typ.values.length) throw FormatException('zły typ $t');
    return Komunikat(Typ.values[t], u(1), u(2), u(3));
  }

  Uint8List get bajty {
    final d = ByteData(rozmiar);
    for (final (i, v) in [typ.index, indeks, seq, arg].indexed) {
      d.setUint32(i * 4, v, Endian.little);
    }
    return d.buffer.asUint8List();
  }

  @override
  String toString() => '${typ.name}(bufor $indeks, seq $seq, arg $arg)';
}

/// Składa komunikaty ze strumienia kawałków (granice kawałków są dowolne).
final class ParserKomunikatow {
  final _bufor = BytesBuilder(copy: false);

  List<Komunikat> dodaj(List<int> kawalek) {
    _bufor.add(kawalek);
    final dane = _bufor.takeBytes();
    final pelne = dane.length ~/ Komunikat.rozmiar * Komunikat.rozmiar;
    final wynik = [
      for (var od = 0; od < pelne; od += Komunikat.rozmiar)
        Komunikat.zBajtow(dane, od),
    ];
    _bufor.add(Uint8List.sublistView(dane, pelne)); // reszta < 16 B
    return wynik;
  }
}
```

Segment jako `Struct` nałożony na pamięć (ćwiczenie 4 z [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md)) plus dwa sposoby dostępu do bufora: `Pointer<Uint8>` dla C i `Uint32List` dla Darta. Oba bez kopiowania:

```dart
// plik: silnik_obrazu/lib/src/segment.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'wspolna_pamiec.dart';

/// Lustro wsp_naglowek z host/wspolne.h (moduł 2.3, ćwiczenie 4).
final class WspNaglowek extends Struct {
  @Uint32()
  external int magia;
  @Uint32()
  external int wersja;
  @Uint32()
  external int szer;
  @Uint32()
  external int wys;
  @Uint32()
  external int liczbaBuforow;
  @Uint32()
  external int rozmiarBufora;
  @Array(2)
  external Array<Uint32> seq;
}

const wspMagia = 0x31465247, wspWersja = 1, wspDaneOd = 4096;

/// Segment hosta: nagłówek + bufory RGBA8, zmapowane bez kopiowania.
final class Segment {
  Segment._(
    this._shm,
    this.szer,
    this.wys,
    this.liczbaBuforow,
    this._rozmiarBufora,
  );

  factory Segment.otworz(String nazwa) {
    // Najpierw pierwsza strona, żeby poznać wymiary (2.3, sekcja 3).
    final strona = WspolnaPamiec.otworz(nazwa, wspDaneOd);
    final h = strona.adres.cast<WspNaglowek>().ref;
    if (h.magia != wspMagia || h.wersja != wspWersja) {
      strona.odmapuj();
      throw FormatException('segment $nazwa: zła magia/wersja');
    }
    final (szer, wys, n, b) = (h.szer, h.wys, h.liczbaBuforow, h.rozmiarBufora);
    strona.odmapuj();
    if (b != szer * wys * 4)
      throw FormatException('rozmiar bufora ≠ szer·wys·4');
    return Segment._(
      WspolnaPamiec.otworz(nazwa, wspDaneOd + n * b),
      szer,
      wys,
      n,
      b,
    );
  }

  final WspolnaPamiec _shm;
  final int szer, wys, liczbaBuforow, _rozmiarBufora;

  WspNaglowek get naglowek => _shm.adres.cast<WspNaglowek>().ref;

  /// Wskaźnik dla FFI — C pracuje wprost na pamięci hosta.
  Pointer<Uint8> bufor(int i) {
    RangeError.checkValidIndex(i, null, 'indeks', liczbaBuforow);
    return _shm.adres + wspDaneOd + i * _rozmiarBufora;
  }

  /// Widok dla kodu Darta (bez kopiowania).
  Uint32List piksele(int i) => bufor(i).cast<Uint32>().asTypedList(szer * wys);

  void zamknij() => _shm.odmapuj();
}
```

---

## 4. Backend

API pakietu nie wie nic o procesach ani gniazdach. To samo API wykorzysta Flutter w sekcji 6:

```dart
// plik: silnik_obrazu/lib/silnik_obrazu.dart
/// Logika backendu: niezależna od transportu (proces + shm albo Flutter).
library;

import 'dart:ffi';
import 'dart:typed_data';

import 'src/filtry_ffi.dart';

export 'src/protokol.dart';
export 'src/segment.dart';

/// Rozmywa obraz RGBA8 leżący pod [px] (C, przez FFI, w miejscu).
void rozmyj(Pointer<Uint8> px, int szer, int wys, int promien) {
  if (flRozmyj(px, szer, wys, promien) != 0)
    throw StateError('fl_rozmyj: brak pamięci');
}

/// Średnia jasność * 100 — w czystym Darcie, na widoku pikseli.
/// Musi dać to samo co fl_jasnosc_x100 w C (host to sprawdza).
int jasnoscX100(Uint32List piksele) {
  var suma = 0;
  for (var i = 0; i < piksele.length; i++) {
    final p = piksele[i];
    suma += (p & 0xFF) * 299 + (p >> 8 & 0xFF) * 587 + (p >> 16 & 0xFF) * 114;
  }
  return suma ~/ piksele.length ~/ 10;
}

/// Wersja C — do testów zgodności.
int jasnoscX100C(Pointer<Uint8> px, int szer, int wys) =>
    flJasnoscX100(px, szer, wys);
```

Testy jednostkowe sprawdzają zgodność Darta z C i parser:

```dart
// plik: silnik_obrazu/test/silnik_obrazu_test.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:silnik_obrazu/silnik_obrazu.dart';
import 'package:test/test.dart';

void main() {
  test('jasność w Darcie == jasność w C', () {
    const szer = 37, wys = 23;
    final px = malloc<Uint8>(szer * wys * 4);
    addTearDown(() => malloc.free(px));
    final b = px.asTypedList(szer * wys * 4);
    for (var i = 0; i < b.length; i++) {
      b[i] = (i * 7919) % 256;
    }
    rozmyj(px, szer, wys, 2);
    expect(
      jasnoscX100(px.cast<Uint32>().asTypedList(szer * wys)),
      jasnoscX100C(px, szer, wys),
    );
  });

  test('rozmycie stałego obrazu nic nie zmienia', () {
    const szer = 8, wys = 8;
    final px = malloc<Uint8>(szer * wys * 4);
    addTearDown(() => malloc.free(px));
    px.asTypedList(szer * wys * 4).fillRange(0, szer * wys * 4, 77);
    rozmyj(px, szer, wys, 3);
    expect(px.asTypedList(szer * wys * 4).every((v) => v == 77), isTrue);
  });

  test('komunikat: bajty tam i z powrotem, sklejone i pocięte', () {
    final a = const Komunikat(Typ.przetworz, 1, 42, 3).bajty;
    final b = const Komunikat(Typ.zamknij, 0, 43, 0).bajty;
    final p = ParserKomunikatow();
    final strumien = Uint8List.fromList([...a, ...b]);
    expect(p.dodaj(strumien.sublist(0, 10)), isEmpty);
    expect(p.dodaj(strumien.sublist(10)).map((k) => '$k'), [
      'przetworz(bufor 1, seq 42, arg 3)',
      'zamknij(bufor 0, seq 43, arg 0)',
    ]);
  });
}
```

Pętla backendu: otwórz segment, nasłuchuj na gnieździe, dla każdego `przetworz` wywołaj C na buforze **w segmencie**, policz jasność w Darcie i odeślij `gotowe`:

```dart
// plik: silnik_obrazu/bin/backend.dart
// Użycie: backend <nazwa-segmentu> <ścieżka-gniazda>
import 'dart:async';
import 'dart:io';

import 'package:silnik_obrazu/silnik_obrazu.dart';

final _zegar = Stopwatch()..start();
void log(String tekst) => stderr.writeln(
  '[backend ${(_zegar.elapsedMicroseconds / 1000).toStringAsFixed(1).padLeft(7)} ms] $tekst',
);

Future<void> main(List<String> args) async {
  if (args.length != 2) {
    stderr.writeln('użycie: backend <segment> <gniazdo>');
    exit(64);
  }
  final [nazwaSegmentu, sciezkaGniazda] = args;
  final segment = Segment.otworz(nazwaSegmentu);
  log(
    'segment $nazwaSegmentu: ${segment.szer}x${segment.wys}, '
    '${segment.liczbaBuforow} bufory',
  );

  final adres = InternetAddress(sciezkaGniazda, type: InternetAddressType.unix);
  final serwer = await ServerSocket.bind(adres, 0);
  log('nasłuchuję na $sciezkaGniazda');
  final sigterm = ProcessSignal.sigterm.watch().listen((_) {
    log('SIGTERM');
    unawaited(serwer.close()); // close() usuwa plik gniazda (2.1)
  });

  // Jeden host = jedno połączenie.
  await for (final polaczenie in serwer.take(1)) {
    await obsluz(polaczenie, segment);
  }
  await serwer.close();
  await sigterm.cancel();
  segment.zamknij(); // nazwę segmentu usuwa host — on go utworzył
  log('koniec');
}

Future<void> obsluz(Socket s, Segment segment) async {
  final parser = ParserKomunikatow();
  await for (final kawalek in s) {
    for (final k in parser.dodaj(kawalek)) {
      switch (k.typ) {
        case Typ.przetworz:
          final sw = Stopwatch()..start();
          try {
            rozmyj(segment.bufor(k.indeks), segment.szer, segment.wys, k.arg);
            final jasnosc = jasnoscX100(segment.piksele(k.indeks));
            s.add(Komunikat(Typ.gotowe, k.indeks, k.seq, jasnosc).bajty);
            if (k.seq % 10 == 0) {
              log(
                'klatka ${k.seq}: rozmycie r=${k.arg} + jasność '
                '${sw.elapsedMicroseconds / 1000} ms',
              );
            }
          } on RangeError catch (e) {
            log('klatka ${k.seq}: $e');
            s.add(Komunikat(Typ.blad, k.indeks, k.seq, 1).bajty);
          }
        case Typ.zamknij:
          log('zamknięcie na żądanie hosta');
          await s.flush();
          s.destroy(); // close() zamyka tylko zapis (2.1)
          return;
        case Typ.gotowe || Typ.blad || Typ.nieznany:
          log('nieoczekiwany komunikat $k');
      }
    }
  }
  log('host rozłączył się');
}
```

---

## 5. Host w C

Host to zwykły program w C. Tworzy segment pamięci współdzielonej, uruchamia backend Darta jako osobny proces, wysyła mu kolejne klatki i sprawdza wyniki. Plik ma 190 linii, ale `main` dzieli się na pięć kroków opisanych w komentarzach: segment, backend, potok klatek, weryfikacja i sprzątanie. Najpierw cztery miejsca, w których zapadają najważniejsze decyzje, potem cały plik.

**Kolejność startu.** Segment powstaje **przed** uruchomieniem backendu, bo backend otwiera go i sprawdza w `main`. Gniazdo tworzy backend (`bind`), a host łączy się z ponawianiem. To prosty sposób na „poczekaj, aż backend będzie gotowy”:

```c
static int uruchom(backend_t *b, const char *exe, const char *shm, const char *gniazdo) {
  unlink(gniazdo); /* pozostałość po poprzedniej instancji (2.1) */
  char *args[] = {(char *)exe, (char *)shm, (char *)gniazdo, NULL};
  if (posix_spawn(&b->pid, exe, NULL, NULL, args, environ) != 0) return -1;
  struct sockaddr_un a = {.sun_family = AF_UNIX};
  strncpy(a.sun_path, gniazdo, sizeof a.sun_path - 1);
  for (int proba = 0; proba < 500; proba++) { /* backend potrzebuje chwili na bind */
    b->fd = socket(AF_UNIX, SOCK_STREAM, 0);
    if (connect(b->fd, (struct sockaddr *)&a, sizeof a) == 0) return 0;
    close(b->fd);
    usleep(10 * 1000);
  }
  return -1;
}
```

**Potok klatek.** Warunek `nastepna - potwierdzona < 2` dopuszcza najwyżej dwie klatki w drodze, bo są dwa bufory. Host renderuje klatkę `k+1` do drugiego bufora, gdy backend przetwarza `k`. Ćwiczenie 2 pokazuje, co się dzieje przy trzech:

```c
  while (potwierdzona < klatek) {
    int padl = 0;
    while (!padl && nastepna < klatek && nastepna - potwierdzona < 2) {
      uint32_t i = nastepna % 2;
      renderuj(bufory[i], nastepna);
      ((wsp_naglowek *)baza)->seq[i] = nastepna;
      pr_komunikat m = {PR_PRZETWORZ, i, nastepna, promien};
      padl = pisz(b.fd, &m, sizeof m) != 0;
      if ((long)nastepna == zabij_po) {
        fprintf(stderr, "[host] test awarii: SIGKILL dla backendu po wysłaniu klatki %u\n", nastepna);
        kill(b.pid, SIGKILL);
        zabij_po = -1;
      }
      nastepna++;
    }
```

**Awaria.** EOF albo błąd na gnieździe, a także `EPIPE` przy zapisie, oznaczają, że backend nie żyje. Host wywołuje `waitpid`, żeby poznać przyczynę, czeka coraz dłużej i uruchamia backend ponownie. **Wszystkie niepotwierdzone klatki** wysyła jeszcze raz (`nastepna = potwierdzona`). Segment przeżywa restart backendu, bo należy do hosta:

```c
    pr_komunikat odp;
    if (padl || czytaj(b.fd, &odp, sizeof odp) != 0) {
      close(b.fd);
      opisz_koniec(b.pid);
      b.pid = -1;
      if (++restarty > 3) { fprintf(stderr, "[host] za dużo awarii, koniec\n"); break; }
      usleep(100 * 1000 * restarty); /* odczekanie rośnie z liczbą awarii */
      if (uruchom(&b, exe, shm, gniazdo) != 0) break;
      fprintf(stderr, "[host] restart: backend pid %d, ponawiam od klatki %u\n", b.pid, potwierdzona);
      nastepna = potwierdzona; /* klatki w drodze przepadły — wyślij je ponownie */
      continue;
    }
```

**Weryfikacja.** Host dołącza tę samą bibliotekę filtrów co backend (`filtry.h`), sam liczy wynik dla każdej klatki i porównuje go z wynikiem backendu bajt po bajcie. Dzięki temu błąd w przekazywaniu danych, np. pomylony bufor albo przesunięcie, nie przejdzie niezauważony:

```c
    /* 4. Weryfikacja: ta sama operacja w C po stronie hosta. */
    renderuj(wzorzec, odp.seq);
    fl_rozmyj(wzorzec, SZER, WYS, (int32_t)promien);
    uint32_t jasnosc_c = fl_jasnosc_x100(wzorzec, SZER, WYS);
    int ok = odp.typ == PR_GOTOWE && odp.seq == potwierdzona &&
             memcmp(wzorzec, bufory[odp.indeks], bufor) == 0 && odp.arg == jasnosc_c;
    if (!ok) bledy++;
```

**Sprzątanie.** Host usuwa nazwę segmentu (`shm_unlink`) i, na wszelki wypadek, plik gniazda. Backend tylko odmapowuje segment i zamyka serwer.

Jedna klatka w drodze wygląda tak:

```mermaid
sequenceDiagram
    participant H as host (C)
    participant S as segment shm
    participant B as backend (Dart AOT)
    H->>S: renderuj klatkę k do bufora k % 2, seq[i] = k
    H->>B: PR_PRZETWORZ (indeks, k, promień)
    Note over H,S: w tym czasie host renderuje k+1 do drugiego bufora
    B->>S: filtr na miejscu w tym samym buforze
    B-->>H: PR_GOTOWE (indeks, k, jasność)
    H->>S: porównanie z wzorcem policzonym w C
```

<details><summary>Pełny plik: <code>host/host.c</code> (190 linii)</summary>

```c
// plik: host/host.c
// Host: segment shm + gniazdo sterujące + nadzór backendu Darta (AOT).
// Użycie: host <backend> [klatek] [promień]
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <spawn.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>

#include "../silnik_obrazu/src/filtry.h" /* ta sama biblioteka: wzorzec do weryfikacji */
#include "wspolne.h"

extern char **environ;
enum { SZER = 1280, WYS = 720 };

typedef struct {
  pid_t pid;
  int fd; /* gniazdo sterujące */
} backend_t;

static double teraz_ms(void) {
  struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t);
  return t.tv_sec * 1e3 + t.tv_nsec / 1e6;
}

/* Klatka testowa k: szachownica przesuwana o k pikseli + gradient. */
static void renderuj(uint8_t *px, uint32_t k) {
  for (int y = 0; y < WYS; y++)
    for (int x = 0; x < SZER; x++) {
      uint8_t *p = px + ((size_t)y * SZER + x) * 4;
      int pole = (((x + (int)k) / 32) + (y / 32)) & 1;
      p[0] = pole ? 230 : 20;
      p[1] = (uint8_t)(x * 255 / SZER);
      p[2] = (uint8_t)(y * 255 / WYS);
      p[3] = 255;
    }
}

static int pisz(int fd, const void *p, size_t n) {
  const char *c = p;
  while (n > 0) {
    ssize_t w = write(fd, c, n);
    if (w < 0 && errno == EINTR) continue;
    if (w <= 0) return -1; /* EPIPE, gdy backend nie żyje (SIGPIPE zignorowany) */
    c += w; n -= (size_t)w;
  }
  return 0;
}

static int czytaj(int fd, void *p, size_t n) {
  char *c = p;
  while (n > 0) {
    ssize_t r = read(fd, c, n);
    if (r < 0 && errno == EINTR) continue;
    if (r <= 0) return -1; /* EOF albo błąd: backend padł */
    c += r; n -= (size_t)r;
  }
  return 0;
}

static int uruchom(backend_t *b, const char *exe, const char *shm, const char *gniazdo) {
  unlink(gniazdo); /* pozostałość po poprzedniej instancji (2.1) */
  char *args[] = {(char *)exe, (char *)shm, (char *)gniazdo, NULL};
  if (posix_spawn(&b->pid, exe, NULL, NULL, args, environ) != 0) return -1;
  struct sockaddr_un a = {.sun_family = AF_UNIX};
  strncpy(a.sun_path, gniazdo, sizeof a.sun_path - 1);
  for (int proba = 0; proba < 500; proba++) { /* backend potrzebuje chwili na bind */
    b->fd = socket(AF_UNIX, SOCK_STREAM, 0);
    if (connect(b->fd, (struct sockaddr *)&a, sizeof a) == 0) return 0;
    close(b->fd);
    usleep(10 * 1000);
  }
  return -1;
}

static void opisz_koniec(pid_t pid) {
  int status;
  waitpid(pid, &status, 0);
  if (WIFSIGNALED(status))
    fprintf(stderr, "[host] backend %d zabity sygnałem %d\n", pid, WTERMSIG(status));
  else
    fprintf(stderr, "[host] backend %d zakończony, kod %d\n", pid, WEXITSTATUS(status));
}

static void zapisz_ppm(const char *plik, const uint8_t *px) {
  FILE *f = fopen(plik, "wb");
  fprintf(f, "P6\n%d %d\n255\n", SZER, WYS);
  for (size_t i = 0; i < (size_t)SZER * WYS; i++) fwrite(px + i * 4, 1, 3, f);
  fclose(f);
}

int main(int argc, char **argv) {
  if (argc < 2) { fprintf(stderr, "użycie: %s <backend> [klatek] [promień]\n", argv[0]); return 64; }
  const char *exe = argv[1];
  uint32_t klatek = argc > 2 ? (uint32_t)atoi(argv[2]) : 60;
  uint32_t promien = argc > 3 ? (uint32_t)atoi(argv[3]) : 4;
  long zabij_po = getenv("HOST_ZABIJ_PO") ? atol(getenv("HOST_ZABIJ_PO")) : -1;
  signal(SIGPIPE, SIG_IGN);

  /* 1. Segment: nagłówek + 2 bufory RGBA8. */
  const size_t bufor = (size_t)SZER * WYS * 4, rozmiar = WSP_DANE_OD + 2 * bufor;
  char shm[32], gniazdo[64];
  snprintf(shm, sizeof shm, "/grf-%d", (int)getpid());
  snprintf(gniazdo, sizeof gniazdo, "/tmp/grf-%d.sock", (int)getpid());
  int sfd = shm_open(shm, O_RDWR | O_CREAT | O_EXCL, 0600);
  if (sfd < 0 || ftruncate(sfd, (off_t)rozmiar) != 0) { perror("shm"); return 1; }
  uint8_t *baza = mmap(NULL, rozmiar, PROT_READ | PROT_WRITE, MAP_SHARED, sfd, 0);
  close(sfd);
  if (baza == MAP_FAILED) { perror("mmap"); shm_unlink(shm); return 1; }
  *(wsp_naglowek *)baza =
      (wsp_naglowek){WSP_MAGIA, WSP_WERSJA, SZER, WYS, 2, (uint32_t)bufor, {0, 0}};
  uint8_t *bufory[2] = {baza + WSP_DANE_OD, baza + WSP_DANE_OD + bufor};
  uint8_t *wzorzec = malloc(bufor);

  /* 2. Backend. */
  backend_t b;
  if (uruchom(&b, exe, shm, gniazdo) != 0) {
    fprintf(stderr, "[host] start backendu nieudany\n");
    shm_unlink(shm); /* segment przeżyłby host (2.3) */
    return 1;
  }
  fprintf(stderr, "[host] backend pid %d, segment %s, gniazdo %s\n", b.pid, shm, gniazdo);

  /* 3. Potok klatek: najwyżej 2 w drodze (podwójne buforowanie). */
  uint32_t nastepna = 0, potwierdzona = 0;
  int bledy = 0, restarty = 0;
  double t0 = teraz_ms();
  while (potwierdzona < klatek) {
    int padl = 0;
    while (!padl && nastepna < klatek && nastepna - potwierdzona < 2) {
      uint32_t i = nastepna % 2;
      renderuj(bufory[i], nastepna);
      ((wsp_naglowek *)baza)->seq[i] = nastepna;
      pr_komunikat m = {PR_PRZETWORZ, i, nastepna, promien};
      padl = pisz(b.fd, &m, sizeof m) != 0;
      if ((long)nastepna == zabij_po) {
        fprintf(stderr, "[host] test awarii: SIGKILL dla backendu po wysłaniu klatki %u\n", nastepna);
        kill(b.pid, SIGKILL);
        zabij_po = -1;
      }
      nastepna++;
    }
    pr_komunikat odp;
    if (padl || czytaj(b.fd, &odp, sizeof odp) != 0) {
      close(b.fd);
      opisz_koniec(b.pid);
      b.pid = -1;
      if (++restarty > 3) { fprintf(stderr, "[host] za dużo awarii, koniec\n"); break; }
      usleep(100 * 1000 * restarty); /* odczekanie rośnie z liczbą awarii */
      if (uruchom(&b, exe, shm, gniazdo) != 0) break;
      fprintf(stderr, "[host] restart: backend pid %d, ponawiam od klatki %u\n", b.pid, potwierdzona);
      nastepna = potwierdzona; /* klatki w drodze przepadły — wyślij je ponownie */
      continue;
    }
    /* 4. Weryfikacja: ta sama operacja w C po stronie hosta. */
    renderuj(wzorzec, odp.seq);
    fl_rozmyj(wzorzec, SZER, WYS, (int32_t)promien);
    uint32_t jasnosc_c = fl_jasnosc_x100(wzorzec, SZER, WYS);
    int ok = odp.typ == PR_GOTOWE && odp.seq == potwierdzona &&
             memcmp(wzorzec, bufory[odp.indeks], bufor) == 0 && odp.arg == jasnosc_c;
    if (!ok) bledy++;
    if (odp.seq + 1 == klatek) zapisz_ppm("wynik.ppm", bufory[odp.indeks]);
    potwierdzona++;
  }
  double ms = teraz_ms() - t0;
  printf("klatek: %u (%dx%d, promień %u), błędy: %d, restarty: %d, %.2f ms/klatkę\n",
         potwierdzona, SZER, WYS, promien, bledy, restarty, ms / (potwierdzona ? potwierdzona : 1));

  /* 5. Łagodne zamknięcie i sprzątanie. */
  if (b.pid > 0) {
    pr_komunikat z = {PR_ZAMKNIJ, 0, nastepna, 0};
    pisz(b.fd, &z, sizeof z);
    close(b.fd);
    opisz_koniec(b.pid);
  }
  munmap(baza, rozmiar);
  shm_unlink(shm);
  unlink(gniazdo); /* na wypadek, gdyby backend nie zdążył */
  free(wzorzec);
  return bledy != 0 || potwierdzona != klatek;
}
```

</details>

---

## 6. Budowanie i uruchomienie

```sh
#!/bin/sh
# plik: build.sh
set -e
cd silnik_obrazu
dart pub get
dart test
dart build cli
cd ..
clang -O2 -Wall -Wextra -o host/host host/host.c silnik_obrazu/src/filtry.c
echo "gotowe: host/host + silnik_obrazu/build/cli/macos_arm64/bundle/"
```

```console
$ ./build.sh
Resolving dependencies...
Downloading packages...
Got dependencies!
Running build hooks...
+3: All tests passed!
Running build hooks...
Compiling backend...
Running link hooks...
Generating snapshot for backend...
Generated: /sciezka/projekt/silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend
gotowe: host/host + silnik_obrazu/build/cli/macos_arm64/bundle/
$ du -sh silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend silnik_obrazu/build/cli/macos_arm64/bundle/lib/libfiltry.dylib
5.7M	silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend
 52K	silnik_obrazu/build/cli/macos_arm64/bundle/lib/libfiltry.dylib
```

Przebieg normalny, 60 klatek, promień 4:

```console
$ ./host/host silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend 60 4; echo "kod: $?"
[backend     0.0 ms] segment /grf-26866: 1280x720, 2 bufory
[backend     0.2 ms] nasłuchuję na /tmp/grf-26866.sock
[host] backend pid 26868, segment /grf-26866, gniazdo /tmp/grf-26866.sock
[backend    23.4 ms] klatka 0: rozmycie r=4 + jasność 20.234 ms
[backend   281.6 ms] klatka 10: rozmycie r=4 + jasność 27.782 ms
[backend   535.5 ms] klatka 20: rozmycie r=4 + jasność 24.44 ms
[backend   789.8 ms] klatka 30: rozmycie r=4 + jasność 28.352 ms
[backend  1041.5 ms] klatka 40: rozmycie r=4 + jasność 24.641 ms
[backend  1291.1 ms] klatka 50: rozmycie r=4 + jasność 22.053 ms
[backend  1582.1 ms] zamknięcie na żądanie hosta
[backend  1582.6 ms] koniec
[host] backend 26868 zakończony, kod 0
klatek: 60 (1280x720, promień 4), błędy: 0, restarty: 0, 26.32 ms/klatkę
kod: 0
```

`błędy: 0` oznacza, że dla każdej z 60 klatek wynik w segmencie był **identyczny bajt po bajcie** z wywołaniem `fl_rozmyj` w hoście, a jasność policzona w Darcie równa wartości z C. Czasy zależą od maszyny. W innych uruchomieniach 16–26 ms na klatkę, a pierwsza klatka bywa wyraźnie wolniejsza (w jednym zimnym uruchomieniu 173 ms), bo pierwsze wywołanie `@Native` ładuje bibliotekę, a pierwszy dostęp do stron segmentu je mapuje. Czas na klatkę po stronie hosta obejmuje też jego własną weryfikację (render + rozmycie wzorca), która tu jest równie droga jak praca backendu. W prawdziwej aplikacji host w tym czasie rysowałby okno.

Wynik ostatniej klatki host zapisuje do `wynik.ppm` (rozmyta szachownica na gradiencie), co pozwala obejrzeć go dowolną przeglądarką obrazów, np. `sips -s format png wynik.ppm --out wynik.png` na macOS.

Test awarii: host sam zabija backend `SIGKILL` po wysłaniu klatki 25:

```console
$ HOST_ZABIJ_PO=25 ./host/host silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend 40 2
[backend     0.0 ms] segment /grf-26869: 1280x720, 2 bufory
[backend     0.2 ms] nasłuchuję na /tmp/grf-26869.sock
[host] backend pid 26870, segment /grf-26869, gniazdo /tmp/grf-26869.sock
[backend    26.7 ms] klatka 0: rozmycie r=2 + jasność 13.74 ms
[backend   233.9 ms] klatka 10: rozmycie r=2 + jasność 18.296 ms
[backend   440.8 ms] klatka 20: rozmycie r=2 + jasność 12.067 ms
[host] test awarii: SIGKILL dla backendu po wysłaniu klatki 25
[host] backend 26870 zabity sygnałem 9
[backend     0.0 ms] segment /grf-26869: 1280x720, 2 bufory
[backend     0.2 ms] nasłuchuję na /tmp/grf-26869.sock
[host] restart: backend pid 26871, ponawiam od klatki 24
[backend   150.4 ms] klatka 30: rozmycie r=2 + jasność 21.564 ms
[backend   388.3 ms] zamknięcie na żądanie hosta
[backend   388.8 ms] koniec
[host] backend 26871 zakończony, kod 0
klatek: 40 (1280x720, promień 2), błędy: 0, restarty: 1, 25.32 ms/klatkę
```

Klatka, od której host ponawia (24 albo 25 w różnych uruchomieniach), zależy od tego, ile klatek backend zdążył potwierdzić przed śmiercią. Ważne, że wszystkie 40 klatek dotarło i każda jest poprawna. Po zakończeniu nie zostaje ani plik gniazda w `/tmp`, ani segment.

### Ta sama paczka dla Linuksa

Projekt nie ma kodu zależnego od systemu poza tym, co już przeniosły moduły 2.1 i 2.3: `posix.dart` wybiera stałe i funkcję `errno` według systemu, a host używa tylko POSIX. Paczkę dla Linuksa buduje się więc na Macu. Pakiet z hakiem buduje `dart build cli --target-os linux` z kompilatorem skrośnym `zig cc` podstawionym pod `<arch>-linux-gnu-gcc` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md), sekcja 4). Skrypty z katalogu `narzedzia/` są tu takie same jak tam:

```sh
#!/bin/sh
# plik: build-linux.sh
# Paczka dla Linuksa z Maca: uruchamiać w `nix-shell -p zig --run './build-linux.sh arm64'`.
set -e
arch=${1:-arm64} # arm64 | x64
case $arch in
  arm64) cel=aarch64-linux-gnu.2.34 ;;
  x64) cel=x86_64-linux-gnu.2.34 ;;
  *) echo "nieznana architektura: $arch" >&2; exit 2 ;;
esac
export PATH="$PWD/narzedzia:$PATH" # <arch>-linux-gnu-gcc → zig cc (moduł 1.7)
cd silnik_obrazu
dart build cli --target-os linux --target-arch "$arch"
cd ..
zig cc -target "$cel" -O2 -Wall -Wextra -o "host/host-linux-$arch" \
  host/host.c silnik_obrazu/src/filtry.c
echo "gotowe: host/host-linux-$arch + silnik_obrazu/build/cli/linux_$arch/bundle/"
```

```console
$ nix-shell -p zig --run './build-linux.sh arm64'
Running build hooks...
Compiling backend...
Running link hooks...
Generating snapshot for backend...
Generated: /sciezka/projekt/silnik_obrazu/build/cli/linux_arm64/bundle/bin/backend
gotowe: host/host-linux-arm64 + silnik_obrazu/build/cli/linux_arm64/bundle/
$ podman run --rm --platform linux/arm64 -v "$PWD":/projekt:Z -w /projekt docker.io/library/debian:bookworm sh -c '
    ./host/host-linux-arm64 silnik_obrazu/build/cli/linux_arm64/bundle/bin/backend 60 4; echo "kod: $?"
    HOST_ZABIJ_PO=25 ./host/host-linux-arm64 silnik_obrazu/build/cli/linux_arm64/bundle/bin/backend 40 2
    ls -A /dev/shm /tmp'
[backend     0.0 ms] segment /grf-2: 1280x720, 2 bufory
[backend     2.5 ms] nasłuchuję na /tmp/grf-2.sock
[host] backend pid 3, segment /grf-2, gniazdo /tmp/grf-2.sock
[backend    29.9 ms] klatka 0: rozmycie r=4 + jasność 15.024 ms
[backend   152.0 ms] klatka 10: rozmycie r=4 + jasność 12.22 ms
[backend   277.5 ms] klatka 20: rozmycie r=4 + jasność 12.551 ms
[backend   407.5 ms] klatka 30: rozmycie r=4 + jasność 13.159 ms
[backend   540.3 ms] klatka 40: rozmycie r=4 + jasność 13.171 ms
[backend   674.1 ms] klatka 50: rozmycie r=4 + jasność 13.546 ms
[backend   857.9 ms] zamknięcie na żądanie hosta
[backend   858.4 ms] koniec
[host] backend 3 zakończony, kod 0
klatek: 60 (1280x720, promień 4), błędy: 0, restarty: 0, 14.09 ms/klatkę
kod: 0
[backend     0.0 ms] segment /grf-6: 1280x720, 2 bufory
[backend     0.2 ms] nasłuchuję na /tmp/grf-6.sock
[host] backend pid 7, segment /grf-6, gniazdo /tmp/grf-6.sock
[backend    15.7 ms] klatka 0: rozmycie r=2 + jasność 8.908 ms
[backend   129.3 ms] klatka 10: rozmycie r=2 + jasność 8.9 ms
[backend   245.7 ms] klatka 20: rozmycie r=2 + jasność 9.414 ms
[host] test awarii: SIGKILL dla backendu po wysłaniu klatki 25
[host] backend 7 zabity sygnałem 9
[backend     0.0 ms] segment /grf-6: 1280x720, 2 bufory
[backend     0.4 ms] nasłuchuję na /tmp/grf-6.sock
[host] restart: backend pid 10, ponawiam od klatki 25
[backend    70.1 ms] klatka 30: rozmycie r=2 + jasność 7.753 ms
[backend   201.1 ms] zamknięcie na żądanie hosta
[backend   201.6 ms] koniec
[host] backend 10 zakończony, kod 0
klatek: 40 (1280x720, promień 2), błędy: 0, restarty: 1, 15.03 ms/klatkę
/dev/shm:

/tmp:
```

Wszystko, co sprawdza host, przechodzi także na Linuksie: każda z 60 klatek jest identyczna bajt po bajcie z wzorcem policzonym w C, restart po `SIGKILL` odzyskuje wszystkie 40 klatek, a po zakończeniu w `/dev/shm` i `/tmp` nie zostaje ani segment, ani plik gniazda. Kolejność dwóch linii (`[host] backend … zakończony` i `klatek: …`) bywa odwrotna niż na macOS, bo stderr backendu i stdout hosta to dwa niezależne strumienie. Czasy z kontenera (w innym uruchomieniu 25 ms na klatkę) są orientacyjne.

Paczka dla x86_64 (`./build-linux.sh x64`) w kontenerze `--platform linux/amd64` daje ten sam wynik `błędy: 0`, tylko kilkanaście razy wolniej, bo kod x86_64 jest tam emulowany:

```console
$ podman run --rm --platform linux/amd64 -v "$PWD":/projekt:Z -w /projekt docker.io/library/debian:bookworm \
    ./host/host-linux-x64 silnik_obrazu/build/cli/linux_x64/bundle/bin/backend 20 4
[backend     0.1 ms] segment /grf-3: 1280x720, 2 bufory
[backend     7.0 ms] nasłuchuję na /tmp/grf-3.sock
[host] backend pid 6, segment /grf-3, gniazdo /tmp/grf-3.sock
[backend   175.8 ms] klatka 0: rozmycie r=4 + jasność 154.587 ms
[backend  1827.4 ms] klatka 10: rozmycie r=4 + jasność 170.198 ms
[backend  3672.0 ms] zamknięcie na żądanie hosta
[backend  3676.2 ms] koniec
[host] backend 6 zakończony, kod 0
klatek: 20 (1280x720, promień 4), błędy: 0, restarty: 0, 182.94 ms/klatkę
```

> **W aplikacji graficznej:** host i backend to osobne pliki, więc paczka dla Linuksa to po prostu inny zestaw plików z tego samego repozytorium. Host linkuje się z bibliotekami okienkowymi Linuksa (GTK, SDL, Wayland), backend nie zmienia się wcale. Jeśli host i backend mają działać w kontenerze, sprawdź limit `/dev/shm` (moduł [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md), sekcja 6). Domyślne 64 MB mieści jedną klatkę 4K RGBA (33 MB), ale już nie dwa bufory, a przekroczenie objawi się dopiero `SIGBUS` przy zapisie.

### Debugowanie projektu

Narzędzia z [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) działają tu bez zmian:

- crash w `filtry.c` → zrzut VM na stderr backendu, host widzi EOF i restartuje. Do diagnozy `lldb -p <pid backendu>` albo uruchom backend ręcznie pod `lldb` z argumentami `<segment> <gniazdo>`, przy działającym hoście w drugim terminalu (host musiałby wtedy łączyć się z istniejącym backendem, co jest prostą modyfikacją `uruchom`);
- logika Darta → zamiast `bundle/bin/backend` host uruchamia `dart run --enable-vm-service=0 --pause-isolates-on-start --write-service-info=service.json bin/backend.dart <segment> <gniazdo>`. Protokół idzie gniazdem, więc baner VM Service na stdout nie przeszkadza.

---

## 7. Ten sam backend we Flutterze

Wariant A (Flutter jako frontend) nie potrzebuje procesu, gniazda ani segmentu. Potrzebny jest tylko pakiet `silnik_obrazu` jako zależność:

```console
$ flutter pub add "silnik_obrazu@{path: ../silnik_obrazu}" ffi
```

Co się przenosi, a co nie:

| Element | Wariant B (proces) | Wariant A (Flutter) |
|---------|--------------------|---------------------|
| `rozmyj`, `jasnoscX100`, hak, `libfiltry` | tak | tak, bez zmian (`flutter build macos` umieści bibliotekę w `Contents/Frameworks/`, jak w 3.1) |
| `bin/backend.dart`, `protokol.dart` | tak | niepotrzebne |
| `segment.dart`, `posix.dart`, `wspolna_pamiec.dart` | tak | niepotrzebne. Bufor to `malloc` w isolate'cie, wynik przez `TransferableTypedData` |
| równoległość | osobny proces | długożyjący isolate (`SilnikWorker` z [3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)) |
| piksele → ekran | host (OpenGL/Metal) | `ImmutableBuffer` + `ImageDescriptor.raw` → `RawImage` (3.1) |
| izolacja awarii | crash backendu ≠ crash okna | crash w C zabija aplikację (3.2, ćwiczenie 1) |

Struktura z sekcji 1 jest celowa: `lib/silnik_obrazu.dart` nie importuje niczego z transportu. Jeśli pakiet zacznie wymagać gniazd albo segmentu w swoim API, wariant A przestanie być „za darmo”. Ćwiczenie 4 sprawdza tę integrację testem `flutter test`.

---

## Podsumowanie

1. Wariant B to trzy kontrakty: układ segmentu (nagłówek z magią i wersją), komunikat sterujący (16 B, little-endian) i cykl życia procesu (start, gotowość, zamknięcie, awaria). Wszystkie trzy są jawne w `wspolne.h` i lustrzanych plikach Darta.
2. Backend pracuje wprost na pamięci hosta: `Pointer<Uint8>` z segmentu idzie do C przez FFI, a `Uint32List` z tego samego adresu do logiki w Darcie. Gniazdem idą tylko indeksy i numery klatek.
3. Biblioteka C trafia do backendu przez hak budowania i `dart build cli`. Hostowi dostarczasz **cały** katalog `bundle/`.
4. Weryfikacja end-to-end bit po bicie (ta sama biblioteka C po obu stronach) i test awarii z restartem to część projektu, a nie dodatek.
5. Ten sam pakiet, bez warstwy transportu, działa we Flutterze. Decyzję A/B z modułu 0.1 można więc odłożyć, dopóki logika żyje w czystym pakiecie Darta.
6. Paczka dla Linuksa (arm64 i x86_64) powstaje na Macu bez zmian w kodzie: `dart build cli --target-os linux` z `zig cc` jako kompilatorem skrośnym i host z `zig cc`. Weryfikacja bit po bicie i test awarii przechodzą w kontenerze tak samo jak na macOS.

---

## Ćwiczenia

### Ćwiczenie 1: Backend bez `lib/` (Przewidź wynik)

Ktoś skopiował do aplikacji tylko plik `bundle/bin/backend`, bez katalogu `bundle/lib`. Co zobaczysz po uruchomieniu `./host/host /tmp/samotny_b/backend 10 2` i z jakim kodem zakończy się host? Wskazówka: kiedy ładuje się biblioteka (1.6) i co host robi po awarii (sekcja 5).

<details><summary>Odpowiedź</summary>

Backend startuje poprawnie (otwiera segment, nasłuchuje), bo biblioteka ładuje się **leniwie**. Przy pierwszej klatce `fl_rozmyj` nie daje się rozwiązać, a `ArgumentError` nie jest łapany (`obsluz` łapie tylko `RangeError`), więc backend kończy się kodem 255. Host widzi EOF, restartuje go, i tak cztery razy:

```console
$ ./host/host /tmp/samotny_b/backend 10 2 2>&1 | grep "^\[host\]\|^klatek"
[host] backend pid 26151, segment /grf-26148, gniazdo /tmp/grf-26148.sock
[host] backend 26151 zakończony, kod 255
[host] restart: backend pid 26152, ponawiam od klatki 0
[host] backend 26152 zakończony, kod 255
[host] restart: backend pid 26153, ponawiam od klatki 0
[host] backend 26153 zakończony, kod 255
[host] restart: backend pid 26154, ponawiam od klatki 0
[host] backend 26154 zakończony, kod 255
[host] za dużo awarii, koniec
klatek: 0 (1280x720, promień 2), błędy: 0, restarty: 4, 725.23 ms/klatkę
```

Host kończy się kodem 1. Stderr backendu zawiera za każdym razem `Unhandled exception: Invalid argument(s): Couldn't resolve native function 'fl_rozmyj' in 'package:silnik_obrazu/src/filtry_ffi.dart' : Failed to load dynamic library '../lib/libfiltry.dylib' relative to '/tmp/samotny_b/backend' ...`. Restartowanie nie ma tu sensu, bo błąd jest w instalacji, a nie przejściowy. Ćwiczenie 3 to poprawia.

</details>

### Ćwiczenie 2: Trzy klatki w drodze (Znajdź błąd)

„Optymalizacja”: żeby backend nigdy nie czekał, ktoś zmienił w hoście warunek na `nastepna - potwierdzona < 3`:

```console
$ ./host_cw2 silnik_obrazu/build/cli/macos_arm64/bundle/bin/backend 60 4 2>/dev/null
klatek: 60 (1280x720, promień 4), błędy: 58, restarty: 0, 26.77 ms/klatkę
```

Skąd 58 błędów i dlaczego nie 60?

<details><summary>Odpowiedź</summary>

Buforów są dwa, a klatka `k` leży w buforze `k % 2`. Przy trzech klatkach w drodze host renderuje klatkę `k+2` do **tego samego** bufora co `k`, zanim odbierze i zweryfikuje wynik `k`. Zależnie od wyścigu nadpisuje albo jeszcze nieprzetworzone wejście (backend rozmywa już klatkę `k+2`, a odpowiada jako `k`), albo wynik, zanim host go porówna. Weryfikacja wtedy zawodzi. Dwie ostatnie klatki są poprawne, bo po nich nie ma już kolejnych, które mogłyby nadpisać bufor. Stąd 58, a nie 60.

Zasada: liczba klatek w drodze ≤ liczba buforów, a właścicielem bufora jest ten, kto ostatnio dostał komunikat z jego indeksem. Chcesz więcej równoległości? Zwiększ `liczba_buforow` w nagłówku (i rozmiar segmentu), a nie tylko limit w pętli. Nagłówek z [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md) już ma na to pole.

</details>

### Ćwiczenie 3: Szybka porażka zamiast restartów (Przepisz idiomatycznie)

Zmień backend i hosta tak, żeby brak biblioteki natywnej (ćwiczenie 1) był wykrywany **przy starcie**, a host go **nie** restartował.

<details><summary>Rozwiązanie referencyjne</summary>

Backend wywołuje tanią funkcję natywną na początku `main` i kończy się kodem `69` (`EX_UNAVAILABLE` z `<sysexits.h>`), jeśli to się nie uda:

```dart
  final [nazwaSegmentu, sciezkaGniazda] = args;
  // Fail fast: pierwsze wywołanie FFI ładuje bibliotekę — zrób je od razu.
  try {
    sprawdzBiblioteke();
  } on ArgumentError catch (e) {
    log('brak biblioteki natywnej: ${'${e.message}'.split(' : ').last}');
    exit(69); // EX_UNAVAILABLE z <sysexits.h>: restart nic nie da
  }
```

```dart
void sprawdzBiblioteke() {
  final px = malloc<Uint8>(4);
  try {
    jasnoscX100C(px, 1, 1);
  } finally {
    malloc.free(px);
  }
}
```

(Do importów dochodzą `dart:ffi` i `package:ffi/ffi.dart`.) Host w `uruchom` sprawdza w pętli łączenia, czy backend nie umarł, zamiast czekać 5 sekund na `connect`:

```c
    b->fd = socket(AF_UNIX, SOCK_STREAM, 0);
    if (connect(b->fd, (struct sockaddr *)&a, sizeof a) == 0) return 0;
    close(b->fd);
    int status; /* backend umarł, zanim zrobił bind? nie czekaj 5 s */
    if (waitpid(b->pid, &status, WNOHANG) == b->pid) {
      int kod = WIFEXITED(status) ? WEXITSTATUS(status) : -1;
      fprintf(stderr, "[host] backend %d zakończył się przed połączeniem, kod %d\n", b->pid, kod);
      b->pid = -1;
      return kod;
    }
```

W pętli restartu `opisz_koniec` zwraca kod wyjścia, a kod 69 przerywa restarty (`if (kod == 69) { ...; break; }`).

```console
$ ./host/host /tmp/samotny_b/backend 10 2
[backend     0.0 ms] brak biblioteki natywnej: Failed to load dynamic library '../lib/libfiltry.dylib' relative to '/tmp/samotny_b/backend': ...

[host] backend 26487 zakończył się przed połączeniem, kod 69
[host] start backendu nieudany
```

Całość trwa 0,18 s zamiast kilku restartów z odczekaniem. Komunikat mówi wprost, czego brakuje. Prawidłowa instalacja działa jak wcześniej (`klatek: 20 (1280x720, promień 2), błędy: 0, restarty: 0`). Ogólnie: rozróżniaj błędy **przejściowe** (restart pomaga) od **konfiguracyjnych** (restart tylko zaśmieca logi) i koduj je w kodzie wyjścia.

</details>

### Ćwiczenie 4: Wariant A — test we Flutterze (Zadanie)

Dodaj `silnik_obrazu` do aplikacji Flutter z modułu 3.1 i napisz test `flutter test`, który rozmywa obraz w osobnym isolate'cie (bufor `malloc`, wynik przez `TransferableTypedData`) i sprawdza, że jasność policzona w Darcie zgadza się z wersją w C.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: aplikacja/test/silnik_obrazu_test.dart
import 'dart:ffi';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:silnik_obrazu/silnik_obrazu.dart';

/// To samo, co robi backend po otrzymaniu komunikatu — tylko w isolate'cie
/// aplikacji zamiast w osobnym procesie. Wynik wraca bez kopiowania.
TransferableTypedData rozmyjWIsolacie(Uint8List rgba, int szer, int wys, int r) {
  final px = malloc<Uint8>(rgba.length);
  try {
    px.asTypedList(rgba.length).setAll(0, rgba);
    rozmyj(px, szer, wys, r);
    return TransferableTypedData.fromList([px.asTypedList(rgba.length)]);
  } finally {
    malloc.free(px);
  }
}

void main() {
  test('silnik_obrazu we Flutterze: rozmycie w isolate, jasność Dart == C', () async {
    const szer = 64, wys = 48;
    final wejscie = Uint8List(szer * wys * 4);
    for (var i = 0; i < wejscie.length; i++) {
      wejscie[i] = i % 4 == 3 ? 255 : (i * 31) % 256;
    }
    final wynik = (await Isolate.run(() => rozmyjWIsolacie(wejscie, szer, wys, 3)))
        .materialize()
        .asUint8List();

    final px = malloc<Uint8>(wynik.length);
    addTearDown(() => malloc.free(px));
    px.asTypedList(wynik.length).setAll(0, wynik);
    expect(jasnoscX100(Uint32List.sublistView(wynik)), jasnoscX100C(px, szer, wys));
    expect(wynik, isNot(equals(wejscie)));
  });
}
```

```console
$ flutter pub add "silnik_obrazu@{path: ../silnik_obrazu}" ffi
$ flutter analyze
No issues found! (ran in 1.2s)
$ flutter test
00:00 +0: loading /sciezka/projekt/aplikacja/test/silnik_obrazu_test.dart
00:00 +0: silnik_obrazu we Flutterze: rozmycie w isolate, jasność Dart == C
00:00 +1: All tests passed!
```

`rozmyjWIsolacie` to w praktyce ciało pętli backendu z sekcji 4, tylko z buforem `malloc` zamiast segmentu i `TransferableTypedData` zamiast komunikatu `gotowe`. W aplikacji umieść tę funkcję w workerze z 3.1, a wynik pokaż przez `pikseleDoObrazu`. Hak pakietu `silnik_obrazu` uruchamia się w `flutter test` i `flutter build` bez żadnej konfiguracji. To ten sam mechanizm, który w 3.1 umieścił bibliotekę w `Contents/Frameworks`.

</details>

---

**Poprzedni moduł:** [3.2 Debugowanie i profilowanie na styku](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)

Koniec tutorialu. Wróć do [README](../README.md), żeby jeszcze raz przejrzeć sekcję „Którą drogę wybrać”, tym razem z wiedzą, ile kosztuje każda z dróg.
