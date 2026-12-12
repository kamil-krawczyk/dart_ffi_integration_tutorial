---
id: "3.1"
title: "Wariant Flutter: backend w procesie aplikacji"
difficulty: "advanced"
section: "03-flutter-i-diagnostyka"
prerequisites:
  - "Wątki, isolate'y i FFI"
  - "Native assets i haki budowania"
  - "Isolate'y — prawdziwa równoległość"
---

# 3.1 Wariant Flutter: backend w procesie aplikacji

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.4 Wątki, isolate'y i FFI](../01-ffi/04-watki-i-isolatey.md), [1.6 Native assets i haki budowania](../01-ffi/06-haki-budowania.md), [8.4 Isolate'y (samouczek języka)](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)
- **Cele nauki:**
  1. Ułożyć monorepo: czysto Dartowy pakiet `silnik` (logika + FFI + hak budowania) i cienką aplikację Flutter zależną od niego przez `path`.
  2. Uruchomić backend w długożyjącym isolate'cie i przekazywać piksele do UI bez zbędnych kopii (`TransferableTypedData`).
  3. Zamienić surowe RGBA na `ui.Image` (`ImmutableBuffer` + `ImageDescriptor.raw`) i narysować je (`RawImage`).
  4. Zweryfikować całość bez klikania: `dart test`, `flutter test`, `flutter analyze`, `flutter build macos` i samosprawdzający się start aplikacji.

---

We Flutterze Dart backendu i Dart interfejsu żyją **w jednym procesie**. Nie potrzeba protokołu ani serializacji, ale trzeba pilnować, żeby obliczenia nie blokowały isolate'u UI, który ma ok. 16 ms na klatkę. Kod C dociera do aplikacji przez ten sam hak budowania co w wariancie CLI (moduł [1.6](../01-ffi/06-haki-budowania.md)). Flutter 3.50.2 ma native assets włączone domyślnie.

---

## 1. Monorepo: pakiet `silnik` + aplikacja

```
monorepo/
  silnik/                    # czysty Dart: logika, FFI, hak — bez Fluttera
    pubspec.yaml
    hook/build.dart
    src/silnik.h, silnik.c
    lib/silnik.dart          # publiczne API
    lib/src/natywne.dart     # @Native
    lib/src/render.dart      # render przez FFI, logika w Darcie
    lib/src/worker.dart      # długożyjący isolate
    bin/silnik.dart          # CLI do ręcznych prób
    test/silnik_test.dart
  aplikacja/                 # flutter create --platforms=macos aplikacja
    pubspec.yaml             # silnik: path: ../silnik
    lib/main.dart, obraz.dart
    test/silnik_test.dart
```

Pakiet `silnik` **nie importuje Fluttera**. To najważniejsza decyzja architektoniczna tego modułu. Dzięki niej:

- logikę testujesz szybkim `dart test`, bez silnika Fluttera;
- ten sam pakiet może zostać backendem-procesem z modułu [2.1](../02-osobny-proces/01-backend-jako-proces.md), gdy okaże się, że frontend będzie natywny. Wystarczy dopisać `bin/` z pętlą protokołu;
- granica między „obliczam” a „wyświetlam” jest wymuszona przez kompilator, a nie przez dyscyplinę.

Zależności `silnik` (te same, co w 1.6):

```yaml
# plik: silnik/pubspec.yaml (fragment)
dependencies:
  code_assets: ^2.2.0
  ffi: ^2.2.0
  hooks: ^2.2.0
  native_toolchain_c: ^0.19.6
```

Kod C: fraktal Mandelbrota jako zastępstwo „ciężkiego” renderowania. Bufor należy do wywołującego.

```c
// plik: silnik/src/silnik.h
#pragma once
#include <stdint.h>

// Rysuje fragment zbioru Mandelbrota do bufora RGBA8 (szer * wys * 4 bajty).
// Bufor należy do wywołującego; funkcja go nie zapamiętuje.
void sk_mandelbrot(uint8_t *rgba, int32_t szer, int32_t wys,
                   double cx, double cy, double skala, int32_t max_iter);
```

```c
// plik: silnik/src/silnik.c
#include "silnik.h"

void sk_mandelbrot(uint8_t *rgba, int32_t szer, int32_t wys,
                   double cx, double cy, double skala, int32_t max_iter) {
  for (int32_t py = 0; py < wys; py++) {
    for (int32_t px = 0; px < szer; px++) {
      double x0 = cx + (px - szer / 2.0) * skala;
      double y0 = cy + (py - wys / 2.0) * skala;
      double x = 0, y = 0;
      int32_t i = 0;
      while (x * x + y * y <= 4.0 && i < max_iter) {
        double xt = x * x - y * y + x0;
        y = 2 * x * y + y0;
        x = xt;
        i++;
      }
      uint8_t *p = rgba + ((int64_t)py * szer + px) * 4;
      uint8_t v = (uint8_t)(i == max_iter ? 0 : 255 * i / max_iter);
      p[0] = v;               // R
      p[1] = (uint8_t)(v / 2); // G
      p[2] = (uint8_t)(255 - v); // B
      p[3] = 255;             // A
    }
  }
}
```

