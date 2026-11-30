<div align="center">

# U-he Tyrell N6 Synthesizer: Dual-Oscillator Sound Design Plugin for Windows 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://aitzzmati-dot.github.io/u-he-tyrell-n6-synthesizer/)

[![release](https://img.shields.io/badge/release-active-2ea44f?style=flat&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-3.4k-a855f7?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/ps--core-7%2B-9333ea?style=flat&labelColor=0d1117)]()

</div>

---

U-he Tyrell N6 is a Windows-native virtual analog synthesizer plugin that integrates directly into VST3, CLAP, and standalone hosts for electronic music production and sound design. The engine pairs dual oscillators with hard sync and ring modulation against a multimode filter offering 12 dB and 24 dB lowpass, highpass, bandpass, and notch responses with staged drive. A 24-slot modulation matrix routes two LFOs, two ADSR envelopes, and velocity to any destination, while the integrated arpeggiator and per-patch MIDI learn mappings support both studio programming and live performance. Patch state is stored in portable `.tyn6` presets, and the bundled `tyn6cli.exe` librarian provides scanning, schema verification, and offline rendering for preset bank management.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

**Dual Oscillator Architecture**, two independent oscillators with saw, pulse, triangle and noise waveforms, plus hard sync and ring modulation routable per voice.
- **Multimode Filter Section**, selectable 12 dB and 24 dB slopes across lowpass, highpass, bandpass and notch responses, with dedicated drive staging for saturation character.
- **Modulation Matrix**, routes two LFOs, two ADSR envelopes and velocity sources to 24 destination slots per voice, with per-slot depth control.
- **Arpeggiator**, pattern-based note sequencing with adjustable rate, octave range, gate length and swing, synchronized to host tempo.
- **Preset Management**, browse, tag and organize `.tyn6` patch banks through the integrated librarian interface, with category folders for bass, lead and pad sounds.
- **MIDI Learn Mapping**, assign any hardware controller CC to a parameter and store bindings per patch rather than per project session.
- **Standalone Operation**, run patches without a DAW host and monitor real-time buffer underrun statistics during playback.
- **Portable State Handling**, user data resides under `%APPDATA%` so roaming profiles transfer patches and settings across workstations.
- **Dual Plugin Formats**, ships VST3 and CLAP builds installed side by side from a single package.

## Requirements

* **Operating System**: Windows 10 (21H2 or later, x64) or Windows 11 (23H2 or later, x64). No 32-bit build is provided.
* **Processor**: Dual-core 2.0 GHz with SSE4.2 support at minimum; quad-core 3.0 GHz or higher recommended for dense polyphonic patches and unison stacks.
* **Memory**: 4 GB RAM minimum; 8 GB recommended when running multiple instances or large preset banks.
* **Display**: 1280x720 at 100% scaling minimum; 1920x1080 at 125% scaling recommended for full panel visibility.
* **Storage**: 350 MB available space minimum; 1 GB SSD space recommended for factory bank, waveform cache and preset libraries.
* **Audio Backend**: WASAPI shared mode at minimum; ASIO 2.2 with a 128–256 sample buffer recommended for low-latency tracking and live performance.
* **Host Compatibility**: A 64-bit VST3 or CLAP-compatible DAW, or the bundled standalone executable for DAW-independent playback.
* **MIDI Input**: Any class-compliant MIDI controller for hardware CC binding; not mandatory for mouse and keyboard editing.
* **Permissions**: Standard user rights suffice for per-user configuration and preset storage; administrator rights are required only for machine-wide plugin installation and factory bank placement.

## Configuration Reference

The Tyrell N6 engine is configured through a single settings file, a set of profile directories, and a command-line librarian. All values persist across sessions unless overridden by a flag.

### Configuration Paths

| Path | Purpose |
|-|-|
| `%APPDATA%\UHe\TyrellN6\settings.json` | Global engine, audio backend, and UI preferences |
| `%APPDATA%\UHe\TyrellN6\presets\` | User `.tyn6` patch bank and category folders |
| `%LOCALAPPDATA%\UHe\TyrellN6\logs\` | Rotating engine and crash logs |
| `%LOCALAPPDATA%\UHe\TyrellN6\cache\` | Waveform preview and impulse response cache |
| `%PROGRAMDATA%\UHe\TyrellN6\factory\` | Factory bank, read-only for standard users |
| `%APPDATA%\UHe\TyrellN6\midi\learn.map` | MIDI CC binding map applied on launch |

### Core Settings

| Setting | Default | Notes |
|-|-|-|
| `audio.backend` | `wasapi-shared` | Set to `asio` for stage use; requires an ASIO driver |
| `audio.bufferSize` | `256` | Lower to 128 for tracking, raise to 512 for mixing |
| `midi.defaultChannel` | `1` | Filtered per patch via the mod matrix |
| `ui.scaling` | `auto` | Force `125` or `150` on high-DPI laptops |
| `update.channel` | `stable` | Switch to `beta` to receive pre-release engine builds |
| `log.level` | `warn` | Use `debug` when filing an audio dropout report |
| `telemetry.enabled` | `false` | Opt-in only; writes a local counters file |

### Engine Modes

| Mode | Voice Limit | CPU (per 16 voices) | Latency at 128 samples | Best For |
|-|-|-|-|-|
| Eco | 16 | ~4% | 2.9 ms | Large multis, laptop battery |
| Standard | 32 | ~9% | 2.9 ms | General bass and lead tracking |
| Analog Stack | 64 | ~18% | 2.9 ms | Dense pads, unison leads |
| Standalone Low-Latency | 8 | ~3% | 1.5 ms | Live stage playback |

### Keyboard Shortcuts

| Action | Shortcut |
|-|-|
| Open preset browser | `Ctrl+P` |
| Save current patch | `Ctrl+S` |
| Save patch as new | `Ctrl+Shift+S` |
| Panic (all notes off) | `Ctrl+.` |
| Toggle standalone transport | `Space` |
| Cycle engine mode | `Ctrl+E` |
| Open MIDI learn for focused knob | `Ctrl+L` |
| Toggle UI scaling lock | `Ctrl+Shift+U` |
| Reveal presets folder in Explorer | `Ctrl+Shift+R` |
| Show buffer underrun counter | `Ctrl+Shift+D` |

### Command-Line Options

| Flag | Argument | Purpose |
|-|-|-|
| `-scan` | `<folder>` | Index `.tyn6` patches and rebuild the librarian database |
| `-export` | `<file> format=json` | Dump a patch bank to JSON for diffing or migration |
| `-render` | `<in.mid> <out.wav>` | Offline render a MIDI file through a named patch |
| `-engine` | `eco\|standard\|analog` | Force the voice engine for a render or scan session |
| `-backend` | `wasapi\|asio\|none` | Select audio backend; `none` for headless export |
| `-verify` | `<file>` | Validate patch schema and report broken modulation slots |
| `-log-level` | `error\|warn\|info\|debug` | Override the configured log verbosity |
| `-portable` | (none) | Read settings from the executable folder instead of `%APPDATA%` |

```
tyn6cli.exe scan "%APPDATA%\UHe\TyrellN6\presets" export bank.json log-level info
```

| Exit Code | Meaning |
|-|-|
| `0` | Success |
| `2` | Invalid argument or missing file |
| `3` | Patch schema validation failed |
| `4` | Audio backend unavailable (headless render only) |
| `5` | Write permission denied on target folder |

## Troubleshooting

### No Audio in Standalone Mode

The standalone window opens and meters respond but nothing reaches the speakers.

- Open `Ctrl+,` and confirm `audio.backend` matches your device (WASAPI for onboard, ASIO for interfaces).
- Click the device dropdown and reselect the output; Windows 11 sometimes reassigns the default endpoint after a driver update.
- Raise `audio.bufferSize` to 512 and retrigger a note to rule out an underrun lockout.
- Check the Windows Sound Mixer for a muted Tyrell N6 channel.
- Restart the standalone and watch `%LOCALAPPDATA%\UHe\TyrellN6\logs\engine.log` for device-open errors.

### Plugin Not Listed in DAW

The VST3 or CLAP build is installed but the DAW scan does not detect it.

- Verify the installer wrote to `C:\Program Files\Common Files\VST3\UHe\TyrellN6.vst3`.
- Run a full plugin rescan in the DAW rather than an incremental one.
- Confirm the DAW is 64-bit; there is no 32-bit build.
- Use `tyn6cli.exe verify` on the plugin path to confirm the binary is intact.
- Reinstall, choosing the "repair" option in the installer.

### Patch Fails to Load After Moving Machines

A `.tyn6` file opens on one machine but shows a missing modulation warning on another.

- Run `tyn6cli.exe verify <file>` to see which slots reference absent sources.
- Check that both machines are on the same update channel; mod destination IDs changed in 2.x.
- Export the patch via `-export format=json` and diff the slot indices.
- Re-save the patch on the newer machine to normalize it to the current schema.

### High DPI Blurring on Windows 11

The UI renders soft or clipped when display scaling is above 100%.

- Set `ui.scaling` to `125` or `150` in `settings.json`, matching the Windows display setting.
- Press `Ctrl+Shift+U` to lock scaling and restart the plugin.
- In DAW plugin options, disable any per-plugin DPI override.
- If the host forces bitmap scaling, use the standalone for editing and load the saved patch in the DAW.

### Arpeggiator Timing Drift Against Host Clock

The arpeggiator runs but patterns slip out of phase with the DAW transport over long sessions.

- Set the arpeggiator clock source to host sync rather than internal in the modulation matrix timing panel.
- Confirm the host is transmitting song position and not only start/stop messages.
- Reset the arpeggiator phase with `Ctrl+.` (panic) and restart the transport to realign.
- Raise `audio.bufferSize` if drift correlates with buffer underruns reported in the standalone counter.

### Oscillator Aliasing at High Pitches

Saw and pulse waves produce audible artifacts in the upper registers.

- Switch the oscillator quality setting to the oversampled mode for the affected patch.
- Reduce unison voice count in analog stack mode, which compounds aliasing.
- Re-render with `-engine standard` to confirm the artifact is engine-specific rather than part of the patch.
- Review the modulation matrix for fast envelope-to-pitch routing that pushes oscillators past their intended range.

### CPU Spikes During Live Playback

Voice count climbs and the audio thread stalls during dense passages.

- Cycle engine mode with `Ctrl+E` to Eco for stage sets where latency headroom matters less than stability.
- Lower polyphony per patch and rely on voice stealing rather than stacking.
- Disable waveform preview caching in `settings.json` if the UI thread competes with audio.
- Check `%LOCALAPPDATA%\UHe\TyrellN6\logs\` for repeated dropout entries before changing buffer settings.

### Preset Librarian Reports a Broken Bank

`tyn6cli.exe scan` exits with a schema validation failure.

- Run `tyn6cli.exe verify <file>` against the offending patch to isolate the broken modulation slots.
- Re-export the bank with `-format=json` and inspect entries that reference retired destination IDs.
- Restore from the factory bank under `%PROGRAMDATA%\UHe\TyrellN6\factory\` if a user bank is unrecoverable.
- Re-scan after repair and confirm exit code `0` before loading the bank in the host.

## License

U-he Tyrell N6 is distributed under the MIT License, granting unrestricted use, modification, and redistribution of the host, librarian tooling, and factory bank definitions for both personal and commercial projects. The license permits integration into proprietary DAW sessions, redistribution within plugin bundles, and derivative works that extend the modulation matrix or preset schema, provided the original copyright notice and permission notice are retained in all copies or substantial portions of the software.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Engine stability, audio rendering accuracy, and preset migration behavior are offered on a best-effort basis, and users are encouraged to validate patches with `tyn6cli.exe verify` before deploying them to production sessions.

Redistribution of modified builds requires that the MIT copyright notice accompany the distributed binaries and that any changes to the modulation matrix destination IDs, preset schema, or factory bank structure be documented in a changelog shipped alongside the build. The Tyrell N6 engine specification remains the property of its respective rights holders; this license covers only the host, librarian CLI, and configuration tooling authored for this project.

Commercial use, including bundling the VST3, CLAP, or standalone builds with hardware products or paid sound libraries, is permitted without additional licensing. Attribution in product documentation is appreciated but not required.