---
id: "1.7"
title: "Linux jako platforma docelowa: kompilacja skrośna z macOS"
difficulty: "advanced"
section: "01-ffi"
prerequisites:
  - "FFI dogłębnie: typy, struktury i ABI"
  - "Native assets i haki budowania"
---

# 1.7 Linux jako platforma docelowa: kompilacja skrośna z macOS

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.1 FFI dogłębnie: typy, struktury i ABI](01-typy-struktury-abi.md) (sekcja 10: różnice macOS/Linux), [1.6 Native assets i haki budowania](06-haki-budowania.md), [dart compile](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/02-dart-compile.md)
- **Cele nauki:**
  1. Kompilować programy Darta dla Linuksa arm64 i x86_64 na Macu (`dart compile exe --target-os linux`) i uruchamiać je w kontenerze.
  2. Kompilować kod C dla Linuksa na Macu przez `zig cc` i wiedzieć, co oznacza wersja glibc w nazwie celu.
  3. Budować pakiet z hakiem `CBuilder` dla Linuksa (`dart build cli --target-os linux`): rozumieć, jakiego kompilatora szuka `native_toolchain_c`, i podsunąć mu `zig cc`.
  4. Dołączać gotową bibliotekę `.so` zbudowaną w kontenerze, gdy kompilacja skrośna nie wchodzi w grę.
  5. Uruchamiać testy i generator wiązań w kontenerze z Dartem bez psucia katalogu roboczego na Macu.

> **Środowisko:** Dart SDK 3.14.2 na macOS arm64; `zig` 0.17.1 z `nix-shell -p zig` (kompilator C dla Linuksa); Podman z maszyną `podman-machine-default` (Linux arm64). Obrazy: `docker.io/library/debian:bookworm` do uruchamiania programów, a dwa własne obrazy z sekcji 1 do narzędzi (`gcc`, `gdb`, `perf`) i do `dart test` na Linuksie. Programy x86_64 działają w kontenerze `--platform linux/amd64` przez emulację: wolno, ale wystarczająco do sprawdzenia poprawności.

---

Backend aplikacji graficznej ma zwykle działać na macOS i na Linuksie. Dart kompiluje AOT na inny system bez dodatkowych narzędzi. Kod C trzeba jednak skompilować kompilatorem, który zna docelowy system i jego bibliotekę standardową. Na Macu dobrze sprawdza się w tej roli `zig cc`: to clang z dołączonymi nagłówkami i bibliotekami glibc dla wielu celów. Wynik uruchamiasz w kontenerze Linux, bo dopiero tam wychodzą różnice z tabeli w [1.1](01-typy-struktury-abi.md).

---

## 1. Kontener jako komputer z Linuksem

Podman na macOS uruchamia kontenery w maszynie wirtualnej z Linuksem arm64. Programy dla `linux_arm64` działają w niej natywnie, a dla `linux_x64` przez emulację w trybie użytkownika. Do samego uruchamiania wystarcza czysty `debian:bookworm`:

```console
$ podman run --rm --platform linux/arm64 docker.io/library/debian:bookworm sh -c 'uname -m; getconf PAGESIZE; ldd --version | head -1'
aarch64
4096
ldd (Debian GLIBC 2.36-9+deb12u14) 2.36
```

Zawsze podawaj `--platform`. Lokalny tag `debian:bookworm` wskazuje jeden wariant obrazu. Gdy poprosisz o drugą architekturę, Podman pobierze ją i przestawi tag (widać wtedy „Trying to pull…”). Przy częstym przełączaniu warto więc oznaczyć warianty osobnymi tagami.

Do debugowania i diagnostyki (moduły [1.2](02-pamiec-i-wlasnosc.md) i [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md)) potrzebne są `gcc`, `gdb`, `readelf` i `perf`. Jeden mały obraz z nimi buduje się raz:

```dockerfile
# plik: Containerfile
FROM docker.io/library/debian:bookworm
RUN apt-get update \
 && apt-get install -y --no-install-recommends gcc libc6-dev gdb binutils linux-perf \
 && rm -rf /var/lib/apt/lists/*
```

```console
$ podman build --platform linux/arm64 -t localhost/ffi-linux -f Containerfile .
...
Successfully tagged localhost/ffi-linux:latest
$ podman run --rm localhost/ffi-linux sh -c 'gcc --version | head -1; gdb --version | head -1'
gcc (Debian 12.2.0-14+deb12u1) 12.2.0
GNU gdb (Debian 13.1-3) 13.1
```

