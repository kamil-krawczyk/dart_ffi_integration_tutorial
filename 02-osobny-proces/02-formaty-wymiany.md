---
id: "2.2"
title: "Formaty wymiany danych"
difficulty: "advanced"
section: "02-osobny-proces"
prerequisites:
  - "Dart jako osobny proces backendu"
  - "dart:math i dart:typed_data"
  - "dart:convert"
---

# 2.2 Formaty wymiany danych

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [2.1 Dart jako osobny proces backendu](01-backend-jako-proces.md) (transport i ramkowanie), [typowane listy, widoki i `ByteData`](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md), [dart:convert](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/05-dart-convert.md)
- **Cele nauki:**
  1. Przenosić tę samą wiadomość (siatkę trójkątów i wynik obliczeń) między C a Dartem w czterech formatach: JSON, własnym binarnym, Protocol Buffers i FlatBuffers.
  2. Projektować własny format binarny tak, żeby Dart mógł czytać tablice liczb **widokiem**, bez kopiowania: wyrównanie, kolejność bajtów, wersja, walidacja.
  3. Generować kod z jednego schematu dla obu stron (`protoc` + `protoc_plugin` + `protobuf-c`, `flatc` + `flatcc`) i rozumieć, co naprawdę znaczy „zero-copy” w Darcie, a co w C.
  4. Mierzyć koszt formatu (rozmiar, kodowanie, dekodowanie, dostęp) zamiast zgadywać, i wybrać format do własnego backendu.

---

Moduł [2.1](01-backend-jako-proces.md) dał nam **ramki**: wiemy, gdzie zaczyna się i kończy wiadomość. Ten moduł dotyczy tego, **co jest w środku ramki**. Dla backendu aplikacji graficznej ładunek to zwykle duże tablice liczb (wierzchołki, indeksy, piksele) plus garść metadanych. Format decyduje o trzech rzeczach: ile bajtów przechodzi przez gniazdo, ile czasu procesor spędza na kodowaniu, i czy odbiorca może używać danych **na miejscu**, bez przepisywania ich do własnych struktur.

Najważniejsza obserwacja z pomiarów na końcu modułu: dla dużych tablic liczb **własny format z widokami** jest w Darcie o rząd wielkości szybszy od wszystkiego innego, a protobuf jest najlepszy dla małych, często zmieniających się wiadomości sterujących. W praktyce wiele aplikacji używa **dwóch** formatów: protobuf lub JSON na komunikaty sterujące, surowe bloki binarne (albo pamięć współdzielona z modułu [2.3](03-pamiec-wspoldzielona.md)) na dane.

---

## 1. Wspólny przykład: siatka trójkątów

Host (frontend w C) wysyła **siatkę**: nazwę, kolor, płaską tablicę wierzchołków `x,y,z,x,y,z,…` (`float`) i tablicę indeksów (`uint32`, po trzy na trójkąt). Backend w Darcie liczy **prostopadłościan otaczający** (*bounding box*) i **pole powierzchni**, po czym odsyła **wynik**. Ta sama para wiadomości przejdzie przez cztery formaty.

Model po stronie Darta nie zależy od formatu. Listy są typowane interfejsem `List<double>`, bo każdy format daje inną implementację listy — i to jest jedna z rzeczy, które zmierzymy.

```dart
// plik: lib/model.dart
import 'dart:math' as math;

/// Siatka trójkątów niezależna od formatu wymiany.
/// Listy są typowane interfejsem (`List<double>`), bo różne formaty dają
/// różne implementacje: `Float32List` (widok), `PbList`, leniwa lista FlatBuffers.
final class Siatka {
  Siatka(this.nazwa, this.kolor, this.wierzcholki, this.indeksy);
  final String nazwa;
  final int kolor; // 0xRRGGBBAA
  final List<double> wierzcholki; // x,y,z,x,y,z,...
  final List<int> indeksy; // po 3 na trójkąt
}

typedef Wek3 = ({double x, double y, double z});

final class Wynik {
  Wynik(this.nazwa, this.min, this.max, this.pole, this.trojkaty);
  final String nazwa;
  final Wek3 min, max;
  final double pole;
  final int trojkaty;

  @override
  String toString() =>
      '$nazwa: min=(${_g(min)}) max=(${_g(max)}) '
      'pole=${_liczba(pole)} trojkaty=$trojkaty';
  static String _g(Wek3 v) => '${_liczba(v.x)},${_liczba(v.y)},${_liczba(v.z)}';
  static String _liczba(double d) =>
      d == d.truncateToDouble() ? d.toInt().toString() : d.toString();
}

/// Obliczenie po stronie backendu: prostopadłościan otaczający i pole powierzchni.
Wynik oblicz(Siatka s) {
  final v = s.wierzcholki;
  var (minX, minY, minZ) = (double.infinity, double.infinity, double.infinity);
  var (maxX, maxY, maxZ) = (
    -double.infinity,
    -double.infinity,
    -double.infinity,
  );
  for (var i = 0; i < v.length; i += 3) {
    minX = math.min(minX, v[i]);
    minY = math.min(minY, v[i + 1]);
    minZ = math.min(minZ, v[i + 2]);
    maxX = math.max(maxX, v[i]);
    maxY = math.max(maxY, v[i + 1]);
    maxZ = math.max(maxZ, v[i + 2]);
  }
  final ix = s.indeksy;
  var pole = 0.0;
  for (var t = 0; t < ix.length; t += 3) {
    final a = 3 * ix[t], b = 3 * ix[t + 1], c = 3 * ix[t + 2];
    final ux = v[b] - v[a], uy = v[b + 1] - v[a + 1], uz = v[b + 2] - v[a + 2];
    final wx = v[c] - v[a], wy = v[c + 1] - v[a + 1], wz = v[c + 2] - v[a + 2];
    final cx = uy * wz - uz * wy,
        cy = uz * wx - ux * wz,
        cz = ux * wy - uy * wx;
    pole += 0.5 * math.sqrt(cx * cx + cy * cy + cz * cz);
  }
  return Wynik(
    s.nazwa,
    (x: minX, y: minY, z: minZ),
    (x: maxX, y: maxY, z: maxZ),
    pole,
    ix.length ~/ 3,
  );
}

/// Kodek jednego formatu: obie wiadomości w obie strony.
abstract interface class Kodek {
  String get nazwa;
  List<int> kodujSiatke(Siatka s);
  Siatka dekodujSiatke(List<int> bajty);
  List<int> kodujWynik(Wynik w);
  Wynik dekodujWynik(List<int> bajty);
}
```

Transport celowo upraszczamy do **jednej wiadomości na stdin i jednej na stdout** — protokół z ramkami, identyfikatorami żądań i gniazdem jest w [2.1](01-backend-jako-proces.md). Backend:

```dart
// plik: bin/oblicz.dart
// Backend: czyta siatkę ze stdin, liczy, odsyła wynik na stdout (log na stderr).
import 'dart:io';
import 'dart:typed_data';

import 'package:formaty/kodeki.dart';

Future<void> main(List<String> args) async {
  final kodek = kodeki[args.single]!;
  final bufor = BytesBuilder(copy: false);
  await stdin.forEach(bufor.add);
  final Uint8List wejscie = bufor.takeBytes();

  final siatka = kodek.dekodujSiatke(wejscie);
  final wynik = oblicz(siatka);
  stderr.writeln(
    '[Dart] ${kodek.nazwa}: ${siatka.wierzcholki.length ~/ 3} '
    'wierzcholkow (${siatka.wierzcholki.runtimeType}), '
    '${wejscie.length} bajtow wejscia',
  );
  stdout.add(kodek.kodujWynik(wynik));
  await stdout.flush();
}
```

```dart
// plik: lib/kodeki.dart
import 'kodek_bin.dart';
import 'kodek_fb.dart';
import 'kodek_json.dart';
import 'kodek_pb.dart';
import 'model.dart';

export 'model.dart';

const kodeki = <String, Kodek>{
  'json': KodekJson(),
  'bin': KodekBin(),
  'pb': KodekProtobuf(),
  'fb': KodekFlatBuffers(),
};
```

Po stronie C jest jeden program `klient` z dwoma trybami: `generuj <format> [n]` buduje płaską siatkę n×n (krok 1, `z = 0`) i wypisuje ją na stdout, a `czytaj <format>` czyta wynik ze stdin. Wspólna część:

```c
// plik: c/klient.c (początek)
// Strona C: generuje siatkę w wybranym formacie (stdout) i czyta wynik (stdin).
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "siatka.pb-c.h"     // protobuf-c
#include "siatka_builder.h"  // flatcc (zapis)
#include "siatka_verifier.h" // flatcc (weryfikacja)

#define NAZWA "plaszczyzna"
#define KOLOR 0x3366CCFFu

// --- wspólne: siatka n×n wierzchołków na płaszczyźnie z=0, krok 1 ---
typedef struct {
  uint32_t nv, ni;   // liczba wierzchołków i indeksów
  float *xyz;        // 3*nv
  uint32_t *idx;     // ni
} siatka;

static siatka zbuduj(uint32_t n) {
  siatka s = {n * n, (n - 1) * (n - 1) * 6, NULL, NULL};
  s.xyz = malloc(sizeof(float) * 3 * s.nv);
  s.idx = malloc(sizeof(uint32_t) * s.ni);
  for (uint32_t y = 0; y < n; y++)
    for (uint32_t x = 0; x < n; x++) {
      float *v = &s.xyz[3 * (y * n + x)];
      v[0] = (float)x; v[1] = (float)y; v[2] = 0.0f;
    }
  uint32_t *p = s.idx;
  for (uint32_t y = 0; y + 1 < n; y++)
    for (uint32_t x = 0; x + 1 < n; x++) {
      uint32_t a = y * n + x, b = a + 1, c = a + n, d = c + 1;
      *p++ = a; *p++ = b; *p++ = c;
      *p++ = b; *p++ = d; *p++ = c;
    }
  return s;
}

static uint8_t *wczytaj_stdin(size_t *dl) {
  size_t poj = 1 << 16, n = 0, r;
  uint8_t *buf = malloc(poj);
  while ((r = fread(buf + n, 1, poj - n, stdin)) > 0) {
    n += r;
    if (n == poj) buf = realloc(buf, poj *= 2);
  }
  *dl = n;
  return buf;
}
```