```dart
// plik: silnik/hook/build.dart
import 'package:code_assets/code_assets.dart';
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    if (!input.config.buildCodeAssets) return;
    await CBuilder.library(
      name: 'silnik',
      // Identyfikator zasobu: package:silnik/src/natywne.dart
      assetName: 'src/natywne.dart',
      sources: ['src/silnik.c'],
      includes: ['src'],
    ).run(input: input, output: output);
  });
}
```

```dart
// plik: silnik/lib/src/natywne.dart
import 'dart:ffi';

// assetId domyślnie = URI tej biblioteki: package:silnik/src/natywne.dart,
// czyli dokładnie to, co hak zgłosił jako assetName.
// Celowo BEZ isLeaf: renderowanie trwa milisekundy (sekcja 3).
@Native<
  Void Function(Pointer<Uint8>, Int32, Int32, Double, Double, Double, Int32)
>(symbol: 'sk_mandelbrot')
external void skMandelbrot(
  Pointer<Uint8> rgba,
  int szer,
  int wys,
  double cx,
  double cy,
  double skala,
  int maxIter,
);
```

Identyfikator zasobu jest tu domyślny (URI pliku z `@Native`), tak jak w ćwiczeniu 3 modułu 1.6. `sk_mandelbrot` celowo **nie** jest `isLeaf`: trwa milisekundy, a długie wywołanie leaf wstrzymałoby GC całej grupy isolate'ów, łącznie z isolate'em UI (moduł [1.4](../01-ffi/04-watki-i-isolatey.md), sekcja 6).

---

## 2. Render i worker

Render przez FFI z jedną kopią: z bufora natywnego do `TransferableTypedData`, które potem przejdzie przez port bez kopiowania.

```dart
// plik: silnik/lib/src/render.dart
import 'dart:ffi';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';

import 'natywne.dart';

/// Parametry jednej klatki: same liczby, więc tanio się kopiują
/// między isolate'ami.
final class Zadanie {
  const Zadanie({
    required this.szer,
    required this.wys,
    this.cx = -0.5,
    this.cy = 0.0,
    this.skala = 0.004,
    this.maxIter = 200,
  });

  final int szer, wys, maxIter;
  final double cx, cy, skala;
}

/// Renderuje w BIEŻĄCYM isolate'cie i od razu pakuje wynik do wysłania.
/// Bufor natywny żyje tylko w tej funkcji; jedyna kopia to fromList.
TransferableTypedData renderujDoWysylki(Zadanie z) {
  final n = z.szer * z.wys * 4;
  final bufor = malloc<Uint8>(n);
  try {
    skMandelbrot(bufor, z.szer, z.wys, z.cx, z.cy, z.skala, z.maxIter);
    return TransferableTypedData.fromList([bufor.asTypedList(n)]);
  } finally {
    malloc.free(bufor);
  }
}

/// Wygodna wersja synchroniczna (testy, narzędzia CLI).
Uint8List renderuj(Zadanie z) =>
    renderujDoWysylki(z).materialize().asUint8List();

/// Czysto Dartowa logika „backendu”: średnia jasność (0..255) obrazu RGBA.
double sredniaJasnosc(Uint8List rgba) {
  var suma = 0;
  for (var i = 0; i < rgba.length; i += 4) {
    suma += (rgba[i] * 299 + rgba[i + 1] * 587 + rgba[i + 2] * 114) ~/ 1000;
  }
  return suma / (rgba.length ~/ 4);
}
```

Długożyjący worker: jeden isolate dla wielu zadań, odpowiedzi dopasowywane po `id`. Wzorzec portów jest opisany w [8.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md). Tu dochodzą rekordy jako wiadomości i obsługa śmierci workera:

```dart
// plik: silnik/lib/src/worker.dart
import 'dart:async';
import 'dart:isolate';
import 'dart:typed_data';

import 'render.dart';

/// Wynik renderowania odebrany w isolate'cie UI.
final class Klatka {
  Klatka(this.szer, this.wys, this.rgba, this.czasRenderu);
  final int szer, wys;
  final Uint8List rgba;
  final Duration czasRenderu;
}

/// Długożyjący worker: jeden isolate, wiele zadań, odpowiedzi po `id`.
final class SilnikWorker {
  SilnikWorker._(this._odpowiedzi, this._isolate) {
    _odpowiedzi.listen(_odbierz);
  }

  final ReceivePort _odpowiedzi;
  final Isolate _isolate;
  final _gotowy = Completer<SendPort>();
  final _oczekujace = <int, Completer<Klatka>>{};
  late final SendPort _doWorkera;
  var _nastepneId = 0;

  static Future<SilnikWorker> uruchom() async {
    final odpowiedzi = ReceivePort('silnik.odpowiedzi');
    final isolate = await Isolate.spawn(
      _petlaWorkera,
      odpowiedzi.sendPort,
      debugName: 'silnik',
      // Nieobsłużony błąd lub śmierć workera trafia na ten sam port.
      onError: odpowiedzi.sendPort,
      onExit: odpowiedzi.sendPort,
    );
    final w = SilnikWorker._(odpowiedzi, isolate);
    w._doWorkera = await w._gotowy.future;
    return w;
  }

  Future<Klatka> renderuj(Zadanie z) {
    final id = _nastepneId++;
    final c = Completer<Klatka>();
    _oczekujace[id] = c;
    _doWorkera.send((id, z));
    return c.future;
  }

  void _odbierz(Object? wiadomosc) {
    switch (wiadomosc) {
      case SendPort port:
        _gotowy.complete(port);
      case (int id, int szer, int wys, TransferableTypedData dane, int us):
        final rgba = dane.materialize().asUint8List();
        _oczekujace
            .remove(id)
            ?.complete(Klatka(szer, wys, rgba, Duration(microseconds: us)));
      case (int id, String blad):
        _oczekujace.remove(id)?.completeError(StateError(blad));
      case [String blad, String _]: // onError: [błąd, stos]
        _porzucWszystkie('worker padł: $blad');
      case null: // onExit
        _porzucWszystkie('worker zakończył działanie');
        _odpowiedzi.close();
    }
  }

  void _porzucWszystkie(String powod) {
    for (final c in _oczekujace.values) {
      c.completeError(StateError(powod));
    }
    _oczekujace.clear();
  }

  /// Łagodne zamknięcie: worker kończy pętlę, onExit zamknie port.
  void zamknij() => _doWorkera.send(null);

  /// Awaryjnie: zabija isolate bez czekania.
  void zabij() => _isolate.kill(priority: Isolate.immediate);
}

Future<void> _petlaWorkera(SendPort doMain) async {
  final wejscie = ReceivePort('silnik.wejscie');
  doMain.send(wejscie.sendPort);
  await for (final wiadomosc in wejscie) {
    switch (wiadomosc) {
      case (int id, Zadanie z):
        try {
          final sw = Stopwatch()..start();
          final dane = renderujDoWysylki(z);
          // TransferableTypedData przechodzi przez port bez kopiowania;
          // materialize() po stronie odbiorcy też nie kopiuje.
          doMain.send((id, z.szer, z.wys, dane, sw.elapsedMicroseconds));
        } catch (e) {
          doMain.send((id, '$e'));
        }
      case null:
        wejscie.close();
    }
  }
}
```

```dart
// plik: silnik/lib/silnik.dart
/// Backend obliczeniowy: czysty Dart + FFI, bez zależności od Fluttera.
library;

export 'src/render.dart'
    show Zadanie, renderuj, renderujDoWysylki, sredniaJasnosc;
export 'src/worker.dart' show Klatka, SilnikWorker;
```

Dlaczego długożyjący worker, a nie `Isolate.run` na każdą klatkę? Nie chodzi o czas uruchomienia. W AOT `Isolate.run` dla małych klatek kosztuje ułamek milisekundy (ćwiczenie 3). Chodzi o **stan**. Prawdziwy backend wczytuje scenę, buduje struktury przyspieszające, trzyma uchwyty natywne (`Pointer`, `NativeFinalizer`), których nie da się wysłać między isolate'ami (1.4). Wszystko to musi żyć między klatkami w jednym miejscu.

> **Pułapka:** `TransferableTypedData.materialize()` można wywołać **tylko raz**. Drugie wywołanie rzuca `ArgumentError`. Odbiorca jest właścicielem danych. Jeśli dane mają trafić w dwa miejsca, skopiuj je po `materialize()`.

Uruchomienie z wiersza poleceń i testy, jeszcze bez Fluttera:

```dart
// plik: silnik/bin/silnik.dart
import 'package:silnik/silnik.dart';

Future<void> main() async {
  final worker = await SilnikWorker.uruchom();
  final k = await worker.renderuj(const Zadanie(szer: 320, wys: 240));
  print('klatka ${k.szer}x${k.wys}, ${k.rgba.length} B');
  print('piksel (0,0): ${k.rgba.sublist(0, 4)}');
  print('średnia jasność: ${sredniaJasnosc(k.rgba).toStringAsFixed(2)}');
  worker.zamknij();
}
```

```console
$ cd silnik
$ dart run bin/silnik.dart
klatka 320x240, 307200 B
piksel (0,0): [6, 3, 249, 255]
średnia jasność: 31.11
```

