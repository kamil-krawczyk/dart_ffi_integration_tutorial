---
id: "2.3"
title: "Pamięć współdzielona między procesami"
difficulty: "advanced"
section: "02-osobny-proces"
prerequisites:
  - "FFI: pamięć i własność"
  - "Dart jako osobny proces backendu"
  - "Formaty wymiany danych"
---

# 2.3 Pamięć współdzielona między procesami

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.2 FFI: pamięć i własność](../01-ffi/02-pamiec-i-wlasnosc.md), [2.1 Dart jako osobny proces backendu](01-backend-jako-proces.md), [2.2 Formaty wymiany danych](02-formaty-wymiany.md)
- **Cele nauki:**
  1. Tworzyć i mapować segment POSIX (`shm_open`/`ftruncate`/`mmap`) po stronie C i po stronie Darta przez `dart:ffi`, łącznie z poprawnym wiązaniem funkcji wariadycznej `shm_open`.
  2. Zaprojektować układ segmentu: nagłówek z magiczną liczbą i wersją, wyrównane bufory, podwójne buforowanie.
  3. Synchronizować procesy przez gniazdo albo potok (przesyłając tylko indeksy i numery sekwencyjne) albo przez operacje atomowe z barierami wywoływane przez FFI.
  4. Znać pułapki: limit nazwy, jednorazowe `ftruncate` na macOS, rozmiar strony, segmenty osierocone po awarii, widoki po `munmap`.
  5. Uruchomić te same programy na Linuksie i wiedzieć, co się tam zmienia: stałe, `errno`, `/dev/shm`, limity.

> **Środowisko:** host i pomocnicza biblioteka C kompilowane `clang` z Xcode Command Line Tools, rozmiar strony z `pagesize` (macOS). Sekcja 6 uruchamia te same programy na Linuksie: Dart przez `dart compile exe --target-os linux`, C przez `zig cc` z `nix-shell -p zig`, a całość w kontenerze `podman run --platform linux/arm64 docker.io/library/debian:bookworm` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)).

---

W module [2.1](01-backend-jako-proces.md) klatka 8 MiB szła przez potok albo gniazdo: host kopiował ją do jądra, jądro do backendu i to samo z powrotem. Pamięć współdzielona usuwa te kopie. Oba procesy mapują ten sam segment pamięci fizycznej, a przez kanał sterujący idzie tylko 8-bajtowy komunikat „bufor 1, klatka 57 gotowa”. Po stronie Darta segment to zwykły `Pointer<Uint8>`, a `asTypedList` (moduł [1.2](../01-ffi/02-pamiec-i-wlasnosc.md)) daje `Uint8List`/`Uint32List` patrzące wprost na piksele hosta.

---

## 1. Segment POSIX z Darta

Funkcje `shm_open`, `ftruncate`, `mmap` i reszta są w libc, która jest już w procesie. `@Native` bez `assetId` znajdzie je więc przez wyszukiwanie w procesie (moduł [1.1](../01-ffi/01-typy-struktury-abi.md)). Nie trzeba żadnej własnej biblioteki.

```dart
// plik: lib/posix.dart
// Minimalne wiązania do POSIX shm/mmap z libc (macOS i Linux).
// Symbole libc są już w procesie, więc @Native bez assetu znajduje je
// przez wyszukiwanie w procesie (moduł 1.1).
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';

// Stałe z <fcntl.h> i <sys/mman.h>. O_CREAT i O_EXCL są na każdym systemie INNE.
const oRdwr = 0x0002;
final oCreat = Platform.isMacOS ? 0x0200 : 0x0040;
final oExcl = Platform.isMacOS ? 0x0800 : 0x0080;
const protRead = 0x01, protWrite = 0x02, mapShared = 0x0001;
final mapFailed = Pointer<Void>.fromAddress(-1);

// int shm_open(const char *, int, ...);  — trzeci argument jest WARIADYCZNY.
@Native<Int Function(Pointer<Utf8>, Int, VarArgs<(Int,)>)>(symbol: 'shm_open')
external int shmOpen(Pointer<Utf8> nazwa, int flagi, int tryb);

@Native<Int Function(Pointer<Utf8>)>(symbol: 'shm_unlink')
external int shmUnlink(Pointer<Utf8> nazwa);

@Native<Int Function(Int, Int64)>(symbol: 'ftruncate')
external int ftruncate(int fd, int rozmiar);

@Native<Pointer<Void> Function(Pointer<Void>, Size, Int, Int, Int, Int64)>(symbol: 'mmap')
external Pointer<Void> mmap(
    Pointer<Void> adres, int dlugosc, int ochrona, int flagi, int fd, int przesuniecie);

@Native<Int Function(Pointer<Void>, Size)>(symbol: 'munmap')
external int munmap(Pointer<Void> adres, int dlugosc);

@Native<Int Function(Int)>(symbol: 'close')
external int close(int fd);

@Native<Int Function(Int, Pointer<Uint8>)>(symbol: 'fstat')
external int fstat(int fd, Pointer<Uint8> bufor);

// errno to zmienna wątku; libc udostępnia ją przez funkcję o nazwie zależnej
// od systemu. @Native rozwiązuje symbol przy pierwszym wywołaniu, więc
// brakujący na danym systemie symbol drugiej funkcji niczemu nie szkodzi.
@Native<Pointer<Int> Function()>(symbol: '__error', isLeaf: true)
external Pointer<Int> _errnoMacos();

@Native<Pointer<Int> Function()>(symbol: '__errno_location', isLeaf: true)
external Pointer<Int> _errnoLinux();

/// errno ostatniego wywołania.
int get errno => (Platform.isMacOS ? _errnoMacos() : _errnoLinux()).value;

@Native<Pointer<Utf8> Function(Int)>(symbol: 'strerror')
external Pointer<Utf8> _strerror(int kod);

String opisBledu(int kod) => _strerror(kod).toDartString();
```

Trzy rzeczy w tych wiązaniach są ważniejsze, niż wyglądają:

- **Stałe i symbole są zależne od systemu.** `O_CREAT` to `0x200` na macOS i `0x40` na Linuksie, `O_EXCL` to `0x800` i `0x80`. Dlatego `oCreat` i `oExcl` są `final`, a nie `const`, i wybierane przez `Platform.isMacOS`. Wartości przepisano z nagłówków obu systemów, a sekcja 6 sprawdza je uruchomieniem. `errno` libc udostępnia przez funkcję o innej nazwie na każdym systemie. `@Native` rozwiązuje symbol leniwie, przy pierwszym wywołaniu, więc obie deklaracje mogą stać obok siebie, a brak `__errno_location` na macOS niczemu nie przeszkadza.
- **`shm_open` jest wariadyczne:** `int shm_open(const char *, int, ...)`. Na arm64 macOS argumenty wariadyczne idą **na stos**, a zwykłe do rejestrów. Wiązanie `Int Function(Pointer<Utf8>, Int, Int)` umieści tryb w rejestrze, a funkcja przeczyta go ze stosu, czyli przeczyta śmieci. Sprawdzone przez `fstat` na deskryptorze:

Pomocniczy program `bin/proba.dart` (kod w sekcji 6) tworzy segment przez obie wersje wiązania i odczytuje tryb przez `fstat` (pole `st_mode` leży na macOS arm64 pod przesunięciem 4):

```console
$ dart run bin/proba.dart | grep tryb
VarArgs: tryb 600
bez VarArgs: tryb 640
```

  Segment „bez `VarArgs`” dostał prawa `0640`, a więc czytelne dla grupy. Wartość zależy od tego, co akurat leżało na stosie. To błąd bezpieczeństwa, którego nie widać w testach. Na Linuksie (arm64 i x86_64) argumenty wariadyczne idą tymi samymi rejestrami co zwykłe, więc złe wiązanie **przypadkiem działa** (sekcja 6). Kod sprawdzony tylko na Linuksie może więc ukrywać ten błąd do pierwszego uruchomienia na Macu.