Drugi obraz służy do uruchamiania samego Darta na Linuksie: testów pakietu z hakiem (sekcja 6) i `ffigen` (moduł [1.5](05-ffigen.md)). Hak `CBuilder` na Linuksie potrzebuje `clang`, a `ffigen` potrzebuje `libclang`:

```dockerfile
# plik: Containerfile.dart
FROM docker.io/library/dart:stable
RUN apt-get update \
 && apt-get install -y --no-install-recommends clang libclang-dev \
 && rm -rf /var/lib/apt/lists/*
```

```console
$ podman build --platform linux/arm64 -t localhost/dart-linux -f Containerfile.dart .
...
Successfully tagged localhost/dart-linux:latest
$ podman run --rm localhost/dart-linux dart --version
Dart SDK version: 3.14.3 (stable) (Tue Dec 8 00:01:08 2026 -0800) on "linux_arm64"
```

Obraz `dart:stable` ma w chwili pisania Darta 3.14.3, o jedną poprawkę nowszego niż 3.14.2 na Macu. Jeśli potrzebujesz identycznej wersji, przypnij tag obrazu do wersji SDK.

> **Pułapka:** kontener działa w maszynie wirtualnej z 3 procesorami i współdzieli je z resztą Maca. Czasy zmierzone w kontenerze (moduły 2.1, 2.3, 4.1) są orientacyjne i nie nadają się do porównań z pomiarami na macOS. Kontener dobrze sprawdza **poprawność**: układ pamięci, ścieżki, stałe systemowe, zachowanie przy awariach.

---

## 2. Program w czystym Darcie

Kompilacja AOT na inny system to jedna opcja. Kompilator i środowisko uruchomieniowe dla wszystkich celów są w SDK:

```dart
// plik: bin/info.dart
import 'dart:ffi';
import 'dart:io';

void main() {
  print('Abi: ${Abi.current()}, system: ${Platform.operatingSystem}');
  print('procesory: ${Platform.numberOfProcessors}');
  print('jądro: ${Platform.operatingSystemVersion.split(' ').take(2).join(' ')}');
}
// Przykładowe wyjście (zależy od maszyny):
// Abi: macos_arm64, system: macos
// procesory: 6
// jądro: Version 27.2.1
```

```console
$ dart compile exe --target-os linux --target-arch arm64 -o linux/info-arm64 bin/info.dart
Generated: /sciezka/czysty/linux/info-arm64
$ dart compile exe --target-os linux --target-arch x64 -o linux/info-x64 bin/info.dart
Generated: /sciezka/czysty/linux/info-x64
$ file linux/*
linux/info-arm64: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, BuildID[sha1]=06f6dc9fe13603fb884cbe0a55da4c331eaa51c5, stripped
linux/info-x64:   ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=bfead418521bff9fc6e4c49fe6707fb349681c84, stripped
$ podman run --rm --platform linux/arm64 -v "$PWD/linux":/w:Z -w /w docker.io/library/debian:bookworm ./info-arm64
Abi: linux_arm64, system: linux
procesory: 3
jądro: Linux 7.2.5-200.fc44.aarch64
```

Opcja `-v "$PWD/linux":/w:Z` montuje katalog z Maca w kontenerze. `:Z` każe Podmanowi ustawić etykietę SELinux, bez której maszyna Podmana (Fedora) nie pozwoli procesowi w kontenerze czytać pliku.

Plik wykonywalny jest dynamicznie linkowany z glibc. Najnowsza wersja symboli, jakiej potrzebuje, wyznacza najstarszy Linux, na którym ruszy:

```console
$ podman run --rm -v "$PWD/linux":/w:Z -w /w localhost/ffi-linux sh -c 'objdump -T info-arm64 | grep -o "GLIBC_[0-9.]*" | sort -uV | tail -1'
GLIBC_2.34
```

Programy AOT z Darta 3.14.2 wymagają więc glibc 2.34 lub nowszej. Debian 12 (2.36) ją ma. W kontenerze Debian 10 (glibc 2.28) ten sam rodzaj programu kończy się od razu komunikatem `version 'GLIBC_2.34' not found`. Systemy z biblioteką musl (Alpine) też odpadają, bo program wymaga interpretera `/lib/ld-linux-aarch64.so.1` z glibc (patrz wynik `file`). W kontenerze `alpine` start kończy się błędem `exec container process (missing dynamic library?) ... No such file or directory`.

---

## 3. Biblioteka C dla Linuksa: `zig cc`

Apple clang z Xcode potrafi wygenerować kod dla Linuksa (`--target=aarch64-linux-gnu`), ale nie ma nagłówków ani bibliotek glibc. Kompilacja `obraz.c` kończy się już na pierwszym `#include`: `fatal error: 'stdio.h' file not found`. `zig cc` ma je w sobie, dla wielu wersji glibc, i nie trzeba niczego instalować na stałe:

```console
$ nix-shell -p zig --run 'zig version'
0.17.1
$ nix-shell -p zig --run 'zig cc -target aarch64-linux-gnu.2.34 -shared -fPIC -O2 -Wall -o linux/libobraz.so src/obraz.c'
$ file linux/libobraz.so
linux/libobraz.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped
```

Cel ma postać `architektura-system-abi.wersja_glibc`:

| Element | Linux arm64 | Linux x86_64 |
|---------|-------------|--------------|
| `dart --target-arch` | `arm64` | `x64` |
| cel `zig cc` | `aarch64-linux-gnu.2.34` | `x86_64-linux-gnu.2.34` |
| `podman --platform` | `linux/arm64` | `linux/amd64` |
| katalog `bundle` z `dart build cli` | `build/cli/linux_arm64/` | `build/cli/linux_x64/` |

Wersja glibc po kropce mówi, z jakimi symbolami biblioteka zostanie zlinkowana. Biblioteka zbudowana dla 2.34 działa na każdej glibc od 2.34 wzwyż. Bez wersji zig wybiera własną domyślną, starszą. Program z Darta i tak wymaga 2.34, więc ta wartość nic nie ogranicza. Do programów z `DynamicLibrary.open` taka biblioteka wystarcza (moduł [1.1](01-typy-struktury-abi.md), sekcja 10). Pakiet z hakiem wymaga jednak, żeby hak sam znalazł kompilator.

---

## 4. Pakiet z hakiem: `dart build cli --target-os linux`

Pakiet `obraz` z modułu [1.6](06-haki-budowania.md) buduje się na macOS bez żadnej konfiguracji. Dla Linuksa:

```console
$ dart build cli --target-os linux --target-arch arm64
Running build hooks...
No compiler configured on host 'macos_arm64' with target 'linux_arm64'.

Unhandled exception:
System not configured correctly: No compiler configured on host 'macos_arm64' with target 'linux_arm64'.
#0      CompilerResolver.resolveCompiler (package:native_toolchain_c/src/cbuilder/compiler_resolver.dart:70:5)
...
  stdout:
  Running `which aarch64-linux-gnu-gcc`.
...
Running build hooks failed.
```

Ostatnia linia z `stdout` haka pokazuje, czego szukał `CBuilder`. W źródłach `native_toolchain_c` 0.19.6 (`lib/src/cbuilder/compiler_resolver.dart`) widać całą regułę. Dla hosta `macos` i celu `linux` resolver próbuje tylko kompilatora GCC z prefiksem celu: `aarch64-linux-gnu-gcc` albo `x86_64-linux-gnu-gcc`. Szuka go w `PATH`, a potem w `/opt/homebrew/bin` i `/usr/local/bin`. Archiwizatora (potrzebnego dla bibliotek statycznych) szuka w tym samym katalogu co kompilator, pod nazwą `<prefiks>-gcc-ar`. Kompilatora z `BuildInput.cCompiler` dostarcza tylko Flutter, `dart build` go nie ustawia.

Wystarczy więc skrypt o tej nazwie, który woła `zig cc`. Drugi, dla archiwizatora, przyda się dopiero przy bibliotekach statycznych, ale nic nie kosztuje:

```sh
#!/bin/sh
# plik: narzedzia/aarch64-linux-gnu-gcc
# Udaje aarch64-linux-gnu-gcc: kompilator skrośny z zig, glibc 2.34.
exec zig cc -target aarch64-linux-gnu.2.34 "$@"
```

```sh
#!/bin/sh
# plik: narzedzia/aarch64-linux-gnu-gcc-ar
exec zig ar "$@"
```

Pliki `x86_64-linux-gnu-gcc` i `x86_64-linux-gnu-gcc-ar` wyglądają tak samo, z celem `x86_64-linux-gnu.2.34`. Po `chmod +x narzedzia/*` budujemy z katalogu pakietu, z `zig` i skryptami w `PATH`:

```console
$ nix-shell -p zig --run 'PATH=$PWD/../narzedzia:$PATH dart build cli --target-os linux --target-arch arm64'
Running build hooks...
Compiling demo...
Running link hooks...
Generating snapshot for demo...
Generated: /sciezka/obraz/build/cli/linux_arm64/bundle/bin/demo
$ find build -type f
build/cli/linux_arm64/bundle/bin/demo
build/cli/linux_arm64/bundle/lib/libobraz.so
$ podman run --rm --platform linux/arm64 -v "$PWD/build/cli/linux_arm64/bundle":/app:Z docker.io/library/debian:bookworm /app/bin/demo
piksele: [245, 245, 245, 245], żywe: 1
po zwolnieniu żywe: 0
```