```dart
// plik: silnik/test/silnik_test.dart
import 'package:silnik/silnik.dart';
import 'package:test/test.dart';

void main() {
  test('render przez FFI daje RGBA o właściwym rozmiarze', () {
    final rgba = renderuj(const Zadanie(szer: 64, wys: 48));
    expect(rgba.length, 64 * 48 * 4);
    expect(rgba[3], 255);
  });

  test('worker odpowiada na kilka zadań po id', () async {
    final w = await SilnikWorker.uruchom();
    final klatki = await Future.wait([
      w.renderuj(const Zadanie(szer: 32, wys: 32)),
      w.renderuj(const Zadanie(szer: 16, wys: 8)),
    ]);
    expect([for (final k in klatki) '${k.szer}x${k.wys}'], ['32x32', '16x8']);
    w.zamknij();
  });
}
```

```console
$ dart test
Running build hooks...
+2: All tests passed!
```

---

## 3. Aplikacja Flutter

```console
$ flutter create --platforms=macos aplikacja
$ cd aplikacja && flutter pub add "silnik@{path: ../silnik}"
```

```yaml
# plik: aplikacja/pubspec.yaml (fragment)
dependencies:
  flutter:
    sdk: flutter
  silnik:
    path: ../silnik
```

### Piksele → `ui.Image`

`dart:ui` nie ma konstruktora „obraz z bajtów”. Droga przez `ImmutableBuffer` i `ImageDescriptor.raw` to oficjalny sposób na surowe RGBA bez kodowania do PNG:

```dart
// plik: aplikacja/lib/obraz.dart
import 'dart:typed_data';
import 'dart:ui' as ui;

/// Surowe piksele RGBA8 → ui.Image (tekstura GPU), bez kodeka PNG.
Future<ui.Image> pikseleDoObrazu(Uint8List rgba, int szer, int wys) async {
  // fromUint8List kopiuje bajty do pamięci silnika (poza stertą Darta).
  final bufor = await ui.ImmutableBuffer.fromUint8List(rgba);
  final opis = ui.ImageDescriptor.raw(
    bufor,
    width: szer,
    height: wys,
    pixelFormat: ui.PixelFormat.rgba8888,
  );
  final kodek = await opis.instantiateCodec();
  final klatka = await kodek.getNextFrame();
  kodek.dispose();
  opis.dispose();
  bufor.dispose();
  return klatka.image;
}
```

`ImmutableBuffer.fromUint8List` kopiuje dane do pamięci silnika (poza stertą Darta). Na Apple Silicon (wspólna pamięć CPU/GPU) to jedyna istotna kopia w tej ścieżce. `ui.decodeImageFromPixels` robi to samo w stylu callbacków. W `dart:ui` Fluttera 3.50.2 jest też `decodeImageFromPixelsSync`, który od razu zwraca `Image` „do narysowania, gdy będzie gotowy”. Tutorial sprawdził tylko jego obecność w źródłach `sky_engine`, nie używa go w przykładach.

### Widżet i tryb samosprawdzenia

Aplikacja uruchamia workera, renderuje klatkę i rysuje ją przez `RawImage`. Żeby zweryfikować całość bez klikania, aplikacja ze zmienną środowiskową `SILNIK_AUTOTEST=1` po narysowaniu pierwszej klatki (`addPostFrameCallback`) wypisuje podsumowanie i kończy się:

```dart
// plik: aplikacja/lib/main.dart
import 'dart:io';
import 'dart:ui' as ui;

import 'package:flutter/widgets.dart';
import 'package:silnik/silnik.dart';

import 'obraz.dart';

void main() => runApp(const Aplikacja());

class Aplikacja extends StatefulWidget {
  const Aplikacja({super.key});

  @override
  State<Aplikacja> createState() => _AplikacjaState();
}

class _AplikacjaState extends State<Aplikacja> {
  SilnikWorker? _worker;
  ui.Image? _obraz;
  String _status = 'uruchamiam silnik…';

  @override
  void initState() {
    super.initState();
    _start();
  }

  Future<void> _start() async {
    final worker = await SilnikWorker.uruchom();
    _worker = worker;
    final k = await worker.renderuj(const Zadanie(szer: 640, wys: 480));
    final obraz = await pikseleDoObrazu(k.rgba, k.szer, k.wys);
    if (!mounted) return;
    setState(() {
      _obraz?.dispose();
      _obraz = obraz;
      _status = 'render: ${k.czasRenderu.inMilliseconds} ms';
    });
    // Tryb samosprawdzenia: po narysowaniu klatki wypisz wynik i zakończ.
    if (Platform.environment['SILNIK_AUTOTEST'] == '1') {
      WidgetsBinding.instance.addPostFrameCallback((_) {
        stdout.writeln('AUTOTEST obraz ${obraz.width}x${obraz.height}, '
            'jasność ${sredniaJasnosc(k.rgba).toStringAsFixed(2)}');
        exit(0);
      });
    }
  }

  @override
  void dispose() {
    _worker?.zamknij();
    _obraz?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: ColoredBox(
        color: const Color(0xFF202020),
        child: Column(
          children: [
            Expanded(child: RawImage(image: _obraz, fit: BoxFit.contain)),
            Padding(
              padding: const EdgeInsets.all(8),
              child: Text(_status),
            ),
          ],
        ),
      ),
    );
  }
}
```