- **`errno` czytamy osobnym wywołaniem FFI.** Między `shm_open` a `__error()` VM Darta może wykonać własne wywołania systemowe (np. GC) i nadpisać `errno`. W praktyce, przy odczycie zaraz po błędzie, działa to niezawodnie, ale gwarancji nie ma. Jeśli kod błędu jest krytyczny, zrób małą funkcję C, która zwraca go razem z wynikiem.

Opakowanie w klasę pilnuje kolejności kroków i sprzątania:

```dart
// plik: lib/wspolna_pamiec.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';

import 'posix.dart';

class BladShm implements Exception {
  BladShm(this.operacja, this.kod);
  final String operacja;
  final int kod;
  @override
  String toString() => 'BladShm: $operacja: ${opisBledu(kod)} (errno $kod)';
}

/// Segment POSIX shm zmapowany do pamięci procesu.
class WspolnaPamiec {
  WspolnaPamiec._(this.nazwa, this.rozmiar, this._adres);

  final String nazwa;
  final int rozmiar;
  Pointer<Uint8> _adres;

  /// Tworzy NOWY segment (O_EXCL) o danym rozmiarze, z prawami tylko dla właściciela.
  factory WspolnaPamiec.utworz(String nazwa, int rozmiar) =>
      _otworz(nazwa, rozmiar, oRdwr | oCreat | oExcl, ustawRozmiar: true);

  /// Otwiera segment utworzony przez inny proces.
  factory WspolnaPamiec.otworz(String nazwa, int rozmiar) =>
      _otworz(nazwa, rozmiar, oRdwr, ustawRozmiar: false);

  static WspolnaPamiec _otworz(String nazwa, int rozmiar, int flagi,
      {required bool ustawRozmiar}) {
    final fd = using((arena) => shmOpen(nazwa.toNativeUtf8(allocator: arena), flagi, 0x180)); // 0600
    if (fd < 0) throw BladShm('shm_open($nazwa)', errno);
    try {
      if (ustawRozmiar && ftruncate(fd, rozmiar) != 0) {
        throw BladShm('ftruncate', errno);
      }
      final p = mmap(nullptr, rozmiar, protRead | protWrite, mapShared, fd, 0);
      if (p == mapFailed) throw BladShm('mmap', errno);
      return WspolnaPamiec._(nazwa, rozmiar, p.cast());
    } finally {
      close(fd); // mapowanie żyje dalej bez deskryptora
    }
  }

  Pointer<Uint8> get adres {
    if (_adres == nullptr) throw StateError('segment $nazwa jest odmapowany');
    return _adres;
  }

  /// Widok bez kopiowania. Ważny tylko do [odmapuj]!
  Uint8List bajty([int od = 0, int? dlugosc]) =>
      (adres + od).asTypedList(dlugosc ?? rozmiar - od);

  void odmapuj() {
    if (_adres == nullptr) return;
    munmap(_adres.cast(), rozmiar);
    _adres = nullptr;
  }

  /// Usuwa NAZWĘ segmentu; pamięć znika, gdy odmapują ją wszyscy.
  static void usun(String nazwa) =>
      using((arena) => shmUnlink(nazwa.toNativeUtf8(allocator: arena)));
}
```

```dart
// plik: bin/podstawy.dart
import 'dart:io';

import 'package:shm/wspolna_pamiec.dart';

void main() {
  final nazwa = '/grf-$pid';
  final a = WspolnaPamiec.utworz(nazwa, 1 << 20);
  final b = WspolnaPamiec.otworz(nazwa, 1 << 20); // drugie mapowanie, jak w innym procesie
  print('adresy różne: ${a.adres.address != b.adres.address}');

  a.bajty()[100] = 42;
  print('b widzi zapis a: ${b.bajty()[100]}');
  print('nowy segment wyzerowany: ${b.bajty(0, 100).every((x) => x == 0)}');

  try {
    WspolnaPamiec.utworz(nazwa, 1 << 20);
  } on BladShm catch (e) {
    print(e);
  }
  try {
    final dluga = WspolnaPamiec.utworz('/${'x' * 31}', 4096); // 32 znaki
    print('32 znaki: OK');
    dluga.odmapuj();
    WspolnaPamiec.usun(dluga.nazwa);
  } on BladShm catch (e) {
    print(e);
  }

  a.odmapuj();
  b.odmapuj();
  WspolnaPamiec.usun(nazwa);
  try {
    WspolnaPamiec.otworz(nazwa, 1 << 20);
  } on BladShm catch (e) {
    print(e);
  }
}
// Przykładowe wyjście (zależy od maszyny):
// adresy różne: true
// b widzi zapis a: 42
// nowy segment wyzerowany: true
// BladShm: shm_open(/grf-84373): File exists (errno 17)
// BladShm: shm_open(/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx): File name too long (errno 63)
// BladShm: shm_open(/grf-84373): No such file or directory (errno 2)
```

Co tu widać:

- Dwa mapowania tego samego segmentu mają **różne adresy**, ale wspólną pamięć. Dlatego adresu wskaźnika nie wolno przekazywać drugiemu procesowi. Przekazuje się **przesunięcie** od początku segmentu.
- Nowy segment jest wyzerowany (`ftruncate` rozszerza obiekt zerami).
- `O_EXCL` chroni przed przypadkowym podłączeniem się do cudzego (albo osieroconego) segmentu.
- 32-znakowa nazwa (z ukośnikiem) przekracza limit macOS. 31 znaków przechodzi. Na Linuksie ta sama nazwa przechodzi (sekcja 6), więc program sprząta też po udanej próbie.

> **Pułapka:** na macOS `ftruncate` na segmencie shm działa **tylko raz**. Każde kolejne wywołanie zwraca `EINVAL`, nawet z tym samym rozmiarem (sprawdzone w `bin/proba.dart`). Segmentu nie da się więc powiększyć. Przy zmianie rozdzielczości okna utwórz nowy segment pod nową nazwą i przełącz na niego obie strony komunikatem. Na Linuksie `ftruncate` można powtarzać (sekcja 6), ale kod przenośny i tak musi zakładać zachowanie macOS.

---

## 2. Układ segmentu: kontrakt binarny

Segment to format binarny jak każdy inny z modułu [2.2](02-formaty-wymiany.md), tylko czytany w miejscu. Musi mieć magiczną liczbę, wersję i wymiary. Bufory muszą być wyrównane, żeby po stronie Darta dało się na nich zrobić `Uint32List.sublistView` (offset podzielny przez 4) i żeby C mogło czytać piksele jako `uint32_t`.

```c
// plik: host/wspolne.h
// Układ segmentu pamięci współdzielonej — KONTRAKT między hostem a backendem.
#pragma once
#include <stdint.h>

#define WSP_MAGIA 0x31465247u /* "GRF1" w little-endian */
#define WSP_WERSJA 1u
#define WSP_DANE_OD 4096u     /* bufory od granicy 4 KiB (strona na Apple Silicon: 16 KiB) */

typedef struct {
  uint32_t magia, wersja;
  uint32_t szer, wys;        /* klatka RGBA8 */
  uint32_t liczba_buforow;   /* 2 = podwójne buforowanie */
  uint32_t rozmiar_bufora;   /* szer * wys * 4, wielokrotność 4096 */
  uint32_t seq[2];           /* numer klatki, która leży w buforze i */
} wsp_naglowek;              /* 32 B; reszta pierwszej strony zarezerwowana */

/* Komunikat po potoku w obie strony: 8 B, little-endian. */
typedef struct {
  uint32_t indeks; /* który bufor */
  uint32_t seq;    /* numer klatki — odpowiedź musi go powtórzyć */
} wsp_komunikat;
```

```
 0        32                  4096                      4096+B                  4096+2B
 ┌─────────┬───────────────────┬─────────────────────────┬─────────────────────────┐
 │nagłówek │ zarezerwowane     │ bufor 0 (RGBA8, B bajtów)│ bufor 1 (RGBA8)         │
 └─────────┴───────────────────┴─────────────────────────┴─────────────────────────┘
```

