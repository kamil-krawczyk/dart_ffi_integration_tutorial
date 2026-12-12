---
id: "2.1"
title: "Dart jako osobny proces backendu"
difficulty: "advanced"
section: "02-osobny-proces"
prerequisites:
  - "W pigułce: architektura i decyzja"
  - "dart:io — procesy i gniazda"
  - "Native assets i haki budowania"
---

# 2.1 Dart jako osobny proces backendu

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [0.1 W pigułce: architektura i decyzja](../00-start/01-w-pigulce-i-decyzja.md), [dart:io: procesy, gniazda TCP i ramkowanie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md) (sekcje 4 i 6), [dart compile](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/02-dart-compile.md), [1.6 Native assets i haki budowania](../01-ffi/06-haki-budowania.md)
- **Cele nauki:**
  1. Zaprojektować binarny protokół ramek (długość, typ, id żądania) z żądaniami, odpowiedziami i zdarzeniami asynchronicznymi.
  2. Napisać parser ramek odporny na dowolne dzielenie i sklejanie strumienia bajtów, bez kwadratowego kopiowania.
  3. Zbudować backend AOT, który mówi tym protokołem przez stdin/stdout albo przez gniazdo Unix, i hosta w C, który go uruchamia.
  4. Zmierzyć przepustowość obu kanałów dla klatek 8 MiB i wiedzieć, co ją ogranicza.
  5. Wykrywać awarie backendu, restartować go z odczekaniem i zamykać go łagodnie.
  6. Zbudować tego samego hosta i backend dla Linuksa i wiedzieć, czym różnią się tam gniazda Unix.

> **Środowisko:** host kompiluje `clang` z Xcode Command Line Tools, a backend `dart compile exe`. Ograniczenia buforów gniazd pokazuje `sysctl`. Sekcja 9 buduje te same programy dla Linuksa na Macu (`dart compile exe --target-os linux`, `zig cc` z `nix-shell -p zig`) i uruchamia je w kontenerze `podman run --platform linux/arm64 docker.io/library/debian:bookworm` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)). Host w Swifcie (sekcja 8) wymaga `swiftc` z Xcode i dotyczy tylko macOS.

---

Jeśli frontend ma być natywny (C, C++, Swift), Dart nie może być wołany jak biblioteka: w Dart 3.14.2 nie ma trybu kompilacji do `.dylib`/`.so`, którą mógłby załadować host (`dart compile --help` oferuje tylko `exe`, `aot-snapshot`, `jit-snapshot`, `kernel`, `js`, `wasm` — moduł [0.1](../00-start/01-w-pigulce-i-decyzja.md)). Dart jest więc **osobnym procesem**: host uruchamia skompilowany AOT program i rozmawia z nim przez potoki albo gniazdo. To nie jest wada w przebraniu — dostajesz izolację awarii (błąd w backendzie nie zabija okna), osobny cykl wydawniczy backendu i możliwość testowania go bez GUI.

Formaty ładunku (JSON, protobuf, FlatBuffers) są tematem modułu [2.2](02-formaty-wymiany.md), a przesyłanie pikseli bez kopiowania przez pamięć współdzieloną — modułu [2.3](03-pamiec-wspoldzielona.md). Tutaj ładunek to surowe bajty.

---

## 1. Architektura: host, backend, kanał

```
┌───────────────────────────┐   ramki (żądania)   ┌────────────────────────────┐
│ host (C / C++ / Swift)    │ ──────────────────▶ │ backend Darta (AOT)        │
│ okno, renderer, pętla UI  │ ◀────────────────── │ parsowanie, obliczenia,    │
│ uruchamia i nadzoruje     │ ramki (odpowiedzi,  │ ew. FFI do bibliotek C     │
│ backend                   │  zdarzenia)         │ logi → stderr              │
└───────────────────────────┘                     └────────────────────────────┘
          stdin/stdout (potoki)  albo  gniazdo Unix (AF_UNIX, SOCK_STREAM)
```

Trzy decyzje do podjęcia na starcie:

1. **Kto kogo uruchamia.** Prawie zawsze host uruchamia backend jako proces potomny. Wtedy host zna PID, dostaje sygnał końca (`waitpid`), a system sprząta backend razem z sesją.
2. **Kanał.** Potoki stdin/stdout nie wymagają żadnej konfiguracji ani plików na dysku, ale zajmują standardowe wyjście (logi muszą iść na stderr). Gniazdo Unix daje kanał dwukierunkowy na jednym deskryptorze, pozwala podłączyć się do już działającego backendu (np. z debuggera albo drugiego okna) i — jak zmierzymy w sekcji 5 — po strojeniu buforów jest szybsze.
3. **Protokół.** Strumień bajtów nie ma pojęcia „wiadomości”. Potrzebne jest ramkowanie, a skoro backend ma wysyłać postęp i zdarzenia niezależnie od odpowiedzi, każda ramka niesie **id żądania**.

> **W aplikacji graficznej:** UI nie może czekać synchronicznie na backend. Host wysyła żądanie i wraca do pętli zdarzeń okna; odpowiedź (i postęp) odbiera nieblokująco, np. przez `poll`/`kqueue` zintegrowany z pętlą UI albo w osobnym wątku, który przekazuje ramki do wątku UI.

---

## 2. Protokół ramek i parser

Nagłówek ma stały rozmiar 12 bajtów: trzy liczby `uint32` w kolejności little-endian. Stały rozmiar oznacza, że czytelnik zawsze wie, ile bajtów potrzebuje, zanim zinterpretuje resztę.

| Bajty | Pole | Znaczenie |
|-------|------|-----------|
| 0–3 | `dlugosc` | liczba bajtów danych **po** nagłówku |
| 4–7 | `typ` | rodzaj ramki (żądanie, odpowiedź, zdarzenie, błąd) |
| 8–11 | `id` | id żądania; odpowiedzi i zdarzenia powtarzają id żądania, którego dotyczą |

Little-endian wybieramy dlatego, że to natywna kolejność arm64 i x86-64: host w C może wczytać nagłówek prosto do `struct` (sekcja 4). `ByteData` w Darcie domyślnie czyta big-endian, więc kolejność podajemy zawsze jawnie (moduł [10.6](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)).

```dart
// plik: lib/protokol.dart
import 'dart:typed_data';

/// Nagłówek ramki: 3 × uint32 little-endian = 12 bajtów.
/// [dlugosc danych][typ][id żądania], potem `dlugosc` bajtów danych.
const rozmiarNaglowka = 12;
const maksDlugosc = 256 * 1024 * 1024; // bezpiecznik: 256 MiB

abstract final class Typ {
  static const ping = 1; // żądanie: dowolne dane → pong z tymi samymi danymi
  static const pong = 2;
  static const inwersja = 3; // żądanie: piksele RGBA → wynik
  static const wynik = 4;
  static const postep = 5; // zdarzenie: uint32 procent, id = id żądania
  static const blad = 6; // odpowiedź: komunikat UTF-8
  static const awaria = 7; // tylko do testów: backend „pada”
  static const zamknij = 8; // łagodne zamknięcie
}

final class Ramka {
  final int typ;
  final int id;
  final Uint8List dane;
  Ramka(this.typ, this.id, [Uint8List? dane]) : dane = dane ?? Uint8List(0);

  @override
  String toString() => 'Ramka(typ: $typ, id: $id, ${dane.length} B)';
}

Uint8List kodujNaglowek(int typ, int id, int dlugosc) {
  final n = ByteData(rozmiarNaglowka)
    ..setUint32(0, dlugosc, Endian.little)
    ..setUint32(4, typ, Endian.little)
    ..setUint32(8, id, Endian.little);
  return n.buffer.asUint8List();
}

/// Składa ramki z kawałków o dowolnych granicach (strumień bajtów
/// nie zna pojęcia „wiadomości”: jedna ramka może przyjść w 10 kawałkach,
/// a 10 ramek w jednym).
final class ParserRamek {
  Uint8List _bufor = Uint8List(64 * 1024);
  int _poczatek = 0; // pierwszy nieprzeczytany bajt
  int _koniec = 0; // pierwszy wolny bajt

  /// Dokłada kawałek i zwraca wszystkie kompletne ramki.
  List<Ramka> dodaj(List<int> kawalek) {
    _zapewnijMiejsce(kawalek.length);
    _bufor.setRange(_koniec, _koniec + kawalek.length, kawalek);
    _koniec += kawalek.length;

    final ramki = <Ramka>[];
    while (_koniec - _poczatek >= rozmiarNaglowka) {
      final n = ByteData.sublistView(_bufor, _poczatek, _poczatek + rozmiarNaglowka);
      final dlugosc = n.getUint32(0, Endian.little);
      if (dlugosc > maksDlugosc) {
        throw FormatException('ramka za duża: $dlugosc B');
      }
      if (_koniec - _poczatek < rozmiarNaglowka + dlugosc) break; // niepełna
      final start = _poczatek + rozmiarNaglowka;
      ramki.add(Ramka(
        n.getUint32(4, Endian.little),
        n.getUint32(8, Endian.little),
        // Kopia: bufor parsera jest za chwilę nadpisywany.
        Uint8List.fromList(Uint8List.sublistView(_bufor, start, start + dlugosc)),
      ));
      _poczatek = start + dlugosc;
    }
    if (_poczatek == _koniec) _poczatek = _koniec = 0; // tanie „przewinięcie”
    return ramki;
  }

  void _zapewnijMiejsce(int ile) {
    if (_koniec + ile <= _bufor.length) return;
    final zajete = _koniec - _poczatek;
    var nowy = _bufor.length;
    while (nowy < zajete + ile) {
      nowy *= 2;
    }
    final b = nowy == _bufor.length ? _bufor : Uint8List(nowy);
    b.setRange(0, zajete, _bufor, _poczatek); // przesunięcie na początek
    _bufor = b;
    _poczatek = 0;
    _koniec = zajete;
  }
}
```