Ten sam program co w 1.6, z biblioteką C skompilowaną na Macu, działa w Linuksie. Plik `stdout.txt` haka (`.dart_tool/hooks_runner/obraz/<skrót>/stdout.txt`) pokazuje, jak `CBuilder` wywołał „gcc”:

```console
$ grep 'gnu-gcc -fPIC' .dart_tool/hooks_runner/obraz/*/stdout.txt
Running `/sciezka/narzedzia/aarch64-linux-gnu-gcc -fPIC -O3 -Wall -Wextra -DRELEASE -DNDEBUG -I/sciezka/obraz/src /sciezka/obraz/src/obraz.c --shared -o /sciezka/obraz/.dart_tool/hooks_runner/shared/obraz/build/0f7d439813/libobraz.so -Wl,-rpath,$ORIGIN -L/sciezka/obraz/.dart_tool/hooks_runner/shared/obraz/build/0f7d439813/`.
```

Na Linuksie `CBuilder` dodaje `-fPIC` i `-Wl,-rpath,$ORIGIN`. Na macOS dołączał framework Foundation, tu niczego takiego nie ma. W wynikowej bibliotece:

```console
$ podman run --rm -v "$PWD/build/cli/linux_arm64/bundle":/app:Z localhost/ffi-linux sh -c '
    readelf -d /app/lib/libobraz.so | grep -E "RUNPATH|NEEDED"
    objdump -T /app/lib/libobraz.so | grep -o "GLIBC_[0-9.]*" | sort -uV'
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
GLIBC_2.17
GLIBC_2.34
```

`RUNPATH $ORIGIN` pozwala bibliotece znaleźć ewentualne zależności leżące obok niej w `bundle/lib`. Samą `libobraz.so` program ładuje tak samo jak na macOS: ścieżką `../lib/libobraz.so` względem pliku wykonywalnego, zapisaną w snapshocie. Katalog `bundle/` można więc przenosić w całości, a samego pliku z `bin/` nie (moduł [1.6](06-haki-budowania.md), sekcja 5).

Dla x86_64 zmienia się tylko architektura i platforma kontenera:

```console
$ nix-shell -p zig --run 'PATH=$PWD/../narzedzia:$PATH dart build cli --target-os linux --target-arch x64'
...
Generated: /sciezka/obraz/build/cli/linux_x64/bundle/bin/demo
$ podman run --rm --platform linux/amd64 -v "$PWD/build/cli/linux_x64/bundle":/app:Z docker.io/library/debian:bookworm /app/bin/demo
piksele: [245, 245, 245, 245], żywe: 1
po zwolnieniu żywe: 0
```

> **Pułapka:** skrypt o nazwie `aarch64-linux-gnu-gcc` udaje GCC, a w środku jest clang. `CBuilder` przekazuje mu flagi w stylu GCC, które clang rozumie. Gdyby hak dodawał flagi specyficzne dla GCC (np. niektóre `-W...`), clang może je odrzucić. W razie wątpliwości zajrzyj do `stdout.txt` haka: jest tam pełne polecenie.

> **W aplikacji graficznej:** w CI na Linuksie hak znajdzie `clang` systemu i zbuduje bibliotekę natywnie. Kompilacja skrośna z Maca przydaje się do szybkiego sprawdzenia przed wypchnięciem zmian. Pozwala też zbudować obie paczki (`macos_arm64` i `linux_*`) z jednego miejsca, np. gdy host aplikacji powstaje na Macu, a backend ma działać też na stacjach z Linuksem.

---

## 5. Bez kompilatora skrośnego: gotowa biblioteka z kontenera

Czasem kompilacja skrośna nie wchodzi w grę. Biblioteka może wymagać `cmake` i zależności systemowych z dystrybucji, dostawca może dawać gotowe `.so`, a polityka projektu może zabraniać kompilatorów spoza dystrybucji. Wtedy bibliotekę buduje się na Linuksie (w kontenerze, w CI, u dostawcy), a hak tylko ją dołącza. Mechanizm `user_defines` z [1.6](06-haki-budowania.md) wystarcza, ale hak musi wybrać plik **dla celu**, który dostał w `input.config.code`:

```dart
// plik: hook/build.dart
import 'dart:io';

import 'package:code_assets/code_assets.dart';
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    if (!input.config.buildCodeAssets) return;
    final cel = input.config.code;

    // Aplikacja może wskazać katalog z gotowymi bibliotekami, ułożonymi
    // według celu: <katalog>/<system>_<architektura>/<plik>.
    final katalog = input.userDefines.path('gotowe_biblioteki');
    if (katalog != null) {
      final plik = katalog.resolve('${cel.targetOS}_${cel.targetArchitecture}/'
          '${cel.targetOS.dylibFileName('obraz')}');
      if (File.fromUri(plik).existsSync()) {
        output.assets.code.add(
          CodeAsset(
            package: input.packageName,
            name: 'libobraz',
            linkMode: DynamicLoadingBundled(),
            file: plik,
          ),
        );
        output.dependencies.add(plik);
        return;
      }
    }

    // Brak gotowej biblioteki dla tego celu: kompilujemy.
    await CBuilder.library(
      name: 'obraz',
      assetName: 'libobraz',
      sources: ['src/obraz.c'],
      includes: ['src'],
      flags: ['-Wall', '-Wextra'],
      frameworks: [],
    ).run(input: input, output: output);
  });
}
```

`cel.targetOS.dylibFileName('obraz')` daje `libobraz.so` dla Linuksa i `libobraz.dylib` dla macOS, a `'${cel.targetOS}_${cel.targetArchitecture}'` to te same napisy, z których powstają nazwy katalogów `build/cli/<cel>`. Aplikacja wskazuje katalog. Ukośnik na końcu jest potrzebny, żeby `resolve` dopisywał ścieżkę do katalogu, a nie zastępował ostatniego członu:

```yaml
# plik: app/pubspec.yaml
name: app
publish_to: none
environment:
  sdk: ^3.14.2

dependencies:
  obraz:
    path: ../obraz

hooks:
  user_defines:
    obraz:
      gotowe_biblioteki: gotowe/
```

Bibliotekę buduje `gcc` z Debiana w kontenerze z sekcji 1. Katalog nadrzędny montujemy, żeby kontener widział źródła pakietu `obraz`. Dla odróżnienia dodajemy `-DOBR_SLEDZ`:

```console
$ mkdir -p gotowe/linux_arm64
$ podman run --rm --platform linux/arm64 -v "$PWD/..":/w:Z -w /w/app localhost/ffi-linux \
    gcc -shared -fPIC -O2 -Wall -DOBR_SLEDZ -o gotowe/linux_arm64/libobraz.so ../obraz/src/obraz.c
$ dart run bin/app.dart
żywe obrazy: 3
żywe obrazy: 0
$ dart build cli --target-os linux --target-arch arm64
Running build hooks...
Compiling app...
Running link hooks...
Generating snapshot for app...
Generated: /sciezka/app/build/cli/linux_arm64/bundle/bin/app
$ podman run --rm --platform linux/arm64 -v "$PWD/build/cli/linux_arm64/bundle":/app:Z docker.io/library/debian:bookworm /app/bin/app
[obraz] utworz 100x50 (zywe: 1)
[obraz] utworz 200x100 (zywe: 2)
[obraz] utworz 300x150 (zywe: 3)
żywe obrazy: 3
żywe obrazy: 0
```

Na Macu (`dart run`) gotowej biblioteki dla `macos_arm64` nie ma, więc hak kompiluje ją clangiem jak zwykle. Dla `linux_arm64` dołącza plik z kontenera. Linie `[obraz]` dowodzą, że w paczce jest właśnie on. Nie trzeba przy tym żadnego `zig` ani skryptów w `PATH`. Dla celu, którego nie ma w katalogu i dla którego nie ma kompilatora, hak kończy się dawnym błędem:

```console
$ dart build cli --target-os linux --target-arch x64
Running build hooks...
No compiler configured on host 'macos_arm64' with target 'linux_x64'.
...
```

> **Pułapka:** na macOS gotowe `.dylib` trzeba linkować z `-Wl,-headerpad_max_install_names`, bo narzędzie przepisuje ich nazwę instalacyjną (moduł [1.6](06-haki-budowania.md)). Dla `.so` na Linuksie nic takiego nie jest potrzebne: plik trafia do `bundle/lib` bez zmian.

---

## 6. Testy i generator w kontenerze z Dartem

`dart test` dla innego systemu nie istnieje. Testy pakietu z hakiem uruchamia się więc na Linuksie, tu w obrazie `localhost/dart-linux` z sekcji 1. Hak działa wtedy natywnie i używa `clang` z obrazu. Katalog pakietu montujemy **tylko do odczytu** i kopiujemy wewnątrz kontenera:

```console
$ podman run --rm -v "$PWD":/src:ro,Z localhost/dart-linux sh -c '
    cp -r /src /w && cd /w && rm -rf .dart_tool build
    dart pub get >/dev/null && dart test'
Running build hooks...
No Visual Studio installation found with the requested Microsoft.VisualStudio.Component.VC.Tools.x86.x64 component.

00:00 +0: loading test/obraz_test.dart
00:00 +0: test/obraz_test.dart: odwroc negatywuje piksele
00:00 +1: test/obraz_test.dart: zły rozmiar → ArgumentError, brak wycieku
00:00 +2: All tests passed!
```

Komunikat o Visual Studio to ostrzeżenie `native_toolchain_c` 0.19.6. Przy szukaniu `clang` resolver sprawdza między innymi katalog instalacji Visual Studio (`lib/src/native_toolchain/clang.dart`), także na Linuksie, i ostrzega, gdy go nie znajdzie. Na wynik nie ma to wpływu, można go zignorować.

Kopia jest potrzebna, bo `dart pub get` zapisuje `.dart_tool/package_config.json` ze ścieżkami pamięci podręcznej **kontenera** (`/root/.pub-cache/...`). Gdyby kontener pracował na katalogu z Maca, następne `dart run` na Macu by się zepsuło (ćwiczenie 2). Tym samym sposobem moduł [1.5](05-ffigen.md) uruchamia `ffigen` na Linuksie.

Fluttera ten sposób nie obejmuje. `flutter build linux` działa tylko na Linuksie:

```console
$ flutter build linux
...
"build linux" only supported on Linux hosts.
```

Aplikację Flutter dla Linuksa (wariant A z modułu [0.1](../00-start/01-w-pigulce-i-decyzja.md)) buduje się więc w CI na Linuksie. Pakiet z logiką i hakiem można jednak sprawdzić w kontenerze, jak wyżej.

---

## 7. Co sprawdzać po przeniesieniu na Linuksa

Kompilacja skrośna usuwa tylko pierwszą przeszkodę. Program, który się zbudował, może nadal zachowywać się inaczej. Lista kontrolna, w kolejności częstości:

1. **`@Native` bez haka.** Fallback po `DynamicLibrary.open` nie działa na Linuksie (`undefined symbol`). Użyj haka, `lookupFunction` albo `LD_PRELOAD` (1.1, sekcja 10).
2. **Stałe i symbole libc** wpisane ręcznie: `O_CREAT`, `RTLD_GLOBAL`, `SO_SNDBUF`, `__error`. Każdą sprawdź w nagłówkach obu systemów (2.1, 2.3).
3. **`char` i `wchar_t`** w wiązaniach: `Char`/`WChar` zamiast typów o stałej szerokości (1.1).
4. **Ścieżki:** biblioteki szukane po nazwie, gniazda w `/tmp` (limit `sun_path`), segmenty w `/dev/shm` (limit 64 MB w kontenerze, 2.3).
5. **Funkcje wariadyczne bez `VarArgs`:** na Linuksie błąd się nie objawia, ale przeniesienie z Linuksa na macOS go ujawni (2.3).

Moduły [2.1](../02-osobny-proces/01-backend-jako-proces.md), [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md), [3.2](../03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) i [4.1](../04-projekt/01-projekt-koncowy.md) uruchamiają swoje programy także w kontenerze i pokazują, co się zmienia.

## Ściągawka

| Co budujesz | Polecenie na Macu | Na co uważać |
|-------------|-------------------|--------------|
| program w czystym Darcie | `dart compile exe --target-os linux --target-arch arm64\|x64` | wynik wymaga glibc ≥ 2.34 (Debian 12 tak, Debian 10 nie) |
| biblioteka C ręcznie | `zig cc -target aarch64-linux-gnu.2.34 -shared -fPIC ...` | Dart mówi `x64`, zig `x86_64`, kontenery `amd64` |
| pakiet z hakiem `CBuilder` | `dart build cli --target-os linux --target-arch ...` | `native_toolchain_c` szuka `aarch64-linux-gnu-gcc` w `PATH`; bez niego „No compiler configured” |
| ten sam pakiet bez kompilatora skrośnego | gotowa `.so` z kontenera + `user_defines` | hak musi wybrać plik według `targetOS`/`targetArchitecture` |
| testy, `ffigen` na Linuksie | `podman run ... dart test` w obrazie z Dartem i clangiem | nie montuj katalogu do zapisu: `pub get` w kontenerze psuje `.dart_tool` na Macu |
| aplikacja Flutter dla Linuksa | brak | „"build linux" only supported on Linux hosts” |
| uruchomienie | `podman run --rm --platform linux/arm64 -v ...:/w:Z ...` | x86_64 przez emulację; `uname` w kontenerze dalej pokazuje `aarch64` |