> **Pułapka:** strona pamięci na Apple Silicon ma **16 KiB**, nie 4 KiB:
>
> ```console
> $ pagesize
> 16384
> ```
>
> Na Linuksie w kontenerze arm64 `getconf PAGESIZE` zwraca 4096, ale jądra Linuksa dla arm64 bywają też konfigurowane z większymi stronami.
>
> Dla jednego `mmap` całego segmentu nie ma to znaczenia. Jeśli jednak chcesz mapować bufory **osobno** (`mmap` z niezerowym `offset`), przesunięcie musi być wielokrotnością rozmiaru strony. Wtedy `WSP_DANE_OD` i rozmiar bufora zaokrąglaj do `sysconf(_SC_PAGESIZE)`, a nie do stałej 4096.

---

## 3. Host w C i backend w Darcie: podwójne buforowanie

Schemat przepływu jest taki: host „renderuje” klatkę `k` do bufora `k % 2`, zapisuje jej numer w `seq[i]` i wysyła potokiem komunikat `{i, k}`. Backend odwraca kolory **w miejscu**, w pamięci hosta, i odsyła ten sam komunikat. Host w tym czasie przygotowuje następną klatkę w drugim buforze. Przed ponownym użyciem bufora `i` czeka na jego zwrot. W drodze są więc najwyżej dwie klatki. Ten sam program w trybie `kopia` przesyła całą klatkę potokiem tam i z powrotem, jak w 2.1, żeby można było porównać.

```c
// plik: host/host_shm.c
// Host: tworzy segment, uruchamia backend Darta, przesyła klatki przez
// pamięć współdzieloną (tryb "shm") albo przez potok (tryb "kopia").
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <spawn.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>
#include "wspolne.h"

extern char **environ;

static void pisz(int fd, const void *p, size_t n) {
  const char *c = p;
  while (n > 0) {
    ssize_t w = write(fd, c, n);
    if (w < 0) { if (errno == EINTR) continue; perror("write"); exit(1); }
    c += w; n -= (size_t)w;
  }
}
static void czytaj(int fd, void *p, size_t n) {
  char *c = p;
  while (n > 0) {
    ssize_t r = read(fd, c, n);
    if (r == 0) { fprintf(stderr, "host: EOF od backendu\n"); exit(1); }
    if (r < 0) { if (errno == EINTR) continue; perror("read"); exit(1); }
    c += r; n -= (size_t)r;
  }
}
static double teraz_ms(void) {
  struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t);
  return t.tv_sec * 1e3 + t.tv_nsec / 1e6;
}
/* "Renderuje" klatkę k: wszystkie bajty RGB = k mod 256, alfa = 255. */
static void renderuj(uint8_t *px, size_t n, uint32_t k) {
  memset(px, (int)(k & 0xff), n);
  for (size_t i = 3; i < n; i += 4) px[i] = 255;
}
static int sprawdz(const uint8_t *px, uint32_t k) {
  return px[0] == (uint8_t)(255 - (k & 0xff)) && px[3] == 255;
}

int main(int argc, char **argv) {
  if (argc < 3) { fprintf(stderr, "użycie: %s <backend> shm|kopia\n", argv[0]); return 2; }
  int tryb_kopii = strcmp(argv[2], "kopia") == 0;
  signal(SIGPIPE, SIG_IGN);

  const uint32_t szer = 1920, wys = 1080, klatek = 200;
  const size_t bufor = (size_t)szer * wys * 4;
  const size_t rozmiar = WSP_DANE_OD + 2 * bufor;

  char nazwa[32];
  snprintf(nazwa, sizeof nazwa, "/grf-%d", (int)getpid()); /* <= 31 znaków! */
  int fd = shm_open(nazwa, O_RDWR | O_CREAT | O_EXCL, 0600);
  if (fd < 0) { perror("shm_open"); return 1; }
  if (ftruncate(fd, (off_t)rozmiar) != 0) { perror("ftruncate"); return 1; }
  uint8_t *baza = mmap(NULL, rozmiar, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
  close(fd);
  if (baza == MAP_FAILED) { perror("mmap"); return 1; }

  wsp_naglowek *h = (wsp_naglowek *)baza;
  *h = (wsp_naglowek){WSP_MAGIA, WSP_WERSJA, szer, wys, 2, (uint32_t)bufor, {0, 0}};
  uint8_t *bufory[2] = {baza + WSP_DANE_OD, baza + WSP_DANE_OD + bufor};

  int do_b[2], od_b[2];
  pipe(do_b); pipe(od_b);
  posix_spawn_file_actions_t a;
  posix_spawn_file_actions_init(&a);
  posix_spawn_file_actions_adddup2(&a, do_b[0], 0);
  posix_spawn_file_actions_adddup2(&a, od_b[1], 1);
  int zamknij[] = {do_b[0], do_b[1], od_b[0], od_b[1]};
  for (int i = 0; i < 4; i++) posix_spawn_file_actions_addclose(&a, zamknij[i]);
  char *args[] = {argv[1], nazwa, argv[2], NULL};
  pid_t pid;
  if (posix_spawn(&pid, argv[1], &a, NULL, args, environ) != 0) { perror("spawn"); return 1; }
  close(do_b[0]); close(od_b[1]);
  int we = od_b[0], wy = do_b[1];

  double t0 = teraz_ms();
  int bledy = 0;
  if (!tryb_kopii) {
    /* Podwójne buforowanie: najwyżej 2 klatki w drodze. Przed ponownym
       użyciem bufora i czekamy, aż backend go odda. */
    for (uint32_t k = 0; k < klatek + 2; k++) {
      if (k >= 2) {
        wsp_komunikat odp;
        czytaj(we, &odp, sizeof odp);
        if (odp.seq != k - 2 || !sprawdz(bufory[odp.indeks], odp.seq)) bledy++;
      }
      if (k < klatek) {
        uint32_t i = k % 2;
        renderuj(bufory[i], bufor, k);
        h->seq[i] = k;
        wsp_komunikat m = {i, k};
        pisz(wy, &m, sizeof m);
      }
    }
  } else {
    uint8_t *px = bufory[0];
    for (uint32_t k = 0; k < klatek; k++) {
      renderuj(px, bufor, k);
      wsp_komunikat m = {0, k};
      pisz(wy, &m, sizeof m);
      pisz(wy, px, bufor);              /* cała klatka przez potok */
      wsp_komunikat odp;
      czytaj(we, &odp, sizeof odp);
      czytaj(we, px, bufor);            /* i z powrotem */
      if (odp.seq != k || !sprawdz(px, k)) bledy++;
    }
  }
  double ms = teraz_ms() - t0;
  printf("%-5s: %u klatek %ux%u, %.2f ms/klatkę, błędy: %d\n", argv[2], klatek, szer,
         wys, ms / klatek, bledy);

  close(wy);                      /* EOF → backend kończy */
  int status;
  waitpid(pid, &status, 0);
  munmap(baza, rozmiar);
  shm_unlink(nazwa);              /* sprząta HOST — on segment utworzył */
  printf("backend: kod %d, segment %s usunięty\n", WEXITSTATUS(status), nazwa);
  return bledy != 0;
}
```

Kanał sterujący to potok stdin/stdout. Kod uruchamiania i pętle `pisz`/`czytaj` to uproszczone wersje z [2.1](01-backend-jako-proces.md). Backend:

```dart
// plik: bin/backend_shm.dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:shm/wspolna_pamiec.dart';

const magia = 0x31465247, wersja = 1, daneOd = 4096;

/// Czyta z strumienia dokładnie tyle bajtów, ile trzeba, do podanego bufora.
class Czytnik {
  Czytnik(Stream<List<int>> s) : _it = StreamIterator(s);
  final StreamIterator<List<int>> _it;
  List<int> _reszta = const [];
  int _poz = 0;

  /// Wypełnia [cel]; zwraca false przy EOF przed pierwszym bajtem.
  Future<bool> czytaj(Uint8List cel) async {
    var ile = 0;
    while (ile < cel.length) {
      if (_poz == _reszta.length) {
        if (!await _it.moveNext()) {
          if (ile == 0) return false;
          throw const FormatException('urwany komunikat');
        }
        _reszta = _it.current;
        _poz = 0;
      }
      final n = (cel.length - ile).clamp(0, _reszta.length - _poz);
      cel.setRange(ile, ile + n, _reszta, _poz);
      ile += n;
      _poz += n;
    }
    return true;
  }
}

/// Odwraca RGB, zostawia alfę: na little-endian alfa to najstarszy bajt słowa.
void odwroc(Uint32List piksele) {
  for (var i = 0; i < piksele.length; i++) {
    piksele[i] ^= 0x00FFFFFF;
  }
}

Future<void> main(List<String> args) async {
  final [nazwa, tryb] = args;
  // Najpierw sam nagłówek: nie znamy jeszcze rozmiaru segmentu.
  final strona = WspolnaPamiec.otworz(nazwa, daneOd);
  final naglowek = Uint32List.fromList(Uint32List.sublistView(strona.bajty(0, 32)));
  if (naglowek[0] != magia || naglowek[1] != wersja) {
    stderr.writeln('[backend] zły nagłówek: ${naglowek[0].toRadixString(16)}');
    exit(65);
  }
  final rozmiarBufora = naglowek[5];
  strona.odmapuj();

  final shm = WspolnaPamiec.otworz(nazwa, daneOd + 2 * rozmiarBufora);
  // Widoki tworzone RAZ — asTypedList nie kopiuje, to tylko okno na pamięć.
  final bufory = [
    for (var i = 0; i < 2; i++)
      Uint32List.sublistView(shm.bajty(daneOd + i * rozmiarBufora, rozmiarBufora)),
  ];
  stderr.writeln('[backend] $nazwa: ${naglowek[2]}x${naglowek[3]}, tryb $tryb');

  final czytnik = Czytnik(stdin);
  final komunikat = Uint8List(8);
  final kom = ByteData.sublistView(komunikat);
  final kopia = Uint8List(tryb == 'kopia' ? rozmiarBufora : 0);
  while (await czytnik.czytaj(komunikat)) {
    if (tryb == 'kopia') {
      await czytnik.czytaj(kopia);
      odwroc(Uint32List.sublistView(kopia));
      stdout..add(komunikat)..add(kopia);
    } else {
      odwroc(bufory[kom.getUint32(0, Endian.little)]); // w miejscu, w pamięci hosta
      stdout.add(komunikat); // odsyłamy tylko {indeks, seq}
    }
    await stdout.flush();
  }
  shm.odmapuj(); // nazwę usuwa host
  stderr.writeln('[backend] koniec');
}
```

Dwie decyzje w backendzie:

- **Dwa etapy mapowania.** Backend nie zna rozmiaru segmentu, dopóki nie przeczyta nagłówka. Mapuje więc najpierw pierwszą stronę, sprawdza magię i wersję, a dopiero potem całość. Rozmiar mógłby też przyjść w argumentach. Nagłówek jest jednak jedynym źródłem prawdy i nie rozjedzie się z rzeczywistością.
- **Widoki tworzone raz.** `Uint32List.sublistView(shm.bajty(...))` nie kopiuje, tylko zapamiętuje adres i długość. Tworzenie widoku przy każdej klatce byłoby tanie, ale niepotrzebne.

```console
$ dart compile exe bin/backend_shm.dart -o build/backend_shm
Generated: /sciezka/shm/build/backend_shm
$ clang -O2 -Wall -o build/host_shm host/host_shm.c
$ ./build/host_shm ./build/backend_shm shm
[backend] /grf-10810: 1920x1080, tryb shm
[backend] koniec
shm  : 200 klatek 1920x1080, 2.73 ms/klatkę, błędy: 0
backend: kod 0, segment /grf-10810 usunięty
$ ./build/host_shm ./build/backend_shm kopia
[backend] /grf-10815: 1920x1080, tryb kopia
[backend] koniec
kopia: 200 klatek 1920x1080, 5.44 ms/klatkę, błędy: 0
backend: kod 0, segment /grf-10815 usunięty
```

W kilku uruchomieniach tryb `shm` dawał 1,5–2,7 ms na klatkę Full HD, a tryb `kopia` 4,4–9,5 ms. Czas `shm` to prawie wyłącznie praca: `memset` po stronie hosta i pętla odwracająca w Darcie (ok. 1,4 ms na 2 Mpx, patrz ćwiczenie 3), częściowo nakładające się dzięki dwóm buforom. Transport kosztuje dwa wywołania systemowe po 8 bajtów, **niezależnie od rozmiaru klatki**. W trybie `kopia` dochodzą 2 × 8 MiB przez jądro, a do tego `Czytnik` składa klatkę z kawałków po 64 KiB.

> **W aplikacji graficznej:** to jest właściwy wzorzec dla strumienia klatek, np. podglądu filtra na żywo albo wyniku symulacji co klatkę. Bufory w segmencie mogą być od razu źródłem tekstury: host robi z nich `glTexSubImage2D` albo, na Apple Silicon ze wspólną pamięcią, `MTLBuffer` przez `newBufferWithBytesNoCopy` (wymaga wyrównania do strony, czyli 16 KiB; niezweryfikowane w tym tutorialu). Dla pojedynczych dużych operacji na żądanie gniazdo z 2.1 jest prostsze i wystarczająco szybkie.

### Dlaczego tu nie potrzeba barier pamięci

Backend czyta piksele, które host zapisał zwykłymi instrukcjami, bez żadnych operacji atomowych. To poprawne, bo między zapisem a odczytem stoi para `write`/`read` na potoku. Wywołanie systemowe, które przekazuje komunikat, działa jak pełna bariera: wszystko, co host zapisał przed `write`, jest widoczne dla procesu, który zobaczył wynik odpowiadającego mu `read`. To samo dotyczy odpowiedzi. **Zasada:** jeśli każda zmiana właściciela bufora przechodzi przez kanał sterujący (gniazdo, potok, semafor), nie potrzebujesz atomów.

---

## 4. Bez wywołań systemowych: numer sekwencyjny i atomy przez FFI

Czasem kanał sterujący jest za wolny. Przykłady: tysiące drobnych aktualizacji na sekundę albo host, który w pętli renderowania tylko **zagląda**, czy jest nowsza klatka, i nie chce czekać. Wtedy sygnałem jest licznik w samym segmencie. Licznik musi jednak być zapisywany i czytany z **barierami**. Inaczej procesor (arm64 ma słaby model pamięci) albo kompilator może pokazać nowy numer klatki, zanim widoczne będą jej dane.

Dart 3.14.2 nie ma operacji atomowych na `Pointer`. Nie ma ich ani w `dart:ffi`, ani w `package:ffi` 2.2.0. `dart:concurrent` zawiera tylko `Mutex` i `ConditionVariable` dla isolate'ów jednej grupy, a nie dla pamięci między procesami. Rozwiązaniem są trzy funkcje w C wołane jako `isLeaf`:

```c
// plik: host/atomy.c
// Operacje atomowe z barierami — Dart 3.14.2 nie ma ich dla Pointer.
#include <stdint.h>

uint32_t atom_laduj(const uint32_t *p) { return __atomic_load_n(p, __ATOMIC_ACQUIRE); }
void atom_zapisz(uint32_t *p, uint32_t v) { __atomic_store_n(p, v, __ATOMIC_RELEASE); }
uint32_t atom_dodaj(uint32_t *p, uint32_t v) { return __atomic_add_fetch(p, v, __ATOMIC_ACQ_REL); }
```

```dart
// plik: lib/atomy.dart
import 'dart:ffi';

// Krótkie, nieblokujące → isLeaf: true (moduł 1.1). Biblioteka ładowana przez
// DynamicLibrary.open w main; w pakiecie użyłbyś haka (moduł 1.6).
@Native<Uint32 Function(Pointer<Uint32>)>(symbol: 'atom_laduj', isLeaf: true)
external int atomLaduj(Pointer<Uint32> p);

@Native<Void Function(Pointer<Uint32>, Uint32)>(symbol: 'atom_zapisz', isLeaf: true)
external void atomZapisz(Pointer<Uint32> p, int v);

@Native<Uint32 Function(Pointer<Uint32>, Uint32)>(symbol: 'atom_dodaj', isLeaf: true)
external int atomDodaj(Pointer<Uint32> p, int v);
```