Dlaczego nie parser z modułu [10.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md) oparty na `BytesBuilder.takeBytes()`? Tamten przy każdym kawałku skleja **całą** zaległą resztę od nowa. Klatka 8 MiB przychodzi w kawałkach po kilkadziesiąt KiB, więc każdy kawałek kopiowałby wszystko, co dotąd przyszło — koszt rośnie kwadratowo z rozmiarem ramki. `ParserRamek` dopisuje kawałek na koniec bufora, który rośnie wykładniczo, a przesuwa dane tylko przy powiększaniu.

> **Pułapka:** pole `dlugosc` pochodzi od drugiej strony. Bez limitu (`maksDlugosc`) uszkodzony lub złośliwy nagłówek z wartością 4 GiB każe parserowi zaalokować 4 GiB. Ćwiczenie 2 pokazuje, jak szybko taki nagłówek powstaje przez przypadek.

Test parsera na strumieniu pociętym w złośliwych miejscach — w środku nagłówka i w środku danych:

```dart
// plik: bin/parser_demo.dart
import 'dart:typed_data';

import 'package:backend/protokol.dart';

Uint8List ramka(int typ, int id, List<int> dane) => Uint8List.fromList(
    [...kodujNaglowek(typ, id, dane.length), ...dane]);

void main() {
  // Dwie ramki sklejone w jeden strumień bajtów...
  final strumien = [
    ...ramka(Typ.ping, 1, [1, 2, 3]),
    ...ramka(Typ.postep, 2, [50, 0, 0, 0]),
  ];
  // ...pocięty w złośliwych miejscach (w środku nagłówka i danych).
  final kawalki = [
    strumien.sublist(0, 5),
    strumien.sublist(5, 14),
    strumien.sublist(14, 30),
    strumien.sublist(30),
  ];
  final parser = ParserRamek();
  for (final k in kawalki) {
    print('kawałek ${k.length} B → ${parser.dodaj(k)}');
  }
}
// Oczekiwane wyjście:
// kawałek 5 B → []
// kawałek 9 B → []
// kawałek 16 B → [Ramka(typ: 1, id: 1, 3 B)]
// kawałek 1 B → [Ramka(typ: 5, id: 2, 4 B)]
```

---

## 3. Backend: jedna pętla, dwa kanały

Backend przyjmuje ramki, odpowiada na `ping` tymi samymi danymi, a żądanie `inwersja` (odwrócenie kolorów RGBA) wykonuje w czterech częściach, wysyłając po każdej zdarzenie postępu. Pętla `obsluz` pracuje na `Stream<List<int>>` i `IOSink`, więc ten sam kod obsługuje `stdin`/`stdout` i `Socket`.

```dart
// plik: bin/backend.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:typed_data';

import 'package:backend/protokol.dart';

// stdout jest kanałem protokołu — logi WYŁĄCZNIE na stderr.
void log(String s) => stderr.writeln('[backend $pid] $s');

Future<void> main(List<String> args) async {
  // SIGTERM od hosta: sprzątamy i kończymy z kodem 0.
  final sigterm = ProcessSignal.sigterm.watch().listen((_) {
    log('SIGTERM — kończę');
    exit(0);
  });

  if (args case ['--socket', final sciezka]) {
    await sluzNaGniezdzie(sciezka);
  } else {
    await obsluz(stdin, stdout);
  }
  await sigterm.cancel(); // inaczej nasłuch sygnału trzyma proces przy życiu
  log('koniec');
}

Future<void> sluzNaGniezdzie(String sciezka) async {
  // Plik gniazda po awarii zostaje na dysku, a bind na istniejącej ścieżce
  // kończy się błędem — usuń pozostałość, zanim zaczniesz nasłuchiwać.
  final plik = File(sciezka);
  if (plik.existsSync()) plik.deleteSync();
  final adres = InternetAddress(sciezka, type: InternetAddressType.unix);
  final serwer = await ServerSocket.bind(adres, 0);
  log('nasłuchuję na $sciezka');
  final polaczenie = await serwer.first; // jeden host = jedno połączenie
  powiekszBufory(polaczenie);
  try {
    await obsluz(polaczenie, polaczenie);
  } finally {
    // destroy(), nie close(): close() zamyka tylko kierunek zapisu, a otwarty
    // kierunek odczytu trzyma proces przy życiu, dopóki host się nie rozłączy.
    polaczenie.destroy();
    await serwer.close(); // close() usuwa też plik gniazda
  }
}

/// SO_SNDBUF/SO_RCVBUF przez surowe opcje. Numery opcji są zależne od
/// systemu (<sys/socket.h>) — dart:io nie ma dla nich stałych.
void powiekszBufory(Socket s) {
  final (soSndbuf, soRcvbuf) = Platform.isMacOS ? (0x1001, 0x1002) : (7, 8);
  const rozmiar = 1 << 20;
  for (final opcja in [soSndbuf, soRcvbuf]) {
    s.setRawOption(
        RawSocketOption.fromInt(RawSocketOption.levelSocket, opcja, rozmiar));
  }
}

/// Pętla protokołu — identyczna dla potoków i gniazda.
Future<void> obsluz(Stream<List<int>> we, IOSink wy) async {
  final parser = ParserRamek();

  void wyslij(int typ, int id, [Uint8List? dane]) {
    dane ??= Uint8List(0);
    wy.add(kodujNaglowek(typ, id, dane.length));
    if (dane.isNotEmpty) wy.add(dane);
  }

  await for (final kawalek in we) {
    for (final r in parser.dodaj(kawalek)) {
      switch (r.typ) {
        case Typ.ping:
          wyslij(Typ.pong, r.id, r.dane);
        case Typ.inwersja:
          await inwersja(r, wyslij, wy);
        case Typ.awaria:
          log('symuluję awarię (exit 70)');
          exit(70);
        case Typ.zamknij:
          log('zamknięcie na żądanie hosta');
          await wy.flush();
          return;
        default:
          wyslij(Typ.blad, r.id, utf8.encode('nieznany typ ${r.typ}'));
      }
    }
  }
  log('EOF na wejściu — host się rozłączył');
  await wy.flush();
}

/// Odwraca kolory RGBA (alfa bez zmian), raportując postęp co 25%.
Future<void> inwersja(
  Ramka r,
  void Function(int, int, [Uint8List?]) wyslij,
  IOSink wy,
) async {
  if (r.dane.length % 4 != 0) {
    wyslij(Typ.blad, r.id, utf8.encode('długość nie jest wielokrotnością 4'));
    return;
  }
  // Widok 32-bitowy na te same bajty: RGBA little-endian → A w najstarszym bajcie.
  final piksele = Uint32List.view(r.dane.buffer, 0, r.dane.length ~/ 4);
  final cwiartka = (piksele.length + 3) ~/ 4;
  for (var c = 0; c < 4; c++) {
    final koniec = ((c + 1) * cwiartka).clamp(0, piksele.length);
    for (var i = c * cwiartka; i < koniec; i++) {
      piksele[i] ^= 0x00FFFFFF;
    }
    wyslij(Typ.postep, r.id,
        (ByteData(4)..setUint32(0, (c + 1) * 25, Endian.little)).buffer.asUint8List());
    await wy.flush(); // oddaj ramkę postępu, zanim policzysz dalej
  }
  wyslij(Typ.wynik, r.id, r.dane);
}
```

Kilka decyzji wartych wyjaśnienia:

- **Logi na stderr.** `stdout` jest kanałem danych; jedna linia tekstu wypisana przez `print` zostanie odczytana przez hosta jako nagłówek ramki. Host przekazuje stderr backendu do swojego stderr (albo do pliku logu) — w sekcji 4 po prostu dziedziczy deskryptor.
- **`await wy.flush()` po zdarzeniu postępu.** `IOSink` buforuje; bez `flush` cztery ramki postępu mogłyby wyjść dopiero razem z wynikiem, co odbiera im sens.
- **`Uint32List.view` na danych ramki.** Parser zwraca dane w świeżo zaalokowanej liście, więc offset 0 jest wyrównany do 4. Widok na **fragment** większego bufora pod nieparzystym offsetem rzuciłby `RangeError` (moduł [2.2](02-formaty-wymiany.md) wraca do wyrównania przy formatach binarnych).
- **`sigterm.cancel()`.** Aktywna subskrypcja sygnału utrzymuje pętlę zdarzeń przy życiu. Bez anulowania backend po EOF na stdin nie zakończyłby się sam.

