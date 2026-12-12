---
id: "3.2"
title: "Debugowanie i profilowanie na styku"
difficulty: "advanced"
section: "03-flutter-i-diagnostyka"
prerequisites:
  - "FFI: pamięć i własność"
  - "Dart jako osobny proces backendu"
  - "Wariant Flutter: backend w procesie aplikacji"
---

# 3.2 Debugowanie i profilowanie na styku

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.2 FFI: pamięć i własność](../01-ffi/02-pamiec-i-wlasnosc.md) (ASan i `leaks`), [2.1 Dart jako osobny proces backendu](../02-osobny-proces/01-backend-jako-proces.md), [3.1 Wariant Flutter](01-wariant-flutter.md)
- **Cele nauki:**
  1. Czytać zrzut awarii VM Darta po crashu w kodzie C i schodzić do linii w C przez `lldb` (wsadowo i przez podłączenie do procesu).
  2. Debugować backend uruchamiany przez natywnego hosta: tryb JIT z VM Service, pauza na starcie, programowe breakpointy przez `package:vm_service`.
  3. Logować po obu stronach tak, żeby dało się skorelować zdarzenia (id żądań, zegar monotoniczny, stderr).
  4. Znać realne koszty styku: wywołanie leaf/non-leaf, callback C→Dart, kopiowanie buforów, i wiedzieć, co profiler Darta widzi z kodu natywnego.
  5. Zrobić to samo na Linuksie: zrzut VM, `gdb` i `perf` dla programu AOT zbudowanego na Macu.

> **Środowisko:** na macOS `lldb` i `codesign` z Xcode Command Line Tools, `sample` i Instruments z macOS; VM Service przez `package:vm_service`. Linuksowe odpowiedniki (sekcje 2 i 5) działają w kontenerze `localhost/ffi-linux` (Debian 12 z `gcc`, `gdb` i `perf`, `Containerfile` w module [1.7](../01-ffi/07-kompilacja-na-linuksa.md)). `perf` wymaga `podman run --privileged`. Programy Darta dla Linuksa buduje na Macu `dart compile exe --target-os linux`.

---

Błąd na styku Dart–C ma trzy możliwe źródła: kod C, wiązania (zła sygnatura, zły wskaźnik przekazany z Darta) i protokół między procesami. Narzędzia z jednego świata widzą tylko połowę obrazu. Debugger Darta nie wejdzie do C, a `lldb` nie pokaże nazw funkcji Darta w AOT. Moduł pokazuje, jak złożyć je w całość. ASan i `leaks` są już w [1.2](../01-ffi/02-pamiec-i-wlasnosc.md), więc tu ich nie powtarzamy.

---

## 1. Crash w C wywołanym z Darta

Biblioteka z błędem: funkcja nie sprawdza `NULL` w tablicy wskaźników na wiersze, a kod Darta wypełnia tylko dwa z trzech wierszy.

```c
// plik: src/filtr.c
#include <stdint.h>
#include <stddef.h>

// Rozjaśnia wiersz pikseli RGBA.
static void rozjasnij_wiersz(uint8_t *wiersz, int32_t szer, int32_t o) {
  for (int32_t x = 0; x < szer * 4; x++) {
    int32_t v = wiersz[x] + o;
    wiersz[x] = (uint8_t)(v > 255 ? 255 : v);
  }
}

// wiersze: tablica wskaźników na wiersze. Nie sprawdza NULL — i to jest bug.
void gr_rozjasnij(uint8_t **wiersze, int32_t wys, int32_t szer, int32_t o) {
  for (int32_t y = 0; y < wys; y++) {
    rozjasnij_wiersz(wiersze[y], szer, o);
  }
}
```

```dart
// plik: bin/crash.dart
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';

@Native<Void Function(Pointer<Pointer<Uint8>>, Int32, Int32, Int32)>(
  symbol: 'gr_rozjasnij',
)
external void grRozjasnij(
  Pointer<Pointer<Uint8>> wiersze,
  int wys,
  int szer,
  int o,
);

void main() {
  DynamicLibrary.open(Platform.isMacOS ? 'libfiltr.dylib' : 'libfiltr.so');
  const szer = 4, wys = 3;
  final piksele = calloc<Uint8>(szer * wys * 4);
  final wiersze = calloc<Pointer<Uint8>>(wys);
  // Błąd po stronie Darta: wypełniamy tylko 2 z 3 wierszy (calloc → NULL).
  for (var y = 0; y < wys - 1; y++) {
    wiersze[y] = piksele + y * szer * 4;
  }
  print('wywołuję gr_rozjasnij…');
  grRozjasnij(wiersze, wys, szer, 10);
  print('nie dojdziemy tutaj');
}
```

Bibliotekę kompilujemy z symbolami debugowania (`-g`), a program jako AOT:

```console
$ clang -shared -O2 -g -o libfiltr.dylib src/filtr.c
$ dart compile exe bin/crash.dart -o crash
Generated: /sciezka/diag/crash
$ ./crash; echo "kod: $?"
wywołuję gr_rozjasnij…

===== CRASH =====
si_signo=Segmentation fault: 11(11), si_code=SEGV_ACCERR(2), si_addr=0x0
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
pid=22769, thread=8975, isolate_group=main(0x1005fcce0), isolate=main(0x1005fbe50)
os=macos, arch=arm64, comp=no, sim=no
isolate_instructions=104fa8000, vm_instructions=0
fp=1700024c8, sp=1700024c0, pc=100be43a4
  pc 0x0000000100be43a4 fp 0x00000001700024c8 gr_rozjasnij+0x84
  pc 0x0000000104fe1920 fp 0x00000001700024f8 Unknown symbol
  pc 0x0000000104fe1874 fp 0x0000000170002530 Unknown symbol
...
-- End of DumpStackTrace
  pc 0x0000000000000000 fp 0x000000016bd624c8 sp 0x0000000000000000 [Stub] Exit frame
  pc 0x0000000109355920 fp 0x000000016bd624f8 sp 0x000000016bd624d8 [Optimized] grRozjasnij+0x84
  pc 0x0000000109355874 fp 0x000000016bd62530 sp 0x000000016bd62508 [Optimized] main+0xc0
  pc 0x0000000109356508 fp 0x000000016bd62540 sp 0x000000016bd62540 [Optimized] main+0x18
kod: 134
```

(Dwa ostatnie bloki pochodzą z dwóch uruchomień, stąd inne adresy.) Jak czytać zrzut:

- `si_addr=0x0` oznacza dereferencję `NULL`. `SEGV_ACCERR` to dostęp do strony bez uprawnień.
- **Pierwsza część** (do `End of DumpStackTrace`) to stos natywny. Ramka z biblioteki C ma nazwę (`gr_rozjasnij+0x84`, z `rozjasnij_wiersz` wkompilowaną inline), a ramki kodu Darta AOT to `Unknown symbol`.
- **Druga część** to stos Darta z nazwami: `[Stub] Exit frame` to przejście Dart→C, a nad nim wiązanie `grRozjasnij` i `main`. Te dwie połowy razem mówią: „`main` wywołał `grRozjasnij`, a ta padła w C”.
- Kod wyjścia 134 (= 128 + `SIGABRT`). VM po wypisaniu zrzutu robi `abort`.

> **Pułapka:** crash w C nie jest wyjątkiem Darta. Nie złapie go `try`/`catch`, `Isolate.run` ani strefa (*zone*) błędów. Ginie cały proces, łącznie z UI we Flutterze (ćwiczenie 1). To najmocniejszy argument za wariantem B z modułu [0.1](../00-start/01-w-pigulce-i-decyzja.md): kod C, któremu nie ufasz (parsery cudzych plików!), uruchamiaj w osobnym procesie.