> **Pułapka:** każdy `ui.Image` trzyma teksturę GPU. Przy podmianie obrazu (`setState`) zwolnij poprzedni (`_obraz?.dispose()`), a w `dispose()` widżetu bieżący. Bez tego animacja 60 klatek/s gubi kilkadziesiąt MB pamięci GPU na sekundę.

### Test, analiza, budowanie, uruchomienie

```dart
// plik: aplikacja/test/silnik_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:silnik/silnik.dart';

void main() {
  test('FFI działa w flutter test (native assets)', () {
    final rgba = renderuj(const Zadanie(szer: 64, wys: 48));
    expect(rgba.length, 64 * 48 * 4);
    expect(rgba[3], 255); // kanał alfa
  });
}
```

```console
$ flutter analyze
Analyzing aplikacja...
No issues found! (ran in 1.0s)
$ flutter test
00:00 +0: loading /sciezka/aplikacja/test/silnik_test.dart
00:00 +0: FFI działa w flutter test (native assets)
00:00 +1: All tests passed!
```

`flutter test` uruchamia hak pakietu `silnik`, więc FFI działa w testach jednostkowych aplikacji bez żadnej konfiguracji.

```console
$ flutter build macos --debug
Building macOS application...
✓ Built build/macos/Build/Products/Debug/aplikacja.app
$ ls build/macos/Build/Products/Debug/aplikacja.app/Contents/Frameworks
App.framework
FlutterMacOS.framework
silnik.framework
$ otool -D build/macos/Build/Products/Debug/aplikacja.app/Contents/Frameworks/silnik.framework/silnik
build/macos/Build/Products/Debug/aplikacja.app/Contents/Frameworks/silnik.framework/silnik (architecture arm64):
@rpath/silnik.framework/silnik
$ SILNIK_AUTOTEST=1 build/macos/Build/Products/Debug/aplikacja.app/Contents/MacOS/aplikacja
[IMPORTANT:flutter/shell/platform/embedder/embedder_surface_metal_impeller.mm(53)] Using the Impeller rendering backend (MetalSDF).
flutter: The Dart VM service is listening on http://127.0.0.1:60485/hEQAaHiEW_g=/
AUTOTEST obraz 640x480, jasność 31.82
```

We Flutterze na macOS biblioteka z haka **nie** ląduje jako luźna `.dylib` (jak `bundle/lib` w `dart build cli`), tylko jako **framework** `Contents/Frameworks/silnik.framework` (nazwa od `name:` w `CBuilder`), czyli tam, gdzie Xcode podpisuje kod. To samo daje `flutter build macos --release` (aplikacja 35,7 MB, autotest przechodzi tak samo). W trybie debug aplikacja ogłasza adres VM Service. Z niego skorzystamy w module [3.2](02-debugowanie-i-profilowanie.md).

Budowanie i uruchomienie zweryfikowano na macOS arm64 (Xcode 27.2). Aplikacji Flutter dla Linuksa nie da się zbudować na Macu: `flutter build linux` kończy się komunikatem `"build linux" only supported on Linux hosts.`. Buduje się ją na Linuksie (zwykle w CI), a mechanizm haków jest ten sam. Sam pakiet `silnik` z hakiem i testami można jednak sprawdzić na Linuksie w kontenerze z Dartem (moduł [1.7](../01-ffi/07-kompilacja-na-linuksa.md), sekcja 6). Androida i iOS tutorial nie weryfikował.

> **W aplikacji graficznej:** jeśli renderer jest natywny (Metal/Vulkan/OpenGL w C++), a Flutter ma być tylko interfejsem wokół niego, kopiowanie pikseli przez `ui.Image` jest złą drogą. Zamiast tego native renderer rysuje do tekstury, którą Flutter wyświetla widżetem `Texture` (*external texture*, rejestrowana po stronie platformy przez `FlutterTextureRegistry`). Istnieje też eksperymentalne Flutter GPU (`package:flutter_gpu`), które daje dostęp do GPU z Darta. Obie drogi są poza zakresem tego tutorialu i nie były weryfikowane.

---

## 4. Ta sama logika w wariancie procesowym