Kompilacja do samodzielnej binarki AOT:

```console
$ dart compile exe bin/backend.dart -o build/backend
Generated: /sciezka/backend/build/backend
$ du -h build/backend
5.7M	build/backend
```

> **W aplikacji graficznej:** jeśli backend korzysta z FFI do biblioteki budowanej hakiem (moduł [1.6](../01-ffi/06-haki-budowania.md)), `dart compile exe` odmówi kompilacji. Użyj `dart build cli` i dystrybuuj **cały** katalog `bundle/` (`bin/` z plikiem wykonywalnym i `lib/` z bibliotekami), a host niech uruchamia `bundle/bin/<nazwa>`. Tak jest zbudowany projekt końcowy [4.1](../04-projekt/01-projekt-koncowy.md).

---

## 4. Host w C

Nagłówek `backend.h` zawiera całego klienta protokołu: uruchamianie backendu (potoki albo gniazdo), zapis i odczyt **pełnych** ramek, łagodne zamknięcie. Funkcje są `static inline`, żeby każdy z trzech programów w tym module mógł go po prostu dołączyć.

```c
// plik: host/backend.h
// Klient protokołu ramek: uruchamianie backendu i wymiana ramek.
#pragma once
#include <errno.h>
#include <poll.h>
#include <signal.h>
#include <spawn.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>

extern char **environ;

enum { TYP_PING = 1, TYP_PONG, TYP_INWERSJA, TYP_WYNIK, TYP_POSTEP,
       TYP_BLAD, TYP_AWARIA, TYP_ZAMKNIJ };

typedef struct {
  pid_t pid;
  int we;  // host czyta stąd (stdout backendu albo gniazdo)
  int wy;  // host pisze tutaj (stdin backendu albo to samo gniazdo)
} backend_t;

typedef struct {
  uint32_t dlugosc, typ, id;
} naglowek_t;  // 12 B; na arm64 i x86-64 układ pamięci = little-endian

// write() może zapisać MNIEJ, niż prosiliśmy (potok ma ~16–64 KiB bufora).
static inline int pisz_wszystko(int fd, const void *buf, size_t n) {
  const uint8_t *p = buf;
  while (n > 0) {
    ssize_t w = write(fd, p, n);
    if (w < 0) {
      if (errno == EINTR) continue;
      return -1;  // np. EPIPE: backend nie żyje
    }
    p += w;
    n -= (size_t)w;
  }
  return 0;
}

// Czyta dokładnie n bajtów. 0 = OK, 1 = EOF, -1 = błąd lub limit czasu.
static inline int czytaj_wszystko(int fd, void *buf, size_t n, int limit_ms) {
  uint8_t *p = buf;
  while (n > 0) {
    struct pollfd pfd = {.fd = fd, .events = POLLIN};
    int g = poll(&pfd, 1, limit_ms);
    if (g == 0) { errno = ETIMEDOUT; return -1; }
    if (g < 0) { if (errno == EINTR) continue; return -1; }
    ssize_t r = read(fd, p, n);
    if (r == 0) return 1;
    if (r < 0) { if (errno == EINTR) continue; return -1; }
    p += r;
    n -= (size_t)r;
  }
  return 0;
}

static inline int wyslij_ramke(backend_t *b, uint32_t typ, uint32_t id,
                        const void *dane, uint32_t dlugosc) {
  naglowek_t n = {dlugosc, typ, id};
  if (pisz_wszystko(b->wy, &n, sizeof n) != 0) return -1;
  return dlugosc ? pisz_wszystko(b->wy, dane, dlugosc) : 0;
}

// Zwraca 0 i ustawia *dane (malloc, zwalnia wołający) albo 1 (EOF) / -1.
static inline int odbierz_ramke(backend_t *b, naglowek_t *n, uint8_t **dane,
                         int limit_ms) {
  int r = czytaj_wszystko(b->we, n, sizeof *n, limit_ms);
  if (r != 0) return r;
  *dane = malloc(n->dlugosc ? n->dlugosc : 1);
  r = czytaj_wszystko(b->we, *dane, n->dlugosc, limit_ms);
  if (r != 0) { free(*dane); *dane = NULL; return r == 1 ? -1 : r; }
  return 0;
}

// Wariant 1: stdin/stdout backendu podpięte do potoków.
static inline int uruchom_stdio(backend_t *b, const char *program) {
  int do_b[2], z_b[2];
  if (pipe(do_b) || pipe(z_b)) return -1;
  posix_spawn_file_actions_t fa;
  posix_spawn_file_actions_init(&fa);
  posix_spawn_file_actions_adddup2(&fa, do_b[0], 0);
  posix_spawn_file_actions_adddup2(&fa, z_b[1], 1);
  // Końcówki hosta nie mogą „wyciec” do dziecka — inaczej EOF nigdy nie dojdzie.
  posix_spawn_file_actions_addclose(&fa, do_b[1]);
  posix_spawn_file_actions_addclose(&fa, z_b[0]);
  char *argv[] = {(char *)program, NULL};
  int e = posix_spawn(&b->pid, program, &fa, NULL, argv, environ);
  posix_spawn_file_actions_destroy(&fa);
  close(do_b[0]);
  close(z_b[1]);
  if (e) { errno = e; return -1; }
  b->wy = do_b[1];
  b->we = z_b[0];
  return 0;
}

// Wariant 2: backend nasłuchuje na gnieździe Unix, host się łączy.
static inline int uruchom_uds(backend_t *b, const char *program, const char *sciezka) {
  char *argv[] = {(char *)program, "--socket", (char *)sciezka, NULL};
  int e = posix_spawn(&b->pid, program, NULL, NULL, argv, environ);
  if (e) { errno = e; return -1; }
  struct sockaddr_un a = {.sun_family = AF_UNIX};
  strncpy(a.sun_path, sciezka, sizeof a.sun_path - 1);
  for (int proba = 0; proba < 200; proba++) {  // backend potrzebuje chwili na bind
    int fd = socket(AF_UNIX, SOCK_STREAM, 0);
    if (connect(fd, (struct sockaddr *)&a, sizeof a) == 0) {
      // Domyślny bufor gniazda Unix na macOS to tylko 8 KiB (sysctl
      // net.local.stream.sendspace) — przy dużych ramkach to wąskie gardło.
      int rozmiar = 1 << 20;
      setsockopt(fd, SOL_SOCKET, SO_SNDBUF, &rozmiar, sizeof rozmiar);
      setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &rozmiar, sizeof rozmiar);
      b->we = b->wy = fd;
      return 0;
    }
    close(fd);
    usleep(10 * 1000);
  }
  return -1;
}

// Łagodne zamknięcie: ZAMKNIJ, EOF, czekanie; po limicie czasu SIGTERM.
static inline int zakoncz(backend_t *b) {
  wyslij_ramke(b, TYP_ZAMKNIJ, 0, NULL, 0);
  close(b->wy);
  if (b->we != b->wy) close(b->we);
  int status = 0;
  for (int i = 0; i < 100; i++) {  // do 1 s
    if (waitpid(b->pid, &status, WNOHANG) == b->pid) return status;
    usleep(10 * 1000);
  }
  kill(b->pid, SIGTERM);
  waitpid(b->pid, &status, 0);
  return status;
}

static inline double teraz_ms(void) {
  struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t);
  return t.tv_sec * 1e3 + t.tv_nsec / 1e6;
}
```

Trzy miejsca, w których naiwny kod w C zawodzi:

1. **Częściowe zapisy i odczyty.** `write` do potoku zapisuje tyle, ile zmieści bufor jądra (na macOS 16–64 KiB), i zwraca tę liczbę. Jeden `write(fd, obraz, 8 MiB)` zapisze fragment. Stąd `pisz_wszystko` i `czytaj_wszystko` w pętlach.
2. **Wyciekające deskryptory.** Gdyby dziecko odziedziczyło końcówkę zapisu „swojego” stdin (`do_b[1]`), nigdy nie zobaczyłoby EOF — bo potok ma wciąż otwartego pisarza, czyli samo dziecko. Stąd `addclose` w akcjach `posix_spawn` i `close` w rodzicu.
3. **`SIGPIPE`.** Zapis do potoku, którego czytelnik nie żyje, domyślnie **zabija proces piszący**, czyli hosta — razem z oknem użytkownika. Po `signal(SIGPIPE, SIG_IGN)` `write` zwraca `-1` z `errno == EPIPE`, które można obsłużyć.

Program demonstracyjny: `ping`, potem klatka Full HD do odwrócenia, z odbiorem zdarzeń postępu.