---

## 2. `lldb`: do linii w C

```console
$ lldb --batch -o run -k "bt 6" -k "frame variable" -k "frame select 1" -k "frame variable" -k quit -- ./crash
(lldb) target create "./crash"
Current executable set to '/sciezka/diag/crash' (arm64).
(lldb) run
wywołuję gr_rozjasnij…
warning: libfiltr.dylib was compiled with optimization - stepping may behave oddly; variables may not be available.
Process 19744 launched: '/sciezka/diag/crash' (arm64)
Process 19744 stopped
* thread #5, name = 'DartWorker', stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
      frame #0: 0x00000001005703a4 libfiltr.dylib`rozjasnij_wiersz(wiersz=0x0000000000000000, szer=4, o=10) at filtr.c:8:17 [opt]
   5   	// Rozjaśnia wiersz pikseli RGBA.
   6   	static void rozjasnij_wiersz(uint8_t *wiersz, int32_t szer, int32_t o) {
   7   	  for (int32_t x = 0; x < szer * 4; x++) {
-> 8   	    int32_t v = wiersz[x] + o;
    	                ^
   9   	    wiersz[x] = (uint8_t)(v > 255 ? 255 : v);
   10  	  }
   11  	}
Target 0: (crash) stopped.
(lldb) bt 6
* thread #5, name = 'DartWorker', stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
  * frame #0: 0x00000001005703a4 libfiltr.dylib`rozjasnij_wiersz(wiersz=0x0000000000000000, szer=4, o=10) at filtr.c:8:17 [opt]
    frame #1: 0x0000000100570370 libfiltr.dylib`gr_rozjasnij(wiersze=0x00000077e7068da0, wys=<unavailable>, szer=4, o=10) at filtr.c:16:5 [opt]
    frame #2: 0x0000000104fc1648 
    frame #3: 0x0000000104fb9920 
    frame #4: 0x0000000104fb9874 
    frame #5: 0x0000000104fba508 
(lldb) frame variable
(uint8_t *) wiersz = 0x0000000000000000
(int32_t) szer = 4
(int32_t) o = 10
(int32_t) x = 0
(int32_t) v = <variable not available>

(lldb) frame select 1
frame #1: 0x0000000100570370 libfiltr.dylib`gr_rozjasnij(wiersze=0x00000077e7068da0, wys=<unavailable>, szer=4, o=10) at filtr.c:16:5 [opt]
   13  	// wiersze: tablica wskaźników na wiersze. Nie sprawdza NULL — i to jest bug.
   14  	void gr_rozjasnij(uint8_t **wiersze, int32_t wys, int32_t szer, int32_t o) {
   15  	  for (int32_t y = 0; y < wys; y++) {
-> 16  	    rozjasnij_wiersz(wiersze[y], szer, o);
    	    ^
   17  	  }
   18  	}
(lldb) frame variable
(uint8_t **) wiersze = 0x00000077e7068da0
(int32_t) wys = <variable not available>

(int32_t) szer = 4
(int32_t) o = 10
(int32_t) y = 2
(lldb) quit
```

- `-o` to komendy wykonywane po kolei. `-k` wykonuje się **dopiero po crashu**. Bez `-k` tryb wsadowy po zatrzymaniu na sygnale nie wykonuje dalszych `-o`.
- `y = 2` i `wiersz = 0x0` wskazują przyczynę: trzeci wiersz nie został wypełniony po stronie Darta.
- Wywołanie biegnie na wątku `DartWorker` z puli VM, a nie na głównym. Isolate nie jest przywiązany do wątku (moduł [1.4](../01-ffi/04-watki-i-isolatey.md)).
- Ramki Darta (#2 i dalej) to same adresy. Do nich służy druga część zrzutu VM z sekcji 1.
- `-O2` daje `<unavailable>` przy części zmiennych. Do sesji debugowania buduj bibliotekę z `-O0 -g`. W haku budowania z 1.6 to `optimizationLevel: OptimizationLevel.o0` i `flags: ['-g']`, najlepiej sterowane przez `user_defines`.
- W tej sesji `lldb` zatrzymał się tylko na właściwym błędzie, bez wcześniejszych zatrzymań na sygnałach wewnętrznych VM, więc `process handle` nie był potrzebny. Jeśli w Twoim scenariuszu debugger staje na sygnałach, których nie rozumiesz, sprawdź stos. Gdy to kod VM, a nie Twój, przepuść sygnał przez `process handle -s false -p true <SYGNAŁ>`.

### Dlaczego nie `lldb -- dart run ...`

```console
$ lldb --batch -o run -- /opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dart bin/crash.dart
(lldb) target create "/opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dart"
Current executable set to '/opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dart' (arm64).
(lldb) settings set -- target.run-args  "bin/crash.dart"
(lldb) run
error: process exited with status -1 (attach failed (Not allowed to attach to process.  Look in the console messages (Console.app), near the debugserver entries, when the attach failed.  The subsystem that denied the attach permission will likely have logged an informative message about why it was denied.))
$ codesign -dv /opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dart 2>&1 | grep flags
CodeDirectory v=20500 size=7984 flags=0x10000(runtime) hashes=239+7 location=embedded
```

Binarka `dart` z SDK jest podpisana z *hardened runtime* (`flags=0x10000(runtime)`) i bez uprawnienia `get-task-allow`, więc macOS nie pozwala debuggerowi się do niej podłączyć. Ta sama przyczyna blokuje `DYLD_INSERT_LIBRARIES` dla ASan (1.2). Program z `dart compile exe` jest podpisany ad hoc (`flags=0x20002(adhoc,linker-signed)`) i z nim `lldb` działa. Wniosek praktyczny: **do debugowania C używaj programu AOT**. Pakiet z hakiem buduj przez `dart build cli`.

### Podłączenie do działającego backendu

Zawieszony backend (zakleszczenie w C, nieskończona pętla) badasz bez restartu:

```console
$ lldb --batch -p 20015 -o "thread list" -o detach
(lldb) process attach --pid 20015
Process 20015 stopped
* thread #1, name = 'dart:backend', queue = 'com.apple.main-thread', stop reason = signal SIGSTOP
...
(lldb) thread list
Process 20015 stopped
* thread #1: tid = 0xb6550, 0x0000000195ecf50c libsystem_kernel.dylib`__psynch_cvwait + 8, name = 'dart:backend', queue = 'com.apple.main-thread', stop reason = signal SIGSTOP
  thread #2: tid = 0xb6554, 0x0000000195ed1fcc libsystem_kernel.dylib`kevent + 8, name = 'dart:io EventHandler'
  thread #3: tid = 0xb6555, 0x0000000195ecd9ec libsystem_kernel.dylib`__workq_kernreturn + 8
  thread #4: tid = 0xb6556, 0x0000000195ecd9ec libsystem_kernel.dylib`__workq_kernreturn + 8
  thread #5: tid = 0xb6557, 0x0000000195ecf50c libsystem_kernel.dylib`__psynch_cvwait + 8, name = 'DartWorker'
(lldb) detach
```

Nazwy wątków pomagają w orientacji: `dart:io EventHandler` to pętla I/O (`kevent`), a `DartWorker` to wątki puli, na których wykonują się isolate'y i wywołania FFI. Backend bezczynnie czekający na stdin wygląda dokładnie tak. Wątek, który od minut stoi w Twojej funkcji C, widać od razu po `bt all`.

### Na Linuksie: zrzut VM i `gdb`

Ten sam `crash.dart` budujemy na Macu dla Linuksa, a bibliotekę kompiluje `gcc` w kontenerze `localhost/ffi-linux`. Najpierw zwykłe uruchomienie:

```console
$ dart compile exe --target-os linux --target-arch arm64 -o lin/crash bin/crash.dart
Generated: /sciezka/diag/lin/crash
$ cp src/filtr.c lin/
$ podman run --rm -v "$PWD/lin":/w:Z -w /w localhost/ffi-linux sh -c '
    gcc -shared -fPIC -O2 -g -o libfiltr.so filtr.c; ./crash; echo "kod: $?"'