Test: producent i konsument w dwóch isolate'ach, każdy z **własnym** mapowaniem segmentu otwartym po nazwie, czyli dokładnie tak, jakby były w dwóch procesach. Słowo 0 to numer opublikowanej klatki, a słowo 1 potwierdzenie konsumenta:

```dart
// plik: bin/seq.dart
// Producent i konsument w dwóch isolate'ach, każdy z WŁASNYM mapowaniem
// segmentu (jak dwa procesy). Synchronizacja tylko przez numer sekwencyjny.
import 'dart:ffi';
import 'dart:io';
import 'dart:isolate';

import 'package:shm/atomy.dart';
import 'package:shm/wspolna_pamiec.dart';

const rozmiar = 4096, klatek = 100000;

void producent(String nazwa) {
  DynamicLibrary.open(
      Platform.isMacOS ? 'build/libatomy.dylib' : 'build/libatomy.so');
  final shm = WspolnaPamiec.otworz(nazwa, rozmiar);
  final seq = shm.adres.cast<Uint32>(); // słowo 0: numer opublikowanej klatki
  final dane = (shm.adres + 64).cast<Uint32>().asTypedList(16);
  for (var k = 1; k <= klatek; k++) {
    while (atomLaduj(seq + 1) != k - 1) {} // czekaj, aż konsument skończy k-1
    dane.fillRange(0, 16, k); // 1. zapisz dane
    atomZapisz(seq, k); // 2. opublikuj (release: dane widoczne PRZED seq)
  }
  shm.odmapuj();
}

Future<void> main() async {
  DynamicLibrary.open(
      Platform.isMacOS ? 'build/libatomy.dylib' : 'build/libatomy.so');
  final nazwa = '/grf-seq-$pid';
  final shm = WspolnaPamiec.utworz(nazwa, rozmiar);
  final seq = shm.adres.cast<Uint32>();
  final dane = (shm.adres + 64).cast<Uint32>().asTypedList(16);
  final koniec = Isolate.run(() => producent(nazwa));

  var niespojne = 0;
  for (var k = 1; k <= klatek; k++) {
    while (atomLaduj(seq) != k) {} // acquire: po tym widać dane klatki k
    if (dane.any((x) => x != k)) niespojne++;
    atomZapisz(seq + 1, k); // słowo 1: potwierdzenie
  }
  await koniec;
  print('klatek: $klatek, niespójnych: $niespojne');
  shm.odmapuj();
  WspolnaPamiec.usun(nazwa);
}
// Oczekiwane wyjście:
// klatek: 100000, niespójnych: 0
```

```console
$ clang -shared -O2 -o build/libatomy.dylib host/atomy.c
$ dart run bin/seq.dart
klatek: 100000, niespójnych: 0
```

Kolejność „najpierw dane, potem `atomZapisz(seq)` z semantyką release” po stronie piszącej i „najpierw `atomLaduj(seq)` z semantyką acquire, potem dane” po stronie czytającej to cały kontrakt. Po stronie C hosta używasz tych samych `__atomic_load_n`/`__atomic_store_n` (albo `<stdatomic.h>`) na `h->seq[i]`.

> **Pułapka:** pętla `while (atomLaduj(seq) != k) {}` to **aktywne czekanie**. Zjada cały rdzeń i jest tu tylko po to, żeby test był krótki. W prawdziwym hoście sprawdzasz licznik raz na klatkę renderowania i bierzesz to, co jest. Jeśli trzeba czekać, czekaj na kanale sterującym (sekcja 3) albo na semaforze nazwanym (`sem_open`, też wariadyczne).

---

## 5. Sprzątanie i awarie

Segment POSIX jest obiektem jądra z nazwą. Nie należy do procesu, więc **przeżywa** jego awarię:

```dart
// plik: bin/cw2.dart
import 'dart:io';

import 'package:shm/wspolna_pamiec.dart';

void main(List<String> args) {
  const nazwa = '/grf-podglad';
  final shm = WspolnaPamiec.utworz(nazwa, 8 << 20);
  shm.bajty()[0] = 7;
  print('utworzono $nazwa');
  if (args.contains('awaria')) exit(1); // symulacja awarii przed sprzątaniem
  shm.odmapuj();
  WspolnaPamiec.usun(nazwa);
}
```

```console
$ dart run bin/cw2.dart
utworzono /grf-podglad
$ dart run bin/cw2.dart awaria; echo "kod: $?"
utworzono /grf-podglad
kod: 1
$ dart run bin/cw2.dart
Unhandled exception:
BladShm: shm_open(/grf-podglad): File exists (errno 17)
...
```

Na macOS nie ma odpowiednika linuksowego `/dev/shm`, w którym można by obejrzeć i usunąć osierocone segmenty. Pamięć wraca dopiero po `shm_unlink` z właściwą nazwą albo po restarcie systemu. Na Linuksie segment to plik w `/dev/shm` i można go usunąć zwykłym `rm` (sekcja 6), ale tylko ręcznie. Reguły, które z tego wynikają:

1. **Twórca sprząta.** W naszym projekcie segment tworzy host i on wywołuje `shm_unlink` po zakończeniu backendu. Backend tylko odmapowuje.
2. **Nazwa zawiera PID twórcy** (`/grf-<pid>`). Restart hosta nie koliduje wtedy z osieroconym segmentem. Przy starcie można też próbować usunąć segmenty po martwych PID-ach, jeśli zapisujesz ich listę.
3. **`shm_unlink` zaraz po podłączeniu się wszystkich stron.** Nazwa jest potrzebna tylko do `shm_open`. Jeśli host usunie ją, gdy backend potwierdzi mapowanie, nawet `SIGKILL` obu procesów nie zostawi śladu. Pamięć zniknie z ostatnim mapowaniem (ćwiczenie 1). Ceną jest brak możliwości ponownego podłączenia backendu po restarcie: nowy backend dostaje nowy segment.

> **Pułapka:** prawa `0600` i `O_EXCL` nie są ozdobą. Segment z prawami `0644` może przeczytać każdy proces użytkownika... albo innego użytkownika, jeśli nazwa jest przewidywalna. A bez `O_EXCL` host może podłączyć się do segmentu podłożonego przez kogoś innego.

---

## 6. Linux: te same programy w kontenerze

Wszystkie programy z tego modułu działają na Linuksie po dwóch zmianach w `posix.dart` z sekcji 1: stałych `O_CREAT`/`O_EXCL` i funkcji `errno`. Programy Darta budujemy na Macu (`dart compile exe --target-os linux --target-arch arm64`), programy C przez `zig cc` (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md)) i uruchamiamy w kontenerze Debiana arm64. Program, który sprawdza różnice między systemami:

```dart
// plik: bin/proba.dart
// Sprawdza na bieżącym systemie: limit nazwy, VarArgs w shm_open, ftruncate.
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';
import 'package:shm/posix.dart';
import 'package:shm/wspolna_pamiec.dart';

// Celowo ZŁE wiązanie: tryb jako zwykły argument zamiast VarArgs.
@Native<Int Function(Pointer<Utf8>, Int, Int)>(symbol: 'shm_open')
external int shmOpenZle(Pointer<Utf8> nazwa, int flagi, int tryb);

/// Prawa dostępu z `struct stat`. Pole st_mode leży pod przesunięciem
/// zależnym od ABI: 4 (macOS arm64), 16 (Linux arm64), 24 (Linux x86_64).
int tryb(int fd) => using((a) {
  final st = a<Uint8>(256);
  fstat(fd, st);
  final przesuniecie = switch (Abi.current()) {
    Abi.macosArm64 => 4,
    Abi.linuxArm64 => 16,
    Abi.linuxX64 => 24,
    final abi => throw UnsupportedError('nieznany układ struct stat: $abi'),
  };
  return (st + przesuniecie).cast<Uint16>().value & 0x1ff;
});

void main() {
  for (final dl in [31, 32, 256, 257]) {
    final nazwa = '/${'y' * (dl - 1)}'; // dl znaków razem z ukośnikiem
    try {
      WspolnaPamiec.utworz(nazwa, 4096).odmapuj();
      WspolnaPamiec.usun(nazwa);
      print('nazwa $dl znaków: OK');
    } on BladShm catch (e) {
      print('nazwa $dl znaków: ${opisBledu(e.kod)}');
    }
  }
  final nazwa = '/grf-proba-$pid';
  using((a) {
    final n = nazwa.toNativeUtf8(allocator: a);
    final fd1 = shmOpen(n, oRdwr | oCreat | oExcl, 0x180); // 0600
    print('VarArgs: tryb ${tryb(fd1).toRadixString(8)}');
    close(fd1);
    shmUnlink(n);

    final fd2 = shmOpenZle(n, oRdwr | oCreat | oExcl, 0x180);
    print('bez VarArgs: tryb ${tryb(fd2).toRadixString(8)}');
    for (final rozmiar in [4096, 8192, 8192]) {
      final r = ftruncate(fd2, rozmiar);
      print('ftruncate($rozmiar): ${r == 0 ? 'OK' : opisBledu(errno)}');
    }
    close(fd2);
    shmUnlink(n);
  });
}
```