```c
// plik: host/host.c
#include "backend.h"

int main(int argc, char **argv) {
  if (argc < 2) { fprintf(stderr, "użycie: host <backend>\n"); return 2; }
  setvbuf(stdout, NULL, _IOLBF, 0);  // linie od razu, nie przy wyjściu
  signal(SIGPIPE, SIG_IGN);  // zapis do martwego backendu → EPIPE, nie śmierć hosta

  backend_t b;
  if (uruchom_stdio(&b, argv[1]) != 0) { perror("posix_spawn"); return 1; }

  naglowek_t n;
  uint8_t *dane;
  wyslij_ramke(&b, TYP_PING, 1, "czesc", 5);
  if (odbierz_ramke(&b, &n, &dane, 5000) == 0) {
    printf("host: typ=%u id=%u dane=%.*s\n", n.typ, n.id, (int)n.dlugosc, dane);
    free(dane);
  }

  // Klatka Full HD RGBA: 1920*1080*4 = 8 294 400 B.
  const uint32_t rozmiar = 1920 * 1080 * 4;
  uint8_t *obraz = malloc(rozmiar);
  for (uint32_t i = 0; i < rozmiar; i++) obraz[i] = (uint8_t)i;

  double t0 = teraz_ms();
  wyslij_ramke(&b, TYP_INWERSJA, 2, obraz, rozmiar);
  for (;;) {
    int r = odbierz_ramke(&b, &n, &dane, 5000);
    if (r != 0) { fprintf(stderr, "host: backend nie odpowiada (%d)\n", r); return 1; }
    if (n.typ == TYP_POSTEP) {
      uint32_t procent;
      memcpy(&procent, dane, 4);
      printf("host: postęp żądania %u: %u%%\n", n.id, procent);
      free(dane);
      continue;
    }
    if (n.typ == TYP_WYNIK) {
      int ok = n.dlugosc == rozmiar;
      for (uint32_t i = 0; ok && i < rozmiar; i++)
        ok = dane[i] == ((i % 4 == 3) ? obraz[i] : (uint8_t)(255 - obraz[i]));
      printf("host: wynik %u B, poprawny: %s\n", n.dlugosc, ok ? "tak" : "NIE");
      fprintf(stderr, "host: czas żądania %.1f ms\n", teraz_ms() - t0);
    }
    free(dane);
    break;
  }
  free(obraz);

  int status = zakoncz(&b);
  printf("host: backend zakończony, kod %d\n", WEXITSTATUS(status));
  return 0;
}
```

```console
$ clang -O2 -Wall -o build/host host/host.c
$ ./build/host ./build/backend
host: typ=2 id=1 dane=czesc
host: postęp żądania 2: 25%
host: postęp żądania 2: 50%
host: postęp żądania 2: 75%
host: postęp żądania 2: 100%
host: wynik 8294400 B, poprawny: tak
host: czas żądania 35.0 ms
[backend 65665] zamknięcie na żądanie hosta
[backend 65665] koniec
host: backend zakończony, kod 0
```

Linie `[backend …]` to stderr backendu — odziedziczył deskryptor 2 hosta, bo `posix_spawn` nie dostał dla niego żadnej akcji. Czas żądania (11–35 ms w różnych uruchomieniach dla 2 × 8 MiB przez potoki plus pętla w Darcie) zależy od maszyny.

---

## 5. Gniazdo Unix i przepustowość

### Gniazdo po stronie Darta

Gniazdo Unix w `dart:io` to zwykły `ServerSocket`/`Socket` z adresem typu `InternetAddressType.unix` i portem `0`. Dwie rzeczy nie są oczywiste: kto usuwa plik gniazda i co się dzieje z nim po awarii.

```dart
// plik: bin/gniazdo_plik.dart
import 'dart:io';

const sciezka = '/tmp/demo-plik.sock';
final adres = InternetAddress(sciezka, type: InternetAddressType.unix);

Future<void> main(List<String> args) async {
  if (args case ['dziecko']) {
    await ServerSocket.bind(adres, 0);
    exit(3); // „awaria”: bez close()
  }
  final s = await ServerSocket.bind(adres, 0);
  print('po bind: ${FileSystemEntity.typeSync(sciezka)}');
  await s.close();
  print('po close: ${FileSystemEntity.typeSync(sciezka)}');

  await Process.run(Platform.resolvedExecutable, ['run', 'bin/gniazdo_plik.dart', 'dziecko']);
  print('po awarii dziecka: ${FileSystemEntity.typeSync(sciezka)}');
  try {
    await ServerSocket.bind(adres, 0);
  } on SocketException catch (e) {
    print('bind: ${e.osError?.message}');
  }
  File(sciezka).deleteSync();
  final s2 = await ServerSocket.bind(adres, 0);
  print('bind po usunięciu: OK');
  await s2.close();
}
```

```console
$ dart run bin/gniazdo_plik.dart
po bind: unixDomainSock
po close: notFound
po awarii dziecka: unixDomainSock
bind: File exists with given unix domain address
bind po usunięciu: OK
```

- `ServerSocket.close()` **usuwa** plik gniazda.
- Proces, który zakończył się bez `close()` (awaria, `exit`, `SIGKILL`), zostawia plik, a następny `bind` na tej ścieżce kończy się `SocketException` z komunikatem `File exists with given unix domain address`. Dlatego `sluzNaGniezdzie` w backendzie usuwa pozostałość przed `bind`. To bezpieczne, o ile ścieżka jest unikalna dla instancji (np. zawiera PID hosta), bo inaczej usuniesz gniazdo działającego backendu.
- Ścieżka jest ograniczona rozmiarem `sun_path`: 104 bajty na macOS. Dłuższa daje `SocketException: Failed to create server socket (OS Error: The length of path exceeds the limit. Check out man 7 unix page)`.

Klient w Darcie (na przykład narzędzie diagnostyczne albo test) łączy się tak samo — `Socket.connect(adres, 0)` — i ponawia próby, dopóki backend nie zrobi `bind`:

```dart
// plik: bin/klient_uds.dart
import 'dart:io';

import 'package:backend/protokol.dart';

Future<void> main() async {
  const sciezka = '/tmp/backend-demo.sock';
  final backend = await Process.start(
      Platform.resolvedExecutable, ['run', 'bin/backend.dart', '--socket', sciezka]);
  backend.stderr.listen(stderr.add); // logi backendu przekazujemy dalej

  final adres = InternetAddress(sciezka, type: InternetAddressType.unix);
  late Socket gniazdo;
  for (var proba = 0;; proba++) {
    try {
      gniazdo = await Socket.connect(adres, 0); // port musi być 0
      break;
    } on SocketException {
      if (proba == 100) rethrow;
      await Future<void>.delayed(const Duration(milliseconds: 50));
    }
  }

  final parser = ParserRamek();
  final odpowiedzi = gniazdo.expand(parser.dodaj);
  gniazdo
    ..add(kodujNaglowek(Typ.ping, 1, 3))
    ..add([7, 8, 9]);
  print('odpowiedź: ${await odpowiedzi.first}');

  gniazdo.add(kodujNaglowek(Typ.zamknij, 0, 0));
  await gniazdo.flush();
  print('kod wyjścia backendu: ${await backend.exitCode}');
  print('plik gniazda istnieje: ${File(sciezka).existsSync()}');
  gniazdo.destroy();
}
```

```console
$ dart run bin/klient_uds.dart
[backend 72921] nasłuchuję na /tmp/backend-demo.sock
odpowiedź: Ramka(typ: 2, id: 1, 3 B)
[backend 72921] zamknięcie na żądanie hosta
[backend 72921] koniec
kod wyjścia backendu: 0
plik gniazda istnieje: false
```

> **Pułapka:** w pierwszej wersji backend kończył obsługę gniazda przez `await polaczenie.close()` i… nie kończył się. `close()` na `Socket` zamyka tylko kierunek **zapisu**; otwarty kierunek odczytu trzyma pętlę zdarzeń, dopóki druga strona się nie rozłączy. Klient czekał na `exitCode` backendu, backend na rozłączenie klienta — zakleszczenie. `destroy()` zamyka oba kierunki (to samo zjawisko opisuje moduł [10.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md) dla TCP).

### Pomiar: potoki kontra gniazdo

`pomiar.c` wysyła 20 razy ramkę `ping` z 8 MiB danych (backend odsyła te same dane) — najpierw przez potoki, potem przez gniazdo:

```c
// plik: host/pomiar.c
// Przepustowość: N razy PING z 8 MiB danych tam i z powrotem.
#include "backend.h"

static double runda(backend_t *b, const uint8_t *buf, uint32_t rozmiar, int n) {
  naglowek_t h;
  uint8_t *dane;
  double t0 = teraz_ms();
  for (int i = 0; i < n; i++) {
    wyslij_ramke(b, TYP_PING, (uint32_t)i, buf, rozmiar);
    if (odbierz_ramke(b, &h, &dane, 5000) != 0) { fprintf(stderr, "błąd\n"); exit(1); }
    free(dane);
  }
  return teraz_ms() - t0;
}

int main(int argc, char **argv) {
  if (argc < 2) return 2;
  signal(SIGPIPE, SIG_IGN);
  const uint32_t rozmiar = 8u << 20;  // 8 MiB
  const int n = 20;
  uint8_t *buf = calloc(rozmiar, 1);

  backend_t b;
  uruchom_stdio(&b, argv[1]);
  runda(&b, buf, rozmiar, 2);  // rozgrzewka
  double ms = runda(&b, buf, rozmiar, n);
  printf("stdin/stdout: %.2f ms/rundę, %.0f MiB/s w każdą stronę\n", ms / n,
         8.0 * n / (ms / 1000));
  zakoncz(&b);

  const char *sciezka = "/tmp/backend-pomiar.sock";
  unlink(sciezka);
  uruchom_uds(&b, argv[1], sciezka);
  runda(&b, buf, rozmiar, 2);
  ms = runda(&b, buf, rozmiar, n);
  printf("gniazdo Unix: %.2f ms/rundę, %.0f MiB/s w każdą stronę\n", ms / n,
         8.0 * n / (ms / 1000));
  zakoncz(&b);
  free(buf);
  return 0;
}
```

