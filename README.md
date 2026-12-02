# MIX DJ STUDIO

Native Android DJ / audio-production app (Kotlin + Compose + Oboe + C++ DSP).

## Honest status (Phase 1)

| Area | State |
|---|---|
| C++ DSP core: biquad filters, 10-band EQ, Freeverb-style reverb with pre-delay, varispeed (slowed/nightcore), BPM detection, offline Slowed+Reverb render | **Implemented and tested on a Linux host** (`cd engine && make test`, 19/19 checks) |
| Android project (Gradle, NDK/CMake, JNI), Oboe playback, FFmpeg decode/encode, Rubber Band | **Not started.** No Android SDK/NDK/network in the build environment |
| Compose UI, Room, SAF import/export, multitrack editor, DJ mixer | **Not started** |
| Debug / Release APK | **Not built.** Cannot be produced until the project is compiled with Android Studio or a CI image that has the SDK + NDK |
| Testing on real hardware | **Not done** |

Nothing above marked "not started" should be considered working.

## Run the DSP tests
```
cd engine && make test
```
Requires only g++ (C++17).

## Known limits of Phase 1 DSP
- Key estimation is not implemented yet (needs FFT + chroma).
- BPM uses a tempo prior centred on 120 BPM (range 60-200), so very slow tracks may read at double tempo.
- EQ/reverb parameter changes are not yet smoothed (needs per-sample ramps to avoid zipper noise in real time).
- Varispeed changes pitch and tempo together. Independent control needs Rubber Band (Phase 3).
