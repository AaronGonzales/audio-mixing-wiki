# Mastering Bus Chain

Reference chain from a Pure Mix mastering walkthrough. Intended as a study example for understanding the purpose and order of each mastering stage.

## Source

Pure Mix mastering tutorial. Original file peaked at -0.3 dBFS. Lowered by -3.0 dB at clip level before processing to create headroom.

## Plugin Chain Order

`FabFilter Pro-Q 3 -> iZotope Ozone 8 Stereo Imager -> iZotope Ozone 8 Dynamics -> Sonnox Oxford Inflator -> Slate Digital FG-X (Transient Only) -> Brainworx Shadow Hills Mastering Compressor -> Waves Abbey Road TG Mastering Chain -> Waves API 2500 -> iZotope Ozone 8 Maximizer -> FabFilter Pro-L 2`

Final output fader ceiling: `-0.6 dBFS`

---

## Stage-by-Stage Notes

### 1. DAW Setup & Headroom

- Original file peaked at `-0.3 dBFS`
- Lowered the entire file by `-3.0 dB` at the clip level to create processing headroom before any plugins

---

### 2. FabFilter Pro-Q 3 — Corrective & Creative Mid/Side EQ

Used for both corrective (medicinal) and creative shaping in Mid/Side mode.

**Mid signal:**

- High pass filter at `27.7 Hz` — removes sub-low junk
- Low boost: `+1.38 dB` at `63 Hz`, Q of `1.2` — adds body to the low end

**Side signal:**

- High pass filter at `53 Hz` — tightens the stereo low end
- Low-mid boost: `+0.5 dB` at `125 Hz` — introduces subtle stereo thickness

---

### 3. iZotope Ozone 8 — Stereo Imager

- Applied a small amount of image spread exclusively between `200 Hz` and `3.39 kHz`
- Gently widens the mid-to-upper-mid range without touching the lows or extreme highs

---

### 4. iZotope Ozone 8 — Dynamics (Multiband Compressor)

Set to Mid/Side mode with 3 active bands.

**Low band (Mid signal):**

- Ratio: `6:1`
- Attack: `250 ms` — slow enough to avoid clamping the kick drum's initial punch
- Release: `500 ms`

**High band (Mid signal — sibilance control):**

- Targeting `4 kHz` and above
- Ratio: `10:1`
- Attack: `250 ms`
- Purpose: defensive sibilance control that avoids altering snare snap

---

### 5. Sonnox Oxford Inflator

- Adds harmonic depth and perceptually inflates the signal
- Does not overdrive peak levels
- Creative stage for density and presence

---

### 6. Slate Digital FG-X — Transient Module Only

- Used strictly as a transient modulator
- Adds subtle musical spice and transient definition to the upper frequencies
- The main limiting section of FG-X is bypassed

---

### 7. Brainworx Shadow Hills Mastering Compressor

- Emulation of the analog hardware
- Used primarily for its transformer tone footprint rather than heavy compression

**Transformer selection:**

- Set to `Iron` position
- Iron introduces a mild top-end softening
- Steel saturates further and is better suited for harsher tracks

---

### 8. Waves Abbey Road TG Mastering Chain

- Used for its limiter section and stereo widening

**Settings:**

- Sidechain filter: `-3.0 dB` dip at approximately `3,000 Hz` — prevents upper-mid transients from aggressively triggering the limiter
- Compression/limiting ratio: `2.8:1` — just barely kissing the meter
- Spreader: adjusted slightly for subtle phase-coherent stereo enhancement
- Gain: `+4.0 dB` makeup gain to begin restoring the volume lost at the start of the chain

---

### 9. Waves API 2500

- Ratio: `1.5:1`
- High threshold, relatively slow attack
- Purpose: additional makeup gain and classic analog glue/cohesion

---

### 10. iZotope Ozone 8 — Maximizer

- Mode: `IRC III (Balanced)`
- True Peak Protection: `ON`
- Purpose: manages internal digital level overs caused by the compounding makeup gains from stages 8 and 9, keeps peaks safe while remaining respectful of transient detail

---

### 11. FabFilter Pro-L 2

- Final safety brickwall limiter
- True Peak Limiting: `ON`
- Purpose: transparent peak catching as a last line of defense

---

### 12. Final Master Output Fader

- Ceiling: `-0.6 dBFS`
- Leaves `0.6 dB` of headroom to safely accommodate lossy codec conversions (MP3, AAC) and prevent inter-sample peak distortion on streaming platforms