wywołuję gr_rozjasnij…
Unhandled exception:
Invalid argument(s): Couldn't resolve native function 'gr_rozjasnij' in 'file:///sciezka/diag/bin/crash.dart' : No asset with id 'file:///sciezka/diag/bin/crash.dart' found. No available native assets. Attempted to fallback to process lookup. ./crash: undefined symbol: gr_rozjasnij.
...
kod: 255
```

To jeszcze nie jest nasz błąd. Na Linuksie `DynamicLibrary.open` nie udostępnia symboli fallbackowi `@Native` (moduł [1.1](../01-ffi/01-typy-struktury-abi.md), sekcja 10). Bez haka budowania najprościej załadować bibliotekę przez `LD_PRELOAD`:

```console
$ podman run --rm -v "$PWD/lin":/w:Z -w /w localhost/ffi-linux sh -c 'LD_PRELOAD=./libfiltr.so ./crash; echo "kod: $?"'
wywołuję gr_rozjasnij…

===== CRASH =====
si_signo=Segmentation fault(11), si_code=SEGV_MAPERR(1), si_addr=(nil)
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "linux_arm64"
pid=10, thread=12, isolate_group=main(0xaaaafd71c970), isolate=main(0xaaaafd7170d0)
os=linux, arch=arm64, comp=no, sim=no
isolate_instructions=ffffb69ff000, vm_instructions=0
fp=ffffb65fdda8, sp=ffffb65fdda0, pc=ffffb6cc0590
  pc 0x0000ffffb6cc0590 fp 0x0000ffffb65fdda8 gr_rozjasnij+0x30
  pc 0x0000ffffb6a3891c fp 0x0000ffffb65fddd8 Unknown symbol
  pc 0x0000ffffb6a38874 fp 0x0000ffffb65fde10 Unknown symbol
...
  pc 0x0000aaaac58270f0 fp 0x0000ffffb65fe090 ./crash+0x3f70f0
...
-- End of DumpStackTrace
  pc 0x0000000000000000 fp 0x0000ffffb65fdda8 sp 0x0000000000000000 [Stub] Exit frame
  pc 0x0000ffffb6a3891c fp 0x0000ffffb65fddd8 sp 0x0000ffffb65fddb8 [Optimized] grRozjasnij+0x80
  pc 0x0000ffffb6a38874 fp 0x0000ffffb65fde10 sp 0x0000ffffb65fdde8 [Optimized] main+0xc0
  pc 0x0000ffffb6a394fc fp 0x0000ffffb65fde20 sp 0x0000ffffb65fde20 [Optimized] main+0x18
...
Aborted (core dumped)
kod: 134
```

Zrzut ma ten sam układ co na macOS: stos natywny z nazwą funkcji C, potem stos Darta z nazwami. Różnice są drobne: `SEGV_MAPERR` (adres poza mapowaniem) zamiast `SEGV_ACCERR`, `si_addr=(nil)` zamiast `0x0`, a ramki pliku wykonywalnego mają postać `./crash+0x...`. Kod wyjścia jest ten sam: 134.

Odpowiednikiem `lldb` jest `gdb`. Bibliotekę budujemy z `-O0 -g`, a `LD_PRELOAD` ustawiamy w środowisku procesu, który `gdb` uruchomi:

```console
$ podman run --rm -v "$PWD/lin":/w:Z -w /w localhost/ffi-linux sh -c '
    gcc -shared -fPIC -O0 -g -o libfiltr.so filtr.c
    gdb -q -batch -ex "set environment LD_PRELOAD ./libfiltr.so" -ex run \
        -ex "bt 4" -ex "info args" -ex "frame 1" -ex "info locals" --args ./crash'
warning: Error disabling address space randomization: Function not implemented
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/aarch64-linux-gnu/libthread_db.so.1".
[New Thread 0xffffb846e160 (LWP 14)]
[New Thread 0xffffb3fff160 (LWP 15)]
wywołuję gr_rozjasnij…

Thread 3 "DartWorker" received signal SIGSEGV, Segmentation fault.
[Switching to Thread 0xffffb3fff160 (LWP 15)]
0x0000ffffb8780578 in rozjasnij_wiersz (wiersz=0x0, szer=4, o=10) at filtr.c:8
8	    int32_t v = wiersz[x] + o;
#0  0x0000ffffb8780578 in rozjasnij_wiersz (wiersz=0x0, szer=4, o=10) at filtr.c:8
#1  0x0000ffffb8780628 in gr_rozjasnij (wiersze=0xffffac001200, wys=3, szer=4, o=10) at filtr.c:16
#2  0x0000ffffb850c63c in ?? ()
#3  0x0000ffffb84aa981 in ?? ()
Backtrace stopped: previous frame inner to this frame (corrupt stack?)
wiersz = 0x0
szer = 4
o = 10
#1  0x0000ffffb8780628 in gr_rozjasnij (wiersze=0xffffac001200, wys=3, szer=4, o=10) at filtr.c:16
16	    rozjasnij_wiersz(wiersze[y], szer, o);
y = 2
```

Diagnoza jest ta sama co z `lldb`: `y = 2`, `wiersz = 0x0`. Kilka różnic praktycznych:

- `gdb` nie potrzebuje podpisów ani uprawnień `get-task-allow`. Ostrzeżenie o ASLR to skutek ograniczeń kontenera (`personality` jest tam zablokowane) i nie przeszkadza.
- Na ramkach Darta `gdb` kończy z „corrupt stack?”. Kod AOT nie ma informacji do rozwijania stosu, których `gdb` oczekuje. Stos Darta bierzesz ze zrzutu VM, jak na macOS.
- Wersja z `-O2` (pierwsze uruchomienie) daje w `gdb` głównie `<optimized out>`, a `gcc` wkompilował `rozjasnij_wiersz` w `gr_rozjasnij`. Do sesji debugowania buduj z `-O0 -g`, tak samo jak dla `lldb`.
- `gdb` nie zatrzymał się na żadnym sygnale wewnętrznym VM, tylko na właściwym `SIGSEGV`.


---

## 3. Debugowanie Darta w backendzie uruchamianym przez hosta

VM Service, czyli debugger, profiler i DevTools, istnieje tylko w trybie JIT. Program AOT odrzuca flagę:

```console
$ DART_VM_OPTIONS=--enable-vm-service ./backend </dev/null
Setting VM flags failed: Unrecognized flags: enable_vm_service
```

Rozwiązanie: host w trybie deweloperskim uruchamia backend przez `dart run` z VM Service, a w produkcji binarkę AOT. Backend z logami (sekcja 4):

```dart
// plik: bin/backend.dart
import 'dart:convert';
import 'dart:io';

final _zegar = Stopwatch()..start(); // monotoniczny, od startu procesu

/// Log na stderr: stdout jest zarezerwowany dla protokołu.
void log(String id, String tekst) => stderr.writeln(
  '[backend ${_zegar.elapsedMicroseconds.toString().padLeft(8)} us] [$id] $tekst',
);

int przetworz(int n) {
  var suma = 0;
  for (var i = 1; i <= n; i++) {
    suma += i * i;
  }
  return suma;
}