Funkcje dla poszczególnych formatów pokazują kolejne sekcje, a `main` — sekcja 6.

---

## 2. JSON: punkt odniesienia

JSON jest wygodny do debugowania (widać go w logu) i nie wymaga niczego poza `dart:convert`. Szczegóły API zna już [moduł o dart:convert](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/05-dart-convert.md); tu ważne są dwie rzeczy specyficzne dla danych liczbowych.

```dart
// plik: lib/kodek_json.dart
import 'dart:convert';

import 'model.dart';

final class KodekJson implements Kodek {
  const KodekJson();
  @override
  String get nazwa => 'json';

  // Fuzja kodera JSON i UTF-8: bez pośredniego Stringa.
  static final _koder = JsonUtf8Encoder();
  static final _dekoder = utf8.decoder.fuse(json.decoder);

  @override
  List<int> kodujSiatke(Siatka s) => _koder.convert({
    'nazwa': s.nazwa,
    'kolor': s.kolor,
    'wierzcholki': s.wierzcholki,
    'indeksy': s.indeksy,
  });

  @override
  Siatka dekodujSiatke(List<int> bajty) {
    final m = _dekoder.convert(bajty) as Map<String, Object?>;
    return Siatka(
      m['nazwa'] as String,
      m['kolor'] as int,
      // JSON nie odróżnia 1 od 1.0: liczby całkowite przychodzą jako int!
      [for (final x in m['wierzcholki'] as List) (x as num).toDouble()],
      (m['indeksy'] as List).cast<int>(),
    );
  }

  @override
  List<int> kodujWynik(Wynik w) => _koder.convert({
    'nazwa': w.nazwa,
    'min': [w.min.x, w.min.y, w.min.z],
    'max': [w.max.x, w.max.y, w.max.z],
    'pole': w.pole,
    'trojkaty': w.trojkaty,
  });

  @override
  Wynik dekodujWynik(List<int> bajty) {
    final m = _dekoder.convert(bajty) as Map<String, Object?>;
    Wek3 w3(Object? l) {
      final x = (l as List).map((e) => (e as num).toDouble()).toList();
      return (x: x[0], y: x[1], z: x[2]);
    }

    return Wynik(
      m['nazwa'] as String,
      w3(m['min']),
      w3(m['max']),
      (m['pole'] as num).toDouble(),
      m['trojkaty'] as int,
    );
  }
}
```

Po stronie C wygenerowanie JSON-a to kilka `sprintf`ów. Parsowanie to już osobna biblioteka (cJSON, yyjson, jsmn) — dlatego w naszym kliencie tryb `czytaj json` po prostu wypisuje odpowiedź.

```c
// plik: c/klient.c (JSON)
// --- JSON: tylko generowanie (parsowanie w C wymaga biblioteki, np. cJSON) ---
static uint8_t *json_siatka(const siatka *s, size_t *dl) {
  size_t poj = 64 + 48 * (size_t)s->nv + 12 * (size_t)s->ni, n = 0;
  char *b = malloc(poj);
  n += sprintf(b + n, "{\"nazwa\":\"%s\",\"kolor\":%u,\"wierzcholki\":[", NAZWA, KOLOR);
  for (uint32_t i = 0; i < 3 * s->nv; i++)
    n += sprintf(b + n, i ? ",%.9g" : "%.9g", s->xyz[i]);  // %.9g: float bez strat
  n += sprintf(b + n, "],\"indeksy\":[");
  for (uint32_t i = 0; i < s->ni; i++) n += sprintf(b + n, i ? ",%u" : "%u", s->idx[i]);
  n += sprintf(b + n, "]}");
  *dl = n;
  return (uint8_t *)b;
}
```

> **Pułapka:** `printf("%g")` wypisuje `0.0f` jako `0`, a `jsonDecode` zamienia `0` na `int`. Rzutowanie listy przez `.cast<double>()` albo `as double` wybuchnie dopiero przy pierwszym całkowitym elemencie (ćwiczenie 2). Liczby z JSON-a zawsze czytaj jako `num` i konwertuj `toDouble()`.

> **Pułapka:** `%g` ma domyślnie 6 cyfr znaczących — za mało dla `float` (potrzeba 9, żeby odczyt dał ten sam bit-w-bit `float`) i dużo za mało dla `double` (17). Dart koduje `double` zawsze najkrótszym napisem, który wraca do tej samej wartości, więc problem leży po stronie C.

---

## 3. Własny format binarny

Własny format to najprostsza droga do zera kopii: tablice wierzchołków i indeksów leżą w ramce dokładnie w takiej postaci, w jakiej leżą w pamięci C, więc host robi `memcpy`, a Dart nakłada **widok** `Float32List` na odebrane bajty.

Układ (wszystkie liczby little-endian, każda sekcja zaczyna się na przesunięciu podzielnym przez 4):

| Przesunięcie | Typ | Siatka | | Przesunięcie | Typ | Wynik |
|---|---|---|---|---|---|---|
| 0 | `char[4]` | `"SIAT"` | | 0 | `char[4]` | `"WYNK"` |
| 4 | `u16` | wersja = 1 | | 4 | `u16`, `u16` | wersja, flagi |
| 6 | `u16` | flagi = 0 | | 8 | `f32[3]` | min |
| 8 | `u32` | kolor | | 20 | `f32[3]` | max |
| 12 | `u32` | `nv` — liczba wierzchołków | | 32 | `f64` | pole (wyrównane do 8) |
| 16 | `u32` | `ni` — liczba indeksów | | 40 | `u32` | trójkąty |
| 20 | `u32` | `dn` — długość nazwy w bajtach | | 44 | `u32` | `dn` |
| 24 | `u8[dn]` + dopełnienie do 4 | nazwa (UTF-8) | | 48 | `u8[dn]` | nazwa |
| `offW` | `f32[3*nv]` | wierzchołki | | | | |
| `offW + 12*nv` | `u32[ni]` | indeksy | | | | |

Strona C — zapis siatki i odczyt wyniku:

```c
// plik: c/klient.c (format własny)
// --- format własny (little-endian, wszystkie przesunięcia podzielne przez 4) ---
static void zapisz_u32(uint8_t *p, uint32_t v) { memcpy(p, &v, 4); } // host LE!

static uint8_t *bin_siatka(const siatka *s, size_t *dl) {
  uint32_t dn = (uint32_t)strlen(NAZWA), dn4 = (dn + 3) & ~3u;
  size_t n = 24 + dn4 + 12 * (size_t)s->nv + 4 * (size_t)s->ni;
  uint8_t *b = calloc(1, n);
  memcpy(b, "SIAT", 4);
  b[4] = 1; b[5] = 0; b[6] = 0; b[7] = 0;   // wersja=1, flagi=0
  zapisz_u32(b + 8, KOLOR);
  zapisz_u32(b + 12, s->nv);
  zapisz_u32(b + 16, s->ni);
  zapisz_u32(b + 20, dn);
  memcpy(b + 24, NAZWA, dn);                 // + dopełnienie zerami do 4
  memcpy(b + 24 + dn4, s->xyz, 12 * (size_t)s->nv);
  memcpy(b + 24 + dn4 + 12 * (size_t)s->nv, s->idx, 4 * (size_t)s->ni);
  *dl = n;
  return b;
}

static int bin_wynik(const uint8_t *b, size_t dl) {
  if (dl < 48 || memcmp(b, "WYNK", 4) != 0) return fprintf(stderr, "zly naglowek\n"), 1;
  uint16_t wersja; memcpy(&wersja, b + 4, 2);
  if (wersja != 1) return fprintf(stderr, "nieznana wersja %u\n", wersja), 1;
  float mn[3], mx[3]; double pole; uint32_t troj, dn;
  memcpy(mn, b + 8, 12); memcpy(mx, b + 20, 12);
  memcpy(&pole, b + 32, 8); memcpy(&troj, b + 40, 4); memcpy(&dn, b + 44, 4);
  if (48 + (size_t)dn > dl) return fprintf(stderr, "uciete dane\n"), 1;
  printf("%.*s: min=(%g,%g,%g) max=(%g,%g,%g) pole=%g trojkaty=%u\n", (int)dn,
         (const char *)b + 48, mn[0], mn[1], mn[2], mx[0], mx[1], mx[2], pole, troj);
  return 0;
}
```

Odczyt pól przez `memcpy` zamiast rzutowania `*(uint32_t *)(b + 8)` nie jest pedanterią: rzutowanie wskaźnika na niewyrównany adres to w C zachowanie niezdefiniowane, a `memcpy` o stałym rozmiarze kompilator i tak zamienia na jedną instrukcję `ldr`.

Strona Darta:

```dart
// plik: lib/kodek_bin.dart
import 'dart:convert';
import 'dart:typed_data';

import 'model.dart';

/// Własny format binarny, little-endian. Każda sekcja zaczyna się
/// na przesunięciu podzielnym przez 4 — dzięki temu można ją czytać widokiem.
///
/// Siatka: 'SIAT' u16 wersja, u16 flagi, u32 kolor, u32 nv, u32 ni, u32 dn,
///         nazwa[dn] + dopełnienie do 4, f32 xyz[3*nv], u32 idx[ni]
/// Wynik:  'WYNK' u16 wersja, u16 flagi, f32 min[3], f32 max[3], f64 pole,
///         u32 trojkaty, u32 dn, nazwa[dn]
final class KodekBin implements Kodek {
  const KodekBin();
  static const wersja = 1;
  @override
  String get nazwa => 'bin';

  @override
  Siatka dekodujSiatke(List<int> wejscie) {
    final b = wejscie is Uint8List ? wejscie : Uint8List.fromList(wejscie);
    final bd = ByteData.sublistView(b);
    if (b.length < 24 || ascii.decode(b.sublist(0, 4)) != 'SIAT') {
      throw const FormatException('zły nagłówek siatki');
    }
    final w = bd.getUint16(4, Endian.little);
    if (w != wersja) throw FormatException('nieznana wersja $w');
    final kolor = bd.getUint32(8, Endian.little);
    final nv = bd.getUint32(12, Endian.little);
    final ni = bd.getUint32(16, Endian.little);
    final dn = bd.getUint32(20, Endian.little);
    final offW = 24 + ((dn + 3) & ~3);
    final offI = offW + 12 * nv;
    // Rozmiary z nagłówka to dane z zewnątrz — sprawdź je, zanim zrobisz widok.
    if (offI + 4 * ni > b.length) throw const FormatException('ucięte dane');
    return Siatka(
      utf8.decode(Uint8List.sublistView(b, 24, 24 + dn)),
      kolor,
      _float32(b, offW, 3 * nv),
      _uint32(b, offI, ni),
    );
  }

  /// Widok bez kopii, jeśli adres jest wyrównany i host jest little-endian;
  /// w przeciwnym razie kopia element po elemencie.
  static Float32List _float32(Uint8List b, int off, int n) {
    final bezwzgl = b.offsetInBytes + off;
    if (bezwzgl % 4 == 0 && Endian.host == Endian.little) {
      return b.buffer.asFloat32List(bezwzgl, n);
    }
    final bd = ByteData.sublistView(b, off, off + 4 * n);
    final wynik = Float32List(n);
    for (var i = 0; i < n; i++) {
      wynik[i] = bd.getFloat32(4 * i, Endian.little);
    }
    return wynik;
  }

  static Uint32List _uint32(Uint8List b, int off, int n) {
    final bezwzgl = b.offsetInBytes + off;
    if (bezwzgl % 4 == 0 && Endian.host == Endian.little) {
      return b.buffer.asUint32List(bezwzgl, n);
    }
    final bd = ByteData.sublistView(b, off, off + 4 * n);
    return Uint32List(n)..setAll(0, [
      for (var i = 0; i < n; i++) bd.getUint32(4 * i, Endian.little),
    ]);
  }

  @override
  Uint8List kodujSiatke(Siatka s) {
    final nazwa = utf8.encode(s.nazwa);
    final offW = 24 + ((nazwa.length + 3) & ~3);
    final nv = s.wierzcholki.length ~/ 3;
    final offI = offW + 12 * nv;
    final b = Uint8List(offI + 4 * s.indeksy.length);
    final bd = ByteData.sublistView(b);
    b.setRange(0, 4, ascii.encode('SIAT'));
    bd.setUint16(4, wersja, Endian.little);
    bd.setUint32(8, s.kolor, Endian.little);
    bd.setUint32(12, nv, Endian.little);
    bd.setUint32(16, s.indeksy.length, Endian.little);
    bd.setUint32(20, nazwa.length, Endian.little);
    b.setRange(24, 24 + nazwa.length, nazwa);
    // Na hoście little-endian widoki typowane mają już właściwą kolejność bajtów.
    b.buffer.asFloat32List(offW, 3 * nv).setAll(0, s.wierzcholki);
    b.buffer.asUint32List(offI, s.indeksy.length).setAll(0, s.indeksy);
    return b;
  }

  @override
  Uint8List kodujWynik(Wynik w) {
    final nazwa = utf8.encode(w.nazwa);
    final b = Uint8List(48 + nazwa.length);
    ByteData.sublistView(b)
      ..setUint16(4, wersja, Endian.little)
      ..setFloat32(8, w.min.x, Endian.little)
      ..setFloat32(12, w.min.y, Endian.little)
      ..setFloat32(16, w.min.z, Endian.little)
      ..setFloat32(20, w.max.x, Endian.little)
      ..setFloat32(24, w.max.y, Endian.little)
      ..setFloat32(28, w.max.z, Endian.little)
      ..setFloat64(32, w.pole, Endian.little)
      ..setUint32(40, w.trojkaty, Endian.little)
      ..setUint32(44, nazwa.length, Endian.little);
    b.setRange(0, 4, ascii.encode('WYNK'));
    b.setRange(48, b.length, nazwa);
    return b;
  }

  @override
  Wynik dekodujWynik(List<int> wejscie) {
    final b = wejscie is Uint8List ? wejscie : Uint8List.fromList(wejscie);
    final bd = ByteData.sublistView(b);
    if (b.length < 48 || ascii.decode(b.sublist(0, 4)) != 'WYNK') {
      throw const FormatException('zły nagłówek wyniku');
    }
    double f(int o) => bd.getFloat32(o, Endian.little);
    final dn = bd.getUint32(44, Endian.little);
    if (48 + dn > b.length) throw const FormatException('ucięte dane');
    return Wynik(
      utf8.decode(Uint8List.sublistView(b, 48, 48 + dn)),
      (x: f(8), y: f(12), z: f(16)),
      (x: f(20), y: f(24), z: f(28)),
      bd.getFloat64(32, Endian.little),
      bd.getUint32(40, Endian.little),
    );
  }
}
```

### Wyrównanie: dlaczego dopełnienie nazwy do 4 bajtów

Widok typowany w Darcie **wymaga** wyrównania początku do rozmiaru elementu — nie ma tu „wolniejszego, ale działającego” trybu jak w x86:

```dart
// plik: bin/wyrownanie.dart
import 'dart:typed_data';

void main() {
  final ramka = Uint8List(4 + 6 + 8); // 4 B nagłówka, 6 B nazwy, 2 floaty
  final nazwaKonczySie = 4 + 6; // 10 — niepodzielne przez 4
  try {
    ramka.buffer.asFloat32List(nazwaKonczySie, 2);
  } on ArgumentError catch (e) {
    print(e);
  }
  // Widok na kawałek bufora, który sam zaczyna się „krzywo”:
  final kawalek = Uint8List.sublistView(ramka, 2); // offsetInBytes == 2
  print('offsetInBytes: ${kawalek.offsetInBytes}');
  try {
    kawalek.buffer.asFloat32List(kawalek.offsetInBytes + 8, 2);
  } on ArgumentError catch (e) {
    print(e);
  }
}
// Oczekiwane wyjście:
// RangeError: Offset (10) must be a multiple of BYTES_PER_ELEMENT (4)
// offsetInBytes: 2
// RangeError: Offset (10) must be a multiple of BYTES_PER_ELEMENT (4)
```

Liczy się **bezwzględne** przesunięcie w `ByteBuffer`, czyli `lista.offsetInBytes + przesunięcie_w_ramce`. Dlatego `_float32` sprawdza oba składniki i ma wolną ścieżkę z kopią. Wyrównanie sekcji w samym formacie to połowa sukcesu. Druga połowa to bufor, do którego trafiła ramka. Jeśli parser ramek z [2.1](01-backend-jako-proces.md) wycina ładunek przez `Uint8List.sublistView` z większego bufora, a nagłówek ramki ma np. 9 bajtów, ładunek zaczyna się krzywo i każda siatka przechodzi ścieżką kopiującą. Projektuj nagłówek ramki tak, by miał długość podzielną przez 8.

> **Pułapka:** `asFloat32List` i `Float32List.view` używają **kolejności bajtów hosta**. Wszystkie dzisiejsze cele Darta (arm64, x64, riscv64) są little-endian, ale format zapisany jako „little-endian” i czytany widokiem jest poprawny tylko dzięki temu. Warunek `Endian.host == Endian.little` w kodeku kosztuje nic, a dokumentuje założenie.

> **Pułapka:** pola `nv`, `ni`, `dn` pochodzą od drugiego procesu. Bez sprawdzenia `offI + 4 * ni > b.length` uszkodzona ramka da `RangeError` w losowym miejscu, a w C — odczyt poza buforem. Waliduj rozmiary **przed** utworzeniem widoków, po obu stronach.

### Wersjonowanie

Pole `wersja` i `flagi` w nagłówku to minimum. Zasada, która się sprawdza: czytnik **odrzuca** nieznaną wersję i nieznane bity flag (głośny błąd), a nowe dane dopisuje się na końcu, za starymi sekcjami. Tak rozszerzamy format w ćwiczeniu 4. Wszystko poza tym — kompatybilność w przód, pola opcjonalne, nieznane pola — robisz sam. Za to właśnie płaci się, wybierając protobuf.

---

## 4. Protocol Buffers

Protobuf opisuje wiadomości w pliku `.proto`, z którego generuje się kod dla każdego języka. Liczby całkowite są kodowane jako **varinty** (małe liczby zajmują mniej bajtów), a każde pole ma numer, dzięki czemu stary czytnik pomija pola, których nie zna.

```proto
// plik: schemat/siatka.proto
syntax = "proto3";
package grafika;

message Vec3 { float x = 1; float y = 2; float z = 3; }

message Siatka {
  string nazwa = 1;
  fixed32 kolor = 2;              // 0xRRGGBBAA
  repeated float wierzcholki = 3; // x,y,z,x,y,z,... (w proto3 domyślnie packed)
  repeated uint32 indeksy = 4;    // trójkąty
}

message Wynik {
  string nazwa = 1;
  Vec3 min = 2;
  Vec3 max = 3;
  double pole = 4;
  uint32 trojkaty = 5;
}
```

`kolor` jest `fixed32`, nie `uint32`: wartość typu `0xRRGGBBAA` prawie zawsze ma ustawiony najwyższy bajt, więc varint zająłby 5 bajtów zamiast 4.

Narzędzia, które zadziałały w tym module: `protoc` 33.6 i `protoc-gen-c` z `protobuf-c` 1.5.2 (oba z `nix-shell -p protobuf protobufc`), wtyczka Darta `protoc_plugin` 25.1.0 aktywowana globalnie i pakiet `protobuf` 6.1.0.

```console
$ dart pub add protobuf:^6.1.0
$ dart pub global activate protoc_plugin 25.1.0
...
Activated protoc_plugin 25.1.0.
$ nix-shell -p protobuf protobufc --run 'protoc --version; protoc-c --version | head -2'
libprotoc 33.6
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
W0000 00:00:1796923923.683666  456810 main.cc:45] `protoc-c` is deprecated. Please use `protoc` instead!
protobuf-c 1.5.2
$ nix-shell -p protobuf protobufc --run 'protoc --dart_out=lib/gen -Ischemat schemat/siatka.proto'
protoc-gen-dart: program not found or is not executable
Please specify a program using absolute path or make sure the program is available in your PATH system variable
--dart_out: protoc-gen-dart: Plugin failed with status code 1.
$ nix-shell -p protobuf protobufc --run 'export PATH=$PATH:$HOME/.pub-cache/bin
    protoc --dart_out=lib/gen -Ischemat schemat/siatka.proto
    protoc --c_out=c -Ischemat schemat/siatka.proto'
$ ls lib/gen c
c:
siatka.pb-c.c
siatka.pb-c.h

lib/gen:
siatka.pb.dart
siatka.pbenum.dart
siatka.pbjson.dart
```