---

## Podsumowanie

1. `dart compile exe --target-os linux --target-arch arm64|x64` działa na Macu bez dodatkowych narzędzi. Wynik wymaga glibc ≥ 2.34.
2. Kod C dla Linuksa kompiluje `zig cc -target <arch>-linux-gnu.<glibc>` z `nix-shell -p zig`. Apple clang sam tego nie zrobi, bo nie ma glibc.
3. `CBuilder` z `native_toolchain_c` 0.19.6 przy kompilacji z macOS na Linuksa szuka tylko `<arch>-linux-gnu-gcc` (i `-gcc-ar`). Skrypty o tych nazwach, które wołają `zig cc`/`zig ar`, wystarczają do `dart build cli --target-os linux`.
4. Wynik działa w kontenerze: `bundle/lib/libx.so` z `RUNPATH $ORIGIN`, ładowana względem pliku wykonywalnego.
5. Bez kompilatora skrośnego hak może dołączyć gotową `.so` zbudowaną w kontenerze. Wybiera ją według `targetOS`/`targetArchitecture`, a dla pozostałych celów kompiluje.
6. Testy pakietu z hakiem i `ffigen` uruchamiaj w kontenerze z Dartem, na kopii katalogu, nie na katalogu z Maca.
7. Flutter dla Linuksa wymaga hosta z Linuksem.
8. Uruchomienie w kontenerze to test poprawności, nie wydajności.

---

## Ćwiczenia

### Ćwiczenie 1: Które jądro? (Przewidź wynik)

Program `bin/info.dart` z sekcji 2 skompilowano z `--target-arch x64` i uruchomiono w kontenerze `--platform linux/amd64`. Co wypisze?

```console
$ podman run --rm --platform linux/amd64 -v "$PWD/linux":/w:Z -w /w docker.io/library/debian:bookworm ./info-x64
```

<details><summary>Odpowiedź</summary>

```
Abi: linux_x64, system: linux
procesory: 3
jądro: Linux 7.2.5-200.fc44.aarch64
```

`Abi.current()` opisuje program, a nie maszynę. Program jest dla `linux_x64`, więc tak się przedstawia. Jądro jest jednak to samo co dla kontenerów arm64: maszyna wirtualna Podmana działa na arm64, a instrukcje x86_64 tłumaczy QEMU w trybie użytkownika (w maszynie jest zarejestrowany jako `qemu-x86_64` w `binfmt_misc`). Wywołania systemowe trafiają do jądra arm64. Dlatego emulacja nadaje się do sprawdzania poprawności programu x86_64, ale nie zachowania specyficznego dla jądra x86_64 ani wydajności.

</details>

### Ćwiczenie 2: Testy przeszły, `dart run` przestał działać (Znajdź błąd)

Ktoś uruchomił testy pakietu `obraz` na Linuksie tak:

```console
$ podman run --rm -v "$PWD":/w:Z -w /w localhost/dart-linux sh -c 'dart pub get >/dev/null && dart test >/dev/null && echo "testy w kontenerze: OK"'
No Visual Studio installation found with the requested Microsoft.VisualStudio.Component.VC.Tools.x86.x64 component.

testy w kontenerze: OK
$ dart run bin/demo.dart
hook/build.dart:4:8: Error: Error when reading '/root/.pub-cache/hosted/pub.dev/code_assets-2.2.0/lib/code_assets.dart': No such file or directory
import 'package:code_assets/code_assets.dart';
       ^
hook/build.dart:5:8: Error: Error when reading '/root/.pub-cache/hosted/pub.dev/hooks-2.2.0/lib/hooks.dart': No such file or directory
import 'package:hooks/hooks.dart';
       ^
...
```

Co się stało i jak to naprawić?

<details><summary>Odpowiedź</summary>

Katalog pakietu był zamontowany do zapisu. `dart pub get` w kontenerze nadpisał `.dart_tool/package_config.json` ścieżkami z kontenera (`/root/.pub-cache/...`), których na Macu nie ma. Hak budowania, kompilowany przed `dart run`, nie znajduje swoich zależności.

Naprawa na Macu: `dart pub get` odtwarza właściwą konfigurację i `dart run bin/demo.dart` znowu działa (sprawdzone). Na przyszłość montuj katalog w kontenerze tylko do odczytu i pracuj na kopii, jak w sekcji 6 (`-v "$PWD":/src:ro,Z` i `cp -r /src /w`). Wtedy `.dart_tool` na Macu i w kontenerze to dwa osobne katalogi i żaden system nie zapisuje stanu drugiego.