Future<void> main() async {
  log('-', 'start, pid $pid');
  await for (final linia in stdin.transform(utf8.decoder).transform(const LineSplitter())) {
    final [id, arg] = linia.split(' ');
    log(id, 'żądanie n=$arg');
    final wynik = przetworz(int.parse(arg));
    stdout.writeln('$id $wynik');
    log(id, 'odpowiedź wysłana');
  }
  log('-', 'stdin zamknięte, koniec');
}
```

Host przełącza tryb zmienną środowiskową:

```c
// plik: src/host.c
// Host uruchamia backend: AOT (domyślnie) albo JIT z VM service (HOST_DEBUG=1).
#include <spawn.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>

extern char **environ;

static double teraz_ms(void) {
  struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t);
  return t.tv_sec * 1e3 + t.tv_nsec / 1e6;
}

int main(void) {
  int do_backendu[2], z_backendu[2];
  pipe(do_backendu);
  pipe(z_backendu);

  posix_spawn_file_actions_t fa;
  posix_spawn_file_actions_init(&fa);
  posix_spawn_file_actions_adddup2(&fa, do_backendu[0], 0);
  posix_spawn_file_actions_adddup2(&fa, z_backendu[1], 1);
  // stderr (2) dziedziczony: logi backendu trafiają do tego samego terminala.
  posix_spawn_file_actions_addclose(&fa, do_backendu[1]);
  posix_spawn_file_actions_addclose(&fa, z_backendu[0]);

  char *aot[] = {"./backend", NULL};
  char *jit[] = {"dart", "run", "--enable-vm-service=0",
                 "--pause-isolates-on-start",
                 "--write-service-info=service.json", "bin/backend.dart", NULL};
  int debug = getenv("HOST_DEBUG") != NULL;
  char **argv = debug ? jit : aot;

  pid_t pid;
  if (posix_spawnp(&pid, argv[0], &fa, NULL, argv, environ) != 0) {
    perror("posix_spawnp");
    return 1;
  }
  close(do_backendu[0]);
  close(z_backendu[1]);
  fprintf(stderr, "[host] backend pid %d (%s)\n", pid, debug ? "JIT" : "AOT");

  FILE *wy = fdopen(do_backendu[1], "w");
  FILE *we = fdopen(z_backendu[0], "r");
  const char *zadania[] = {"r1 1000", "r2 2000"};
  char linia[256];
  for (int i = 0; i < 2; i++) {
    double t0 = teraz_ms();
    fprintf(wy, "%s\n", zadania[i]);
    fflush(wy);
    // W trybie JIT VM wypisuje na stdout baner VM service — pomijamy
    // wszystko, co nie zaczyna się od id naszego żądania.
    int ok = 0;
    while (fgets(linia, sizeof linia, we)) {
      linia[strcspn(linia, "\n")] = 0;
      if (strncmp(linia, zadania[i], 2) == 0) { ok = 1; break; }
      fprintf(stderr, "[host] pomijam obcą linię: %.60s...\n", linia);
    }
    if (!ok) break;
    fprintf(stderr, "[host] odpowiedź '%s' po %.2f ms\n", linia, teraz_ms() - t0);
  }
  fclose(wy); // EOF na stdin backendu = sygnał do zakończenia
  int status;
  waitpid(pid, &status, 0);
  fprintf(stderr, "[host] backend zakończony, kod %d\n", WEXITSTATUS(status));
  fclose(we);
  return 0;
}
```

Trzy flagi robią całą robotę:

- `--enable-vm-service=0`: port wybierany przez system, bez kolizji przy kilku backendach;
- `--pause-isolates-on-start`: backend czeka, aż debugger ustawi breakpointy, więc nie przegapisz inicjalizacji;
- `--write-service-info=service.json`: adres VM Service trafia do pliku, z którego czyta go narzędzie (IDE: „Attach to Dart process”, DevTools albo własny skrypt).

> **Pułapka:** VM w trybie JIT z VM Service wypisuje baner `The Dart VM service is listening on ...` **na stdout**, czyli na kanał protokołu. Host z sekcji 2.1 wziąłby go za ramkę (ćwiczenie 2). Dlatego host deweloperski albo pomija obce linie (jak tu, protokół tekstowy), albo, lepiej, w trybie debugowania rozmawia z backendem przez gniazdo Unix (2.1, sekcja 5), a nie przez stdout.

Programowy debugger: skrypt czeka na pauzę startową, ustawia breakpoint w `przetworz` (linia 17, `return suma;`), wznawia, a po zatrzymaniu wylicza zmienne w ramce. To samo robi IDE, tylko przez GUI:

```dart
// plik: bin/sonda.dart
// Podłącza się do backendu uruchomionego przez hosta z --write-service-info.
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

