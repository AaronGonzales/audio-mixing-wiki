# Rock Mix Bus Chains

Starting-point bus chains for instrumental rock mixes using the plugins available in this workspace. These are for glue, tone, and cohesion. If a bus needs extreme fixing, go back and fix the individual tracks first.

## General Approach

- Keep bus processing lighter than track processing.
- Use the bus to make elements feel connected, not to force a sound that is not already working.
- Add one or two stages that each do a small job instead of stacking heavy processing.
- If the whole mix collapses when you bypass the bus, the bus is probably doing too much.

## Master Mix Bus

### Main Starting Chain

`uaudio_ssl_g_bus_compressor -> uaudio_ampex_atr-102_tape -> FabFilter Pro-L 2`

- `uaudio_ssl_g_bus_compressor`: light glue only. Aim for about `1` to `2 dB` of gain reduction on the loudest sections.
- `uaudio_ampex_atr-102_tape`: subtle cohesion, top-end smoothing, and a more finished feel.
- `FabFilter Pro-L 2`: use as a safety limiter while mixing, not as a heavy loudness stage.

Suggested starting approach:

- keep the bus compressor slow enough that the mix still punches
- do not let the compressor flatten the snare and kick energy
- use the tape stage for tone, not obvious saturation
- leave headroom while you are still balancing the mix

### Smoother Alternative

`uaudio_ampex_atr-102_tape -> uaudio_manley_variable_mu -> FabFilter Pro-L 2`

- use this when the track is more melodic and less aggressive
- this version can feel more open and less forward than the SSL bus compressor chain

### If The Mix Feels Harsh But Balanced

`uaudio_ssl_g_bus_compressor -> uaudio_ampex_atr-102_tape -> Ozone 11 Clarity -> FabFilter Pro-L 2`

- use `Ozone 11 Clarity` very carefully
- if it starts sounding processed, remove it and fix the harshness inside the mix instead

## Drum Bus

### Aggressive Rock Drum Bus

`uaudio_api_2500 -> uaudio_sound_city_studios -> uaudio_ampex_atr-102_tape`

- `uaudio_api_2500`: punch and attitude
- `uaudio_sound_city_studios`: added room size and rock character
- `uaudio_ampex_atr-102_tape`: makes the bus feel more finished

Use this when the drums need excitement and size.

### Simpler Drum Bus

`uaudio_ssl_g_bus_compressor -> uaudio_studer_a800`

- use this when the kit already sounds close and just needs glue
- this is the safer option if the drum mix is already busy

### Parallel Drum Smash Bus

`uaudio_distressor -> Soundtoys DevilLoc -> uaudio_verve_essentials`

- crush this hard
- blend it underneath the clean drum bus
- bring it up until the drums feel more alive, then back it off slightly

## Guitar Bus

This is the combined bus for all guitar elements after the separate rhythm and lead buses are already working.

### Main Guitar Bus

`uaudio_helios_type_69 -> FabFilter Saturn 2 -> uaudio_ssl_g_bus_compressor`

- `uaudio_helios_type_69`: broad tone shaping, usually upper-mid presence or low-mid cleanup
- `FabFilter Saturn 2`: gentle density and cohesion
- `uaudio_ssl_g_bus_compressor`: very light glue

Use this if the rhythm and lead feel like separate layers and need to sit together more naturally.

### Cleaner Guitar Bus

`FabFilter Pro-Q 3 -> uaudio_la3a -> uaudio_oxide_tape`

- use this if you want the guitars to stay smooth and controlled
- this version is safer if the arrangement is already dense

## Bass Bus

### Main Bass Bus

`uaudio_teletronix_la-2a_gray -> uaudio_ampex_atr-102_tape`

- `uaudio_teletronix_la-2a_gray`: smooth level stability
- `uaudio_ampex_atr-102_tape`: thickness and finish

This is usually enough if the bass tone is already right.

### Bass Bus With More Presence

`FabFilter Pro-Q 3 -> uaudio_ua_1176ln_rev_e -> uaudio_oxide_tape`

- use this when the bass needs more edge and control to speak through guitars
- keep the 1176 assertive but not crushed

## Reverb Buses

### Drum Or Guitar Plate

`uaudio_pure_plate -> FabFilter Pro-Q 3`

- high-pass the return so low mids do not build up
- low-pass if the reverb is competing with cymbals or pick attack

### Bigger Chamber Or Room

`ValhallaVintageVerb -> FabFilter Pro-Q 3`

- darker settings usually sit better in rock than bright settings
- tune the decay so it supports size without washing out the groove

### Lead Delay Bus

`EchoBoyJr -> FabFilter Pro-Q 3`

- keep the delay return darker than the dry lead
- filter lows so the delay stays out of the kick and bass range

## Instrumental Rock Priorities

In an instrumental rock mix, these buses usually matter most:

1. Drum bus
2. Guitar buses
3. Master bus
4. Bass bus

The lead guitar often occupies the center role that a vocal would normally take, so the drum bus and guitar buses do a lot of the emotional work.

## Practical Starting Setup

If you want the safest full-bus layout to start with, use this:

- Master bus: `uaudio_ssl_g_bus_compressor -> uaudio_ampex_atr-102_tape -> FabFilter Pro-L 2`
- Drum bus: `uaudio_api_2500 -> uaudio_sound_city_studios -> uaudio_ampex_atr-102_tape`
- Guitar bus: `uaudio_helios_type_69 -> FabFilter Saturn 2 -> uaudio_ssl_g_bus_compressor`
- Bass bus: `uaudio_teletronix_la-2a_gray -> uaudio_ampex_atr-102_tape`
- Drum smash parallel: `uaudio_distressor -> Soundtoys DevilLoc -> uaudio_verve_essentials`

## Rules Of Thumb

- If only one element feels wrong, fix that element or its own bus before touching the master bus.
- If the mix loses all energy when you bypass the master bus, the master bus is doing too much.
- If the mix gets smaller when bus compression is on, back off the threshold or slow the attack.
- If the bus chain sounds exciting only because it is loud, level-match before deciding.
- If the low mids get crowded, cut buildup on the source buses before cutting the master.