Pierwszy pomiar, **bez** `setsockopt` w hoście i bez `powiekszBufory` w backendzie:

```console
$ ./build/pomiar ./build/backend 2>/dev/null
stdin/stdout: 8.60 ms/rundę, 930 MiB/s w każdą stronę
gniazdo Unix: 46.23 ms/rundę, 173 MiB/s w każdą stronę
```

Gniazdo kilka razy wolniejsze od potoków? Przyczyna jest w konfiguracji systemu:

```console
$ sysctl net.local.stream.sendspace net.local.stream.recvspace
net.local.stream.sendspace: 8192
net.local.stream.recvspace: 8192
```

Domyślny bufor strumieniowego gniazda Unix na macOS to 8 KiB, więc 8 MiB przechodzi w ponad tysiącu porcji, a każda to przełączenie kontekstu i wybudzenie pętli zdarzeń Darta. Po powiększeniu buforów do 1 MiB po **obu** stronach (`setsockopt` w `uruchom_uds`, `Socket.setRawOption` w `powiekszBufory`):

```console
$ ./build/pomiar ./build/backend 2>/dev/null
stdin/stdout: 3.73 ms/rundę, 2146 MiB/s w każdą stronę
gniazdo Unix: 2.49 ms/rundę, 3210 MiB/s w każdą stronę
```

Liczby zależą mocno od obciążenia maszyny (Apple Silicon, AOT). W różnych sesjach pomiarowych potoki dawały od 350 do 2150 MiB/s, a gniazdo z dużymi buforami od 1000 do 3200 MiB/s. Stała pozostawała tylko kolejność: gniazdo z 8 KiB bufora jest najwolniejsze, a gniazdo z 1 MiB bufora najszybsze. Powiększenie bufora tylko po stronie hosta niczego nie dało (62 ms/rundę) — wąskim gardłem był odbiór i wysyłka w procesie Darta.

> **Pułapka:** `RawSocketOption.levelSocket` jest przenośne, ale numery opcji `SO_SNDBUF`/`SO_RCVBUF` nie: na macOS to `0x1001`/`0x1002`, na Linuksie `7`/`8` (sekcja 9 sprawdza je w obu systemach). `dart:io` nie ma dla nich stałych, stąd warunek `Platform.isMacOS`.

Co z tego wynika dla aplikacji graficznej: klatka 8 MiB tam i z powrotem to 2,5–5 ms przez gniazdo — przy 60 FPS (16,7 ms na klatkę) to dużo, ale do zaakceptowania dla operacji na żądanie (filtr, import pliku). Dla strumienia klatek właściwa jest pamięć współdzielona, gdzie przez gniazdo idą tylko numery buforów — moduł [2.3](03-pamiec-wspoldzielona.md).

---

## 6. Awarie, restart i zamykanie

Backend w osobnym procesie może paść na trzy sposoby: kończy się sam z kodem błędu (nieobsłużony wyjątek, `exit`), zostaje zabity sygnałem (OOM, `SIGKILL`, `SIGSEGV` w kodzie FFI), albo zawiesza się. Host rozpoznaje dwa pierwsze po EOF na odczycie lub `EPIPE` na zapisie, a trzeci po przekroczeniu limitu czasu w `poll`. Potem **musi** wywołać `waitpid` — inaczej zostanie proces-zombie — i dopiero wtedy zna przyczynę.

```c
// plik: host/nadzorca.c
// Wykrywanie awarii backendu i restart z wykładniczym odczekaniem (backoff).
#include "backend.h"

static void opisz_koniec(pid_t pid) {
  int status;
  waitpid(pid, &status, 0);  // zbiera „zombie” i mówi, JAK proces się skończył
  if (WIFEXITED(status))
    printf("nadzorca: backend %d zakończył się kodem %d\n", pid, WEXITSTATUS(status));
  else if (WIFSIGNALED(status))
    printf("nadzorca: backend %d zabity sygnałem %d\n", pid, WTERMSIG(status));
}

// Jedno żądanie PING; 0 = OK, inaczej backend nie żyje lub milczy.
static int ping(backend_t *b, uint32_t id) {
  naglowek_t n;
  uint8_t *dane;
  if (wyslij_ramke(b, TYP_PING, id, "x", 1) != 0) return -1;
  int r = odbierz_ramke(b, &n, &dane, 2000);
  if (r == 0) free(dane);
  return r;
}

int main(int argc, char **argv) {
  if (argc < 2) return 2;
  setvbuf(stdout, NULL, _IOLBF, 0);
  signal(SIGPIPE, SIG_IGN);

  backend_t b;
  uruchom_stdio(&b, argv[1]);
  int odczekanie_ms = 100, restarty = 0;

  for (uint32_t id = 1; id <= 6; id++) {
    if (id == 3) wyslij_ramke(&b, TYP_AWARIA, id, NULL, 0);  // symulacja błędu
    if (id == 5) kill(b.pid, SIGKILL);                       // „OOM killer”
    if (ping(&b, id) == 0) {
      printf("nadzorca: żądanie %u OK (pid %d)\n", id, b.pid);
      odczekanie_ms = 100;  // zdrowy backend zeruje backoff
      continue;
    }
    // EOF albo EPIPE: proces po drugiej stronie już nie istnieje.
    close(b.we);
    close(b.wy);
    opisz_koniec(b.pid);
    if (++restarty > 3) { printf("nadzorca: za dużo restartów\n"); return 1; }
    printf("nadzorca: restart za %d ms\n", odczekanie_ms);
    usleep(odczekanie_ms * 1000);
    odczekanie_ms *= 2;
    uruchom_stdio(&b, argv[1]);
    if (ping(&b, id) == 0) printf("nadzorca: żądanie %u ponowione OK (pid %d)\n", id, b.pid);
  }
  int status = zakoncz(&b);
  printf("nadzorca: koniec, kod backendu %d\n", WEXITSTATUS(status));
  return 0;
}
```

```console
$ ./build/nadzorca ./build/backend
nadzorca: żądanie 1 OK (pid 84554)
nadzorca: żądanie 2 OK (pid 84554)
[backend 84554] symuluję awarię (exit 70)
nadzorca: backend 84554 zakończył się kodem 70
nadzorca: restart za 100 ms
nadzorca: żądanie 3 ponowione OK (pid 84565)
nadzorca: żądanie 4 OK (pid 84565)
nadzorca: backend 84565 zabity sygnałem 9
nadzorca: restart za 100 ms
nadzorca: żądanie 5 ponowione OK (pid 84566)
nadzorca: żądanie 6 OK (pid 84566)
[backend 84566] zamknięcie na żądanie hosta
[backend 84566] koniec
nadzorca: koniec, kod backendu 0
```

Odczekanie podwaja się tylko przy awariach następujących po sobie; udane żądanie je zeruje. To chroni przed pętlą „start–crash–start” przy błędzie, który wywala backend od razu po uruchomieniu (np. brak biblioteki dynamicznej), a jednocześnie nie karze za pojedynczą awarię.

> **Pułapka:** restart nie przywraca **stanu** backendu. Jeśli backend trzymał np. wczytaną scenę, host musi ją wysłać ponownie, a żądania „w locie” ponowić albo zgłosić użytkownikowi jako nieudane. Projektuj protokół tak, żeby żądania były idempotentne albo niosły pełny kontekst.

Łagodne zamknięcie (`zakoncz` w `backend.h`) ma trzy stopnie: ramka `zamknij`, zamknięcie stdin (EOF), a po sekundzie `SIGTERM`. Backend obsługuje każdy z nich:

```console
$ (sleep 5 | ./build/backend) & sleep 1; pkill -TERM -f build/backend; wait; echo "kod: $?"
[backend 63961] SIGTERM — kończę
kod: 0
$ ./build/backend < /dev/null; echo "kod: $?"
[backend 64068] EOF na wejściu — host się rozłączył
[backend 64068] koniec
kod: 0
```

`SIGKILL` (i awaria) omija wszystkie te ścieżki — dlatego zasoby, które przeżywają proces (plik gniazda, pamięć współdzielona z [2.3](03-pamiec-wspoldzielona.md)), musi sprzątać **host** albo następny start backendu.

---

## 7. Testowanie backendu bez hosta

Protokół jest kontraktem, więc warto go testować po stronie Darta — szybko, w trybie JIT, bez kompilowania C. `Process.start(Platform.resolvedExecutable, ['run', ...])` uruchamia backend tym samym `dart`, którym biegną testy.