Future<void> main() async {
  final plik = File('service.json');
  while (!plik.existsSync() || plik.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 50));
  }
  final http = Uri.parse(jsonDecode(plik.readAsStringSync())['uri'] as String);
  final ws = http.replace(scheme: 'ws', path: '${http.path}ws');
  final vm = await vmServiceConnectUri(ws.toString());

  // Czekamy, aż główny isolate backendu zatrzyma się na starcie.
  late Isolate iso;
  while (true) {
    final ids = (await vm.getVM()).isolates!;
    if (ids.isNotEmpty) {
      iso = await vm.getIsolate(ids.first.id!);
      if (iso.pauseEvent?.kind == EventKind.kPauseStart) break;
    }
    await Future<void>.delayed(const Duration(milliseconds: 50));
  }
  final id = iso.id!;
  print('sonda: isolate ${iso.name}, pauza: ${iso.pauseEvent!.kind}');

  await vm.streamListen(EventStreams.kDebug);
  final pauza = vm.onDebugEvent.firstWhere(
    (e) => e.kind == EventKind.kPauseBreakpoint,
  );
  final bp = await vm.addBreakpointWithScriptUri(id, iso.rootLib!.uri!, 17);
  print('sonda: breakpoint w ${iso.rootLib!.uri!.split('/').last}:17 '
      '(rozwiązany: ${bp.resolved})');
  await vm.resume(id);

  await pauza;
  final stos = await vm.getStack(id);
  final ramka = stos.frames!.first;
  print('sonda: zatrzymano w ${ramka.code!.name}');
  for (final wyr in ['n', 'suma']) {
    final w = await vm.evaluateInFrame(id, 0, wyr) as InstanceRef;
    print('sonda:   $wyr = ${w.valueAsString}');
  }
  await vm.removeBreakpoint(id, bp.id!);
  await vm.resume(id);
  await vm.dispose();
}
```

```console
$ HOST_DEBUG=1 ./host > /dev/null &  dart run bin/sonda.dart
sonda: isolate main, pauza: PauseStart
sonda: breakpoint w backend.dart:17 (rozwiązany: true)
sonda: zatrzymano w [Unoptimized] przetworz
sonda:   n = 1000
sonda:   suma = 333833500
```

Stderr hosta i backendu w tym samym uruchomieniu:

```console
[host] backend pid 19313 (JIT)
[host] pomijam obcą linię: The Dart VM service is listening on http://127.0.0.1:60627/d...
[host] pomijam obcą linię: The Dart DevTools debugger and profiler is available at: htt...
[backend      107 us] [-] start, pid 19313
[backend    10533 us] [r1] żądanie n=1000
[backend    70575 us] [r1] odpowiedź wysłana
[host] odpowiedź 'r1 333833500' po 673.33 ms
[backend    70782 us] [r2] żądanie n=2000
[host] odpowiedź 'r2 2668667000' po 0.27 ms
[backend    70859 us] [r2] odpowiedź wysłana
[backend    72202 us] [-] stdin zamknięte, koniec
[host] backend zakończony, kod 0
```

Host zmierzył dla `r1` 673 ms, a backend obsłużył je w 60 ms. Różnica to czas, przez który backend stał na pauzie startowej i na breakpoincie. W trybie debugowania host **musi** mieć dłuższe (albo wyłączone) limity czasu z 2.1, inaczej zabije backend zatrzymany przez debugger. Ten sam host w trybie AOT:

```console
$ ./host
[host] backend pid 19391 (AOT)
[backend        0 us] [-] start, pid 19391
[backend       97 us] [r1] żądanie n=1000
[backend      108 us] [r1] odpowiedź wysłana
[host] odpowiedź 'r1 333833500' po 23.21 ms
[backend      133 us] [r2] żądanie n=2000
[backend      143 us] [r2] odpowiedź wysłana
[host] odpowiedź 'r2 2668667000' po 0.02 ms
[backend      161 us] [-] stdin zamknięte, koniec
[host] backend zakończony, kod 0
```

Pierwsze żądanie (23 ms po stronie hosta) obejmuje start procesu AOT, czyli załadowanie i zmapowanie snapshotu. W JIT bez debuggera start trwa setki milisekund (kompilacja do kernela i rozgrzewka).

> **W aplikacji graficznej:** we Flutterze (wariant A) VM Service jest dostępny w trybie debug i profile od razu: aplikacja z 3.1 wypisała `flutter: The Dart VM service is listening on ...`. Do tego samego adresu łączy się DevTools albo skrypt z `package:vm_service`. W wariancie B to host decyduje, czy backend ma VM Service. Zrób z tego przełącznik w ustawieniach deweloperskich aplikacji.

---

## 4. Logowanie po obu stronach

Reguły, które wynikają z poprzednich sekcji:

1. **Backend loguje na stderr**, nigdy na stdout (2.1). Host przekazuje stderr dalej, dziedzicząc deskryptor jak tutaj, albo czyta go i przepisuje do własnego logu z prefiksem.
2. **Każda linia ma id żądania** (`[r1]`). Bez niego przy kilku żądaniach w locie logi obu procesów nie dają się połączyć.
3. **Zegar monotoniczny** (`Stopwatch` w Darcie, `CLOCK_MONOTONIC` w C) do mierzenia odcinków. `DateTime.now()` może skoczyć przy synchronizacji NTP. Do korelacji między procesami wystarcza id żądania i kolejność. Jeśli potrzebujesz wspólnej osi czasu, host może przy starcie wysłać backendowi swój odczyt zegara.
4. **Linia logu to jedno wywołanie `writeln`**. Kilka procesów piszących na ten sam terminal przeplata się na granicach zapisów, a nie znaków. Widać to wyżej: `[host] odpowiedź 'r2 ...'` wyprzedziła `[backend ...] [r2] odpowiedź wysłana`, bo backend wysłał odpowiedź **przed** zalogowaniem.

---

## 5. Profilowanie: co widać z kodu natywnego

Program spędza czas po części w C (`gr_ciezka`), a po części w Darcie (`czescDartowa`):

```c
// plik: src/ciezka.c
#include <stdint.h>
#include <math.h>

// Celowo ciężka funkcja C: „rozmycie” liczone naiwnie.
double gr_ciezka(int32_t n) {
  double s = 0;
  for (int32_t i = 0; i < n; i++) s += sin(i * 0.001) * cos(i * 0.002);
  return s;
}
```

```dart
// plik: bin/goracy.dart
import 'dart:ffi';
import 'dart:io';

@Native<Double Function(Int32)>(symbol: 'gr_ciezka')
external double grCiezka(int n);

double czescDartowa(int n) {
  var s = 0.0;
  for (var i = 0; i < n; i++) {
    s += (i % 7) * 0.5;
  }
  return s;
}

void main() {
  DynamicLibrary.open(Platform.isMacOS ? 'libciezka.dylib' : 'libciezka.so');
  final sw = Stopwatch()..start();
  var acc = 0.0;
  while (sw.elapsed.inSeconds < 3) {
    acc += grCiezka(200000) + czescDartowa(200000);
  }
  print('koniec ${acc.isFinite}');
}
```

Skrypt pobiera próbki CPU przez VM Service i grupuje je po ramce na szczycie stosu:

```dart
// plik: bin/profil.dart
// Pobiera próbki CPU z backendu uruchomionego z --write-service-info.
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

Future<void> main() async {
  final plik = File('service.json');
  while (!plik.existsSync() || plik.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 50));
  }
  final http = Uri.parse(jsonDecode(plik.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );
  final id = (await vm.getVM()).isolates!.first.id!;
  await Future<void>.delayed(const Duration(seconds: 2));
  final probki = await vm.getCpuSamples(id, 0, 1 << 62);
  final ile = <String, int>{};
  for (final s in probki.samples!) {
    final f = probki.functions![s.stack!.first]; // ramka na szczycie stosu
    final nazwa = switch (f.function) {
      FuncRef(:final name) => 'Dart   $name',
      NativeFunction(:final name) => 'natywna $name',
      final inne => '${inne.runtimeType}',
    };
    ile[nazwa] = (ile[nazwa] ?? 0) + 1;
  }
  final top = ile.entries.toList()..sort((a, b) => b.value.compareTo(a.value));
  print('próbek: ${probki.samples!.length}');
  for (final e in top.take(5)) {
    print('${(100 * e.value / probki.samples!.length).toStringAsFixed(0).padLeft(3)}%  ${e.key}');
  }
  await vm.dispose();
}
```

Pierwsza próba z `--enable-vm-service`:

```console
$ dart run --enable-vm-service=0 --write-service-info=service.json bin/goracy.dart &
$ dart run bin/profil.dart
Unhandled exception:
getCpuSamples: (100) Feature is disabled
Profiler is disabled.
```

Profiler włącza dopiero `--observe`:

```console
$ dart run --observe=0 --write-service-info=service.json bin/goracy.dart &
$ dart run bin/profil.dart
próbek: 1587
 80%  Dart   grCiezka
 14%  Dart   czescDartowa
  6%  natywna __psynch_cvwait
  0%  natywna dart::FreeList::SplitElementAfterAndEnqueue
  0%  Dart   _open
```

Czas spędzony **w C** profiler Darta przypisuje ramce wiązania `grCiezka` (wrapper `@Native`). Funkcja `gr_ciezka` z biblioteki nie pojawia się jako osobna ramka. Do pytania „która funkcja C jest gorąca” potrzebny jest profiler systemowy: Instruments (Time Profiler) albo `sample <pid>` na macOS, `perf` na Linuksie. Profiler Darta odpowie natomiast na pytanie, **ile** czasu idzie w FFI, a ile w Darcie.

Na Linuksie `perf` działa z programem AOT bez żadnych flag. W kontenerze potrzebuje `--privileged`, bo korzysta z liczników jądra (`perf_event_open`):

```console
$ dart compile exe --target-os linux --target-arch arm64 -o lin/goracy bin/goracy.dart
Generated: /sciezka/diag/lin/goracy
$ cp src/ciezka.c lin/
$ podman run --rm --privileged -v "$PWD/lin":/w:Z -w /w localhost/ffi-linux sh -c '
    gcc -shared -fPIC -O2 -g -o libciezka.so ciezka.c -lm
    LD_PRELOAD=./libciezka.so perf record -q -o /tmp/p.data ./goracy
    perf report -i /tmp/p.data --stdio --sort dso,sym 2>/dev/null | grep "%" | head -8
    perf report -i /tmp/p.data --stdio --sort dso 2>/dev/null | grep "%" | head -4'
