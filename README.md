# Bass Prism Pro

**Three-band parallel bass distortion with an input stage, noise gate, 6-band EQ and cabinet IR loader, for MOD devices** (LV2 plugin)
by HLG Audio Labs · free and open source (MIT licence) · mono in, mono out · version 2.8

<p align="center"><img src="docs/bass-prism-pro-face.jpg" alt="Bass Prism Pro pedal face" width="720"></p>

Bass Prism Pro is the big brother of the free [Bass Prism](https://github.com/danimourinho/bass-prism). It has the same three-band distortion engine, plus the tools you would normally add as extra pedals around it: an input gain, a noise gate and a 6-band EQ, all in one pedal with its own hand-painted face.

The distortion sound is the same as Bass Prism. With Input at 0 dB, the gate off, the EQ off, Output at 0 dB (the same as 70 % on Bass Prism) and the same cabinet settings, Bass Prism Pro sounds exactly like Bass Prism, sample for sample.

## Bass Prism vs Bass Prism Pro

| | Bass Prism | Bass Prism Pro |
|---|:---:|:---:|
| Three parallel bands (Low clean + compressed, Mid and High distorted) | ✓ | ✓ |
| Low/Mid and Mid/High crossover knobs | ✓ | ✓ |
| Feed switch (DI / PRE-DRIVEN) | ✓ | ✓ |
| Band mute buttons (M) | ✓ | ✓ |
| Cabinet IR loader with LOW THRU CAB | ✓ | ✓ |
| Browse and download cabinet IRs from TONE3000 (with MOD OS 1.14 or newer) | ✓ | ✓ |
| Soft output ceiling | ✓ | ✓ |
| **Input gain** (-48 to +12 dB) | | ✓ |
| **Noise gate** with threshold knob (-96 to 0 dB) | | ✓ |
| **Output in dB** (-48 to +12 dB, up to 12 dB of boost) | | ✓ |
| **6-band EQ** with sliders and EQ ON switch | | ✓ |
| **Hand-painted pedal face** with lit buttons and moving sliders | | ✓ |
| **Analyser screen** (VIEW): band shapes, EQ curve and live spectrum, with draggable dots | | ✓ |

## Installation

The plugin is a single recipe file, `bass-prism-pro.mk`. Download it from the [Releases](https://github.com/danimourinho/Bass-Prism-Pro/releases) page (it is also in this repository). To install it:

1. Connect your MOD device over USB, open the MOD Cloud Builder (builder.mod.audio/buildroot) and upload `bass-prism-pro.mk`.
2. The builder compiles Bass Prism Pro for the MOD Dwarf, MOD Duo and MOD Duo X in one go.
3. Install it to your device from the builder, then add **Bass Prism Pro** to a pedalboard like any other plugin.

Note: the Cloud Builder installs to real MOD devices only, so it doesn't work for MOD Desktop.
Bass Prism Pro is a separate plugin from Bass Prism, so you can have both on your device.

## Signal flow

1. **Input** gain
2. The three bands in parallel: **Low** (clean, compressed), **Mid** and **High** (distorted)
3. **Cabinet IR** on the Mid and High bands (and on Low too with LOW THRU CAB)
4. **EQ**
5. **Gate**
6. **Output** and the soft ceiling

The gate listens to your clean input after the Input knob, so it follows your playing, not the distortion.

## Controls

The pedal face (left to right, top to bottom) and the MOD settings screen show the controls in this order.

| Control | Range | Default | What it does |
|---|---|---|---|
| **Feed** | DI / PRE-DRIVEN | DI | The small slide switch under INPUT. DI is for a clean bass, PRE-DRIVEN for a signal that is already distorted. |
| **Input** (Pro) | -48 to +12 dB | 0 | Level going into the whole pedal. |
| **Gate** ON (Pro) | on / off | off | Turns the noise gate on. |
| **Gate** knob (Pro) | -96 to 0 dB | -60 | Gate threshold: below this input level the sound is faded out. |
| **Low Mute / Comp / Level** | on/off, 0–100 %, -48 to 0 dB | off, 50, -12 | The clean low band: mute, amount of compression, volume. |
| **Mid Mute / Drive / Level** | on/off, 0–100 %, -48 to 0 dB | off, 50, -12 | The mid band: mute, how hard it is distorted, volume. |
| **High Mute / Drive / Level** | on/off, 0–100 %, -48 to 0 dB | off, 50, -12 | The high band: mute, how hard it is distorted, volume. |
| **Low/Mid Split** | 70–400 Hz | 200 | Where the low band ends and the mid band starts. |
| **Mid/High Split** | 100–2000 Hz | 800 | Where the mid band ends and the high band starts. |
| **EQ ON** (Pro) | on / off | off | Turns the 6-band EQ on (red light). |
| **EQ sliders** (Pro) | -12 to +12 dB each | 0 | 100 Hz, 250 Hz, 500 Hz, 1 kHz, 1.5 kHz, 5 kHz. |
| **Cab ON** | on / off | on | Turns the cabinet IR on or off (yellow light). Does nothing until an IR is loaded. |
| **Low thru Cab** | on / off | off | Off: only Mid and High go through the cabinet. On: all three bands do (blue light). |
| **Cab IR Select** | a .wav file | none | The speaker cabinet impulse response. The loaded name is shown under the button. |
| **Output** | -48 to +12 dB | 0 | Master volume. 0 dB is neutral (the same as 70 % on Bass Prism). |
| **ON / OFF** | footswitch | on | Bypass: passes your dry signal straight through. |

## The Pro extras

### Input

Sets the level going into the pedal, from -48 to +12 dB, before everything else. Turn it down to tame a very hot signal, for example from an active bass or a boost pedal.

The Mid and High bands are distortion, so they are already pushed as far as they go: more input makes them sustain a little longer but hardly louder. The Low band is clean, so it follows the Input knob directly. Turning Input up therefore mostly makes the low end bigger. Use **Output** to make the whole sound louder, and **Mid/High Drive** for more grit.

### Noise gate

Press the button under the GATE knob to turn the gate on, then turn the knob until the noise between notes disappears but your notes still ring out.

- It listens to your clean input, so the decision is based on your playing, not on the distortion noise.
- It opens in about 1 ms, stays open 50 ms after you stop, then fades out smoothly. It closes 6 dB below where it opens, so it does not chatter on fading notes.
- It acts on the whole sound, after the EQ and before Output.
- The threshold goes from -96 dB (closes only on near silence) to 0 dB (cuts almost everything).
- With the gate off, it does not touch the sound at all.

### 6-band EQ

Shape the final tone after the bands are mixed (and after the cabinet).

- **100 Hz** low shelf, **250 Hz, 500 Hz, 1 kHz, 1.5 kHz** bells, **5 kHz** high shelf. Each band goes from -12 to +12 dB.
- **EQ ON** (red light) switches the whole EQ in and out, so you can compare quickly. Changes glide over about 50 ms, so there are no clicks.
- With EQ off, or every slider at 0, the EQ is skipped completely.

### Hand-painted face

A worn, rusty metal pedal with real-looking knobs, EQ sliders whose caps and shadows move, lit glass buttons for EQ, CAB and LOW THRU, glowing band mute buttons, and a footswitch and CAB IR SELECT button that look pressed while you hold them.

### Analyser screen (VIEW)

![The analyser screen](docs/bass-prism-pro-screen.jpg)

Press **VIEW** (bottom right) and a screen slides down from under the pedal. Press it again and it slides back up. View is also in the settings screen, so you can put it on a footswitch.

- **Coloured curves:** the Low (red), Mid (amber) and High (blue) bands. They follow the split and level knobs. A muted band is drawn dotted.
- **White line:** the EQ curve (scale on the right, +12 to -12 dB, with a clear 0 line).
- **Grey area:** a live spectrum of what comes out of the plugin.
- **L / M / H dots:** drag them. L sits on the Low/Mid split and H on the Mid/High split: sideways moves the split, up and down moves that band's level. M moves the Mid level, and sideways slides both splits together. The knobs on the pedal turn with you.
- **EQ dots:** drag them up and down (EQ on) and the EQ sliders follow.

The screen is drawn in your browser. The plugin only measures the spectrum while the screen is open, so it costs nothing when closed, and the sound is exactly the same either way. The screen shows in the MOD web interface, not on the unit's own display.

### Output

The master volume, from -48 to +12 dB. 0 dB leaves the level as it is. The soft ceiling still keeps the loudest peaks smooth when you push it.

## The CAB section and TONE3000

Press **CAB IR SELECT** to open the list of speaker cabinet files (.wav) in your device's **Speaker Cabinets IRs** folder, and pick one. You can also pick it from the settings screen (**Cab IR**).

On **MOD OS 1.14 or newer**, the same list also has a **Browse tones** entry. This is MOD's built-in [TONE3000](https://www.tone3000.com) integration: you can browse the cabinet IRs on TONE3000 and download one straight to your device, without a computer, and it loads into Bass Prism Pro.

- By default only the Mid and High bands go through the cabinet, so the low end stays clean and tight. Turn on **LOW THRU CAB** to send all three bands through it.
- The loudness of each cabinet is matched automatically, so changing files does not make the volume jump.
- No added latency, and switching or changing files while playing uses a short fade, so there are no clicks.
- Most WAV files work: 8, 16, 24 or 32-bit, 32 or 64-bit float, mono or stereo (the first channel is used), at any common sample rate. The first 2048 samples are used (about 43 ms at 48 kHz).

## The Feed switch: DI or PRE-DRIVEN

- **DI (default):** for a clean bass, or only clean effects before the pedal.
- **PRE-DRIVEN:** for a signal that is already distorted (a fuzz or drive pedal, or an amp capture before Bass Prism Pro). The signal going into the Mid and High distortion is turned down by 12 dB and brought back up afterwards, so it doesn't get harsh and fizzy. The Low band is not affected.

## Quick-start tips

1. Start with the defaults, then bring the bands in one at a time by raising each Level.
2. Set the splits to match your bass: a lower Low/Mid split keeps more of the body in the clean low band.
3. Use Low Comp for weight and sustain, and Mid and High Drive for aggression.
4. Load a cabinet IR (or browse one on TONE3000) and keep LOW THRU CAB off for the tightest low end.
5. Turn the gate on and raise the threshold until the noise between notes is gone.
6. Finish with the EQ, then set the final volume with Output.

## Compatibility

Made for **MOD Dwarf, MOD Duo and MOD Duo X** and built from one recipe with the MOD Cloud Builder.
**Tested on the MOD Dwarf.** It should work on the Duo and Duo X too. Feedback is welcome.
TONE3000 browsing needs MOD OS 1.14 or newer. Everything else works on older versions too.

## Building from source

The easiest way is the Cloud Builder recipe above. The recipe `bass-prism-pro.mk` contains the complete source: the C++ plugin code (built with [DPF](https://github.com/DISTRHO/DPF), commit `61d38eb638449647fb8395a35c5b8dab7e981ba7`), the LV2 description files and the pedal face. To build it yourself, copy the three source blocks from the recipe (`DistrhoPluginInfo.h`, `Makefile` and `BassPrismPlugin.cpp`) into `examples/bass-prism-pro/` inside DPF and run `make NOOPT=true lv2_dsp` there.

## Changes

- **2.8:** New analyser screen: a VIEW button (also in settings, can go on a footswitch) slides down a screen with the three bands, the EQ curve and a live output spectrum. Drag the L / M / H dots to set the splits and levels, and the EQ dots to set the EQ. The sound is unchanged.
- **2.7:** Wider ranges: Input -48 to +12 dB, Gate threshold -96 to 0 dB, and Output is now in dB (-48 to +12 dB, was 0–100 %). The default sound is unchanged. Pedalboards saved with 2.6 or older start with Output at 0 dB.

## Feedback

Found a bug or have an idea? Please open an issue.

## Licence

MIT, see [LICENSE](LICENSE). Built with [DPF](https://github.com/DISTRHO/DPF) (ISC licence).