Gdy frontend okaże się natywny, z `silnik` przenosisz bez zmian `lib/src/render.dart`, `lib/src/natywne.dart` i hak. Dopisujesz:

1. `bin/backend.dart` z pętlą protokołu z [2.1](../02-osobny-proces/01-backend-jako-proces.md): żądanie `render` z parametrami `Zadanie`, odpowiedź z pikselami albo, lepiej, z indeksem bufora w pamięci współdzielonej ([2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md)). `skMandelbrot` może wtedy pisać **wprost** do segmentu, bo segment to zwykły `Pointer<Uint8>`;
2. budowanie przez `dart build cli` (hak!) i dołączenie `bundle/` do aplikacji hosta.

`SilnikWorker` przestaje być potrzebny: w osobnym procesie nie ma isolate'u UI do ochrony, a równoległość daje sam proces. Tak właśnie zbudowany jest projekt końcowy [4.1](../04-projekt/01-projekt-koncowy.md).

## Ściągawka

| Element | We Flutterze (3.50.2, Dart 3.14.2) | Na co uważać |
|---------|-----------------------------------|--------------|
| logika | osobny pakiet Darta bez importu `flutter` | wtedy działa też w CLI/procesie z 2.1 i w `dart test` |
| kod C | `hook/build.dart` w pakiecie `silnik` | `flutter build macos` pakuje go jako `silnik.framework` |
| flagi | brak (`enable-native-assets` domyślnie włączone) | `flutter config --no-enable-native-assets` by to wyłączyło |
| praca w tle | długożyjący isolate z portami | `Isolate.run` na klatkę też działa, ale nie trzyma stanu |
| piksele z isolate'u | `TransferableTypedData` | `materialize()` można wywołać tylko raz |
| piksele → obraz | `ImmutableBuffer.fromUint8List` + `ImageDescriptor.raw` | `dispose()` bufora, deskryptora i kodeka |
| rysowanie | `RawImage` albo `Canvas.drawImage` w `CustomPainter` | `ui.Image` trzeba zwolnić (`dispose`) przy podmianie |
| testy | `dart test` w `silnik`, `flutter test` w aplikacji | oba uruchamiają haki |
| natywny renderer | `Texture` (zewnętrzna tekstura), Flutter GPU | poza zakresem — tylko wzmianka |

---

## Podsumowanie

1. Logika backendu to czysty pakiet Darta bez importu Fluttera, z FFI i hakiem. Aplikacja Flutter jest cienką warstwą zależną od niego przez `path`.
2. Flutter 3.50.2 uruchamia haki domyślnie w `flutter test`, `flutter build` i `flutter run`. Na macOS biblioteka trafia do `Contents/Frameworks/<nazwa>.framework`.
3. Obliczenia w długożyjącym isolate'cie. Wynik przez `TransferableTypedData` (jedna kopia z pamięci natywnej, potem bez kopiowania), a `materialize()` tylko raz.
4. Surowe RGBA → `ImmutableBuffer.fromUint8List` → `ImageDescriptor.raw` → kodek → `ui.Image`. Zwalniaj bufor, deskryptor, kodek i poprzednie obrazy.
5. Długie wywołania C w workerze nie powinny być `isLeaf`, bo wstrzymałyby GC całej grupy, łącznie z UI.
6. Tryb samosprawdzenia (zmienna środowiskowa + `addPostFrameCallback` + `exit`) pozwala zweryfikować pełny łańcuch FFI → isolate → `ui.Image` → klatka bez klikania.

---

## Ćwiczenia

### Ćwiczenie 1: Zamknięcie a zabicie (Przewidź wynik)

```dart
// plik: silnik/bin/cw1.dart
import 'package:silnik/silnik.dart';

Future<void> main() async {
  final w = await SilnikWorker.uruchom();
  final a = w.renderuj(const Zadanie(szer: 64, wys: 64));
  final b = w.renderuj(const Zadanie(szer: 32, wys: 32));
  w.zamknij();
  print('a: ${(await a).szer}, b: ${(await b).szer}');

  final w2 = await SilnikWorker.uruchom();
  final c = w2.renderuj(const Zadanie(szer: 2000, wys: 2000, maxIter: 2000));
  w2.zabij();
  try {
    await c;
  } on StateError catch (e) {
    print('c: ${e.message}');
  }
}
```

Co wypisze program (z workerem z sekcji 2)?

<details><summary>Odpowiedź</summary>

```
a: 64, b: 32
c: worker zakończył działanie
```