Na macOS i w kontenerze Linux arm64:

```console
$ dart run bin/proba.dart
nazwa 31 znaków: OK
nazwa 32 znaków: File name too long
nazwa 256 znaków: File name too long
nazwa 257 znaków: File name too long
VarArgs: tryb 600
bez VarArgs: tryb 201
ftruncate(4096): OK
ftruncate(8192): Invalid argument
ftruncate(8192): Invalid argument
$ dart compile exe --target-os linux --target-arch arm64 -o lin/proba bin/proba.dart
Generated: /sciezka/shm/lin/proba
$ podman run --rm --platform linux/arm64 -v "$PWD/lin":/w:Z -w /w docker.io/library/debian:bookworm ./proba
nazwa 31 znaków: OK
nazwa 32 znaków: OK
nazwa 256 znaków: OK
nazwa 257 znaków: File name too long
VarArgs: tryb 600
bez VarArgs: tryb 600
ftruncate(4096): OK
ftruncate(8192): OK
ftruncate(8192): OK
```

Ten sam program skompilowany dla x86_64 i uruchomiony w kontenerze `linux/amd64` wypisuje to samo co Linux arm64. Wnioski:

- **Limit nazwy:** 255 znaków bez ukośnika (`NAME_MAX`), bo segment to zwykły plik w `/dev/shm`. Na macOS tylko 31 (`PSHMNAMLEN`).
- **`VarArgs`:** na Linuksie złe wiązanie daje poprawne `0600`. Na arm64 i x86_64 Linuksa argumenty wariadyczne idą tymi samymi rejestrami co zwykłe. Na macOS arm64 trafiają na stos, a funkcja czyta śmieci (tu `0201`, w sekcji 1 `0640`). Brak `VarArgs` jest błędem na obu systemach, ale widać go tylko na Macu.
- **`ftruncate`** na Linuksie można powtarzać, także zmieniając rozmiar.
- **`struct stat`** ma inny układ na każdym z trzech ABI. Tu wystarczył switch po `Abi.current()`, ale prawdziwy kod, który czyta struktury systemowe, powinien je wziąć z nagłówka przez `ffigen` albo przez małą funkcję C, a nie z przesunięć wpisanych ręcznie.

Program `podstawy.dart` z sekcji 1 działa bez zmian, a 32-znakowa nazwa przechodzi:

```console
$ podman run --rm --platform linux/arm64 -v "$PWD/lin":/w:Z -w /w docker.io/library/debian:bookworm ./podstawy
adresy różne: true
b widzi zapis a: 42
nowy segment wyzerowany: true
BladShm: shm_open(/grf-2): File exists (errno 17)
32 znaki: OK
BladShm: shm_open(/grf-2): No such file or directory (errno 2)
```

`File exists (errno 17)` i `No such file or directory (errno 2)` dowodzą, że `__errno_location` i stałe `O_CREAT`/`O_EXCL` dla Linuksa są poprawne. Przy złym `O_EXCL` druga próba utworzenia by się udała.

Host i backend z sekcji 3 (host skompilowany `zig cc -target aarch64-linux-gnu`, bez `-lrt`, bo w glibc 2.34+ `shm_open` jest w libc):

```console
$ podman run --rm --platform linux/arm64 -v "$PWD/lin":/w:Z -w /w docker.io/library/debian:bookworm sh -c './host_shm ./backend_shm shm; ./host_shm ./backend_shm kopia'
[backend] /grf-2: 1920x1080, tryb shm
[backend] koniec
shm  : 200 klatek 1920x1080, 1.34 ms/klatkę, błędy: 0
backend: kod 0, segment /grf-2 usunięty
[backend] /grf-6: 1920x1080, tryb kopia
[backend] koniec
kopia: 200 klatek 1920x1080, 10.68 ms/klatkę, błędy: 0
backend: kod 0, segment /grf-6 usunięty
```

Zero błędów w obu trybach. W kilku uruchomieniach `shm` dawał 1,3–1,7 ms na klatkę, a `kopia` 10–16 ms. Przewaga pamięci współdzielonej jest tu większa niż na macOS, bo potoki w kontenerze są wolniejsze (moduł [2.1](01-backend-jako-proces.md), sekcja 9). Bezwzględne liczby z kontenera są jednak orientacyjne.

Licznik z atomami z sekcji 4 ładuje `libatomy.so` przez `DynamicLibrary.open` i woła ją przez `@Native` bez haka. To właśnie przypadek, który na Linuksie nie działa (moduł [1.1](../01-ffi/01-typy-struktury-abi.md), sekcja 10):

```console
$ podman run --rm --platform linux/arm64 -v "$PWD/lin":/w:Z -w /w docker.io/library/debian:bookworm sh -c '
    ./seq 2>&1 | head -2; ls /dev/shm; LD_PRELOAD=build/libatomy.so ./seq'
Unhandled exception:
Invalid argument(s): Couldn't resolve native function 'atom_laduj' in 'package:shm/atomy.dart' : No asset with id 'package:shm/atomy.dart' found. No available native assets. Attempted to fallback to process lookup. ./seq: undefined symbol: atom_laduj.
grf-seq-12
klatek: 100000, niespójnych: 0
```

Z `LD_PRELOAD` symbole biblioteki są globalne i program działa: 100 000 klatek bez niespójności, więc bariery z `__atomic_*` działają też na Linuksie. W pakiecie zamiast `LD_PRELOAD` byłby hak budowania. Przy okazji widać skutek wyjątku: `seq` zginął przed `shm_unlink` i zostawił segment `grf-seq-12`.

Osierocone segmenty, temat sekcji 5, na Linuksie da się obejrzeć i usunąć jak pliki:

```console
$ podman run --rm --platform linux/arm64 -v "$PWD/lin":/w:Z -w /w docker.io/library/debian:bookworm sh -c '
    ./cw2; ./cw2 awaria; echo "kod: $?"; ls -ls /dev/shm; df -h /dev/shm
    ./cw2 2>&1 | head -2; rm /dev/shm/grf-podglad; ./cw2; echo "kod: $?"'
utworzono /grf-podglad
utworzono /grf-podglad
kod: 1
total 4
4 -rw-------. 1 root root 8388608 Dec 11 19:49 grf-podglad
0 -rw-------. 1 root root    4096 Dec 11 19:49 grf-seq-12
Filesystem      Size  Used Avail Use% Mounted on
shm              63M  4.0K   63M   1% /dev/shm
Unhandled exception:
BladShm: shm_open(/grf-podglad): File exists (errno 17)
utworzono /grf-podglad
kod: 0
```

Trzy rzeczy, których na macOS nie zobaczysz:

- Segment ma rozmiar 8 MiB, ale zajmuje 4 KiB (pierwsza kolumna `ls -s`). Strony powstają przy pierwszym zapisie, a `cw2` zapisał tylko bajt 0.
- Prawa `-rw-------` to `0600` z `shm_open`.
- `rm /dev/shm/grf-podglad` działa jak `shm_unlink`. To wygodne narzędzie do sprzątania podczas pracy, ale nie zastępuje reguł z sekcji 5: w produkcji nikt nie będzie usuwał plików ręcznie.