```dart
// plik: test/backend_test.dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:backend/protokol.dart';
import 'package:test/test.dart';

void main() {
  late Process proces;
  late StreamIterator<Ramka> ramki;

  setUp(() async {
    // W testach backend startuje w JIT — bez kompilowania AOT.
    proces = await Process.start(Platform.resolvedExecutable, ['run', 'bin/backend.dart']);
    final parser = ParserRamek();
    ramki = StreamIterator(proces.stdout.expand(parser.dodaj));
    proces.stderr.drain<void>();
  });

  tearDown(() => proces.kill());

  void wyslij(int typ, int id, List<int> dane) {
    proces.stdin
      ..add(kodujNaglowek(typ, id, dane.length))
      ..add(dane);
  }

  test('ping odsyła te same dane z tym samym id', () async {
    wyslij(Typ.ping, 42, [1, 2, 3]);
    expect(await ramki.moveNext(), isTrue);
    expect(ramki.current.typ, Typ.pong);
    expect(ramki.current.id, 42);
    expect(ramki.current.dane, [1, 2, 3]);
  });

  test('inwersja: 4 zdarzenia postępu, potem wynik', () async {
    wyslij(Typ.inwersja, 7, Uint8List.fromList([10, 20, 30, 40, 0, 0, 0, 255]));
    final typy = <int>[];
    while (await ramki.moveNext()) {
      typy.add(ramki.current.typ);
      if (ramki.current.typ == Typ.wynik) break;
    }
    expect(typy, [Typ.postep, Typ.postep, Typ.postep, Typ.postep, Typ.wynik]);
    expect(ramki.current.dane, [245, 235, 225, 40, 255, 255, 255, 255]);
  });

  test('zamknij kończy proces kodem 0', () async {
    wyslij(Typ.zamknij, 0, []);
    expect(await proces.exitCode, 0);
  });
}
```

```console
$ dart test -r expanded
00:00 +0: loading test/backend_test.dart
00:00 +0: test/backend_test.dart: ping odsyła te same dane z tym samym id
00:00 +1: test/backend_test.dart: inwersja: 4 zdarzenia postępu, potem wynik
00:00 +2: test/backend_test.dart: zamknij kończy proces kodem 0
00:01 +3: All tests passed!
```

`proces.stderr.drain()` jest konieczne: niewyczytany potok stderr zapełni się po ~64 KiB logów i backend zablokuje się na zapisie (moduł [10.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md), sekcja 4).

---

## 8. Host w Swift

Protokół nie zależy od języka hosta. Minimalny host w Swift (Foundation: `Process`, `Pipe`, `FileHandle`) wysyła `ping` i zamyka backend:

```swift
// plik: host/host.swift
import Foundation

// Ten sam protokół: [dlugosc][typ][id] jako UInt32 little-endian, potem dane.
func ramka(typ: UInt32, id: UInt32, dane: [UInt8]) -> Data {
  var d = Data()
  for v in [UInt32(dane.count), typ, id] { withUnsafeBytes(of: v.littleEndian) { d.append(contentsOf: $0) } }
  d.append(contentsOf: dane)
  return d
}

func czytaj(_ h: FileHandle, _ n: Int) throws -> Data {
  var wynik = Data()
  while wynik.count < n {
    guard let kawalek = try h.read(upToCount: n - wynik.count), !kawalek.isEmpty else {
      throw CocoaError(.fileReadUnknown)  // EOF: backend nie żyje
    }
    wynik.append(kawalek)
  }
  return wynik
}

let backend = Process()
backend.executableURL = URL(fileURLWithPath: CommandLine.arguments[1])
let doB = Pipe(), zB = Pipe()
backend.standardInput = doB
backend.standardOutput = zB
try backend.run()

try doB.fileHandleForWriting.write(contentsOf: ramka(typ: 1, id: 7, dane: Array("czesc".utf8)))
let nagl = try czytaj(zB.fileHandleForReading, 12)
let pola = (0..<3).map { i in nagl.withUnsafeBytes { UInt32(littleEndian: $0.loadUnaligned(fromByteOffset: i * 4, as: UInt32.self)) } }
let dane = try czytaj(zB.fileHandleForReading, Int(pola[0]))
print("swift: typ=\(pola[1]) id=\(pola[2]) dane=\(String(decoding: dane, as: UTF8.self))")

try doB.fileHandleForWriting.write(contentsOf: ramka(typ: 8, id: 0, dane: []))
try doB.fileHandleForWriting.close()
backend.waitUntilExit()
print("swift: backend zakończony, kod \(backend.terminationStatus)")
```

```console
$ swiftc -O -o build/host_swift host/host.swift
$ ./build/host_swift ./build/backend
swift: typ=2 id=7 dane=czesc
[backend 84527] zamknięcie na żądanie hosta
[backend 84527] koniec
swift: backend zakończony, kod 0
```

`Pipe` w Foundation nie ignoruje `SIGPIPE` za ciebie — w prawdziwej aplikacji dodaj `signal(SIGPIPE, SIG_IGN)` tak jak w C. Pozostałe elementy (nadzór, restart, gniazdo) przenoszą się jeden do jednego; w tym module zweryfikowano tylko pokazany program.

---

## 9. Linux: ten sam host i backend w kontenerze

Host w C i backend w Darcie korzystają tylko z POSIX (`posix_spawn`, `poll`, `waitpid`, gniazda Unix), więc na Linuksie działają bez zmian w kodzie. Jedyna zmiana to numery opcji gniazda w `powiekszBufory`, uwzględnione już w kodzie z sekcji 3. Wszystko budujemy na Macu: backend przez `dart compile exe --target-os linux`, a programy C przez `zig cc` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)). Uruchamiamy je w kontenerze Linux arm64:

```console
$ dart compile exe --target-os linux --target-arch arm64 -o build/linux/backend bin/backend.dart
Generated: /sciezka/backend/build/linux/backend
$ nix-shell -p zig --run 'for f in host nadzorca pomiar bufory; do
    zig cc -target aarch64-linux-gnu -O2 -Wall -o build/linux/$f host/$f.c; done'
$ cd build/linux
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm ./host ./backend
host: typ=2 id=1 dane=czesc
host: postęp żądania 2: 25%
host: postęp żądania 2: 50%
host: postęp żądania 2: 75%
host: postęp żądania 2: 100%
host: wynik 8294400 B, poprawny: tak
host: czas żądania 52.4 ms
[backend 5] zamknięcie na żądanie hosta
[backend 5] koniec
host: backend zakończony, kod 0
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm ./nadzorca ./backend
nadzorca: żądanie 1 OK (pid 38)
nadzorca: żądanie 2 OK (pid 38)
[backend 38] symuluję awarię (exit 70)
nadzorca: backend 38 zakończył się kodem 70
nadzorca: restart za 100 ms
nadzorca: żądanie 3 ponowione OK (pid 41)
nadzorca: żądanie 4 OK (pid 41)
nadzorca: backend 41 zabity sygnałem 9
nadzorca: restart za 100 ms
nadzorca: żądanie 5 ponowione OK (pid 44)
nadzorca: żądanie 6 OK (pid 44)
[backend 44] zamknięcie na żądanie hosta
[backend 44] koniec
nadzorca: koniec, kod backendu 0
```

Protokół, zdarzenia postępu, kody wyjścia i sygnały zachowują się tak samo. Małe PID-y to skutek osobnej przestrzeni procesów kontenera.

Różnią się bufory gniazd. Program `bufory.c` pokazuje numery opcji i rozmiary buforów dla pary gniazd Unix:

```c
// plik: host/bufory.c
// Domyślne i faktyczne rozmiary buforów strumieniowego gniazda Unix.
#include <stdio.h>
#include <sys/socket.h>
#include <unistd.h>

static void pokaz(int fd, const char *opis) {
  int snd, rcv;
  socklen_t n = sizeof snd;
  getsockopt(fd, SOL_SOCKET, SO_SNDBUF, &snd, &n);
  n = sizeof rcv;
  getsockopt(fd, SOL_SOCKET, SO_RCVBUF, &rcv, &n);
  printf("%-22s SO_SNDBUF=%d SO_RCVBUF=%d\n", opis, snd, rcv);
}

int main(void) {
  int para[2];
  socketpair(AF_UNIX, SOCK_STREAM, 0, para);
  printf("SO_SNDBUF=0x%x SO_RCVBUF=0x%x\n", SO_SNDBUF, SO_RCVBUF);
  pokaz(para[0], "domyślnie:");
  int rozmiar = 1 << 20;
  setsockopt(para[0], SOL_SOCKET, SO_SNDBUF, &rozmiar, sizeof rozmiar);
  setsockopt(para[0], SOL_SOCKET, SO_RCVBUF, &rozmiar, sizeof rozmiar);
  pokaz(para[0], "po ustawieniu 1 MiB:");
  close(para[0]);
  close(para[1]);
  return 0;
}
```