koniec true
    41.83%  libm.so.6         [.] cosf32x
    40.60%  libm.so.6         [.] sinf32x
     6.08%  goracy            [.] 0x00000000005c9adc
     3.07%  libciezka.so      [.] sin@plt
     2.66%  libciezka.so      [.] gr_ciezka
     2.65%  goracy            [.] 0x00000000005c9af8
     2.50%  libciezka.so      [.] cos@plt
     0.35%  goracy            [.] 0x00000000005c9b00
    82.43%  libm.so.6       
     9.33%  goracy          
     8.22%  libciezka.so    
     0.01%  [vdso]          
```

`perf` widzi to, czego nie widzi profiler Darta: czas w C rozkłada się na `sin`/`cos` z `libm` (82%) i samą pętlę `gr_ciezka` z jej wpisami PLT (8%). Kod Darta to tylko adresy wewnątrz `goracy` (9%). Program AOT nie ma tablicy symboli, którą `perf` umiałby przeczytać. Przypisanie tych adresów do funkcji Darta wymaga symboli zapisanych przy kompilacji (`dart compile exe --save-debugging-info`) i osobnego kroku. Na pytanie „ile w C, ile w Darcie” wystarcza jednak podział według plików (`--sort dso`). `LD_PRELOAD` jest tu z tego samego powodu co przy `gdb`: fallback `@Native` na Linuksie nie widzi bibliotek z `DynamicLibrary.open`.

> **Pułapka:** `--observe` włącza też `--pause-isolates-on-exit`. Po zakończeniu `main` proces **nie kończy się**, tylko wypisuje `vm-service: isolate(...) 'main' has no debugger attached and is paused at exit` i czeka. Skrypty CI, które uruchamiają backend z `--observe`, muszą go potem zabić albo dodać `--no-pause-isolates-on-exit`.

### Oś czasu (Timeline)

Zakresy z `dart:developer` są widoczne w DevTools (zakładka Performance) i w pliku Perfetto:

```dart
// plik: bin/os_czasu.dart
import 'dart:developer';
import 'dart:ffi';

@Native<Int32 Function(Int32)>(symbol: 'gr_nic')
external int grNic(int x);

void main() {
  DynamicLibrary.open('libpomiar.dylib');
  for (var klatka = 0; klatka < 3; klatka++) {
    // Zakres widoczny w DevTools (Performance) i w pliku Perfetto.
    Timeline.timeSync('klatka', arguments: {'nr': '$klatka'}, () {
      Timeline.timeSync('ffi:gr_nic', () => grNic(klatka));
    });
  }
  print('gotowe');
}
```

```console
$ dart run --timeline-recorder=perfettofile:slad.pftrace --timeline-streams=Dart bin/os_czasu.dart
gotowe
$ strings slad.pftrace | grep -E "klatka|ffi:gr_nic|nr" | sort | uniq -c
   3 ffi:gr_nic"
   3 klatka"
   2 {"nr":"0"}"&R
   2 {"nr":"1"}"&R
   2 {"nr":"2"}"&R
```

Plik otwierasz w [ui.perfetto.dev](https://ui.perfetto.dev). W AOT, gdzie nie ma flag wiersza poleceń, ten sam zapis włącza zmienna środowiskowa (sprawdzone, plik powstaje):

```console
$ DART_VM_OPTIONS=--timeline-recorder=perfettofile:slad2.pftrace,--timeline-streams=Dart ./os_czasu
gotowe
```

To jedyne narzędzie z tej sekcji, które działa w produkcyjnym backendzie AOT. Zakresy wokół wywołań FFI i obsługi żądań dają oś czasu bez VM Service.

---

## 6. Ile kosztuje styk

```c
// plik: src/pomiar.c
#include <stdint.h>

int32_t gr_nic(int32_t x) { return x + 1; }

// Wywołuje callback Darta n razy; zwraca sumę wyników.
int64_t gr_wywolaj_n(int32_t (*cb)(int32_t), int32_t n) {
  int64_t suma = 0;
  for (int32_t i = 0; i < n; i++) suma += cb(i);
  return suma;
}
```

```dart
// plik: bin/pomiar.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';

typedef NicC = Int32 Function(Int32);
typedef NicD = int Function(int);

@Native<NicC>(symbol: 'gr_nic', isLeaf: true)
external int nicNativeLeaf(int x);

@Native<NicC>(symbol: 'gr_nic')
external int nicNative(int x);

@Native<Int64 Function(Pointer<NativeFunction<NicC>>, Int32)>(
  symbol: 'gr_wywolaj_n',
)
external int wywolajN(Pointer<NativeFunction<NicC>> cb, int n);

@pragma('vm:never-inline')
int nicDart(int x) => x + 1;

int zDarta(int x) => x + 1;

/// Zwraca średni czas jednego wywołania w ns (najlepszy z 5 przebiegów).
double zmierz(int n, int Function(int) f) {
  var najlepszy = double.infinity;
  for (var proba = 0; proba < 5; proba++) {
    final sw = Stopwatch()..start();
    var acc = 0;
    for (var i = 0; i < n; i++) {
      acc += f(i);
    }
    final ns = sw.elapsedMicroseconds * 1000 / n;
    if (acc == -1) print(acc); // nie pozwól wyrzucić pętli
    if (ns < najlepszy) najlepszy = ns;
  }
  return najlepszy;
}

void wypisz(String nazwa, double ns) =>
    print('${nazwa.padRight(34)} ${ns.toStringAsFixed(1).padLeft(7)} ns');

