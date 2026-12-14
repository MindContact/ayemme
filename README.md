# ayemme

*[Italiano](README.it.md)*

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
| `src/voices.js` | `Voices`, `TICK_RATE`: the device played with several voices, outside a tracker. `setInstrument(fields)`, `setPreset(name)`, `configure(settings)`, `noteOn(note, velocity)`, `noteOff(note)`, `allNotesOff()`, `command(letter, param)`, `bend`, `gain`, `render(left, right, n)` |
| `src/worklet.js` | the AudioWorklet processor `'ayemme'`: `Voices` behind a message port |
| `src/node.js` | `createAyemmeNode(ctx, { voices })`: loads the worklet, returns the node |
| `src/editor.js` | the instrument editor for a host page (default export): `{ id, build(kit, instrument) }` |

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

## In a page

`src/node.js` loads the worklet and gives back an `AudioWorkletNode` that
plays the device with several voices, no tracker needed:

```js
import { createAyemmeNode } from './ayemme/src/node.js';

const ctx = new AudioContext();
const node = await createAyemmeNode(ctx, { voices: 8 });
node.connect(ctx.destination);
node.port.postMessage({ type: 'preset', name: 'AY square' });
node.port.postMessage({ type: 'noteOn', note: 60, velocity: 0.9 });
node.port.postMessage({ type: 'noteOff', note: 60 });
```

The messages: `instrument` (the fields of the table above), `preset`,
`configure`, `noteOn`, `noteOff`, `allNotesOff`, `command`, `bend`, `gain`;
they are listed at the top of `src/worklet.js`.

Without a worklet (in Node, in a test, in your own processor) use `Voices`:

```js
import { Voices } from './ayemme/src/index.js';

const voices = new Voices(48000, { voices: 8 });
voices.setPreset('AY square');
voices.noteOn(60);
voices.render(left, right, 128);        // stereo, overwrites the buffers
voices.noteOff(60);
```

## As a plugin

A host that speaks Hexline's device interface takes two modules: the device
(`src/device.js`, pure computation, for the audio thread) and the editor of
its instrument (`src/editor.js`, DOM, for the page). The editor exports
`{ id, build(kit, instrument) }`: `build` returns the controls, made with
the `kit` the host passes (`kit.range`, `kit.select`, `kit.section`...,
described in Hexline's `docs/devices.md`), so it carries no styles and no
framework. In Hexline the two lines are:

```js
import ay from '../../lib/ayemme/src/device.js';     // src/devices/index.js
import ay from '../../lib/ayemme/src/editor.js';     // src/devices/editors.js
```

## Development

```bash
npm test        # node:test, no dependencies
npm run demo    # serves the repo on :8147, open /examples/ (node tools/serve.mjs [port])
```

The page in `examples/` plays a short phrase with each preset.

## License

[MIT](LICENSE) © MindContact | Roberto Luttino