> **Pułapka:** `protoc --dart_out` szuka programu `protoc-gen-dart` w `PATH`. `dart pub global activate` instaluje go w `~/.pub-cache/bin`, którego `nix-shell` (ani CI) nie musi mieć w `PATH` — stąd błąd powyżej. `protoc --c_out` z kolei używa `protoc-gen-c` z pakietu `protobufc`; osobny program `protoc-c` jest przestarzały, co sam ogłasza.

Kodek po stronie Darta to cienka warstwa nad wygenerowanymi klasami:

```dart
// plik: lib/kodek_pb.dart
import 'gen/siatka.pb.dart' as pb;
import 'model.dart';

final class KodekProtobuf implements Kodek {
  const KodekProtobuf();
  @override
  String get nazwa => 'pb';

  @override
  List<int> kodujSiatke(Siatka s) => pb.Siatka(
    nazwa: s.nazwa,
    kolor: s.kolor,
    wierzcholki: s.wierzcholki, // kopiowane do PbList
    indeksy: s.indeksy,
  ).writeToBuffer();

  @override
  Siatka dekodujSiatke(List<int> bajty) {
    // Pełne dekodowanie: każda liczba trafia do PbList (kopia).
    final m = pb.Siatka.fromBuffer(bajty);
    return Siatka(m.nazwa, m.kolor, m.wierzcholki, m.indeksy);
  }

  @override
  List<int> kodujWynik(Wynik w) => pb.Wynik(
    nazwa: w.nazwa,
    min: pb.Vec3(x: w.min.x, y: w.min.y, z: w.min.z),
    max: pb.Vec3(x: w.max.x, y: w.max.y, z: w.max.z),
    pole: w.pole,
    trojkaty: w.trojkaty,
  ).writeToBuffer();

  @override
  Wynik dekodujWynik(List<int> bajty) {
    final m = pb.Wynik.fromBuffer(bajty);
    // Brakujące pole wiadomości daje domyślną instancję (x=y=z=0), nie null.
    return Wynik(
      m.nazwa,
      (x: m.min.x, y: m.min.y, z: m.min.z),
      (x: m.max.x, y: m.max.y, z: m.max.z),
      m.pole,
      m.trojkaty,
    );
  }
}
```

Po stronie C `protobuf-c` pozwala zakodować wiadomość **bez kopiowania tablic do struktury**: pola `wierzcholki`/`indeksy` to zwykłe wskaźniki, które ustawiamy na nasze bufory. Dekodowanie (`unpack`) zawsze alokuje nową strukturę, którą trzeba zwolnić:

```c
// plik: c/klient.c (protobuf-c)
// --- protobuf-c ---
static uint8_t *pb_siatka(const siatka *s, size_t *dl) {
  Grafika__Siatka m = GRAFIKA__SIATKA__INIT;
  m.nazwa = NAZWA;
  m.kolor = KOLOR;
  m.n_wierzcholki = 3 * (size_t)s->nv; m.wierzcholki = s->xyz;  // bez kopii
  m.n_indeksy = s->ni;                 m.indeksy = s->idx;
  *dl = grafika__siatka__get_packed_size(&m);
  uint8_t *b = malloc(*dl);
  grafika__siatka__pack(&m, b);
  return b;
}

static int pb_wynik(const uint8_t *b, size_t dl) {
  Grafika__Wynik *w = grafika__wynik__unpack(NULL, dl, b);  // alokuje!
  if (!w || !w->min || !w->max) return fprintf(stderr, "zly protobuf\n"), 1;
  printf("%s: min=(%g,%g,%g) max=(%g,%g,%g) pole=%g trojkaty=%u\n", w->nazwa,
         w->min->x, w->min->y, w->min->z, w->max->x, w->max->y, w->max->z,
         w->pole, w->trojkaty);
  grafika__wynik__free_unpacked(w, NULL);
  return 0;
}
```

W C brak zagnieżdżonej wiadomości to `NULL` (stąd `!w->min`), w Darcie — instancja domyślna z zerami i `hasMin() == false`. Ta sama wiadomość, dwa różne sposoby wyrażenia „brak”.

### Ewolucja schematu

Najmocniejsza cecha protobufa: nowa wersja hosta może dopisać pole, a stary backend dalej działa i **zachowuje** nieznane pole przy ponownym kodowaniu. Symulujemy to, doklejając ręcznie pole numer 15:

```dart
// plik: bin/ewolucja.dart
// Nowsza wersja hosta dopisuje pole nr 15 (np. „id_materialu”, varint 42),
// którego ten backend jeszcze nie zna.
import 'package:formaty/gen/siatka.pb.dart' as pb;

void main() {
  final stare = pb.Wynik(
    nazwa: 'kostka',
    pole: 6,
    trojkaty: 12,
  ).writeToBuffer();
  // Klucz pola: (numer << 3) | typ; typ 0 = varint.
  final nowe = [...stare, 15 << 3 | 0, 42];

  final w = pb.Wynik.fromBuffer(nowe);
  print('${w.nazwa}, pole=${w.pole}, trojkaty=${w.trojkaty}');
  print('nieznane pola: ${w.unknownFields.asMap().keys.toList()}');
  print('hasMin: ${w.hasMin()}, min.x=${w.min.x}');
  // Nieznane pole przetrwa ponowne zakodowanie (np. gdy backend tylko przekazuje dalej).
  print(
    'po ponownym zakodowaniu: ${w.writeToBuffer().length} == ${nowe.length}',
  );
}
// Oczekiwane wyjście:
// kostka, pole=6.0, trojkaty=12
// nieznane pola: [15]
// hasMin: false, min.x=0.0
// po ponownym zakodowaniu: 21 == 21
```

Reguły ewolucji: nigdy nie zmieniaj numeru ani typu istniejącego pola, usunięte numery oznaczaj `reserved`, nowe pola dodawaj z nowymi numerami.

> **W aplikacji graficznej:** frontend i backend często są wydawane razem, w jednej paczce — wtedy ewolucja schematu jest mniej ważna, niż się wydaje. Liczy się, gdy backend jest aktualizowany osobno (wtyczki, serwer renderujący) albo gdy dane trafiają na dysk (pliki projektu, cache).

---

## 5. FlatBuffers

FlatBuffers to format zaprojektowany pod **odczyt bez parsowania**: bufor ma tabele z przesunięciami (*vtable*), a dostęp do pola to odczyt spod wyliczonego adresu. Wektor liczb leży w buforze jako ciągły, wyrównany blok — w C dostajesz do niego zwykły wskaźnik `const float *`.

```
// plik: schemat/siatka.fbs
namespace grafika;

struct Vec3 { x: float; y: float; z: float; }

table Siatka {
  nazwa: string;
  kolor: uint32;              // 0xRRGGBBAA
  wierzcholki: [float];       // x,y,z,x,y,z,... — ciągły blok float-ów
  indeksy: [uint32];          // trójkąty
}

table Wynik {
  nazwa: string;
  min: Vec3;
  max: Vec3;
  pole: double;
  trojkaty: uint32;
}

root_type Siatka;
```

Narzędzia: `flatc` 25.12.19 (generator dla Darta, `nix-shell -p flatbuffers`), pakiet Darta `flat_buffers` 25.9.23, a dla C — `flatcc` 0.6.4 (`nix-shell -p flatcc`; generuje nagłówki, a do zapisu potrzebuje statycznej biblioteki `libflatccrt.a`). Oficjalny `flatc` generuje też C++, ale nie czyste C.

```console
$ dart pub add flat_buffers:^25.9.23
$ nix-shell -p flatbuffers flatcc --run 'flatc --version; flatcc --version'
flatc version 25.12.19
flatcc FlatBuffers schema compiler for C by dvide.com
version: 0.6.4
$ nix-shell -p flatbuffers flatcc --run 'flatc --dart -o lib/gen schemat/siatka.fbs
    flatcc -a -o c schemat/siatka.fbs'
$ ls lib/gen/siatka_grafika_generated.dart c/*.h
c/flatbuffers_common_builder.h  c/siatka.pb-c.h        c/siatka_reader.h
c/flatbuffers_common_reader.h   c/siatka_builder.h     c/siatka_verifier.h
lib/gen/siatka_grafika_generated.dart
```

Wygenerowany kod Darta dla wektora `[float]` wygląda tak (dosłownie z pliku):

```dart
  List<double>? get wierzcholki => const fb.ListReader<double>(fb.Float32Reader()).vTableGetNullable(_bc, _bcOffset, 8);
```

To jest sedno różnicy między C a Dartem. W C `grafika_Siatka_wierzcholki(t)` zwraca `const float *` wskazujący w bufor, a Dart dostaje **leniwą listę**: nic nie jest kopiowane, ale każde `lista[i]` to wywołanie czytnika, który odczytuje `float` przez `ByteData`. Odczyt jest „zero-copy”, ale nie „zero-cost”, co widać w pomiarach.