```console
$ clang -Wall -o build/bufory host/bufory.c && ./build/bufory
SO_SNDBUF=0x1001 SO_RCVBUF=0x1002
domyślnie:            SO_SNDBUF=8192 SO_RCVBUF=8192
po ustawieniu 1 MiB:   SO_SNDBUF=1048576 SO_RCVBUF=1048576
$ podman run --rm --platform linux/arm64 -v "$PWD/build/linux":/w:Z -w /w docker.io/library/debian:bookworm sh -c './bufory; cat /proc/sys/net/core/wmem_default /proc/sys/net/core/wmem_max'
SO_SNDBUF=0x7 SO_RCVBUF=0x8
domyślnie:            SO_SNDBUF=212992 SO_RCVBUF=212992
po ustawieniu 1 MiB:   SO_SNDBUF=2097152 SO_RCVBUF=2097152
212992
4194304
```

Trzy różnice:

- **Numery opcji** to `7`/`8` zamiast `0x1001`/`0x1002`. Kod C tego nie widzi, bo bierze stałe z nagłówka. Kod Darta z `RawSocketOption.fromInt` musi je wybrać sam, stąd warunek w `powiekszBufory`.
- **Domyślny bufor** to 208 KiB (`net.core.wmem_default`), a nie 8 KiB. Problem z sekcji 5 jest więc na Linuksie znacznie mniejszy.
- **Jądro podwaja ustawioną wartość** (część bufora idzie na struktury wewnętrzne), a górny limit wyznacza `net.core.wmem_max`/`rmem_max`. Bez uprawnień administratora nie da się go przekroczyć. W tej maszynie Podmana limit wynosi 4 MiB, na innych dystrybucjach bywa mniejszy, i wtedy `setsockopt` po cichu przycina wartość.

Pomiar z sekcji 5 w kontenerze. Najpierw bez powiększania buforów (`pomiar_nb` i `backend_nb` to warianty bez `setsockopt` i bez `powiekszBufory`), potem z nim:

```console
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm sh -c 'for i in 1 2 3; do ./pomiar_nb ./backend_nb 2>/dev/null; done'
stdin/stdout: 23.04 ms/rundę, 347 MiB/s w każdą stronę
gniazdo Unix: 11.31 ms/rundę, 707 MiB/s w każdą stronę
stdin/stdout: 21.49 ms/rundę, 372 MiB/s w każdą stronę
gniazdo Unix: 10.25 ms/rundę, 781 MiB/s w każdą stronę
stdin/stdout: 28.11 ms/rundę, 285 MiB/s w każdą stronę
gniazdo Unix: 17.52 ms/rundę, 457 MiB/s w każdą stronę
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm sh -c 'for i in 1 2; do ./pomiar ./backend 2>/dev/null; done'
stdin/stdout: 24.17 ms/rundę, 331 MiB/s w każdą stronę
gniazdo Unix: 9.99 ms/rundę, 801 MiB/s w każdą stronę
stdin/stdout: 22.73 ms/rundę, 352 MiB/s w każdą stronę
gniazdo Unix: 8.62 ms/rundę, 928 MiB/s w każdą stronę
```

Na Linuksie gniazdo jest szybsze od potoków już z domyślnymi buforami, a powiększenie daje niewiele. Wolniejsze są za to potoki: domyślny bufor potoku w Linuksie ma 64 KiB (`fcntl(fd, F_GETPIPE_SZ)` w kontenerze zwraca 65536), więc 8 MiB przechodzi w ponad stu porcjach. Bezwzględne liczby nie nadają się do porównań z macOS. Kontener działa w maszynie wirtualnej z 3 procesorami współdzielonymi z resztą systemu (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)). Wniosek przenosi się jednak na oba systemy: dla dużych ramek wybierz gniazdo i ustaw bufory po obu stronach. Na macOS to konieczność, na Linuksie nie szkodzi.

> **Pułapka:** ścieżka gniazda Unix ma limit długości z rozmiaru `sun_path`: 104 bajty na macOS i 108 na Linuksie (sprawdzone `sizeof` w obu systemach). Sam `$TMPDIR` na macOS (`/var/folders/.../T/`) ma 49 znaków, prawie połowę limitu, zanim dodasz nazwę pliku. Host w tym module używa krótkiego `/tmp/...` na obu systemach.

## Ściągawka

| Element | W Dart (`dart:io`) | Na co uważać |
|---------|---------------------|--------------|
| backend | `dart compile exe` (albo `dart build cli`, gdy są haki) | binarka ~6 MB, start w milisekundach, bez JIT |
| kanał przez potoki | `stdin` / `stdout` | **każdy** `print` psuje protokół — logi tylko na `stderr` |
| kanał przez gniazdo Unix | `InternetAddress(sciezka, type: InternetAddressType.unix)`, port `0` | plik gniazda zostaje po awarii; ścieżka ≤ 104 B na macOS, ≤ 108 B na Linuksie |
| ramkowanie | nagłówek 12 B: długość, typ, id | strumień nie zna granic wiadomości — parser musi składać kawałki |
| zdarzenia | ramki z id żądania, które je wywołało | host musi umieć odebrać ramkę, o którą „nie prosił” |
| duże bufory | jedna ramka z danymi | domyślny bufor gniazda Unix na macOS to 8 KiB (na Linuksie 208 KiB) — powiększ go |
| awaria backendu | host widzi EOF / `EPIPE`, potem `waitpid` | bez `SIG_IGN` na `SIGPIPE` zapis zabija **hosta** |
| zamykanie | ramka „zamknij”, EOF na stdin, `SIGTERM` | `ProcessSignal.sigterm.watch()` trzyma proces przy życiu, dopóki go nie anulujesz |

---

## Podsumowanie

1. Dart 3.14.2 nie kompiluje się do biblioteki dla hosta C — natywny frontend uruchamia backend AOT jako proces potomny i rozmawia z nim protokołem.
2. Strumień bajtów nie ma granic wiadomości: nagłówek stałej długości (długość, typ, id) i parser, który składa kawałki bez kwadratowego kopiowania, z limitem rozmiaru ramki.
3. Id żądania w każdej ramce pozwala przeplatać odpowiedzi, zdarzenia postępu i wiele żądań w locie.
4. Przy potokach `stdout` należy wyłącznie do protokołu; logi idą na `stderr`, który host przekazuje dalej albo wyczytuje.
5. W C: pętle wokół `write`/`read`, zamknięte końcówki potoków w dziecku, `SIGPIPE` ignorowany, `poll` z limitem czasu.
6. Gniazdo Unix: `close()` usuwa plik, awaria go zostawia (`File exists…` przy następnym `bind`), ścieżka ≤ 104 B (macOS) lub 108 B (Linux); `Socket.close()` zamyka tylko zapis — kończ przez `destroy()`.
7. Domyślne 8 KiB bufora gniazda Unix na macOS ogranicza przepustowość do ~120–170 MiB/s. Po powiększeniu do 1 MiB po obu stronach gniazdo osiąga 1–3 GiB/s, więcej niż potoki.
8. Awarię rozpoznajesz po EOF/`EPIPE`, przyczynę po `waitpid`; restartuj z rosnącym odczekaniem i pamiętaj, że stan backendu przepadł.
9. Ten sam host i backend działają na Linuksie bez zmian w logice. Różnią się numery opcji gniazd (`7`/`8`), domyślny bufor gniazda Unix (208 KiB) i limit ścieżki gniazda (108 B).

---

## Ćwiczenia

### Ćwiczenie 1: Ile ramek i kiedy? (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'package:backend/protokol.dart';

void main() {
  final p = ParserRamek();
  final a = [...kodujNaglowek(Typ.zamknij, 9, 0)];
  final b = [...kodujNaglowek(Typ.ping, 1, 2), 0xAA, 0xBB];
  print(p.dodaj(a.sublist(0, 11)).length);
  print(p.dodaj([...a.sublist(11), ...b.sublist(0, 13)]));
  print(p.dodaj(b.sublist(13)));
  print(p.dodaj([]));
}
```

Co wypisze program?

<details><summary>Odpowiedź</summary>

```
0
[Ramka(typ: 8, id: 9, 0 B)]
[Ramka(typ: 1, id: 1, 2 B)]
[]
```

- 11 bajtów to za mało nawet na nagłówek — zero ramek.
- Drugi kawałek dopełnia nagłówek ramki `zamknij` (12 B, długość 0 — kompletna sama nagłówkiem) i dokłada cały nagłówek `ping` plus 1 z 2 bajtów danych. Ramka `ping` jest niepełna i czeka.
- Trzeci kawałek to ostatni bajt danych `ping`.
- Pusty kawałek jest poprawny i nic nie zmienia. Ramka o długości 0 to pełnoprawna ramka — dobry sposób na sygnały bez danych.

</details>

### Ćwiczenie 2: Backend „mówi” 1,8 GB (Znajdź błąd)

Backend działa w testach jednostkowych, ale host przy każdym starcie zgłasza „ramka za duża” i zrywa połączenie. W `main` backendu ktoś dodał na początku `print('gotowy');`. Ten program odtwarza to, co widzi parser hosta:

```dart
// plik: bin/cw2.dart
import 'dart:convert';

import 'package:backend/protokol.dart';

