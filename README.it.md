# ayemme

*[English](README.md)*

Il General Instrument AY-3-8910 e lo Yamaha YM2149, il chip sonoro dello ZX
Spectrum 128, dell'Amstrad CPC, dell'MSX e dell'Atari ST, emulati in
JavaScript puro a partire dal datasheet: tre generatori di tono a onda
quadra, un generatore di rumore, il mixer, il volume logaritmico e il
generatore di inviluppo condiviso con le sue 16 forme. Lo accompagna un
device per tracker il cui strumento è una tabella per tick, come i "sample"
dei tracker AY.

Il nome: **AY** + **YM**, letti in italiano (*a-i-emme*).

Nessuna dipendenza, nessuna build: moduli ES che girano in un AudioWorklet
nel browser e in Node, dove si può provare e renderizzare offline. Nato
dentro [Hexline](https://github.com/MindContact/hexline), il tracker che lo
suona.

## Moduli

| Modulo | Cosa esporta |
|---|---|
| `src/chip.js` | `AyChip`, `CLOCKS` (`zx`, `cpc`, `st`, `msx`), `noteToPeriod(midi, clock)`: il chip. `setTonePeriod`, `setNoisePeriod`, `setMixer`, `setVolume`, `setEnvPeriod`, `setEnvShape`, `render(n)` |
| `src/device.js` | il device per tracker (export di default): un chip per traccia, suona il canale A |
| `src/voices.js` | `Voices`, `TICK_RATE`: il device suonato con più voci, fuori da un tracker. `setInstrument(fields)`, `setPreset(name)`, `configure(settings)`, `noteOn(note, velocity)`, `noteOff(note)`, `allNotesOff()`, `command(letter, param)`, `bend`, `gain`, `render(left, right, n)` |
| `src/worklet.js` | il processor AudioWorklet `'ayemme'`: `Voices` dietro una porta di messaggi |
| `src/node.js` | `createAyemmeNode(ctx, { voices })`: carica il worklet, restituisce il nodo |
| `src/editor.js` | l'editor dello strumento per una pagina host (export di default): `{ id, build(kit, instrument) }` |

## Come device di un tracker

`src/device.js` esporta un descrittore nell'interfaccia dei device di Hexline
(`docs/devices.md` in quel repository, api 1): `id` `'ay'`,
`createInstrument()`, `presets()`, `commands` e `create(sampleRate)`.
Un'istanza suona una nota alla volta: `noteOn(instrument, pitch)`,
`noteOff()`, `command(letter, param)`, `tick(pitch)` una volta per tick e
`render(...)` a blocchi.

```js
import device from './ayemme/src/device.js';

const synth = device.create(48000);
const instrument = { ...device.createInstrument(), ...device.presets()[0] };
synth.noteOn(instrument, 60);           // nota MIDI
synth.tick(60);                         // una volta per tick: 50 volte al secondo a 125 BPM
synth.render(buffer, 960);              // mono
synth.noteOff();
```

## Lo strumento

| Campo | Significato |
|---|---|
| `clock` | `zx`, `cpc`, `st`, `msx`: il clock del chip della macchina |
| `table` | una riga per tick: `[tone, noise, volume 0–15, note, absolute, noisePeriod]`; `note` è uno scostamento in semitoni, o una nota MIDI se `absolute` |
| `loop` | riga a cui la tabella torna, −1 tiene l'ultima |
| `releaseRate` | passi di volume persi per tick dopo il rilascio della nota |
| `env`, `envShape`, `envRatio` | inviluppo hardware attivo, la sua forma (0–15) e il suo periodo in sedicesimi del periodo del tono: il basso "buzzer" |

Comandi: `Nxx` periodo del rumore, `Yx_` forma dell'inviluppo (lo fa
ripartire), `Zxx` rapporto dell'inviluppo.

## Usarlo direttamente

```js
import { AyChip, CLOCKS, noteToPeriod } from './ayemme/src/index.js';

const chip = new AyChip(48000, CLOCKS.zx);
chip.setTonePeriod(0, noteToPeriod(69, CLOCKS.zx));
chip.setMixer(0, true, false);      // canale, tono attivo, rumore spento
chip.setVolume(0, 15);
const sample = chip.render(1);
```

## In una pagina

`src/node.js` carica il worklet e restituisce un `AudioWorkletNode` che suona
il device con più voci, senza bisogno di un tracker:

```js
import { createAyemmeNode } from './ayemme/src/node.js';

const ctx = new AudioContext();
const node = await createAyemmeNode(ctx, { voices: 8 });
node.connect(ctx.destination);
node.port.postMessage({ type: 'preset', name: 'AY square' });
node.port.postMessage({ type: 'noteOn', note: 60, velocity: 0.9 });
node.port.postMessage({ type: 'noteOff', note: 60 });
```

I messaggi: `instrument` (i campi della tabella qui sopra), `preset`,
`configure`, `noteOn`, `noteOff`, `allNotesOff`, `command`, `bend`, `gain`;
sono elencati in cima a `src/worklet.js`.

Senza worklet (in Node, in un test, in un tuo processor) usa `Voices`:

```js
import { Voices } from './ayemme/src/index.js';

const voices = new Voices(48000, { voices: 8 });
voices.setPreset('AY square');
voices.noteOn(60);
voices.render(left, right, 128);        // stereo, sovrascrive i buffer
voices.noteOff(60);
```

## Come plugin

Un host che parla l'interfaccia dei device di Hexline prende due moduli: il
device (`src/device.js`, puro calcolo, per il thread audio) e l'editor del
suo strumento (`src/editor.js`, DOM, per la pagina). L'editor esporta `{ id,
build(kit, instrument) }`: `build` restituisce i controlli, fatti con il
`kit` che l'host gli passa (`kit.range`, `kit.select`, `kit.section`...,
descritto in `docs/devices.md` di Hexline), quindi non porta stili né
framework. In Hexline le due righe sono:

```js
import ay from '../../lib/ayemme/src/device.js';     // src/devices/index.js
import ay from '../../lib/ayemme/src/editor.js';     // src/devices/editors.js
```

## Sviluppo

```bash
npm test        # node:test, nessuna dipendenza
npm run demo    # serve il repo su :8147, apri /examples/ (node tools/serve.mjs [porta])
```

La pagina in `examples/` suona una breve frase con ogni preset.

## Licenza

[MIT](LICENSE) © MindContact | Roberto Luttino