</details>

### Ćwiczenie 3: Cztery polecenia, dwie architektury (Przepisz idiomatycznie)

Skrypt buduje i uruchamia `bin/info.dart` dla obu architektur:

```sh
#!/bin/sh
set -e
dart compile exe --target-os linux --target-arch arm64 -o linux/arm64/info bin/info.dart
podman run --rm --platform linux/arm64 -v "$PWD/linux/arm64":/w:Z -w /w docker.io/library/debian:bookworm ./info
dart compile exe --target-os linux --target-arch x64 -o linux/x64/info bin/info.dart
podman run --rm --platform linux/x64 -v "$PWD/linux/x64":/w:Z -w /w docker.io/library/debian:bookworm ./info
```

Przepisz go na pętlę po architekturach. Przy okazji znajdź błąd, który powtórzenie ukryło.

<details><summary>Rozwiązanie referencyjne</summary>

```sh
#!/bin/sh
# plik: tool/linux.sh
# Buduje bin/info.dart dla obu architektur Linuksa i uruchamia w kontenerach.
set -e
for arch in arm64 x64; do
  case $arch in
    arm64) platforma=linux/arm64 ;;
    x64) platforma=linux/amd64 ;; # Docker/Podman mówią amd64, Dart mówi x64
  esac
  mkdir -p "linux/$arch"
  dart compile exe --target-os linux --target-arch "$arch" \
    -o "linux/$arch/info" bin/info.dart
  podman run --rm --platform "$platforma" -v "$PWD/linux/$arch":/w:Z -w /w \
    docker.io/library/debian:bookworm ./info
done
```

```console
$ ./tool/linux.sh
Generated: /sciezka/czysty/linux/arm64/info
Abi: linux_arm64, system: linux
procesory: 3
jądro: Linux 7.2.5-200.fc44.aarch64
Generated: /sciezka/czysty/linux/x64/info
Abi: linux_x64, system: linux
procesory: 3
jądro: Linux 7.2.5-200.fc44.aarch64
```

Błąd w oryginale: `--platform linux/x64`. Dart nazywa architekturę `x64`, a Podman (za konwencją OCI) `amd64`. Pętla z jawną mapą nazw trzyma tę różnicę w jednym miejscu. Z celem `zig cc` jest tak samo: tam to `x86_64` (tabela w sekcji 3). Dodatkowo `mkdir -p` zapewnia katalog wyjściowy, którego oryginał nie tworzył.

</details>

### Ćwiczenie 4: Gotowa biblioteka dla x86_64 (Zadanie)

W sekcji 5 `dart build cli --target-os linux --target-arch x64` w aplikacji `app` kończy się błędem „No compiler configured”. Nie dodając skryptów do `PATH`, spraw, żeby zadziałało i żeby program uruchomił się w kontenerze `linux/amd64`.

<details><summary>Rozwiązanie referencyjne</summary>

Hak szuka pliku `gotowe/linux_x64/libobraz.so`, więc wystarczy go dostarczyć. Bez kontenera amd64 z `gcc` najprościej zbudować go przez `zig cc`, ręcznie, poza hakiem:

```console
$ mkdir -p gotowe/linux_x64
$ nix-shell -p zig --run 'zig cc -target x86_64-linux-gnu.2.34 -shared -fPIC -O2 -o gotowe/linux_x64/libobraz.so ../obraz/src/obraz.c'
$ dart build cli --target-os linux --target-arch x64
...
Generated: /sciezka/app/build/cli/linux_x64/bundle/bin/app
$ podman run --rm --platform linux/amd64 -v "$PWD/build/cli/linux_x64/bundle":/app:Z docker.io/library/debian:bookworm /app/bin/app
żywe obrazy: 3
żywe obrazy: 0
$ find gotowe -type f
gotowe/linux_arm64/libobraz.so
gotowe/linux_x64/libobraz.so
```

Tym razem bez linii `[obraz]`, bo biblioteka powstała bez `-DOBR_SLEDZ`. Katalog `gotowe/` z podkatalogami według celu to dobry kształt na artefakty z CI: każde zadanie CI buduje bibliotekę dla swojego celu, a aplikacja na Macu składa z nich paczki dla wszystkich systemów.

</details>

---

**Następny moduł:** [2.1 Dart jako osobny proces backendu](../02-osobny-proces/01-backend-jako-proces.md)
**Poprzedni moduł:** [1.6 Native assets i haki budowania](06-haki-budowania.md)