void main() {
  // Tak wygląda strumień stdout backendu, który przy starcie zrobił print('gotowy').
  final strumien = [...utf8.encode('gotowy\n'), ...kodujNaglowek(Typ.pong, 1, 0)];
  try {
    print(ParserRamek().dodaj(strumien));
  } on FormatException catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// ramka za duża: 1869901671 B
```

Skąd ta liczba i jak trwale zapobiec takim błędom?

<details><summary>Odpowiedź</summary>

Pierwsze 4 bajty strumienia to `g`, `o`, `t`, `o` = `0x67 0x6F 0x74 0x6F`, odczytane jako little-endian `0x6F746F67` = 1 869 901 671. Parser bierze tekst za nagłówek ramki. Bez limitu `maksDlugosc` próbowałby czekać na 1,8 GB danych (albo je zaalokować), a host wisiałby bez komunikatu.

Poprawki, od najważniejszej:

1. Logi tylko na `stderr` (`stderr.writeln`, `package:logging` z handlerem piszącym na stderr). `print` w backendzie mówiącym przez stdout to błąd.
2. Jeśli boisz się, że zależność coś wypisze na stdout, użyj gniazda Unix zamiast potoków — wtedy stdout nie jest kanałem protokołu.
3. Dodaj do nagłówka **magiczną liczbę** (np. 4 bajty `GRF1`) — parser odrzuci śmieci od razu z czytelnym komunikatem, zamiast interpretować je jako długość.

</details>

### Ćwiczenie 3: Jedno zdarzenie = jedna ramka? (Przepisz idiomatycznie)

Ten klient zakłada, że pierwsze zdarzenie strumienia `stdout` zawiera całą odpowiedź:

```dart
// plik: bin/cw3_naiwnie.dart
import 'dart:io';
import 'dart:typed_data';

import 'package:backend/protokol.dart';

Future<void> main() async {
  final p = await Process.start(Platform.resolvedExecutable, ['run', 'bin/backend.dart']);
  p.stdin
    ..add(kodujNaglowek(Typ.ping, 1, 1 << 20))
    ..add(Uint8List(1 << 20));
  // „Jedno zdarzenie danych = jedna ramka” — założenie z gniazd datagramowych.
  final kawalek = await p.stdout.first;
  final dlugosc = ByteData.sublistView(Uint8List.fromList(kawalek)).getUint32(0, Endian.little);
  print('nagłówek mówi: $dlugosc B, kawałek ma: ${kawalek.length - rozmiarNaglowka} B danych');
  p.kill();
}
// Przykładowe wyjście (zależy od maszyny):
// nagłówek mówi: 1048576 B, kawałek ma: 0 B danych
```

Przepisz go tak, żeby odbierał pełną ramkę, a potem zamykał backend i kończył się sam (bez `kill`).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3.dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:backend/protokol.dart';

Future<void> main() async {
  final p = await Process.start(Platform.resolvedExecutable, ['run', 'bin/backend.dart']);
  final ramki = StreamIterator(p.stdout.expand(ParserRamek().dodaj));
  p.stdin
    ..add(kodujNaglowek(Typ.ping, 1, 1 << 20))
    ..add(Uint8List(1 << 20))
    ..add(kodujNaglowek(Typ.zamknij, 0, 0));
  await p.stdin.close(); // EOF dla backendu — gdyby zamknij nie dotarło
  await ramki.moveNext();
  print('odebrano: ${ramki.current}');
  print('kod wyjścia: ${await p.exitCode}');
  await ramki.cancel(); // wstrzymana subskrypcja stdout też trzymałaby proces
}
// Oczekiwane wyjście:
// odebrano: Ramka(typ: 2, id: 1, 1048576 B)
// kod wyjścia: 0
```

- `stdout.expand(parser.dodaj)` zamienia strumień kawałków w strumień ramek — granice kawałków przestają mieć znaczenie.
- `StreamIterator` pozwala czytać ramki „po kolei” w stylu `read` z C.
- `ramki.cancel()` jest konieczne: `StreamIterator` po `moveNext` trzyma **wstrzymaną** subskrypcję `stdout`, a ta utrzymuje proces klienta przy życiu nawet po zakończeniu backendu. Bez tej linii program wypisuje obie linie i wisi.

</details>

### Ćwiczenie 4: Klient z wieloma żądaniami w locie (Zadanie)

Napisz w Darcie klasę `KlientBackendu`, która:

- uruchamia backend i nadaje żądaniom kolejne id,
- pozwala wysłać kilka żądań naraz i zwraca `Future<Ramka>` dla każdego,
- przekazuje zdarzenia postępu do opcjonalnego callbacku danego żądania,
- ma limit czasu na żądanie,
- gdy backend padnie, kończy błędem **wszystkie** oczekujące żądania i odrzuca nowe.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:backend/protokol.dart';

final class KlientBackendu {
  final Process _proces;
  final _oczekujace = <int, (Completer<Ramka>, void Function(int)?)>{};
  late final StreamSubscription<Ramka> _sub;
  var _nastepneId = 1;
  var _dziala = true;

  KlientBackendu._(this._proces) {
    _sub = _proces.stdout.expand(ParserRamek().dodaj).listen(_odebrano,
        onDone: () {
      _dziala = false;
      _porzucWszystkie(StateError('backend zakończył działanie'));
    });
    _proces.stderr.drain<void>();
    // Zapis do stdin martwego procesu kończy się asynchronicznym
    // SocketException (EPIPE) na `stdin.done` — bez obsługi zabija program.
    _proces.stdin.done.ignore();
  }

  static Future<KlientBackendu> uruchom() async => KlientBackendu._(await Process.start(
      Platform.resolvedExecutable, ['run', 'bin/backend.dart']));

  Future<Ramka> zadanie(int typ, List<int> dane,
      {void Function(int procent)? postep,
      Duration limit = const Duration(seconds: 5)}) {
    if (!_dziala) return Future.error(StateError('backend nie działa'));
    final id = _nastepneId++;
    final c = Completer<Ramka>();
    _oczekujace[id] = (c, postep);
    _proces.stdin
      ..add(kodujNaglowek(typ, id, dane.length))
      ..add(dane);
    return c.future.timeout(limit, onTimeout: () {
      _oczekujace.remove(id); // spóźniona odpowiedź zostanie zignorowana
      throw TimeoutException('żądanie $id', limit);
    });
  }

  void _odebrano(Ramka r) {
    final wpis = _oczekujace[r.id];
    if (wpis == null) return;
    if (r.typ == Typ.postep) {
      wpis.$2?.call(ByteData.sublistView(r.dane).getUint32(0, Endian.little));
      return;
    }
    _oczekujace.remove(r.id);
    wpis.$1.complete(r);
  }

  void _porzucWszystkie(Object blad) {
    for (final (c, _) in _oczekujace.values) {
      c.completeError(blad);
    }
    _oczekujace.clear();
  }

  Future<int> zamknij() async {
    if (_dziala) _proces.stdin.add(kodujNaglowek(Typ.zamknij, 0, 0));
    await _proces.stdin.close().catchError((_) {});
    final kod = await _proces.exitCode;
    await _sub.cancel();
    return kod;
  }
}

Future<void> main() async {
  final k = await KlientBackendu.uruchom();
  final wyniki = await Future.wait([
    k.zadanie(Typ.inwersja, Uint8List(4 << 20),
        postep: (p) => print('A: $p%')),
    k.zadanie(Typ.ping, [1, 2, 3]),
  ]);
  print(wyniki);

  k.zadanie(Typ.awaria, []).ignore();
  final zgubione = k.zadanie(Typ.ping, [4]); // backend padnie, zanim odpowie
  try {
    await zgubione;
  } on StateError catch (e) {
    print('ping po awarii: ${e.message}');
  }
  print('kod wyjścia: ${await k.zamknij()}');
}
```

```
A: 25%
A: 50%
A: 75%
A: 100%
[Ramka(typ: 4, id: 1, 4194304 B), Ramka(typ: 2, id: 2, 3 B)]
ping po awarii: backend zakończył działanie
kod wyjścia: 70
```

- Mapa `id → (Completer, callback)` to sedno multipleksowania; ramki postępu nie zdejmują wpisu z mapy, odpowiedź końcowa tak.
- Backend przetwarza żądania po kolei, więc `ping` (id 2) dostaje odpowiedź dopiero po inwersji. Kolejność odpowiedzi jest jednak sprawą backendu — klient opiera się wyłącznie na id.
- `_proces.stdin.done.ignore()` — w pierwszej wersji `zamknij()` po awarii backendu kończyło program wyjątkiem `SocketException: Write failed (OS Error: Broken pipe, errno = 32)`. VM Darta ignoruje `SIGPIPE`, ale błąd zapisu do martwego procesu trafia asynchronicznie do `stdin.done`, a nieobsłużony zabija program.
- Kolejność `awaria` przed `ping` jest celowa: backend obsługuje ramki po kolei, więc `ping` wysłany przed `awaria` dostałby jeszcze odpowiedź.

</details>

---

**Następny moduł:** [2.2 Formaty wymiany danych](02-formaty-wymiany.md)
**Poprzedni moduł:** [1.7 Linux jako platforma docelowa: kompilacja skrośna z macOS](../01-ffi/07-kompilacja-na-linuksa.md)