```dart
// plik: lib/kodek_fb.dart
import 'gen/siatka_grafika_generated.dart' as fbg;
import 'model.dart';

final class KodekFlatBuffers implements Kodek {
  const KodekFlatBuffers();
  @override
  String get nazwa => 'fb';

  @override
  List<int> kodujSiatke(Siatka s) => fbg.SiatkaObjectBuilder(
    nazwa: s.nazwa,
    kolor: s.kolor,
    wierzcholki: s.wierzcholki,
    indeksy: s.indeksy,
  ).toBytes();

  @override
  Siatka dekodujSiatke(List<int> bajty) {
    // Nic nie jest dekodowane z góry: obiekt i listy to leniwe widoki na bajty.
    final m = fbg.Siatka(bajty);
    return Siatka(
      m.nazwa ?? '',
      m.kolor,
      m.wierzcholki ?? const [],
      m.indeksy ?? const [],
    );
  }

  @override
  List<int> kodujWynik(Wynik w) => fbg.WynikObjectBuilder(
    nazwa: w.nazwa,
    min: fbg.Vec3ObjectBuilder(x: w.min.x, y: w.min.y, z: w.min.z),
    max: fbg.Vec3ObjectBuilder(x: w.max.x, y: w.max.y, z: w.max.z),
    pole: w.pole,
    trojkaty: w.trojkaty,
  ).toBytes();

  @override
  Wynik dekodujWynik(List<int> bajty) {
    final m = fbg.Wynik(bajty);
    final mn = m.min!, mx = m.max!;
    return Wynik(
      m.nazwa ?? '',
      (x: mn.x, y: mn.y, z: mn.z),
      (x: mx.x, y: mx.y, z: mx.z),
      m.pole,
      m.trojkaty,
    );
  }
}
```

Po stronie C zapis przez builder `flatcc`, odczyt — po **weryfikacji** — bezpośrednio z bufora:

```c
// plik: c/klient.c (FlatBuffers / flatcc)
// --- FlatBuffers (flatcc) ---
static uint8_t *fb_siatka(const siatka *s, size_t *dl) {
  flatcc_builder_t B;
  flatcc_builder_init(&B);
  grafika_Siatka_start_as_root(&B);
  grafika_Siatka_nazwa_create_str(&B, NAZWA);
  grafika_Siatka_kolor_add(&B, KOLOR);
  grafika_Siatka_wierzcholki_create(&B, s->xyz, 3 * (size_t)s->nv);
  grafika_Siatka_indeksy_create(&B, s->idx, s->ni);
  grafika_Siatka_end_as_root(&B);
  uint8_t *b = flatcc_builder_finalize_buffer(&B, dl);  // zwolnij przez free()
  flatcc_builder_clear(&B);
  return b;
}

static int fb_wynik(const uint8_t *b, size_t dl) {
  int blad = grafika_Wynik_verify_as_root(b, dl);  // obce dane: najpierw weryfikacja
  if (blad) return fprintf(stderr, "zly flatbuffer: %s\n", flatcc_verify_error_string(blad)), 1;
  grafika_Wynik_table_t w = grafika_Wynik_as_root(b);  // zero kopii: wskaźniki w bufor
  grafika_Vec3_struct_t mn = grafika_Wynik_min(w), mx = grafika_Wynik_max(w);
  printf("%s: min=(%g,%g,%g) max=(%g,%g,%g) pole=%g trojkaty=%u\n",
         grafika_Wynik_nazwa(w), mn->x, mn->y, mn->z, mx->x, mx->y, mx->z,
         grafika_Wynik_pole(w), grafika_Wynik_trojkaty(w));
  return 0;
}
```

> **Pułapka:** odczyt FlatBuffers bez weryfikacji ufa przesunięciom zapisanym w buforze. Uszkodzony lub złośliwy bufor w C to odczyt spod dowolnego adresu. `flatcc` generuje weryfikator (`*_verify_as_root`), a `package:flat_buffers` 25.9.23 **nie ma** weryfikatora: uszkodzony bufor kończy się w Darcie `RangeError`, i to dopiero przy dostępie do pola (sekcja 7). Proces Darta nie spadnie, ale błąd pojawi się w losowym miejscu obliczeń, nie przy dekodowaniu.

---

## 6. Wszystko razem: C → Dart → C

Koniec pliku `klient.c` — wybór formatu:

```c
// plik: c/klient.c (koniec)
int main(int argc, char **argv) {
  if (argc < 3) return fprintf(stderr, "uzycie: klient generuj|czytaj bin|pb|fb|json [n]\n"), 2;
  const char *tryb = argv[1], *fmt = argv[2];
  if (strcmp(tryb, "generuj") == 0) {
    siatka s = zbuduj(argc > 3 ? (uint32_t)atoi(argv[3]) : 3);
    size_t dl = 0;
    uint8_t *b = !strcmp(fmt, "bin") ? bin_siatka(&s, &dl)
               : !strcmp(fmt, "pb")  ? pb_siatka(&s, &dl)
               : !strcmp(fmt, "fb")  ? fb_siatka(&s, &dl)
               : !strcmp(fmt, "json") ? json_siatka(&s, &dl) : NULL;
    if (!b) return fprintf(stderr, "nieznany format %s\n", fmt), 2;
    fwrite(b, 1, dl, stdout);
    fprintf(stderr, "[C] %s: %u wierzcholkow, %u indeksow, %zu bajtow\n", fmt, s.nv, s.ni, dl);
    free(b); free(s.xyz); free(s.idx);
    return 0;
  }
  size_t dl;
  uint8_t *b = wczytaj_stdin(&dl);
  int wynik = !strcmp(fmt, "bin") ? bin_wynik(b, dl)
            : !strcmp(fmt, "pb")  ? pb_wynik(b, dl)
            : !strcmp(fmt, "fb")  ? fb_wynik(b, dl)
            : (fwrite(b, 1, dl, stdout), puts(""), 0);  // json: wypisz surowo
  free(b);
  return wynik;
}
```

Budowanie: `protobuf-c` linkujemy dynamicznie (flagi z `pkg-config`), a runtime `flatcc` statycznie. Backend kompilujemy AOT ([dart compile](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/02-dart-compile.md)):

```console
$ nix-shell -p protobufc flatcc pkg-config --run 'clang -O2 -Wall -o klient c/klient.c c/siatka.pb-c.c -Ic \
    $(pkg-config --cflags --libs libprotobuf-c) \
    -I$(dirname $(dirname $(which flatcc)))/include $(dirname $(dirname $(which flatcc)))/lib/libflatccrt.a'
$ dart compile exe bin/oblicz.dart -o oblicz
Generated: /sciezka/formaty/oblicz
$ for f in bin pb fb json; do ./klient generuj $f 3 | ./oblicz $f | ./klient czytaj $f; done
[C] bin: 9 wierzcholkow, 24 indeksow, 240 bajtow
[Dart] bin: 9 wierzcholkow (_Float32ArrayView), 240 bajtow wejscia
plaszczyzna: min=(0,0,0) max=(2,2,0) pole=4 trojkaty=8
[C] pb: 9 wierzcholkow, 24 indeksow, 154 bajtow
[Dart] pb: 9 wierzcholkow (PbList<double>), 154 bajtow wejscia
plaszczyzna: min=(0,0,0) max=(2,2,0) pole=4 trojkaty=8
[C] fb: 9 wierzcholkow, 24 indeksow, 264 bajtow
[Dart] fb: 9 wierzcholkow (_FbGenericList<double>), 264 bajtow wejscia
plaszczyzna: min=(0,0,0) max=(2,2,0) pole=4 trojkaty=8
[C] json: 9 wierzcholkow, 24 indeksow, 171 bajtow
[Dart] json: 9 wierzcholkow (List<double>), 171 bajtow wejscia
{"nazwa":"plaszczyzna","min":[0.0,0.0,0.0],"max":[2.0,2.0,0.0],"pole":4.0,"trojkaty":8}
```

Typ listy w logu backendu mówi wszystko: format własny dał **widok** na odebrane bajty (`_Float32ArrayView`), protobuf — skopiowaną listę `PbList`, FlatBuffers — leniwą listę `_FbGenericList`, a JSON — zwykłą listę zbudowaną element po elemencie.

To samo dla siatki 317×317 (100 489 wierzcholków, prawie 200 tys. trójkątów):

```console
$ for f in json bin pb fb; do ./klient generuj $f 317 2>&1 >/dev/null; done
[C] json: 100489 wierzcholkow, 599136 indeksow, 4467792 bajtow
[C] bin: 100489 wierzcholkow, 599136 indeksow, 3602448 bajtow
[C] pb: 100489 wierzcholkow, 599136 indeksow, 2905873 bajtow
[C] fb: 100489 wierzcholkow, 599136 indeksow, 3602472 bajtow
$ ./klient generuj fb 317 2>/dev/null | ./oblicz fb 2>/dev/null | ./klient czytaj fb
plaszczyzna: min=(0,0,0) max=(316,316,0) pole=99856 trojkaty=199712
```

Protobuf jest najmniejszy, bo indeksy (zwykle małe liczby) kodują się varintami na 1–3 bajtach zamiast 4. FlatBuffers i format własny mają prawie identyczny rozmiar — oba to „surowe tablice + mały nagłówek”. JSON z C jest tu wyjątkowo mały, bo wszystkie współrzędne są całkowite (`%.9g` wypisuje `316`, a nie `316.0`); z ułamkami urósłby do ok. 6 MiB, co pokazuje pomiar w sekcji 8.

Wszystkie cztery kodeki mają też test w obie strony (Dart → Dart), który warto trzymać w CI obok testów C ↔ Dart:

```dart
// plik: test/kodeki_test.dart
import 'dart:typed_data';

import 'package:formaty/kodeki.dart';
import 'package:test/test.dart';

void main() {
  final s = Siatka(
    'trójkąt',
    0x11223344,
    Float32List.fromList([0, 0, 0, 1, 0, 0, 0, 1, 0.5]),
    Uint32List.fromList([0, 1, 2]),
  );
  for (final k in kodeki.values) {
    test('${k.nazwa}: siatka i wynik przechodzą w obie strony', () {
      final s2 = k.dekodujSiatke(k.kodujSiatke(s));
      expect(s2.nazwa, s.nazwa);
      expect(s2.kolor, s.kolor);
      expect(s2.wierzcholki, s.wierzcholki);
      expect(s2.indeksy, s.indeksy);
      final w = oblicz(s2);
      expect(k.dekodujWynik(k.kodujWynik(w)).toString(), w.toString());
    });
  }
}
```

```console
$ dart test -r expanded
+0: loading test/kodeki_test.dart
+0: test/kodeki_test.dart: json: siatka i wynik przechodzą w obie strony
+1: test/kodeki_test.dart: bin: siatka i wynik przechodzą w obie strony
+2: test/kodeki_test.dart: pb: siatka i wynik przechodzą w obie strony
+3: test/kodeki_test.dart: fb: siatka i wynik przechodzą w obie strony
+4: All tests passed!
```

