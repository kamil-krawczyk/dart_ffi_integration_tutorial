# Dart jako backend aplikacji graficznej: FFI i integracja

Samouczek dla osób, które znają Darta i chcą użyć go jako **backendu obliczeniowego** aplikacji graficznej, czyli warstwy, która liczy, przetwarza obrazy i trzyma stan, a nie rysuje. Frontend może być napisany we Flutterze albo natywnie (C, C++, Swift, silnik gry). Samouczek pomaga wybrać między tymi drogami i pokazuje obie: od `dart:ffi` i haków budowania, przez backend jako osobny proces z gniazdem i pamięcią współdzieloną, po wariant Flutter, debugowanie na styku Dart–C i projekt końcowy.

Nie powtarza podstaw języka, isolate'ów ani `dart:typed_data`. Tam, gdzie są potrzebne, odsyła do [samouczka języka Dart](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md).

## Środowisko

- Przykłady sprawdzono na **macOS (Apple Silicon, arm64)** z **Dart SDK 3.14.2** z Homebrew i **Flutter 3.50.2**. Wersje pakietów: `hooks` 2.2.0, `code_assets` 2.2.0, `native_toolchain_c` 0.19.6, `ffigen` 23.0.0, `ffi` 2.2.0, `protobuf` 6.1.0, `flat_buffers` 25.9.23.
- Narzędzia systemowe pochodzą z macOS i Xcode Command Line Tools (`clang`, `lldb`, `nm`, `otool`, `leaks`, `sample`). Pozostałe uruchamiane są doraźnie przez `nix-shell -p <pakiet>`: `protobuf`, `protobufc`, `flatbuffers`, `flatcc` (moduł 2.2) i `zig` jako kompilator C dla Linuksa (moduł 1.7). Nic nie jest instalowane na stałe.
- Platformy docelowe to **macOS i Linux** (arm64 i x86_64). Programy dla Linuksa powstają na Macu przez kompilację skrośną (`dart compile exe` i `dart build cli` z `--target-os linux`, kod C przez `zig cc`). Uruchamiane są w kontenerach Podman Linux arm64 (`podman run --platform linux/arm64 ...`, obrazy `debian:bookworm` i `dart:stable` oraz dwa obrazy pochodne z modułu [1.7](01-ffi/07-kompilacja-na-linuksa.md)). Tak sprawdzono różnice ABI i ładowania bibliotek (1.1), ASan i LeakSanitizer (1.2), `ffigen` (1.5), haki budowania (1.7), hosta i backend (2.1), pamięć współdzieloną (2.3), `gdb` i `perf` (3.2) oraz projekt końcowy (4.1). x86_64 działa w kontenerach przez emulację. Kontener działa w maszynie wirtualnej Podmana, więc czasy z Linuksa są orientacyjne.
- Moduły mocno zależne od narzędzi mają na początku ramkę **Środowisko** z listą tego, czego używają i skąd to wziąć.
- Windows jest poza zakresem samouczka.

## Jak korzystać