- `zamknij()` wysyła `null` **za** dwoma zadaniami. Port przetwarza wiadomości po kolei, więc worker kończy oba rendery, odsyła wyniki i dopiero potem zamyka port. Łagodne zamknięcie nie gubi zadań wysłanych wcześniej.
- `zabij()` z `Isolate.immediate` przerywa isolate natychmiast. Duży render (2000×2000, 2000 iteracji) nie zdąży się skończyć. Wiadomość `onExit` (`null`) trafia na port odpowiedzi, a `_porzucWszystkie` kończy błędem oczekujące `c`. Bez `onExit` przyszłość `c` nigdy by się nie zakończyła.
- Uwaga na kod natywny: `Isolate.immediate` nie przerywa trwającego wywołania C, bo VM może zatrzymać isolate dopiero po powrocie do Darta. W pomiarze kontrolnym (JIT, render tej klatki trwa ok. 680 ms) błąd `c` przyszedł dopiero 312 ms po `zabij()`, a nie natychmiast.

</details>

### Ćwiczenie 2: Program, który kończy się w milczeniu (Znajdź błąd)

```dart
// plik: silnik/bin/cw2.dart
import 'package:silnik/silnik.dart';

Future<void> main() async {
  final w = await SilnikWorker.uruchom();
  w.zabij();
  await Future<void>.delayed(const Duration(milliseconds: 100)); // onExit dociera
  try {
    final k = await w.renderuj(const Zadanie(szer: 8, wys: 8));
    print('klatka ${k.szer}x${k.wys}');
  } on StateError catch (e) {
    print('błąd: ${e.message}');
  }
  print('koniec main');
}
```

```console
$ dart run bin/cw2.dart; echo "kod: $?"
kod: 0
```

Program nie wypisał **nic**, nawet `koniec main`, i zakończył się kodem 0. Gdzie jest błąd w `SilnikWorker` z sekcji 2 i jak go naprawić?

<details><summary>Odpowiedź</summary>

Po śmierci workera `onExit` zamyka `_odpowiedzi`. Kolejne `renderuj` wysyła zadanie na `SendPort` martwego isolate'u. Wysłanie na zamknięty port **cicho ginie** ([8.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)). Completer czeka w mapie i nigdy się nie zakończy. Ponieważ żaden otwarty port ani timer nie trzyma już isolate'u `main`, pętla zdarzeń jest pusta i program po prostu się kończy, w połowie `await`, bez wyjątku. We Flutterze objaw jest inny: UI czeka wiecznie na klatkę, a spinner kręci się bez końca.

Poprawka: zapamiętać, że worker nie żyje, i od razu odrzucać nowe zadania.

```dart
  var _nastepneId = 0;
  String? _powodKonca; // != null → worker nie żyje, nowe zadania od razu błędem

  Future<Klatka> renderuj(Zadanie z) {
    if (_powodKonca case final powod?) return Future.error(StateError(powod));
    final id = _nastepneId++;
    // ...
  }

  // w _odbierz:
      case null: // onExit
        _powodKonca = 'worker zakończył działanie';
        _porzucWszystkie(_powodKonca!);
```

```console
$ dart run bin/cw2.dart; echo "kod: $?"
błąd: worker zakończył działanie
koniec main
kod: 0
```

Ogólna lekcja: każda przyszłość, która czeka na odpowiedź z portu, musi mieć ścieżkę zakończenia przy śmierci drugiej strony. To ten sam problem, co EOF na potoku w wariancie procesowym (2.1, sekcja 6).

</details>

### Ćwiczenie 3: `Isolate.run` na każdą klatkę (Przepisz idiomatycznie)

```dart
// plik: silnik/bin/cw3_przed.dart
import 'dart:isolate';
import 'dart:typed_data';

import 'package:silnik/silnik.dart';

// „Animacja”: 200 klatek przybliżania, każda w nowym isolate'cie.
Future<void> main() async {
  final sw = Stopwatch()..start();
  var suma = 0.0;
  for (var i = 0; i < 200; i++) {
    final z = Zadanie(
      szer: 96,
      wys: 64,
      maxIter: 20,
      skala: 0.004 * (1 - i / 400),
    );
    final Uint8List rgba = await Isolate.run(() => renderuj(z));
    suma += sredniaJasnosc(rgba);
  }
  print(
    '200 klatek: ${sw.elapsedMilliseconds} ms, suma jasności ${suma.toStringAsFixed(1)}',
  );
}
```

Przepisz animację na `SilnikWorker` i zmierz obie wersje w AOT (`dart build cli`, bo pakiet ma hak).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: silnik/bin/cw3_po.dart
import 'package:silnik/silnik.dart';