---

## 7. Uszkodzone dane

Backend dostaje bajty z innego procesu, więc musi przetrwać ucięte lub zepsute wiadomości (np. host padł w połowie zapisu). Każdy format zgłasza to inaczej:

```dart
// plik: bin/uszkodzone.dart
// Jak każdy kodek reaguje na obcięte dane — backend dostaje je z zewnątrz.
import 'package:formaty/kodeki.dart';

void main() {
  final s = Siatka(
    'trojkat',
    0xFF0000FF,
    [0, 0, 0, 1, 0, 0, 0, 1, 0],
    [0, 1, 2],
  );
  for (final k in kodeki.values) {
    final bajty = k.kodujSiatke(s);
    final uciete = bajty.sublist(0, bajty.length ~/ 2);
    try {
      final d = k.dekodujSiatke(uciete);
      // Leniwe formaty mogą „udać się” teraz i wybuchnąć dopiero przy dostępie.
      print('${k.nazwa}: zdekodowano?! wynik: ${oblicz(d)}');
    } catch (e) {
      print('${k.nazwa}: ${e.runtimeType}: ${e.toString().split('\n').first}');
    }
  }
}
// Oczekiwane wyjście:
// json: FormatException: FormatException: Unexpected end of input (at offset 54)
// bin: FormatException: FormatException: ucięte dane
// pb: InvalidProtocolBufferException: InvalidProtocolBufferException: While parsing a protocol message, the input ended unexpectedly
// fb: IndexError: RangeError (byteOffset): Index out of range: index should be less than 52: 95
```

JSON, format własny (bo sami go walidujemy) i protobuf rzucają **wyjątek formatu** — backend może go złapać, odesłać błąd i żyć dalej. FlatBuffers rzuca `RangeError`, czyli `Error`, a nie `Exception` — w Darcie to sygnał błędu programisty (zob. [wyjątki i błędy](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/04-errors/01-exceptions.md)). Jeśli backend łapie tylko `on FormatException`, zepsuty FlatBuffer go zabije.

Strona C z weryfikatorem `flatcc` i z `protobuf-c` odrzuca ucięte odpowiedzi czysto:

```console
$ ./klient generuj fb 3 2>/dev/null | ./oblicz fb 2>/dev/null | head -c 40 | ./klient czytaj fb; echo "kod=$?"
zly flatbuffer: table size out of range
kod=1
$ ./klient generuj pb 3 2>/dev/null | ./oblicz pb 2>/dev/null | head -c 10 | ./klient czytaj pb; echo "kod=$?"
zly protobuf
kod=1
$ ./klient generuj bin 3 2>/dev/null | head -c 100 | ./oblicz bin 2>&1 | head -3
Unhandled exception:
FormatException: ucięte dane
#0      KodekBin.dekodujSiatke (package:formaty/kodek_bin.dart:36)
```

> **W aplikacji graficznej:** ramkowanie z [2.1](01-backend-jako-proces.md) gwarantuje, że do kodeka trafia **cała** ramka, więc ucięte dane zdarzają się rzadko. Zepsute dane — już nie: błąd w hoście, niezgodne wersje schematu, przesunięcie o bajt w parserze ramek. Pętla obsługi żądań w backendzie powinna łapać błędy dekodowania per żądanie i odsyłać odpowiedź z błędem zamiast kończyć proces.

---

## 8. Pomiar: rozmiar, kodowanie, dekodowanie, dostęp

Mierzymy po stronie Darta, w programie skompilowanym AOT, dla siatki 317×317 z ułamkowym `z`. „Dekoduj” to samo wywołanie `dekodujSiatke`, a „dekoduj+oblicz” obejmuje też przejście obliczeń po wszystkich danych — dla formatów leniwych dopiero ta kolumna jest uczciwa.

```dart
// plik: bin/pomiar.dart
// Pomiar: kodowanie, rozmiar, dekodowanie i dekodowanie+obliczenie dla siatki n×n.
import 'dart:typed_data';

import 'package:formaty/kodeki.dart';

Siatka zbuduj(int n) {
  final v = Float32List(3 * n * n);
  for (var y = 0; y < n; y++) {
    for (var x = 0; x < n; x++) {
      final i = 3 * (y * n + x);
      v[i] = x.toDouble();
      v[i + 1] = y.toDouble();
      v[i + 2] = ((x * 7 + y * 3) % 10) / 10; // trochę „prawdziwych” ułamków
    }
  }
  final ix = Uint32List(6 * (n - 1) * (n - 1));
  var p = 0;
  for (var y = 0; y + 1 < n; y++) {
    for (var x = 0; x + 1 < n; x++) {
      final a = y * n + x, b = a + 1, c = a + n, d = c + 1;
      ix
        ..[p++] = a
        ..[p++] = b
        ..[p++] = c
        ..[p++] = b
        ..[p++] = d
        ..[p++] = c;
    }
  }
  return Siatka('plaszczyzna', 0x3366CCFF, v, ix);
}

/// Mediana z [razy] pomiarów w milisekundach.
double ms(void Function() f, {int razy = 11}) {
  f(); // rozgrzewka: alokacja sterty, pierwsze wywołania
  final czasy = <int>[];
  for (var i = 0; i < razy; i++) {
    final sw = Stopwatch()..start();
    f();
    czasy.add(sw.elapsedMicroseconds);
  }
  czasy.sort();
  return czasy[razy ~/ 2] / 1000;
}

void main(List<String> args) {
  final s = zbuduj(317);
  final wzorzec = oblicz(s);
  final wszystkie = args.isEmpty;
  if (wszystkie) {
    print(
      'siatka: ${s.wierzcholki.length ~/ 3} wierzcholkow, '
      '${s.indeksy.length ~/ 3} trojkatow',
    );
    print('format  rozmiar[KiB]  koduj[ms]  dekoduj[ms]  dekoduj+oblicz[ms]');
  }
  // Każdy format najlepiej mierzyć w osobnym procesie (./pomiar bin itd.),
  // żeby kolejne typy list nie zmieniały profilu wywołań w oblicz().
  for (final nazwa in wszystkie ? kodeki.keys : args) {
    final k = kodeki[nazwa]!;
    late List<int> bajty;
    late Wynik w;
    final tKod = ms(() => bajty = k.kodujSiatke(s));
    final tDek = ms(() => k.dekodujSiatke(bajty));
    final tObl = ms(() => w = oblicz(k.dekodujSiatke(bajty)));
    if ((w.pole - wzorzec.pole).abs() > 1e-6) {
      throw StateError('$nazwa: zły wynik');
    }
    String l(num x, int szer, [int miejsca = 2]) =>
        x.toStringAsFixed(miejsca).padLeft(szer);
    print(
      '${nazwa.padRight(6)}  ${l(bajty.length / 1024, 12, 0)}'
      '  ${l(tKod, 9)}  ${l(tDek, 11)}  ${l(tObl, 18)}',
    );
  }
  if (wszystkie) {
    print(
      'samo oblicz() na Float32List: ${ms(() => oblicz(s)).toStringAsFixed(2)} ms',
    );
  }
}
```

```console
$ dart compile exe bin/pomiar.dart -o pomiar
Generated: /sciezka/formaty/pomiar
$ ./pomiar
siatka: 100489 wierzcholkow, 199712 trojkatow
format  rozmiar[KiB]  koduj[ms]  dekoduj[ms]  dekoduj+oblicz[ms]
json            6139      95.52        62.28               76.39
bin             3518       0.50         0.00               22.83
pb              2838      59.90        35.05               38.70
fb              3518      28.67         0.00               35.10
samo oblicz() na Float32List: 21.35 ms
$ for f in json bin pb fb; do ./pomiar $f; done
json            6139      92.52        64.58              111.17
bin             3518       0.33         0.00               24.45
pb              2838      52.06        34.88               46.80
fb              3518      27.92         0.00               33.93
```

Przykładowe wyjście (zależy od maszyny) — Apple Silicon, w trakcie pomiaru maszyna była obciążona innymi procesami, więc rozrzut między przebiegami sięga kilkudziesięciu procent. Wnioski są jednak stabilne:

1. **Format własny**: kodowanie to w praktyce `memcpy` (0,3–0,5 ms dla 3,5 MiB), dekodowanie — utworzenie dwóch widoków (poniżej 10 µs, stąd `0.00`). Cały czas „dekoduj+oblicz” to samo obliczenie.
2. **FlatBuffers** w Darcie: dekodowanie nic nie kosztuje, ale obliczenie na leniwej liście jest wyraźnie wolniejsze niż na `Float32List` (każdy dostęp to wywołanie czytnika i odczyt przez `ByteData`), a kodowanie kosztuje dziesiątki milisekund, bo builder zapisuje element po elemencie.
3. **Protobuf**: najmniejszy na drucie, ale kodowanie i dekodowanie kosztują po kilkadziesiąt milisekund — każda liczba przechodzi przez koder varintów i trafia do `PbList`.
4. **JSON**: największy i najwolniejszy w obie strony; przy 100 tys. wierzchołków to już kilka klatek animacji.
5. Dla porównania: przesłanie 3,5 MiB przez gniazdo uniksowe trwa rząd milisekund (pomiar w [2.1](01-backend-jako-proces.md)), więc dla dużych siatek **koszt formatu przewyższa koszt transportu**. Gdy i transport jest za drogi, zostaje pamięć współdzielona ([2.3](03-pamiec-wspoldzielona.md)) — wtedy formatem jest po prostu układ bajtów w nagłówku i tablicach, jak w naszym formacie własnym.

> **Pułapka:** mierząc kilka formatów w jednym procesie, mierzysz także historię procesu: kolejne implementacje `List<double>` trafiają do tej samej funkcji `oblicz`, a sterta rośnie. Porównuj formaty w osobnych procesach, z rozgrzewką i medianą, i zawsze mierz razem z **dostępem** do danych, nie samo „dekodowanie” formatów leniwych.

---

## 9. Który format wybrać

