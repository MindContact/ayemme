# ayemme

The General Instrument AY-3-8910 and the Yamaha YM2149, the sound chip of
the ZX Spectrum 128, the Amstrad CPC, the MSX and the Atari ST, emulated in
plain JavaScript from the datasheet: three square-wave tone generators, a
noise generator, the mixer, logarithmic volume and the shared envelope
generator with its 16 shapes. With it comes a tracker device whose
instrument is a per-tick table, like the "samples" of AY trackers.

The name: **AY** + **YM**, read in Italian (*a-i-emme*).

No dependencies, no build: ES modules that run in an AudioWorklet in the
browser and in Node, where you can test and render offline. Born inside
[Hexline](https://github.com/MindContact/hexline), the tracker that plays it.

## Modules

| Module | What it exports |
|---|---|
| `src/chip.js` | `AyChip`, `CLOCKS` (`zx`, `cpc`, `st`, `msx`), `noteToPeriod(midi, clock)`: the chip. `setTonePeriod`, `setNoisePeriod`, `setMixer`, `setVolume`, `setEnvPeriod`, `setEnvShape`, `render(n)` |
| `src/device.js` | the tracker device (default export): one chip per track, channel A sounds |

## As a tracker device

`src/device.js` exports a descriptor in Hexline's device interface
(`docs/devices.md` there, api 1): `id` `'ay'`, `createInstrument()`,
`presets()`, `commands` and `create(sampleRate)`. An instance plays one note
at a time: `noteOn(instrument, pitch)`, `noteOff()`, `command(letter, param)`,
`tick(pitch)` once per tick and `render(...)` in blocks.

```js
import device from './ayemme/src/device.js';

const synth = device.create(48000);
const instrument = { ...device.createInstrument(), ...device.presets()[0] };
synth.noteOn(instrument, 60);           // MIDI note
synth.tick(60);                         // once per tick: 50 times a second at 125 BPM
synth.render(buffer, 960);              // mono
synth.noteOff();
```

## The instrument

| Field | Meaning |
|---|---|
| `clock` | `zx`, `cpc`, `st`, `msx`: the machine's chip clock |
| `table` | one line per tick: `[tone, noise, volume 0–15, note, absolute, noisePeriod]`; `note` is an offset in semitones, or a MIDI note if `absolute` |
| `loop` | line the table goes back to, −1 holds the last |
| `releaseRate` | volume steps lost per tick after the note is released |
| `env`, `envShape`, `envRatio` | hardware envelope on, its shape (0–15) and its period as sixteenths of the tone period: the "buzzer" bass |

Commands: `Nxx` noise period, `Yx_` envelope shape (restarts it), `Zxx`
envelope ratio.

## Using it directly

```js
import { AyChip, CLOCKS, noteToPeriod } from './ayemme/src/index.js';

const chip = new AyChip(48000, CLOCKS.zx);
chip.setTonePeriod(0, noteToPeriod(69, CLOCKS.zx));
chip.setMixer(0, true, false);      // channel, tone on, noise off
chip.setVolume(0, 15);
const sample = chip.render(1);
```

## Development

```bash
npm test        # node:test, no dependencies
npm run demo    # serves the repo on :8147, open /examples/ (node tools/serve.mjs [port])
```

The page in `examples/` plays a short phrase with each preset.