void main() {
  final lib = DynamicLibrary.open('libpomiar.dylib');
  final nicLookup = lib.lookupFunction<NicC, NicD>('gr_nic');
  final nicLookupLeaf = lib.lookupFunction<NicC, NicD>('gr_nic', isLeaf: true);
  const n = 10000000;

  print('--- jedno wywołanie Dart → C (int → int) ---');
  wypisz('funkcja Darta (never-inline)', zmierz(n, nicDart));
  wypisz('@Native isLeaf: true', zmierz(n, (x) => nicNativeLeaf(x)));
  wypisz('@Native', zmierz(n, (x) => nicNative(x)));
  wypisz('lookupFunction isLeaf: true', zmierz(n, nicLookupLeaf));
  wypisz('lookupFunction', zmierz(n, nicLookup));

  print('--- callback C → Dart (na wywołanie) ---');
  final cbStat = Pointer.fromFunction<NicC>(zDarta, 0);
  final cbLok = NativeCallable<NicC>.isolateLocal(zDarta, exceptionalReturn: 0);
  for (final (nazwa, cb) in [
    ('Pointer.fromFunction', cbStat),
    ('NativeCallable.isolateLocal', cbLok.nativeFunction),
  ]) {
    var najlepszy = double.infinity;
    for (var proba = 0; proba < 5; proba++) {
      final sw = Stopwatch()..start();
      wywolajN(cb, 1000000);
      final ns = sw.elapsedMicroseconds * 1000 / 1000000;
      if (ns < najlepszy) najlepszy = ns;
    }
    wypisz(nazwa, najlepszy);
  }
  cbLok.close();

  print('--- kopiowanie Uint8List → pamięć natywna ---');
  for (final mib in [1, 8]) {
    final rozmiar = mib << 20;
    final zrodlo = Uint8List(rozmiar)..fillRange(0, rozmiar, 7);
    final cel = malloc<Uint8>(rozmiar);
    final widok = cel.asTypedList(rozmiar);
    var najlepszy = double.infinity;
    for (var proba = 0; proba < 20; proba++) {
      final sw = Stopwatch()..start();
      widok.setAll(0, zrodlo);
      final us = sw.elapsedMicroseconds.toDouble();
      if (us < najlepszy) najlepszy = us;
    }
    final gbs = rozmiar / (najlepszy / 1e6) / 1e9;
    print('setAll $mib MiB: ${najlepszy.toStringAsFixed(0)} us '
        '(${gbs.toStringAsFixed(1)} GB/s)');
    malloc.free(cel);
  }
}
```

```console
$ clang -shared -O2 -o libpomiar.dylib src/pomiar.c
$ dart compile exe bin/pomiar.dart -o pomiar && ./pomiar
--- jedno wywołanie Dart → C (int → int) ---
funkcja Darta (never-inline)           2.8 ns
@Native isLeaf: true                   3.5 ns
@Native                                8.4 ns
lookupFunction isLeaf: true            2.7 ns
lookupFunction                         7.7 ns
--- callback C → Dart (na wywołanie) ---
Pointer.fromFunction                  22.7 ns
NativeCallable.isolateLocal           22.6 ns
--- kopiowanie Uint8List → pamięć natywna ---
setAll 1 MiB: 35 us (30.0 GB/s)
setAll 8 MiB: 211 us (39.8 GB/s)
```

Wyniki dotyczą Apple Silicon i AOT. Drugie uruchomienie dało te same rzędy wielkości (3,1 / 8,7 / 2,7 / 7,7 ns; callbacki 24 ns). Co z nich wynika:

- **Wywołanie leaf kosztuje tyle, co zwykłe wywołanie funkcji Darta** (ok. 3 ns). Non-leaf jest 2–3 razy droższe, bo VM zapisuje stan przejścia, żeby GC i inne isolate'y mogły działać w trakcie. `@Native` i `lookupFunction` kosztują w praktyce tyle samo. Wybieraj między nimi z innych powodów (1.1, 1.6).
- **Callback C→Dart to ok. 23 ns.** Biblioteka, która woła Darta dla każdego piksela Full HD, traci na samych przejściach ok. 48 ms na klatkę. Dlatego callbacki służą do zdarzeń (postęp, gotowość), a nie do pracy na danych (1.3).
- **Kopiowanie 8 MiB to ok. 0,2 ms** (30–40 GB/s, `memmove` pod spodem). Przy jednej klatce na wywołanie to mało w porównaniu z samą pracą. Bezkopiowe triki z 1.2 i 2.3 opłacają się przy wielu klatkach na sekundę i przy przesyłaniu między procesami, a nie przy pojedynczym wywołaniu FFI.
- W JIT (`dart run`) liczby są inne i mniej stabilne. **Mierz zawsze w AOT**, bo w nim działa produkcyjny backend.

## Ściągawka

| Sytuacja | Narzędzie | Na co uważać |
|----------|-----------|--------------|
| SIGSEGV w C wywołanym z Darta | zrzut `===== CRASH =====` z VM | `try`/`catch` w Darcie tego **nie** złapie — ginie cały proces |
| linia w C, zmienne | `lldb` na programie AOT (`dart compile exe`); na Linuksie `gdb` | `lldb -- dart ...` nie działa: binarka SDK ma *hardened runtime* |
| zawieszony backend | `lldb -p <pid>`, `thread list`, `bt all` | dla programu AOT działa (podpis ad hoc) |
| breakpoint w Darcie backendu | JIT: `dart run --enable-vm-service=0 --pause-isolates-on-start` | VM Service **nie istnieje** w AOT (`Unrecognized flags`) |
| VM Service a protokół na stdout | `--write-service-info=plik.json` | baner VM Service idzie na **stdout** i psuje protokół |
| profil CPU | `--observe` + `getCpuSamples`; funkcje C: Instruments/`sample`, na Linuksie `perf` | samo `--enable-vm-service`: „Profiler is disabled” |
| oś czasu | `Timeline.timeSync` + `--timeline-recorder=perfettofile:...` | w AOT przez `DART_VM_OPTIONS` |
| koszt wywołań | mikrobenchmark w AOT | leaf ≈ 3 ns, non-leaf ≈ 8 ns, callback C→Dart ≈ 23 ns |

---

## Podsumowanie

1. Crash w C zabija cały proces, a `try`/`catch` i isolate'y nie pomagają. Zrzut VM zawiera stos natywny (z nazwami funkcji C) i stos Darta (z nazwami funkcji Darta). Czytaj obie części.
2. `lldb` działa z programami AOT (podpis ad hoc), a nie z `dart` z SDK (hardened runtime). Tryb wsadowy: `-o run`, a komendy po crashu przez `-k`. Bibliotekę do debugowania buduj z `-O0 -g`.
3. VM Service istnieje tylko w JIT. Host deweloperski uruchamia backend przez `dart run --enable-vm-service=0 --pause-isolates-on-start --write-service-info=...`, a produkcyjny binarkę AOT.
4. Baner VM Service idzie na stdout. W trybie debugowania protokół przez gniazdo albo filtrowanie linii, a limity czasu hosta wyłączone.
5. Profiler CPU wymaga `--observe`, które zatrzymuje isolate przy wyjściu. Czas w C trafia do ramki wiązania FFI, a szczegóły C pokaże profiler systemowy.
6. Oś czasu (`Timeline`, `perfettofile`) działa też w AOT przez `DART_VM_OPTIONS`.
7. Koszty na Apple Silicon/AOT: leaf ≈ 3 ns, non-leaf ≈ 8 ns, callback C→Dart ≈ 23 ns, kopia 8 MiB ≈ 0,2 ms.

---

## Ćwiczenia

### Ćwiczenie 1: Crash w `Isolate.run` (Przewidź wynik)

```dart
// plik: bin/cw1.dart
import 'dart:ffi';
import 'dart:isolate';

import 'package:ffi/ffi.dart';

@Native<Void Function(Pointer<Pointer<Uint8>>, Int32, Int32, Int32)>(
  symbol: 'gr_rozjasnij',
)
external void grRozjasnij(Pointer<Pointer<Uint8>> w, int wys, int szer, int o);

Future<void> main() async {
  DynamicLibrary.open('libfiltr.dylib');
  print('start');
  try {
    await Isolate.run(() {
      final wiersze = calloc<Pointer<Uint8>>(1); // jeden wiersz: NULL
      grRozjasnij(wiersze, 1, 4, 10);
    });
    print('isolate zakończony');
  } catch (e) {
    print('złapano: $e');
  } finally {
    print('finally');
  }
}
```

Co wypisze program skompilowany przez `dart compile exe` (stdout) i jaki będzie kod wyjścia?

<details><summary>Odpowiedź</summary>

```console
$ ./cw1 2>/dev/null; echo "kod: $?"
start
kod: 134
```

Nie pojawi się ani `złapano`, ani `finally`. SIGSEGV w kodzie C nie jest wyjątkiem Darta. Handler sygnału VM wypisuje zrzut `===== CRASH =====` na stderr i wywołuje `abort` (128 + 6 = 134). Isolate'y dzielą proces, więc zginął także `main`. We Flutterze zginęłoby całe okno. Izolację awarii kodu natywnego daje tylko osobny proces (2.1), a z nim host, który wykrywa EOF i restartuje backend.

</details>

### Ćwiczenie 2: Odpowiedź, która jest banerem (Znajdź błąd)

Ktoś uprościł pętlę odbioru w hoście z sekcji 3 do jednego `fgets`:

```c
    if (!fgets(linia, sizeof linia, we)) break;
    linia[strcspn(linia, "\n")] = 0;
    fprintf(stderr, "[host] odpowiedź '%s' po %.2f ms\n", linia, teraz_ms() - t0);