| Kryterium | JSON | własny binarny | Protocol Buffers | FlatBuffers |
|-----------|------|----------------|------------------|-------------|
| Duże tablice liczb w Darcie | wolno | **najszybciej** (widok `Float32List`) | kopia do `PbList` | leniwy odczyt przez `ByteData` |
| Zero-copy w C | nie | tak (`memcpy` / wskaźnik) | nie (`unpack` alokuje) | **tak**, po weryfikacji |
| Rozmiar | największy | surowe bajty | **najmniejszy** (varinty) | surowe bajty + vtable |
| Ewolucja schematu | luźna (klucze) | ręczna: wersja + flagi | **najlepsza** (numery pól, nieznane pola) | dobra (pola tylko dopisywane) |
| Walidacja uszkodzonych danych | parser | ręczna | wbudowana (`InvalidProtocolBufferException`) | weryfikator w C; **brak w Darcie** |
| Narzędzia i zależności | żadne w Darcie; biblioteka w C | żadne | `protoc` + `protoc_plugin` + `protobuf-c` | `flatc` + `flatcc` |
| Debugowanie | czytelny tekst | hexdump + opis formatu | `protoc --decode` | `flatc --json` |

Praktyczna recepta dla backendu aplikacji graficznej:

- **Komunikaty sterujące** (otwórz plik, zmień parametr, postęp, błąd): protobuf. Mały narzut, dobra ewolucja, typy po obu stronach z jednego schematu. JSON, jeśli wygoda debugowania jest ważniejsza niż rozmiar i nie chcesz dodawać generatora.
- **Duże dane** (siatki, obrazy, bufory wierzchołków): własny prosty układ binarny z wyrównaniem i wersją, przesyłany jako osobna ramka albo przez pamięć współdzieloną. W protobufie można go przenosić jako pole `bytes` — wtedy jednak dekoder kopiuje te bajty do nowego bufora, więc dla największych danych lepsza jest osobna ramka.
- **FlatBuffers** ma sens, gdy po stronie natywnej odczyt bez parsowania jest kluczowy (np. host w C/C++ czyta wielkie sceny z dysku lub z pamięci współdzielonej), a Dart tylko część danych odczytuje lub zapisuje.

> **W aplikacji graficznej:** jeśli wybierzesz wariant Flutter ([3.1](../03-flutter-i-diagnostyka/01-wariant-flutter.md)), backend i UI są w jednym procesie i formatu wymiany między nimi w ogóle nie ma: isolate'y przekazują `TransferableTypedData`, a biblioteki C dostają wskaźniki przez FFI. Formaty z tego modułu wracają wtedy tylko na granicy plików i sieci.

## Ściągawka

| Format | Po stronie C | Po stronie Darta | Na co uważać |
|--------|--------------|------------------|--------------|
| JSON | generowanie `printf`em; parsowanie wymaga biblioteki (np. cJSON) | `dart:convert`, bez zależności | 1,5–2× większy, najwolniejszy; `0` przychodzi jako `int`, nie `double` |
| własny binarny | `memcpy` struktur i tablic | `ByteData` + `asFloat32List` (widok, zero kopii) | wyrównanie do 4/8, kolejność bajtów, wersjonowanie robisz sam |
| Protocol Buffers | `protobuf-c` (generator + mała biblioteka) | `package:protobuf` + `protoc_plugin` | dekodowanie **zawsze kopiuje**; najmniejszy rozmiar (varinty); dobra ewolucja schematu |
| FlatBuffers | `flatcc` (nagłówki + mała biblioteka), dostęp przez wskaźniki | `package:flat_buffers` + `flatc --dart` | w Darcie „zero-copy” = leniwe odczyty przez `ByteData`, nie `Float32List`; brak weryfikatora w Darcie |

---

## Podsumowanie

1. Format ładunku decyduje o tym, czy Dart może używać danych na miejscu. Tylko układ binarny z wyrównanymi sekcjami daje prawdziwy widok `Float32List` bez kopii.
2. Widoki typowane wymagają wyrównania **bezwzględnego** przesunięcia w `ByteBuffer` (`offsetInBytes + offset`) i zakładają kolejność bajtów hosta. Sprawdzaj oba warunki i miej ścieżkę zapasową z kopią.
3. Rozmiary z nagłówka to dane z zewnątrz: waliduj je przed utworzeniem widoku, po obu stronach.
4. JSON: liczby całkowite przychodzą jako `int`, więc czytaj je jako `num` i wołaj `toDouble()`; po stronie C `%g` gubi precyzję `float` — używaj `%.9g`.
5. Protobuf (`protobuf` 6.1.0 + `protoc_plugin` 25.1.0, `protobuf-c` 1.5.2) daje najmniejsze wiadomości i najlepszą ewolucję schematu, ale dekodowanie w Darcie zawsze kopiuje dane do obiektów.
6. FlatBuffers (`flatc` 25.12.19 + `flat_buffers` 25.9.23, `flatcc` 0.6.4) to w C prawdziwe zero-copy po weryfikacji. W Darcie to leniwe listy czytane przez `ByteData`, bez weryfikatora, a uszkodzony bufor daje `RangeError` (błąd, nie wyjątek).
7. Mierz w AOT, w osobnych procesach, z dostępem do danych. Dla dużych siatek koszt formatu łatwo przewyższa koszt transportu.

---

## Ćwiczenia

### Ćwiczenie 1: Ile bajtów? (Przewidź wynik)

Co wypisze program? Zwróć uwagę na pierwszą linię — w proto3 pola z wartością domyślną „nie są przesyłane”.

```dart
// plik: bin/cw1.dart
import 'package:formaty/gen/siatka.pb.dart' as pb;

void main() {
  print(pb.Wynik(pole: 0, trojkaty: 0).writeToBuffer().length);
  print(pb.Vec3(x: 1).writeToBuffer().length);
  print(pb.Siatka(indeksy: [1, 2, 300]).writeToBuffer().length);
  final w = pb.Wynik.fromBuffer(<int>[]);
  print('"${w.nazwa}" ${w.hasMin()} ${w.min.x}');
}
```

<details><summary>Odpowiedź</summary>

```
11
5
6
"" false 0.0
```

- **11**, a nie 0. `package:protobuf` 6.1.0 zapisuje pola, które zostały **jawnie ustawione**, nawet na wartość domyślną: `pole` to klucz + 8 bajtów `double` (9 B), `trojkaty` to klucz + varint `0` (2 B). `protobuf-c` 1.5.2 dla tej samej wiadomości z zerami zwraca z `get_packed_size` wartość 0 — sprawdziliśmy to krótkim programem w C. Obie strony odczytają obie wersje tak samo, ale nie zakładaj, że rozmiar zakodowanej wiadomości jest identyczny w różnych implementacjach (np. przy porównywaniu bajtów w testach lub liczeniu skrótów).
- **5**: klucz pola 1 (1 B) + `float` (4 B). `y` i `z` nie były ustawiane, więc nie są zapisane.
- **6**: klucz pola 4 (1 B) + długość bloku *packed* (1 B) + varinty `1` (1 B), `2` (1 B), `300` (2 B).
- Pusta wiadomość jest poprawna: wszystkie pola mają wartości domyślne, a pole wiadomości `min` to instancja domyślna, z `hasMin() == false`.

</details>

### Ćwiczenie 2: Suma, która nie chce się policzyć (Znajdź błąd)

Backend czyta wierzchołki z JSON-a wygenerowanego przez hosta w C. Program wypisuje pierwszą linię, a potem pada. Dlaczego, i dlaczego dopiero w `sumaX`, a nie w linii z `cast`?

```dart
// plik: bin/cw2.dart
import 'dart:convert';

double sumaX(List<double> xyz) {
  var s = 0.0;
  for (var i = 0; i < xyz.length; i += 3) {
    s += xyz[i];
  }
  return s;
}

void main() {
  // Host w C wypisał wierzchołki przez printf("%g") — tak samo zrobiłby to każdy koder JSON.
  const odHosta = '{"wierzcholki":[0.5,0,0, 1,0,0, 2.5,1,0]}';
  final m = jsonDecode(odHosta) as Map<String, Object?>;
  final xyz = (m['wierzcholki'] as List).cast<double>(); // „rzutujemy” listę
  print('wczytano ${xyz.length} liczb');
  print('suma x = ${sumaX(xyz)}');
}
// Oczekiwane wyjście:
// wczytano 9 liczb
// Unhandled exception:
// type 'int' is not a subtype of type 'double' in type cast
// #0      _CastListBase.[] (dart:_internal/cast.dart:101:46)
```

<details><summary>Odpowiedź</summary>

JSON nie ma osobnego typu dla liczb całkowitych i zmiennoprzecinkowych. `jsonDecode` zamienia `0` i `1` na `int`, a `0.5` na `double`. `cast<double>()` niczego nie konwertuje i niczego od razu nie sprawdza: zwraca **leniwy widok**, który rzutuje każdy element dopiero przy odczycie. Dlatego `length` działa, a błąd pojawia się przy `xyz[3]` (wartość `1`) wewnątrz `sumaX` — daleko od miejsca, w którym popełniono błąd. Poprawka: konwertuj każdy element jako `num`:

```dart
final xyz = [for (final x in m['wierzcholki'] as List) (x as num).toDouble()];
```

Po tej zmianie program wypisuje `suma x = 4.0`. Tak robi `KodekJson.dekodujSiatke`. Jeśli lista ma być duża, od razu zbuduj `Float32List` (`Float32List.fromList(...)`), żeby dalsze obliczenia działały na typowanej liście.

</details>

### Ćwiczenie 3: Czytnik bajt po bajcie (Przepisz idiomatycznie)

Funkcja `czytajRecznie` czyta nasz format własny, składając liczby z bajtów przesunięciami i kopiując każdą liczbę do zwykłej listy. Przepisz ją idiomatycznie: `ByteData.sublistView` dla nagłówka, widoki dla tablic, poprawne dekodowanie nazwy, walidacja. Porównaj wynik i czas w AOT.

