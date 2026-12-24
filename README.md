# Unary

<img src="Media/Unary.png" width="128" align="center" alt="Unary cover art with a pink ring and a musical note on white">

**Unary** by urntt. Track 01 of **Arity**.

2:41 · 102 BPM · 4/4 · 48 kHz stereo

## Files

| Files | Contents |
| --- | --- |
| [MP3](Unary.mp3) · [FLAC](Unary.flac) · [WAV](Unary.wav) | A 320 kbps MP3 and two 24-bit lossless masters. |
| [Stems/](Stems/) | Seven 24-bit PCM WAV files for use in any DAW. |
| [Audio/](Audio/) | Seven 32-bit floating-point WAV tracks and a separate [master](Audio/Master.wav) for comparison. |
| [Unary.mid](Unary.mid) · [MIDI/](MIDI/) | A multitrack score and seven individual MIDI files, each with 960 ticks per quarter note and 18 section markers. |
| [Unary.rpp](Unary.rpp) · [Effects/Unary/](Effects/Unary/) | A REAPER project with audio and MIDI takes for each part. Each JSFX instrument reads a WAV sample bank in the same folder. For example, `Unary48-Keyboard.jsfx` loads `Keyboard.wav`. |
| [Media/Unary.png](Media/Unary.png) | The cover embedded in the masters and stems. |

The seven parts, in project order, are Keyboard, Bass, Drums, Guitar, Strings, Synth and Percussion.

## Edit in REAPER

1. Install [Git LFS](https://git-lfs.com/) and run `git lfs install` before cloning. The full project takes about 1.08 GiB. If you already cloned it, run `git lfs pull` from the repository root. A GitHub ZIP may contain only a pointer to the [keyboard sample bank](Effects/Unary/Keyboard.wav). The complete file is 117,903,418 bytes.
2. Keep the folder structure intact and open [Unary.rpp](Unary.rpp). The project plays the finished audio takes by default.
3. To edit a part, select its media item, press `T` to switch to the MIDI take and double-click to open the editor. Press `T` again to return to the audio take.
4. To hear your edits in a new audio file, leave the desired takes active and render the project. The default output is `Unary-Render.wav` in the repository root.

## Credits

The part names below match the sample banks in `Effects/Unary/` and the tracks in `Audio/` and `Stems/`. These samples also appear in the full mix and masters.

| Part | Source and contributors | Original sample terms |
| --- | --- | --- |
| Keyboard | [Salamander Grand Piano v3](https://github.com/sfzinstruments/SalamanderGrandPiano), recorded by Alexander Holm. SFZ mapping and FLAC conversion by kinwie. | [CC BY 3.0 Unported](https://creativecommons.org/licenses/by/3.0/) · [Local copy](LICENSES/CC-BY-3.0.txt) |
| Guitar and some Synth arpeggios | [Shinyguitar](https://github.com/sfzinstruments/karoryfer.shinyguitar) by Karoryfer Samples. Performance and mapping by D. Smolken. | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · [Publisher's notice](https://shop.karoryfer.com/pages/free-samples) |
| Strings | [VSCO 2 Community Edition](https://versilian-studios.com/vsco-community/) by Versilian Studios. | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · [Source repository](https://github.com/sgossner/VSCO-2-CE) |

I trimmed, resampled and transposed the piano samples, arranged them in velocity layers, shaped them with envelopes, then filtered and mixed them. The piano credit applies to the keyboard tracks, the sample bank and the full mix.

The [CC0 1.0 dedication](LICENSES/CC0-1.0.txt) applies only to the original Shinyguitar and VSCO 2 CE samples. It does not extend to the composition, other parts, software or artwork.

## License

© 2026 urntt. I license my contributions to the music, recording, stems, MIDI, REAPER project and cover artwork under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en) to the extent that I hold the rights to license them.

You may share and adapt the licensed material, including for commercial use. Credit urntt, link to the source and license, retain applicable [sample credits](#credits) and existing modification notices, and describe your changes. Follow the ShareAlike terms when sharing adaptations.

The CC BY-SA 4.0 license excludes the JSFX code and standalone sample banks. See the [license scope](LICENSE) and [original sample terms](#credits).