Future<void> main() async {
  final sw = Stopwatch()..start();
  final worker =
      await SilnikWorker.uruchom(); // raz: isolate + załadowanie biblioteki
  var suma = 0.0;
  for (var i = 0; i < 200; i++) {
    final k = await worker.renderuj(
      Zadanie(szer: 96, wys: 64, maxIter: 20, skala: 0.004 * (1 - i / 400)),
    );
    suma += sredniaJasnosc(k.rgba);
  }
  worker.zamknij();
  print(
    '200 klatek: ${sw.elapsedMilliseconds} ms, suma jasności ${suma.toStringAsFixed(1)}',
  );
}
```

```console
$ dart build cli -t bin/cw3_przed.dart -o build/cw3a && build/cw3a/bundle/bin/cw3_przed
200 klatek: 31 ms, suma jasności 5800.0
$ dart build cli -t bin/cw3_po.dart -o build/cw3b && build/cw3b/bundle/bin/cw3_po
200 klatek: 30 ms, suma jasności 5800.0
```

Wynik może zaskoczyć: w AOT `Isolate.run` na klatkę kosztuje tyle co nic (pierwsze, „zimne” uruchomienia: 73 i 68 ms, kolejne: 28–32 ms dla obu wersji). Nowy isolate w tej samej grupie dzieli kod i bibliotekę natywną już załadowaną do procesu. Mimo to wersja z workerem jest idiomatyczna dla backendu, bo:

- stan (wczytana scena, cache, uchwyty natywne) żyje między klatkami w jednym miejscu, a `Isolate.run` musiałby go odtwarzać albo kopiować przy każdej klatce;
- jest jedno miejsce do obsługi błędów, zamykania i kolejkowania (ćwiczenie 4);
- domknięcie w `Isolate.run` łatwo przypadkiem przechwytuje duże obiekty i kopiuje je przy każdym wywołaniu ([8.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md), sekcja 3).

</details>

### Ćwiczenie 4: Tylko najnowsza klatka (Zadanie)

Przeciąganie widoku myszą generuje dziesiątki żądań na sekundę, a render trwa dłużej niż odstęp między nimi. Kolejka FIFO w workerze sprawia, że obraz „goni” mysz z coraz większym opóźnieniem. Napisz nakładkę `OstatniaKlatka` na `SilnikWorker`: najwyżej jedno zadanie w renderze i jedno czekające. Nowe żądanie zastępuje czekające, a zastąpione kończy się wynikiem `null`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// plik: silnik/bin/cw4.dart
import 'dart:async';

import 'package:silnik/silnik.dart';

/// Najwyżej jedna klatka w renderze i jedna czekająca; starsze czekające
/// są porzucane (null), bo użytkownik i tak już przesunął widok dalej.
final class OstatniaKlatka {
  OstatniaKlatka(this._worker);
  final SilnikWorker _worker;
  var _wToku = false;
  (Zadanie, Completer<Klatka?>)? _czeka;

  Future<Klatka?> zadaj(Zadanie z) {
    final c = Completer<Klatka?>();
    if (!_wToku) {
      _uruchom(z, c);
    } else {
      _czeka?.$2.complete(null); // poprzednia czekająca jest już nieaktualna
      _czeka = (z, c);
    }
    return c.future;
  }

  void _uruchom(Zadanie z, Completer<Klatka?> c) {
    _wToku = true;
    _worker.renderuj(z).then(c.complete, onError: c.completeError).whenComplete(() {
      _wToku = false;
      if (_czeka case (final z2, final c2)) {
        _czeka = null;
        _uruchom(z2, c2);
      }
    });
  }
}

Future<void> main() async {
  final worker = await SilnikWorker.uruchom();
  final ostatnia = OstatniaKlatka(worker);
  // 10 żądań „naraz” — jak zdarzenia przeciągania myszą w jednej klatce UI.
  final wyniki = await Future.wait([
    for (var i = 0; i < 10; i++)
      ostatnia.zadaj(Zadanie(szer: 200 + i, wys: 100, maxIter: 50)),
  ]);
  final wyrenderowane = [
    for (final (i, k) in wyniki.indexed)
      if (k != null) '$i:${k.szer}',
  ];
  print('wyrenderowane: $wyrenderowane');
  print('pominięte: ${wyniki.where((k) => k == null).length}');
  worker.zamknij();
}
// Oczekiwane wyjście:
// wyrenderowane: [0:200, 9:209]
// pominięte: 8
```

Pierwsze żądanie trafia od razu do workera. Żądania 1–8 kolejno zastępują się nawzajem jako „czekające”, a ostatnie (9) zostaje wyrenderowane po zakończeniu pierwszego. W widżecie ignorujesz `null`, a dla nie-`null` podmieniasz obraz. Opóźnienie względem myszy nigdy nie przekracza wtedy dwóch czasów renderu. To samo w wariancie procesowym robi host: nie wysyła nowego żądania, dopóki backend nie odda bufora (podwójne buforowanie z [2.3](../02-osobny-proces/03-pamiec-wspoldzielona.md)).

</details>

---

**Następny moduł:** [3.2 Debugowanie i profilowanie na styku](02-debugowanie-i-profilowanie.md)
**Poprzedni moduł:** [2.3 Pamięć współdzielona między procesami](../02-osobny-proces/03-pamiec-wspoldzielona.md)