```dart
// plik: bin/cw3.dart (wersja do przepisania)
import 'dart:typed_data';

import 'package:formaty/model.dart';

// Wersja „przed”: ręczne składanie bajtów, kopia każdej liczby, nazwa jako Latin-1.
Siatka czytajRecznie(List<int> b) {
  int u32(int o) => b[o] | b[o + 1] << 8 | b[o + 2] << 16 | b[o + 3] << 24;
  double f32(int o) {
    final bd = ByteData(4);
    for (var i = 0; i < 4; i++) {
      bd.setUint8(i, b[o + i]);
    }
    return bd.getFloat32(0, Endian.little);
  }

  final nv = u32(12), ni = u32(16), dn = u32(20);
  final offW = 24 + ((dn + 3) & ~3);
  final xyz = <double>[];
  for (var i = 0; i < 3 * nv; i++) {
    xyz.add(f32(offW + 4 * i));
  }
  final idx = <int>[];
  for (var i = 0; i < ni; i++) {
    idx.add(u32(offW + 12 * nv + 4 * i));
  }
  return Siatka(String.fromCharCodes(b.sublist(24, 24 + dn)), u32(8), xyz, idx);
}
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3.dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:formaty/kodek_bin.dart';
import 'package:formaty/model.dart';

// Wersja „przed”: ręczne składanie bajtów, kopia każdej liczby, nazwa jako Latin-1.
Siatka czytajRecznie(List<int> b) {
  int u32(int o) => b[o] | b[o + 1] << 8 | b[o + 2] << 16 | b[o + 3] << 24;
  double f32(int o) {
    final bd = ByteData(4);
    for (var i = 0; i < 4; i++) {
      bd.setUint8(i, b[o + i]);
    }
    return bd.getFloat32(0, Endian.little);
  }

  final nv = u32(12), ni = u32(16), dn = u32(20);
  final offW = 24 + ((dn + 3) & ~3);
  final xyz = <double>[];
  for (var i = 0; i < 3 * nv; i++) {
    xyz.add(f32(offW + 4 * i));
  }
  final idx = <int>[];
  for (var i = 0; i < ni; i++) {
    idx.add(u32(offW + 12 * nv + 4 * i));
  }
  return Siatka(String.fromCharCodes(b.sublist(24, 24 + dn)), u32(8), xyz, idx);
}

// Wersja „po”: ByteData.sublistView na nagłówek, widoki na dane, utf8, walidacja.
Siatka czytajWidokami(Uint8List b) {
  final bd = ByteData.sublistView(b);
  if (b.length < 24 || ascii.decode(b.sublist(0, 4)) != 'SIAT') {
    throw const FormatException('zły nagłówek');
  }
  int u32(int o) => bd.getUint32(o, Endian.little);
  final nv = u32(12), ni = u32(16), dn = u32(20);
  final offW = 24 + ((dn + 3) & ~3), offI = offW + 12 * nv;
  if (offI + 4 * ni > b.length) throw const FormatException('ucięte dane');
  final baza = b.offsetInBytes;
  assert(baza % 4 == 0 && Endian.host == Endian.little);
  return Siatka(
    utf8.decode(Uint8List.sublistView(b, 24, 24 + dn)),
    u32(8),
    b.buffer.asFloat32List(baza + offW, 3 * nv),
    b.buffer.asUint32List(baza + offI, ni),
  );
}

void main() {
  final n = 317, xyz = Float32List(3 * n * n), idx = Uint32List(6 * n);
  for (var i = 0; i < xyz.length; i++) {
    xyz[i] = i * 0.25;
  }
  final bajty = const KodekBin().kodujSiatke(Siatka('łąka', 1, xyz, idx));
  for (final (opis, f) in [
    ('recznie', () => czytajRecznie(bajty)),
    ('widokami', () => czytajWidokami(bajty)),
  ]) {
    final sw = Stopwatch()..start();
    final s = f();
    final us = sw.elapsedMicroseconds;
    print(
      '$opis: nazwa=${s.nazwa} ostatni x=${s.wierzcholki[s.wierzcholki.length - 3]}'
      ' (${us >= 1000 ? '${us ~/ 1000} ms' : '$us µs'})',
    );
  }
}
```

```console
$ dart compile exe bin/cw3.dart -o cw3
Generated: /sciezka/formaty/cw3
$ ./cw3
recznie: nazwa=ÅÄka ostatni x=75366.0 (13 ms)
widokami: nazwa=łąka ostatni x=75366.0 (3 µs)
```

Przykładowe wyjście (zależy od maszyny). Co się zmieniło:

- `String.fromCharCodes` na bajtach UTF-8 traktuje każdy bajt jak osobny znak (Latin-1), więc „łąka” zamienia się w krzaki. Nazwa jest w UTF-8, więc trzeba użyć `utf8.decode`.
- Ręczne `|`/`<<` i `ByteData(4)` na każdą liczbę to setki tysięcy małych alokacji. `ByteData.sublistView` czyta nagłówek wprost, a tablice stają się widokami: czas spada z milisekund do mikrosekund.
- Doszła walidacja magii i rozmiarów. Pełna wersja z zapasową ścieżką dla niewyrównanych buforów to `KodekBin.dekodujSiatke`.
- Uwaga: widoki współdzielą pamięć z buforem ramki. Jeśli ten bufor zostanie potem ponownie użyty (np. pula buforów w parserze ramek), siatka „zmieni się pod spodem”. Wtedy skopiuj dane (`Float32List.fromList(widok)`) albo oddawaj bufor do puli dopiero po zakończeniu obliczeń.

</details>

### Ćwiczenie 4: Wersja 2 z normalnymi (Zadanie)

Rozszerz format własny o opcjonalne **normalne wierzchołków** tak, żeby nowy backend czytał zarówno stare ramki (wersja 1), jak i nowe (wersja 2):

- wersja 2 ustawia bit 0 pola `flagi`, gdy po indeksach następuje sekcja `f32 normalne[3*nv]`;
- czytnik odrzuca nieznane wersje **i nieznane bity flag**;
- normalne mają być widokiem, bez kopii;
- dopisz koder wersji 2 i sprawdź: ramka v1 → `normalne == null`, ramka v2 → normalne, ramka z flagą `0x3` → błąd.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:formaty/kodek_bin.dart';
import 'package:formaty/model.dart';

const flagaNormalne = 0x1;

/// Wersja 2: jeśli flagi mają bit 0, po indeksach jest f32 normalne[3*nv].
/// Czytnik rozumie wersje 1 i 2; nieznane bity flag to błąd, nie cisza.
(Siatka, Float32List?) dekodujV2(Uint8List b) {
  final bd = ByteData.sublistView(b);
  if (b.length < 24 || ascii.decode(b.sublist(0, 4)) != 'SIAT') {
    throw const FormatException('zły nagłówek');
  }
  final wersja = bd.getUint16(4, Endian.little);
  final flagi = bd.getUint16(6, Endian.little);
  if (wersja != 1 && wersja != 2) {
    throw FormatException('nieznana wersja $wersja');
  }
  if (flagi & ~flagaNormalne != 0) {
    throw FormatException('nieznane flagi $flagi');
  }
  int u32(int o) => bd.getUint32(o, Endian.little);
  final nv = u32(12), ni = u32(16), dn = u32(20);
  final offW = 24 + ((dn + 3) & ~3),
      offI = offW + 12 * nv,
      offN = offI + 4 * ni;
  final maNormalne = wersja == 2 && flagi & flagaNormalne != 0;
  if (offN + (maNormalne ? 12 * nv : 0) > b.length) {
    throw const FormatException('ucięte dane');
  }
  final baza = b.offsetInBytes; // zakładamy wyrównany bufor (patrz sekcja 3)
  final s = Siatka(
    utf8.decode(Uint8List.sublistView(b, 24, 24 + dn)),
    u32(8),
    b.buffer.asFloat32List(baza + offW, 3 * nv),
    b.buffer.asUint32List(baza + offI, ni),
  );
  return (s, maNormalne ? b.buffer.asFloat32List(baza + offN, 3 * nv) : null);
}

Uint8List kodujV2(Siatka s, Float32List normalne) {
  final v1 = const KodekBin().kodujSiatke(s);
  final b = Uint8List(v1.length + normalne.lengthInBytes)..setAll(0, v1);
  ByteData.sublistView(b)
    ..setUint16(4, 2, Endian.little)
    ..setUint16(6, flagaNormalne, Endian.little);
  b.buffer.asFloat32List(v1.length, normalne.length).setAll(0, normalne);
  return b;
}

void main() {
  final s = Siatka(
    'trojkat',
    0xFF,
    Float32List.fromList([0, 0, 0, 1, 0, 0, 0, 1, 0]),
    Uint32List.fromList([0, 1, 2]),
  );
  final n = Float32List.fromList([0, 0, 1, 0, 0, 1, 0, 0, 1]);

  final (s1, n1) = dekodujV2(const KodekBin().kodujSiatke(s));
  print('v1: ${s1.nazwa}, normalne=$n1');
  final (s2, n2) = dekodujV2(kodujV2(s, n));
  print('v2: ${s2.nazwa}, normalne=$n2');

  final zle = kodujV2(s, n);
  ByteData.sublistView(zle).setUint16(6, 0x3, Endian.little);
  try {
    dekodujV2(zle);
  } on FormatException catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// v1: trojkat, normalne=null
// v2: trojkat, normalne=[0.0, 0.0, 1.0, 0.0, 0.0, 1.0, 0.0, 0.0, 1.0]
// nieznane flagi 3
```

Dlaczego tak:

- Nowa sekcja jest dopisana **na końcu**, więc wszystkie przesunięcia z wersji 1 się nie zmieniają. Koder v2 to koder v1 plus doklejony blok.
- Sekcja indeksów ma długość podzielną przez 4, więc normalne są automatycznie wyrównane — widok działa bez dopełnienia.
- Odrzucanie nieznanych flag sprawia, że przyszła wersja 3, która doda np. bit 1 „kolory wierzchołków”, zostanie przez ten backend **głośno odrzucona**, zamiast po cichu potraktowana jak siatka bez kolorów. To ręczny odpowiednik tego, co protobuf daje za darmo przez numery pól — tylko w odwrotnej polityce (protobuf nieznane pola zachowuje i pomija).

</details>

---

**Następny moduł:** [2.3 Pamięć współdzielona między procesami](03-pamiec-wspoldzielona.md)
**Poprzedni moduł:** [2.1 Dart jako osobny proces backendu](01-backend-jako-proces.md)
