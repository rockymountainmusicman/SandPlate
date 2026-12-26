# Sand Plate

A tremolo and phase effect that happens in space. A VST3, Audio Unit (Mac) and standalone app by Umberfield.

A normal tremolo turns the whole sound up and down together. Sand Plate cuts it into 24 slices, and each slice shakes a brass
plate in its own pattern. Two horns travel over the plate, one for each ear. A horn hears a slice loudly where the plate is
moving, not at all over a still line, and with its phase flipped on the other side. Lows and highs come and go at different
moments in each ear. The sand settles along the still lines of the loudest pattern.

## The view
Drag a horn to move the middle of its path. Drag anywhere else to look around, use the mouse wheel to zoom, and double-click a
horn (or the floor) to put it back. **Flat view** draws the plate from above without 3D graphics. It switches on by itself if
the computer has no working OpenGL 3.2.

## Controls
* **Left horn / Right horn**: **Speed** (still to 8 trips a second), or **Tempo sync** with a **Length** from 8 bars to 1/8.
  Synced horns follow the song position, so a passage sounds the same every time you play it.
* **Travel**: how far the horns move. **Depth**: how much they hear of the pattern. **Ring**: how long the metal rings.
* **Horn height**: raise the horns, and fine patterns fade while the room comes in.
* **Hidden wheel**: SpaceWheel's slow drift under the effect. Most of it is carried by level, tone and pitch, so it survives in mono.
  At **Off** it is out of the path. With tempo sync on, the horns stay locked and only the air and space drift.
* **Input**: *Stereo* (each horn hears its own side) or *Mono* (both hear the two sides added together).
* **Mix**, **Output**. Loudness is corrected from the settings, not by following the sound, so it doesn't pump. Adds no latency to report.

## Presets
Eleven factory presets, and your own in `Documents / Umberfield Presets / Sand Plate`.

## Build
```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel 4
ctest --test-dir build -C Release --output-on-failure
```
GitHub Actions builds the Windows, Mac and Linux installers on every push. JUCE 8.0.12 carries the ASIO headers, so the Windows
app has ASIO without a separate SDK. JUCE is AGPLv3 or commercial; see juce.com. The ASIO headers have Steinberg's own terms.
Fonts: Old Standard TT and Barlow, SIL Open Font License (texts in `assets`).

Every Umberfield Audio installer brings the shared Umberfield Uninstaller. This one's product list is version 1.0.1, which adds Sand Plate.

## Bookends

The strip along the bottom puts the two amplifiers of Umberto's hand-built pedal around the whole plugin: a MOSFET booster with a
fixed 5k resistor in front and a Fetzer Valve JFET stage behind, with a volume knob ahead of the JFET. It is off by default and then a plain wire, so songs
saved before it sound the same. **Volume** at 0 dB is as loud as without Bookends; higher is louder and warmer. Switched on, the
two stages add about one sample of delay (0.02 ms), which is not reported to the host. Factory presets leave the strip as it is.