> **Pułapka:** w kontenerze `/dev/shm` ma domyślnie tylko 64 MB (`df` pokazuje 63M). Dwa bufory Full HD to 16 MiB, ale backend 4K z kilkoma buforami przekroczy limit, a `ftruncate` się uda. Błąd (`SIGBUS`) pojawi się dopiero przy zapisie do strony, na którą zabrakło miejsca. W kontenerach ustaw `podman run --shm-size=512m` (albo odpowiednik w swoim orkiestratorze).

## Ściągawka

| Element | C | Dart (`dart:ffi`) | Na co uważać |
|---------|---|-------------------|--------------|
| utworzenie | `shm_open(nazwa, O_RDWR\|O_CREAT\|O_EXCL, 0600)` | `@Native` z `VarArgs<(Int,)>` | `shm_open` jest **wariadyczne** — bez `VarArgs` tryb jest losowy |
| nazwa | `"/grf-<pid>"` | to samo | macOS: najwyżej 31 znaków (`PSHMNAMLEN`), inaczej `ENAMETOOLONG`; Linux: 255 bez ukośnika |
| rozmiar | `ftruncate(fd, n)` | to samo przez FFI | macOS: **tylko raz** — drugie wywołanie daje `EINVAL`; Linux: dowolnie wiele razy |
| mapowanie | `mmap(NULL, n, PROT_READ\|PROT_WRITE, MAP_SHARED, fd, 0)` | `Pointer<Uint8>` + `asTypedList` | widok po `munmap` = dostęp do niezmapowanej pamięci |
| deskryptor | można zamknąć po `mmap` | to samo | mapowanie żyje dalej |
| usunięcie | `shm_unlink(nazwa)` | to samo | usuwa **nazwę**; pamięć znika po ostatnim `munmap` |
| awaria | segment zostaje do restartu systemu | to samo | sprząta twórca; nazwy z PID; na Linuksie widać go w `/dev/shm` |
| synchronizacja | gniazdo/potok albo `__atomic_*` | gniazdo/potok albo funkcje C przez FFI | Dart 3.14.2 **nie ma** operacji atomowych na `Pointer` |
| `errno` | zmienna wątku | `__error()` (macOS) / `__errno_location()` (Linux) przez FFI | VM może nadpisać `errno` między wywołaniami |

---

## Podsumowanie

1. Pamięć współdzielona usuwa kopiowanie klatek między procesami. Kanałem sterującym idą tylko indeksy buforów i numery klatek, a koszt transportu nie zależy od rozmiaru danych.
2. Po stronie Darta wystarczy `@Native` do libc: `shm_open` (z `VarArgs<(Int,)>`, bo jest wariadyczne), `ftruncate`, `mmap`, `munmap`, `shm_unlink`. Stałe i symbol `errno` są zależne od systemu.
3. `asTypedList` na zmapowanej pamięci daje widok bez kopiowania. Ważny jest tylko do `munmap`, więc pilnuj tego opakowaniem.
4. Segment to kontrakt binarny: magia, wersja, wymiary, wyrównane bufory. Ten sam nagłówek po obu stronach (C `struct`, Dart `Struct` albo `Uint32List`).
5. macOS: nazwa do 31 znaków, `ftruncate` tylko raz, strona 16 KiB na Apple Silicon. Linux: nazwa do 255 znaków, `ftruncate` wielokrotnie, strona 4 KiB w kontenerze, segmenty widoczne w `/dev/shm` (w kontenerze domyślnie 64 MB). Pisz kod pod ostrzejsze ograniczenia macOS.
6. Jeśli każda zmiana właściciela bufora przechodzi przez wywołanie systemowe (potok, gniazdo), bariery nie są potrzebne. Bez niego użyj funkcji C z `__atomic_*` (acquire/release) wołanych jako `isLeaf`.
7. Segment przeżywa awarię. Sprząta twórca, nazwy zawierają PID, a `shm_unlink` najlepiej wywołać zaraz po podłączeniu się wszystkich stron.

---

## Ćwiczenia

### Ćwiczenie 1: Widoki, kopie i `shm_unlink` (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'dart:io';
import 'dart:typed_data';

import 'package:shm/wspolna_pamiec.dart';

void main() {
  final nazwa = '/grf-cw1-$pid';
  final a = WspolnaPamiec.utworz(nazwa, 4096);
  final b = WspolnaPamiec.otworz(nazwa, 4096);
  final widok = a.bajty(0, 4);
  final kopia = Uint8List.fromList(widok);
  b.bajty()[0] = 9;
  print('${widok[0]} ${kopia[0]}');

  WspolnaPamiec.usun(nazwa);
  b.bajty()[1] = 5;
  print(a.bajty()[1]);
  a.odmapuj();
  print(b.bajty()[0]);
  b.odmapuj();
  try {
    print(widok.length);
    print(a.bajty()[0]);
  } on StateError catch (e) {
    print(e.message);
  }
}
```

<details><summary>Odpowiedź</summary>

```
9 0
5
9
4
segment /grf-cw1-<pid> jest odmapowany
```

- `widok` patrzy na pamięć segmentu, więc widzi zapis przez `b`. `kopia` ma własną pamięć na stercie Darta i została z zerem.
- `usun` (`shm_unlink`) usuwa tylko **nazwę**. Istniejące mapowania działają dalej, a zapis przez `b` jest widoczny przez `a`.
- Po `a.odmapuj()` mapowanie `b` nadal istnieje, bo pamięć zniknie dopiero z ostatnim mapowaniem.
- `widok.length` to wciąż 4. Typowana lista **nie wie**, że jej pamięć została odmapowana. Odczyt `widok[0]` w tym miejscu byłby dostępem do niezmapowanej pamięci (SIGSEGV albo, co gorsza, cudze dane, jeśli adres został ponownie użyty). Przed tym chroni tylko opakowanie: `a.bajty()` rzuca `StateError`. Widoki, które już rozdałeś, musisz unieważnić sam, np. nie przechowując ich dłużej niż segment.

</details>

### Ćwiczenie 2: Podgląd, który działa tylko raz (Znajdź błąd)

Narzędzie podglądu tworzy segment o stałej nazwie, a po zakończeniu go usuwa. Po pierwszej awarii (symulowanej argumentem `awaria`) nie da się go już uruchomić. Uruchomienie programu jest pokazane w sekcji 5. Co jest nie tak i jak to naprawić, nie rezygnując z `O_EXCL`?

<details><summary>Odpowiedź</summary>

Stała nazwa `/grf-podglad` + `O_EXCL` + sprzątanie dopiero na końcu `main`. Awaria (tu `exit(1)`, w praktyce wyjątek, `SIGKILL`, crash w FFI) pomija `usun`, segment zostaje w jądrze, a następne `utworz` dostaje `EEXIST`. Dowód, że segment przeżył:

```console
$ dart run bin/sprzataj.dart
przeżył: 7
```

Poprawki (najlepiej razem):

1. Nazwa z PID: `'/grf-podglad-$pid'`. Nowy proces nie koliduje ze szczątkami starego.
2. `shm_unlink` zaraz po utworzeniu i podłączeniu się wszystkich stron (sekcja 5, reguła 3). Jeśli segment jest prywatny dla procesu, a nazwa potrzebna jest tylko do przekazania go drugiemu procesowi, okno, w którym awaria zostawia śmieci, zawęża się do milisekund.
3. Sprzątanie w `try`/`finally` i w obsłudze `ProcessSignal.sigterm` (2.1). Nie pomoże na `SIGKILL` ani crash, dlatego nie zastępuje punktów 1–2.

Usuwanie „na ślepo” przed `utworz` (`usun(nazwa); utworz(nazwa)`) gasi objaw. Jeśli jednak działa druga instancja, odbierasz jej nazwę segmentu.

</details>

### Ćwiczenie 3: Jasność klatki (Przepisz idiomatycznie)

Funkcja liczy średnią jasność klatki leżącej w segmencie. Działa, ale przy każdym wywołaniu kopiuje 8 MiB i czyta bajt po bajcie przez `ByteData`:

```dart
// plik: bin/cw3_przed.dart
import 'dart:io';
import 'dart:typed_data';

