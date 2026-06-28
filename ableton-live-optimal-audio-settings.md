# Ableton Live Optimal Audio Settings (This PC)

Target system:

- CPU: Intel Core i7-14700K
- RAM: 128 GB
- GPU: RTX 4060 (not critical for audio)
- Interface: Universal Audio Volt (ASIO)

---

## Recommended Core Settings

1. Driver Type: ASIO
2. Audio Device: Universal Audio Volt ASIO driver
3. In/Out Sample Rate: 48 kHz (recommended default)
4. Driver Error Compensation: 0.00 ms (leave at zero unless measured with loopback test)

Notes:

- Use 44.1 kHz only if your workflow is strictly music release focused and you want slightly lower CPU load.
- 48 kHz is a strong modern default for music/video compatibility.

---

## Buffer Size by Workflow

### Tracking (live play/record)

- 64 samples (first choice)
- 32 samples (only if fully stable)
- 128 samples (if pops/clicks appear)

### Production (editing/arranging with plugins)

- 128 samples

### Mixing

- 256 to 512 samples

### Mastering / Heavy Chains

- 512 to 1024 samples

---

## What Your Current Setting Means

Current screenshot: 44.1 kHz, 256 samples, around 14.8 ms overall latency.

- Good for mixing.
- Not ideal for tight real-time playing/recording.
- For recording feel, drop to 64 or 128 samples.

---

## Ableton Preferences to Keep Enabled

- Multicore/Multithread Support: ON
- Delay Compensation: ON
- Reduced Latency When Monitoring:
  - ON while recording
  - OFF while mixing/mastering
- Sample Rate Conversion Quality:
  - Draft/Normal while producing (if CPU is high)
  - High for final export

---

## Windows Stability Tweaks

1. Use High Performance or Ultimate Performance power plan.
2. Disable USB selective suspend / USB power saving on the interface port.
3. Connect the Volt directly to a motherboard USB port (avoid hubs).
4. Close heavy background apps (browsers/video/render tools) when tracking at low buffer sizes.

---

## Practical Presets

### Preset A: Record

- 48 kHz
- 64 samples
- Reduced Latency When Monitoring: ON

### Preset B: Produce

- 48 kHz
- 128 samples
- Reduced Latency When Monitoring: ON

### Preset C: Mix

- 48 kHz
- 256 or 512 samples
- Reduced Latency When Monitoring: OFF

### Preset D: Master

- 48 kHz
- 512 or 1024 samples
- Reduced Latency When Monitoring: OFF

---

## Quick Rule for Session Switching

- If recording feels delayed: lower buffer.
- If CPU spikes/pops happen: raise buffer.
- Keep sample rate fixed per project to avoid unnecessary conversion.
