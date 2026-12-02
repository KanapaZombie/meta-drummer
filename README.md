# meta-drummer

Experimental percussion generator for IDM, breakcore, glitch, industrial and drum & bass.
A single-file, dependency-free web app: open `index.html` in any modern browser and press **Play**.

The workflow borrows deliberately from three tools:

- **Stochas** — the sequencer: steps carry *probability* (25/50/75/100 %), not just on/off. Click a step to cycle its probability; right-click clears it. Randomization is the core workflow, not a gimmick.
- **Glitch2** — the effects section: a probabilistic slice engine. On every 16th step, each enabled effect rolls against its own probability; a hit wins and gets processed by stutter, retrigger, gate, ring-mod or bitcrush.
- **Microtonic** — the sound design: all four drums are synthesized from oscillators, noise and envelopes (no samples), each shaped by four macro knobs (Vol / Tune / Decay / Tone). Metallic, synthetic, punchy — not realistic.

On top of that sits a fifth **SAMPLE channel**: load your own breakbeat loop, slice it (fixed divisions or automatic transient detection), and play the slices through the same probabilistic glitch engine — see [Sample channel & slicer](#sample-channel--slicer).

---

## 1. Architecture overview

```
                 ┌────────────────────── UI (index.html) ──────────────────────┐
                 │  transport · glitch FX · sequencer grid · master · export    │
                 └──────────────┬──────────────────────────────────────────────┘
                                │ state (plain JS object)
                 ┌──────────────▼──────────────┐
                 │  Deterministic scheduler    │  lookahead loop (25 ms tick,
                 │  stepRng(seed, loop, step)  │  120 ms horizon) — identical
                 └──────────────┬──────────────┘  rolls in playback AND export
                                │ trigger(voice, time, vel, pitch)
     ┌──────────────────────────▼───────────────────────────┐
     │ 5 voice buses (kick/snare/hat/cym/sample)            │
     │   each: gain ← mute/solo/vol                         │
     │ voices: Web Audio synthesis + sample-slice playback  │
     └──────────────────────────┬───────────────────────────┘
                                │ per-step routing (Glitch engine)
        ┌───────────────┬───────┴───────┬──────────────┐
        │ ring mod bus  │ bitcrush bus  │ direct (dry) │
        └───────────────┴───────┬───────┴──────────────┘
                                ▼
             bus ──► drive (tanh waveshaper) ──► delay send (optional)
                                ▼
             limiter (DynamicsCompressor, threshold −3 dB, ratio 20, 2 ms attack)
                                ▼
                        master output
```

Key design decisions:

- **One deterministic RNG** (`stepRng`) is seeded per `(seed, loop index, step)`. Playback and
  offline export execute the exact same scheduling code, so an exported WAV is bit-faithful to
  what you heard — including all probability and glitch rolls.
- **Scheduling, not polling:** voices are scheduled ahead of time with sample-accurate
  `AudioContext` timestamps (classic lookahead pattern), so timing is rock-solid even when the
  tab is busy.
- **Glitch effects are routing decisions**, not inserts: an affected step's voices are simply
  routed through the ring-mod or crush bus, or re-fired as accelerated repeats (stutter /
  retrig) or chopped by a square-wave gain (gate). This keeps the DSP trivially cheap.
- **No AudioWorklet, no fetch, no modules:** the bitcrusher is a quantizing `WaveShaper` curve,
  so the app runs identically whether served over http(s) or opened directly from disk
  (`file://`).

## Sample channel & slicer

The fifth channel, **SAMPLE**, runs your own material through the identical probability + glitch machinery:

1. Click **Load** in the SAMPLE row and pick any audio file the browser can decode (wav, mp3, ogg, flac…).
2. Pick a slice mode:
   - **No slices** — each trigger fires the whole loop as a one-shot;
   - **4 / 8 / 16 / 32** — equal divisions of the loop;
   - **Auto (transients)** — onset detection (spectral-flux style energy envelope, 5 ms hop, 70 ms minimum gap, adaptive threshold, capped at 32 slices) chops the loop at its hits.
3. Each grid step triggers the matching slice (step *i* → slice *i* mod N), so a 16-step pattern at 100 % plays the loop in order — then probability, stutter, retrig (pitch-shifted via playback rate), gate, ring mod and bitcrush chop it into something new.
4. Knobs: **Rate** (speed/pitch), **Gate** (slice length, 0.1–2× — from tight clicks to overlapping bleeds), **Flt** (lowpass), **Vol**.

The SAMPLE channel is included in the full-mix export and has its own 44.1 kHz / 16-bit mono stem export, deterministically identical to playback like every other channel.

## 2. Technology stack recommendation

| | chosen | why |
|---|---|---|
| **Platform** | Web (Web Audio API) | zero install, runs on any OS, easiest export path (OfflineAudioContext → WAV) |
| **Language** | Vanilla JavaScript (ES2020) | smallest possible codebase and maintenance burden |
| **Dependencies** | **none** | fully satisfies the open-source requirement; nothing to license, update or audit |
| **UI** | hand-written HTML/CSS | minimal UI needs no framework |

Deliberately **not** chosen:

- **JUCE / C++ / VST3** — meets the plugin goal but multiplies build complexity (per-OS toolchains,
  plugin validation, installer/signing). Revisit if in-host integration becomes a hard requirement
  (see roadmap); the scheduling/synthesis design here ports 1:1 to C++.
- **React + Tone.js** — fine, but Tone.js adds ~300 kB for things Web Audio already does natively,
  and React adds a build chain for a UI with ~40 controls.
- **Electron** — a 100+ MB wrapper around what is already a perfect web app.

## 3. Project structure

```
meta-drummer/
├── index.html    # the entire application (UI + scheduler + synthesis + FX + export)
├── README.md     # this document
└── LICENSE       # MIT
```

`index.html` is organized into clearly separated sections you can later split into modules:

1. constants & state
2. utilities (seeded PRNG, curves, noise)
3. audio graph builder (buses, limiter, delay, ring mod, bitcrush worklet)
4. drum synthesis (kick / snare / hat / cymbal voices)
5. sequencer & glitch engine
6. transport (lookahead scheduler, playhead)
7. export (offline render + WAV encoder)
8. pattern generation (genre-aware randomizer)
9. UI construction & event wiring

## 4. Source code

Everything lives in [`index.html`](index.html) (~800 lines, commented by section). No build step,
no bundler, no `node_modules`.

## 5. Build instructions

There is nothing to build.

- **Run:** double-click `index.html` — that's all. The app is plain HTML/JS with no modules,
  no fetches and no AudioWorklet, so it works from `file://`. If you prefer a local server:
  ```bash
  python3 -m http.server 8000   # then open http://localhost:8000
  ```
- **Browser support:** any current Chrome, Edge, Firefox or Safari (needs `OfflineAudioContext`,
  i.e. ~2019+). Audio starts on the first Play click (browser autoplay policy).
- **If something fails,** the status line at the bottom shows the error message.

## 6. Export workflow

1. Set BPM, pattern length (16/32), swing/humanize, and tune your pattern (the **Seed** value
   makes everything reproducible).
2. Choose loop length under **Export → Bars** (1, 2, 4 or 8 loops of the pattern).
3. **Export Mix** renders offline at **48 kHz / 24-bit stereo** WAV.
4. **Kick / Snare / Hi-Hat / Cymbal** buttons render each channel soloed at **44.1 kHz / 16-bit
   mono** WAV — same deterministic performance, so stems line up perfectly with the mix.

Technical path: `OfflineAudioContext` runs the same graph and scheduler in faster-than-real-time,
then a hand-written encoder writes standard RIFF/WAVE PCM (16- or 24-bit, little-endian) and the
browser downloads it. The master chain — drive → (delay) → limiter at −3 dB — is identical in
offline renders, so exports never clip and arrive punchy.

## 7. Future feature roadmap

Short term

- [ ] Per-step velocity editing (shift+click cycles accent levels)
- [ ] Pattern chains / song mode (A–D patterns with per-bar switching)
- [ ] Preset save/load as small JSON files (pattern + all knobs)
- [ ] Copy/paste and shift steps per channel
- [ ] More glitch types: tape stop, reverse slice, formant/pitch-shift slice

Medium term

- [x] Sample channel: upload a breakbeat, auto/fixed slicing, slices through the full prob/glitch engine
- [ ] Drag-and-drop sample loading onto the channel row
- [ ] Per-channel FX inserts (independent crush/ring per voice bus)
- [ ] Euclidean fill generator and probability morphing over time
- [ ] Stereo width / per-voice pan, send reverb (free convolution with generated impulses)

Long term

- [ ] JUCE/C++ port as a VST3/CLAP plugin reusing the same scheduler + synthesis design (plan below)
- [ ] MIDI out (trigger external hardware from the probabilistic engine)
- [ ] Project file format and drag-and-drop DAW interchange (stems + tempo map)

### VST3/CLAP port plan (Ableton Live)

The web engine was deliberately shaped to port 1:1. Concrete steps:

1. **Skeleton** — JUCE 8 + CMake: `juce_add_plugin` with VST3 + Standalone targets, stereo out, `JUCE_VST3_CAN_REPLACE_VST2=0`.
2. **Scheduler** — the lookahead loop becomes sample-exact scheduling inside `processBlock`: maintain `nextStepSample`, fire voices whose timestamp falls in the current block. Keep `stepRng(seed, loop, step)` **byte-identical** to the JS version so exported patterns reproduce in the plugin.
3. **Voices** — each `v*()` function becomes a small voice class (`KickVoice`, `SnareVoice`, …, `SliceVoice`) rendering into the block; the noise buffer is generated once at init.
4. **Glitch engine** — ring mod → `juce::dsp::Oscillator` modulating a gain; crush → quantization on the block; stutter/retrig/gate stay at the scheduling level exactly as here.
5. **Parameters** — every knob becomes an `AudioProcessorValueTreeState` parameter; per-step probability grid stored in a `ValueTree` for undo/serialize.
6. **UI** — fastest path: `WebBrowserComponent` hosting this very `index.html` (relaying control changes via `window.webkit.messageHandlers`-style bridge), native `Component` UI later.
7. **Sample channel** — `AudioFormatManager` drag-drop loader + the same onset slicer ported to C++ (it is ~40 lines).
8. **Build & validate** — `cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --config Release`, then `pluginval --strictness-level 10` before loading in Live.

Estimated scope: ~1500–2000 lines of C++ on top of JUCE; the hard design decisions (deterministic scheduling, routing-based glitch, probability model) are already solved here.

## License

MIT — see [LICENSE](LICENSE).