import 'package:shm/wspolna_pamiec.dart';

/// Średnia jasność (R+G+B)/3 klatki RGBA leżącej w segmencie od [od].
double jasnosc(WspolnaPamiec shm, int od, int pikseli) {
  final klatka = Uint8List.fromList(shm.bajty(od, pikseli * 4)); // kopia 8 MiB
  final bd = ByteData.view(klatka.buffer);
  var suma = 0;
  for (var i = 0; i < pikseli; i++) {
    suma += bd.getUint8(i * 4) + bd.getUint8(i * 4 + 1) + bd.getUint8(i * 4 + 2);
  }
  return suma / (pikseli * 3);
}

void main() {
  const pikseli = 1920 * 1080;
  final shm = WspolnaPamiec.utworz('/grf-cw3-$pid', 4096 + pikseli * 4);
  final px = shm.bajty(4096);
  for (var i = 0; i < px.length; i++) {
    px[i] = i % 4 == 3 ? 255 : i % 251;
  }
  final sw = Stopwatch()..start();
  var j = 0.0;
  for (var r = 0; r < 20; r++) {
    j = jasnosc(shm, 4096, pikseli);
  }
  final ms = sw.elapsedMicroseconds / 20 / 1000;
  print('jasność: ${j.toStringAsFixed(3)}, ${ms.toStringAsFixed(2)} ms/klatkę');
  shm.odmapuj();
  WspolnaPamiec.usun(shm.nazwa);
}
```

Przepisz ją tak, żeby pracowała na widoku `Uint32List` utworzonym raz przez wywołującego.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw3_po.dart
import 'dart:io';
import 'dart:typed_data';

import 'package:shm/wspolna_pamiec.dart';

/// Widok tworzony raz przez wywołującego; zero kopii, jeden odczyt na piksel.
double jasnosc(Uint32List piksele) {
  var suma = 0;
  for (var i = 0; i < piksele.length; i++) {
    final p = piksele[i];
    suma += (p & 0xFF) + (p >> 8 & 0xFF) + (p >> 16 & 0xFF); // R, G, B (little-endian)
  }
  return suma / (piksele.length * 3);
}

void main() {
  const pikseli = 1920 * 1080;
  final shm = WspolnaPamiec.utworz('/grf-cw3-$pid', 4096 + pikseli * 4);
  final px = shm.bajty(4096);
  for (var i = 0; i < px.length; i++) {
    px[i] = i % 4 == 3 ? 255 : i % 251;
  }
  final klatka = Uint32List.sublistView(px); // offset 4096 → wyrównany do 4
  final sw = Stopwatch()..start();
  var j = 0.0;
  for (var r = 0; r < 20; r++) {
    j = jasnosc(klatka);
  }
  final ms = sw.elapsedMicroseconds / 20 / 1000;
  print('jasność: ${j.toStringAsFixed(3)}, ${ms.toStringAsFixed(2)} ms/klatkę');
  shm.odmapuj();
  WspolnaPamiec.usun(shm.nazwa);
}
```

```console
$ dart compile exe bin/cw3_przed.dart -o build/cw3_przed && ./build/cw3_przed
jasność: 124.999, 2.95 ms/klatkę
$ dart compile exe bin/cw3_po.dart -o build/cw3_po && ./build/cw3_po
jasność: 124.999, 1.74 ms/klatkę
```

Znika kopia 8 MiB, a odczyt jednego słowa 32-bitowego zastępuje trzy odczyty bajtów. Kanały wyłuskujemy przesunięciami: na little-endian R to najmłodszy bajt słowa.

> **Pułapka:** pierwsza wersja „po” iterowała `for (final p in piksele)` i była **wolniejsza** od wersji z kopią: ok. 4,6 ms wobec 2,8 ms na klatkę (AOT, 20 powtórzeń). Pętla z indeksem na tej samej liście dała 1,4 ms. W gorących pętlach po dużych `Uint32List` w AOT mierz, zanim uwierzysz, że `for-in` jest „tak samo szybkie”.

</details>

### Ćwiczenie 4: Nagłówek jako `Struct` (Zadanie)

Backend w sekcji 3 czyta nagłówek przez `Uint32List` i indeksy `[0]`, `[5]`. To łatwo pomylić. Odwzoruj `wsp_naglowek` jako `Struct` (z `@Array(2)` dla `seq`) nałożony wprost na segment i napisz `sprawdzNaglowek`, który zwraca opis problemu (zła magia, wersja, niespójny rozmiar bufora, za mały segment) albo `null`. Sprawdź `sizeOf` z C.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
import 'dart:ffi';
import 'dart:io';

import 'package:shm/wspolna_pamiec.dart';

/// Lustro `wsp_naglowek` z host/wspolne.h — pola czytane wprost z segmentu.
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

/// Zwraca opis problemu albo null, gdy nagłówek pasuje do segmentu o [rozmiarze].
String? sprawdzNaglowek(WspNaglowek h, int rozmiar) {
  if (h.magia != wspMagia) return 'zła magia 0x${h.magia.toRadixString(16)}';
  if (h.wersja != wspWersja) return 'nieobsługiwana wersja ${h.wersja}';
  if (h.rozmiarBufora != h.szer * h.wys * 4) return 'rozmiar bufora ≠ szer·wys·4';
  final potrzeba = wspDaneOd + h.liczbaBuforow * h.rozmiarBufora;
  if (potrzeba > rozmiar) return 'segment za mały: $rozmiar < $potrzeba';
  return null;
}

void main() {
  print('sizeOf<WspNaglowek>() = ${sizeOf<WspNaglowek>()}');
  final shm = WspolnaPamiec.utworz('/grf-cw4-$pid', wspDaneOd + 2 * 64 * 32 * 4);
  final h = shm.adres.cast<WspNaglowek>().ref;
  print('pusty: ${sprawdzNaglowek(h, shm.rozmiar)}');
  h
    ..magia = wspMagia
    ..wersja = wspWersja
    ..szer = 64
    ..wys = 32
    ..liczbaBuforow = 2
    ..rozmiarBufora = 64 * 32 * 4;
  h.seq[1] = 7;
  print('poprawny: ${sprawdzNaglowek(h, shm.rozmiar)}');
  print('seq[1] w bajtach 28..31: ${shm.bajty(28, 4)}');
  h.liczbaBuforow = 3;
  print('3 bufory: ${sprawdzNaglowek(h, shm.rozmiar)}');
  shm.odmapuj();
  WspolnaPamiec.usun(shm.nazwa);
}
// Oczekiwane wyjście:
// sizeOf<WspNaglowek>() = 32
// pusty: zła magia 0x0
// poprawny: null
// seq[1] w bajtach 28..31: [7, 0, 0, 0]
// 3 bufory: segment za mały: 20480 < 28672
```

Kontrola po stronie C:

```c
// plik: rozmiar.c
#include <stdio.h>
#include <stddef.h>
#include "wspolne.h"

int main(void) {
  printf("sizeof(wsp_naglowek)=%zu offsetof(seq)=%zu\n", sizeof(wsp_naglowek),
         offsetof(wsp_naglowek, seq));
}
```

```console
$ clang -I host -o build/rozmiar rozmiar.c && ./build/rozmiar
sizeof(wsp_naglowek)=32 offsetof(seq)=24
```

`shm.adres.cast<WspNaglowek>().ref` nie kopiuje. Każdy odczyt pola to odczyt z segmentu, a zapis (`h.szer = 64`) trafia od razu do pamięci współdzielonej. Pola `seq` czytane przez `ref` **nie są** atomowe. Jeśli służą do synchronizacji bez kanału sterującego, czytaj je przez `atomLaduj(adres + 24)` z sekcji 4. Wyjście `seq[1] w bajtach 28..31: [7, 0, 0, 0]` potwierdza przesunięcie 24 + 4 i kolejność little-endian.

</details>

---

**Następny moduł:** [3.1 Wariant Flutter: backend w procesie aplikacji](../03-flutter-i-diagnostyka/01-wariant-flutter.md)
**Poprzedni moduł:** [2.2 Formaty wymiany danych](02-formaty-wymiany.md)
