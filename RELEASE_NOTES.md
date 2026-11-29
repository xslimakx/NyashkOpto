# NyashkOpto v1.2.1

- The **ENVELOPE** screen now shows the burst the sound really has. It simulated the compressor at 16 kHz, where the look-ahead caught a loud entry later: FIRM showed +3.9 dB (+6.8 dB at Peak Reduction 70) while the real output has +2.4-2.6 dB. The preview now runs at 48 kHz, like the audio. Added a test.

# NyashkOpto v1.2.0

- A new panel under the main one: you can set how the compressor catches loud entries.
  - **ONSET: VINTAGE / SOFT / FIRM**. VINTAGE: like a real LA-2A, the first 10–20 ms of a loud entry get through (the hit, the punch). SOFT: lets a little through (up to ~4 dB). FIRM: no spike (up to ~2 dB), as in 1.1.0, and this is the default.
  - **ATTACK**: attack speed, 2.5–40 ms (10 ms = classic opto, the attack stays program-dependent).
  - **RELEASE**: speed of both release stages, 15–240 ms (60 ms = classic opto: a fast part of 60 ms, a slow one of 0.5–5 s).
  - **SC HPF**: a low-cut filter in the detector (OFF, 20–400 Hz). The bass no longer "pumps" the compression, and the sound itself is not filtered.
  - The **ENVELOPE** screen: shows what the compressor will do with a loud entry at your settings, and how many dB of spike get through.
- The window is taller (800×610). Old projects open at the new size, their sound settings do not change: the defaults are FIRM, 10 ms, 60 ms, SC HPF OFF, i.e. as in 1.1.0.

# NyashkOpto v1.1.0

- No more sharp spike when a vocal (or anything) comes in loud after silence. Before, the slow opto let the first 10–20 ms through almost uncompressed: 5–21 dB louder than what followed. Now a fast peak detector with a 2 ms look-ahead immediately brings the compression to where it would have got anyway: a spike of 1–2 dB.
- The normal opto behaviour is unchanged (average compression on vocals within 0.2 dB): the same smooth "breathing" and two-stage release.
- 2 ms latency (the DAW compensates for it automatically).

# NyashkOpto v1.0.14

- The waveform on the WAVE · GR screen now has smooth edges instead of jagged bars.

# NyashkOpto v1.0.13

- No more random crackles caused by other copies of the plugin: the audio thread took a global lock (left over from the screenshot demo mode) shared by all copies. When Bitwig processed several tracks in parallel, one audio thread could wait for another and miss its deadline. The check is now lock-free.

# NyashkOpto v1.0.12

- Several copies of the plugin in one project now open instantly: before, the second window took up to 1.5 s to open, and closing any window blocked the DAW for up to 1 s (a window waited for every window of our plugins in the process to close, not just its own). Because of this the first window in Bitwig could disappear for a second.

# NyashkOpto v1.0.11

- New buttons: the key sits in a recess in the panel, convex and matte; when switched on it glows from inside and the light falls softly on the panel around it (before, the glow was clipped by a rectangular frame).

# NyashkOpto v1.0.10

- VU: instead of a round cap, a curved black cover across the whole bottom of the scale, like classic VU meters; the needle comes out from under it, the mode label is on the cover.

# NyashkOpto v1.0.9

- The VU needle now comes out of a pivot under the cap at the bottom of the scale, like a real VU meter (before, it hung in the middle of the dial).

# NyashkOpto v1.0.8

- Scales, ticks, LEDs and labels are now anti-aliased (drawn 4 times larger and scaled down), with no jagged edges.
- Additive glow, like real LEDs: a soft halo and a bright core.
- Smooth animations: buttons light up and fade out, the LED rings glide after the knob, the rim around a knob fades in smoothly.
- Optimisation: the screen refreshes 30 times per second (Opto was 60), and the animations add no extra redraws.

# NyashkOpto v1.0.7

- Design details: the knob pointer starts at the edge of the cap (like a real engraving), the side walls of the metal knobs catch the light, a thin rim glows around the knob you turn or hover, LED rings without extra ticks on the small knobs, peak-level marks on the LED scales, larger labels.

# NyashkOpto v1.0.6

- New design: modern analog hardware. The case, knobs, buttons and screens are rendered as real physical objects: machined aluminium knobs with a knurled wall, three-layer shadows, anodised metal with scratches, dust and worn edges, backlit buttons, LED arcs around the knobs, glass over the screens.
- Knobs: drag up / down (Shift for fine), mouse wheel, double-click for the default value, right-click to type a number. The value is shown on hover.

# NyashkOpto v1.0.5

- **No colouring of hot signals:** the output safety ceiling started at -0.45 dBFS and softly squashed any peak above it, even with Peak Reduction at 0. It now starts at -0.04 dBFS, so anything that already fits passes unchanged.
- New behaviour tests: gain reduction rises steadily with Peak Reduction, Compress ~3:1 / Limit ~12:1, attack ~8 ms, release 50 % in ~120 ms with a slow tail of seconds, HF follow only affects highs, linked stereo, same result at 44.1 and 96 kHz, hum only at the chosen mains frequency.

# NyashkOpto v1.0.4

- **Waveform without breaks:** the live waveform was drawn as one thin line per column, which overlapped unevenly on the pixel grid and showed stripes and gaps. It is now one continuous filled band for the input and one for the output.
- The waveform scrolls smoothly between audio blocks (and the window redraws at 60 fps).

# NyashkOpto v1.0.3

- **Alt-tab fix (Linux):** after alt-tab, minimising or covering the window, parts of the picture (backgrounds, knobs, images) could stay blank until something on them moved. The window is now drawn again in full whenever the system throws its contents away, and pictures are no longer lost while the window is hidden or a frame is skipped.
- Smoother images in the CPU renderer (used when Vulkan is not available): pictures drawn smaller than their real size, such as knobs and photos, are now scaled with mipmaps instead of picking single pixels, so they no longer look grainy or jagged.
- **Display fix:** the built-in CPU renderer (used when Vulkan is not available) drew pixels on the shared edges of triangles twice, which showed as brighter seams and specks in see-through fills (spectra, curves, bars). It now uses an exact fill rule like a GPU: every pixel is drawn once, without holes.
- VU meter: the needle's pivot sits under a cover like on a real meter, so the needle no longer crosses the GAIN REDUCTION / INPUT / OUTPUT label.
- Value boxes have a small gap between them, and a value that would not fit its box is drawn smaller instead of running over the frame.
- Clicking a value box and pressing Enter no longer changes a value whose unit matters (for example "1.03 s" was read back as 1.03 ms).
- New automatic test: every parameter's text is typed back over its whole range and must give the same value.

# NyashkOpto v1.0.2

- **Live waveform:** the last 4 seconds of input (grey) and output (white) with the gain reduction line hanging from the top, so you can see the compressor working.

# NyashkOpto v1.0.1

Sound-quality pass on the optical compressor.

- **Transparent at Peak Reduction 0:** the threshold slides up below 20, so the compressor really does nothing at 0, even on full-scale peaks (new test).
- **Cleaner ANALOG mode:** the soft saturation uses an anti-aliased (first-order antiderivative) tanh, so it no longer adds aliasing; DC from the asymmetric stage is removed.
- **Click-free BYPASS:** about 5 ms crossfade instead of a hard switch (new test).
- **Output ceiling:** gain, trim and saturation can never push the signal over 0 dBFS (soft ceiling at about -0.5 dBFS).
- **macOS:** the resize grip uses host units, so the window resizes correctly on Retina displays.