1. Zainstaluj Darta 3.14 lub nowszego (`dart --version`) i kompilator C (`clang` z Xcode Command Line Tools). Do modułu 3.1 potrzebny jest Flutter z obsługą desktopu, a do części linuksowych Podman i `nix-shell` (albo `zig` zainstalowany w inny sposób).
2. Zacznij od modułu 0.1: opisuje trzy warianty architektury, mierzy je i wskazuje, które moduły są obowiązkowe dla wybranej drogi (sekcja [Którą drogę wybrać](#którą-drogę-wybrać) niżej to skrót).
3. Każdy przykład ma w pierwszej linii komentarz `// plik: ...` z położeniem w pakiecie. Pliki C kompiluj poleceniem podanym w module, programy Darta uruchamiaj `dart run`, a pomiary powtarzaj na programach AOT (`dart build cli` lub `dart compile exe`), bo JIT daje inne liczby.
4. Rób ćwiczenia na końcu modułów przed zajrzeniem do rozwiązań. W tym samouczku „Znajdź błąd” często oznacza błąd, który nie rzuca wyjątku, tylko psuje pamięć albo po cichu kończy proces.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze fakty i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja (z Darta albo z C) prowadzi do błędu, często do błędu pamięci |
| **W aplikacji graficznej** | Co temat oznacza dla backendu obliczeniowego aplikacji graficznej: budżet klatki, bufory obrazu, izolacja awarii |
| `// plik: ...` | Ścieżka pliku w pakiecie przykładu |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny, z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Czasy, adresy, PID-y i kolejność zależna od wątków: wynik z jednego uruchomienia, u Ciebie liczby będą inne |
| `/sciezka/...` | Zamaskowana ścieżka lokalna w wyjściu konsoli |

## Którą drogę wybrać

Pełne porównanie z liczbami jest w module [0.1](00-start/01-w-pigulce-i-decyzja.md). Skrót:

| Droga | Kiedy | Obowiązkowe moduły | Pomiń lub przejrzyj |
|-------|-------|--------------------|---------------------|
| **A: Flutter + backend w isolate'cie** | Interfejs bogaty w kontrolki, jeden zespół piszący w Darcie, jedna paczka do dystrybucji | 0.1, 1.4, 1.6, 3.1, 3.2 (oraz 1.1–1.3, jeśli backend woła C) | 2.1–2.3 |
| **B: natywny frontend + backend Darta jako osobny proces** | Istniejący renderer lub silnik gry w C/C++/Swift, cudzy kod C, którego crash nie może zabić okna | 0.1, 1.7, 2.1, 2.2, 2.3, 3.2, 4.1 | 3.1 |
| **C: FFI do biblioteki C** (wewnątrz A albo B) | Zmierzone wąskie gardło obliczeniowe albo gotowa biblioteka C | 1.1–1.7 | — |

Backend ma działać na macOS i na Linuksie. Na tej różnicy zależy więcej, niż sugeruje kod: `char` bez znaku na Linuksie arm64, inne stałe systemowe, inne ścieżki wyszukiwania bibliotek i inna widoczność symboli po `DynamicLibrary.open`. Tabela różnic jest w module [1.1](01-ffi/01-typy-struktury-abi.md) (sekcja 10), a budowanie dla Linuksa na Macu w module [1.7](01-ffi/07-kompilacja-na-linuksa.md). W drodze B backend i host buduje się dla Linuksa z tego samego repozytorium (sekcje linuksowe w 2.1, 2.3 i 4.1). W drodze A pakiet z logiką i hakiem da się sprawdzić na Linuksie w kontenerze, ale samą aplikację Flutter dla Linuksa buduje się na Linuksie (`flutter build linux` nie działa na macOS).

Trzy fakty, które najczęściej rozstrzygają:

- **Dart nie kompiluje się do biblioteki współdzielonej**, którą host C mógłby załadować i wołać. Natywny frontend rozmawia z Dartem przez IPC (droga B) albo osadza VM, czego SDK oficjalnie nie wspiera (moduł 0.1, sekcja 2).
- **Crash w kodzie C zabija cały proces Darta**, a `try`/`catch` nic tu nie pomoże. W drodze A oznacza to zamknięcie aplikacji. W drodze B host zauważa śmierć backendu i go restartuje (moduły 2.1 i 4.1).
- **Koszt transportu:** wywołanie FFI to nanosekundy, wiadomość między isolate'ami to ułamek milisekundy, a 8 MiB przez gniazdo Unix w obie strony to 2,5–5 ms. W drodze B duże bufory przesyła się przez pamięć współdzieloną (moduł 2.3).

Jeśli jeszcze nie wiesz, którą drogę wybrać, trzymaj logikę w pakiecie bez importu Fluttera i bez transportu (moduł 0.1, sekcja 4). Ten sam pakiet obsłuży wtedy obie drogi, co pokazuje projekt końcowy.

## Spis treści

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [W pigułce: architektura i decyzja](00-start/01-w-pigulce-i-decyzja.md) | advanced | Trzy warianty (Flutter, osobny proces, FFI), czego nie ma (Dart jako biblioteka dla hosta C), kryteria wyboru na zmierzonych liczbach, logika niezależna od transportu. |

### 1. FFI
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [FFI dogłębnie: typy, struktury i ABI](01-ffi/01-typy-struktury-abi.md) | advanced | `@Native` i `DynamicLibrary`, typy natywne i ABI, wskaźniki, struktury przez wartość i wskaźnik, unie i tablice w strukturach, napisy UTF-8, `@Packed` i `sizeOf`. |
| 1.2 | [FFI: pamięć i własność](01-ffi/02-pamiec-i-wlasnosc.md) | advanced | `malloc`/`calloc`/`Arena`, `asTypedList` i `.address`, `NativeFinalizer`, kontrakty własności, ASan na programach AOT. |
| 1.3 | [Wywołania zwrotne z C do Darta](01-ffi/03-wywolania-zwrotne.md) | advanced | `Pointer.fromFunction`, `NativeCallable.isolateLocal` i `listener`, `exceptionalReturn`, `Dart_PostCObject` z dowolnego wątku C. |
| 1.4 | [Wątki, isolate'y i FFI](01-ffi/04-watki-i-isolatey.md) | advanced | Blokujące wywołania FFI, co isolate'y współdzielą w świecie C, przekazywanie buforów natywnych, pthread kontra isolate'y, *thread affinity*. |
| 1.5 | [ffigen: wiązania z nagłówków](01-ffi/05-ffigen.md) | advanced | `ffigen` 23 z konfiguracją w Darcie (`FfiGenerator`), wygenerowany kod, styl `@Native` kontra klasa z `DynamicLibrary`, prawdziwy nagłówek `stb_image.h`, granice generatora. |
| 1.6 | [Native assets i haki budowania](01-ffi/06-haki-budowania.md) | advanced | `hook/build.dart` z `CBuilder`, cache, `dart test`, `dart build cli` i przenośny bundle, `user_defines`, gotowe biblioteki, ograniczenia. |
| 1.7 | [Linux jako platforma docelowa: kompilacja skrośna z macOS](01-ffi/07-kompilacja-na-linuksa.md) | advanced | `dart compile exe --target-os linux`, `zig cc`, `dart build cli --target-os linux` z hakiem `CBuilder`, gotowa `.so` z kontenera, testy i `ffigen` w kontenerze z Dartem. |

### 2. Backend jako osobny proces
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Dart jako osobny proces backendu](02-osobny-proces/01-backend-jako-proces.md) | advanced | Host C uruchamia backend AOT, potoki i gniazda Unix, ramkowanie wiadomości, przepustowość, restart po awarii, host w Swifcie, ten sam host i backend na Linuksie. |
| 2.2 | [Formaty wymiany danych](02-osobny-proces/02-formaty-wymiany.md) | advanced | JSON, własny format binarny z widokami, Protocol Buffers i FlatBuffers po obu stronach; pomiary rozmiaru i czasu. |
| 2.3 | [Pamięć współdzielona między procesami](02-osobny-proces/03-pamiec-wspoldzielona.md) | advanced | `shm_open` (funkcja wariadyczna, `VarArgs`) i `mmap` z Darta, układ segmentu, atomowe liczniki przez pomocnik C, protokół sekwencyjny, podwójne buforowanie klatek, różnice na Linuksie (`/dev/shm`, stałe, limity). |

### 3. Flutter i diagnostyka
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Wariant Flutter: backend w procesie aplikacji](03-flutter-i-diagnostyka/01-wariant-flutter.md) | advanced | Pakiet silnika z hakiem budowania we Flutterze, worker w isolate'cie, wyświetlanie bufora przez `ImageDescriptor.raw`, budowanie na macOS. |
| 3.2 | [Debugowanie i profilowanie na styku](03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) | advanced | Crash w C, `lldb` na programach AOT (na Linuksie `gdb`), VM Service w backendzie uruchamianym przez host, profiler CPU i `perf`, Timeline w AOT, koszty FFI. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt końcowy](04-projekt/01-projekt-koncowy.md) | advanced | Silnik filtrów obrazu w C za FFI, backend Darta z gniazdem i pamięcią współdzieloną, host C z restartem i weryfikacją wyników, paczka dla Linuksa, ten sam silnik we Flutterze. |

## Powiązane samouczki

- [Samouczek języka Dart](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md): isolate'y, `dart:typed_data`, `async`/`await`. Ten samouczek zakłada ich znajomość.