```

W trybie AOT wszystko działa. W trybie `HOST_DEBUG=1`:

```console
$ HOST_DEBUG=1 ./host_naiwny
[host] backend pid 20633 (JIT)
[host] odpowiedź 'The Dart VM service is listening on http://127.0.0.1:<PORT>/<TOKEN>/' po 216.47 ms
[host] odpowiedź 'The Dart DevTools debugger and profiler is available at: http://127.0.0.1:<PORT>/<TOKEN>/devtools/?uri=ws://127.0.0.1:<PORT>/<TOKEN>/ws' po 0.04 ms
```

Potem host wisi. Dlaczego, i jak to naprawić porządnie?

<details><summary>Odpowiedź</summary>

VM w trybie JIT z VM Service wypisuje dwie linie banera na **stdout** procesu, czyli w potok, który host czyta jako odpowiedzi. Host przyjmuje je jako odpowiedzi na `r1` i `r2`, zamyka stdin backendu i czeka w `waitpid`. Backend tymczasem stoi na `--pause-isolates-on-start` (nikt go nie wznowił), więc nigdy się nie kończy.

Naprawy, od najsłabszej:

1. Pomijanie linii, które nie zaczynają się od id żądania. Tak robi `src/host.c`. Działa przy protokole tekstowym, ale baner w protokole binarnym z 2.1 dałby „ramkę” o absurdalnej długości (por. ćwiczenie 2 w 2.1).
2. W trybie debugowania kanał protokołu przez gniazdo Unix (2.1, sekcja 5), a stdout tylko na baner i ewentualne śmieci.
3. W każdym trybie: ramki z magiczną liczbą, limit długości i limit czasu (wyłączany w trybie debugowania), żeby nieoczekiwane dane dawały czytelny błąd zamiast zawieszenia.

</details>

### Ćwiczenie 3: Logi, których nie da się połączyć (Przepisz idiomatycznie)

```dart
// plik: bin/cw3_przed.dart
import 'dart:convert';
import 'dart:io';

int przetworz(int n) {
  var suma = 0;
  for (var i = 1; i <= n; i++) {
    suma += i * i;
  }
  return suma;
}

Future<void> main() async {
  print('${DateTime.now()} start');
  await for (final linia in stdin.transform(utf8.decoder).transform(const LineSplitter())) {
    final [id, arg] = linia.split(' ');
    print('${DateTime.now()} żądanie');
    stdout.writeln('$id ${przetworz(int.parse(arg))}');
    print('${DateTime.now()} odpowiedź wysłana');
  }
}
```

```console
$ printf 'r1 1000\nr2 2000\n' | dart run bin/cw3_przed.dart
2026-12-11 06:39:28.932470 start
2026-12-11 06:39:28.942638 żądanie
r1 333833500
2026-12-11 06:39:28.945485 odpowiedź wysłana
2026-12-11 06:39:28.945585 żądanie
r2 2668667000
2026-12-11 06:39:28.945655 odpowiedź wysłana
```

Wskaż trzy problemy i przepisz logowanie.

<details><summary>Rozwiązanie referencyjne</summary>

Problemy: (1) `print` pisze na stdout, w kanał protokołu, więc host dostaje logi jako odpowiedzi; (2) linie nie mają id żądania; (3) `DateTime.now()` to zegar ścienny, nieodporny na korekty i mało przydatny do mierzenia odcinków.

Wersja docelowa to `bin/backend.dart` z sekcji 3 (`log(id, tekst)` na stderr ze `Stopwatch`):

```console
$ printf 'r1 1000\nr2 2000\n' | dart run bin/backend.dart 2>/dev/null
r1 333833500
r2 2668667000
$ printf 'r1 1000\nr2 2000\n' | dart run bin/backend.dart 2>&1 >/dev/null
[backend       83 us] [-] start, pid 22621
[backend    11203 us] [r1] żądanie n=1000
[backend    11513 us] [r1] odpowiedź wysłana
[backend    11603 us] [r2] żądanie n=2000
[backend    11667 us] [r2] odpowiedź wysłana
[backend    12629 us] [-] stdin zamknięte, koniec
```

Stdout zawiera teraz wyłącznie protokół, a stderr wyłącznie logi z id i czasem względnym. W większym backendzie zastąp `log` przez `package:logging` z handlerem piszącym `record.loggerName`/id na `stderr`.

</details>

### Ćwiczenie 4: Punkt logowania bez zmiany kodu (Zadanie)

Napisz narzędzie, które podłącza się do backendu uruchomionego przez `HOST_DEBUG=1 ./host`, ustawia breakpoint na linii 27 `bin/backend.dart` (`log(id, 'odpowiedź wysłana');`), przy każdym zatrzymaniu wypisuje `id` i `wynik`, wznawia backend i kończy się razem z nim. To *logpoint*: logowanie dołożone z zewnątrz, bez przebudowy backendu.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: bin/cw4.dart
// Punkt logowania (logpoint): przy każdym przejściu przez backend.dart:27
// wypisz id i wynik żądania, po czym wznów — bez zmiany kodu backendu.
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

Future<void> main() async {
  final plik = File('service.json');
  while (!plik.existsSync() || plik.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 50));
  }
  final http = Uri.parse(jsonDecode(plik.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );

  late Isolate iso;
  do {
    await Future<void>.delayed(const Duration(milliseconds: 50));
    final ids = (await vm.getVM()).isolates!;
    if (ids.isNotEmpty) iso = await vm.getIsolate(ids.first.id!);
  } while (iso.pauseEvent?.kind != EventKind.kPauseStart);
  final id = iso.id!;

  await vm.streamListen(EventStreams.kDebug);
  await vm.streamListen(EventStreams.kIsolate);
  final koniec = vm.onIsolateEvent
      .where((e) => e.kind == EventKind.kIsolateExit)
      .first;
  vm.onDebugEvent
      .where((e) => e.kind == EventKind.kPauseBreakpoint)
      .listen((e) async {
    final wartosci = [
      for (final wyr in ['id', 'wynik'])
        ((await vm.evaluateInFrame(id, 0, wyr)) as InstanceRef).valueAsString,
    ];
    print('logpoint: id=${wartosci[0]} wynik=${wartosci[1]}');
    await vm.resume(id);
  });
  await vm.addBreakpointWithScriptUri(id, iso.rootLib!.uri!, 27);
  await vm.resume(id);

  await koniec;
  print('logpoint: isolate backendu zakończony');
  await vm.dispose();
}
```

```console
$ HOST_DEBUG=1 ./host 2>/dev/null >/dev/null &  dart run bin/cw4.dart
logpoint: id=r1 wynik=333833500
logpoint: id=r2 wynik=2668667000
logpoint: isolate backendu zakończony
```

- Słuchacz `onDebugEvent` reaguje na **każde** zatrzymanie, a nie na pierwsze, jak `firstWhere` w `sonda.dart`.
- Koniec backendu wykrywamy zdarzeniem `IsolateExit` ze strumienia `Isolate`. Nie trzeba do tego `--pause-isolates-on-exit`, które zatrzymałoby backend na końcu i zawiesiło hosta w `waitpid`.
- `evaluateInFrame(id, 0, ...)` wylicza wyrażenie w ramce na szczycie stosu. Zmienne lokalne `id` i `wynik` są dostępne, bo linia 27 jest w ich zasięgu.

</details>

---

**Następny moduł:** [4.1 Projekt końcowy](../04-projekt/01-projekt-koncowy.md)
**Poprzedni moduł:** [3.1 Wariant Flutter: backend w procesie aplikacji](01-wariant-flutter.md)
