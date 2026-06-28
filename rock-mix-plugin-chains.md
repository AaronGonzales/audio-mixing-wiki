# Rock Mix Plugin Chains

Starting-point chains built from the plugins listed in this workspace. These are meant to get you to a usable rock mix fast, not to be followed rigidly on every song.

## General Approach

- Use the first EQ or channel strip for cleanup and tone direction.
- Use one main compressor for control, then add a second stage only if the source still feels too jumpy or small.
- Add saturation after the main dynamics stage when you want size and density.
- Keep time-based effects on sends unless the effect is a core part of the sound.

## Drums

### Kick In

`uaudio_ssl_e_channel_strip -> uaudio_dbx_160 -> uaudio_pultec_eqp-1a -> FabFilter Pro-Q 3`

- `uaudio_ssl_e_channel_strip`: high-pass only if needed, shape the upper mids for beater click, use the gate only if bleed is out of control.
- `uaudio_dbx_160`: fast, punchy control for consistent rock attack.
- `uaudio_pultec_eqp-1a`: add low-end weight and a little top click.
- `FabFilter Pro-Q 3`: make the final narrow cuts after hearing the whole kit.

### Kick Out or Low-End Kick Mic

`uaudio_610_b -> uaudio_teletronix_la-2a_gray -> uaudio_pultec_hlf-3c`

- This is the rounder, heavier kick chain.
- Blend this under the kick-in track for body rather than attack.

### Snare Top

`uaudio_api_vision_channel_strip -> uaudio_ua_1176ln_rev_e -> uaudio_pultec_meq-5 -> Soundtoys Decapitator`

- `uaudio_api_vision_channel_strip`: API midrange works well for crack and presence.
- `uaudio_ua_1176ln_rev_e`: fast compression for snap.
- `uaudio_pultec_meq-5`: push upper mids if the snare needs more stick definition.
- `Soundtoys Decapitator`: low drive, just enough to thicken the center.

### Snare Bottom

`FabFilter Pro-Q 3 -> uaudio_176`

- Filter aggressively and compress only enough to hold the wire sound in place.
- Blend for sizzle; do not build the main snare tone here.

### Toms

`uaudio_ssl_e_channel_strip -> uaudio_ua_1176ae -> uaudio_oxide_tape`

- Gate carefully in the SSL strip.
- Use the `uaudio_ua_1176ae` for impact.
- `uaudio_oxide_tape` adds size without needing much more EQ.

### Overheads

`uaudio_neve_1073 -> FabFilter Pro-Q 3 -> uaudio_studer_a800`

- `uaudio_neve_1073`: broad tone shaping.
- `FabFilter Pro-Q 3`: clean low-mid buildup or harsh cymbal spots.
- `uaudio_studer_a800`: glue and soften the transient edges.

### Room Mics

`uaudio_helios_type_69 -> uaudio_175_b -> Soundtoys DevilLocDeluxe`

- Start with only the `uaudio_helios_type_69` and `uaudio_175_b`.
- Blend in `Soundtoys DevilLocDeluxe` in parallel when the kit needs aggression.

### Corner Room Mic

`FabFilter Pro-Q 3 -> uaudio_176 -> Soundtoys Decapitator -> uaudio_oxide_tape`

- Start with a steep high-pass, then cut ugly low-mid buildup before compressing. Corner mics usually carry a lot of boxiness around the kick and low tom region.
- `uaudio_176`: hit this harder than you would an overhead or normal room mic. A corner mic usually works best when it is obviously pumping.
- `Soundtoys Decapitator`: add a little grind so the room reads as attitude, not just distance.
- `uaudio_oxide_tape`: rounds the top and makes the crushed ambience feel more record-like.

Alternative: `uaudio_helios_type_69 -> uaudio_175_b -> Soundtoys DevilLocDeluxe`

- Use the `uaudio_helios_type_69` version when you want more classic rock bloom and less aggressive smack.
- Use the `Soundtoys DevilLocDeluxe` version in parallel if the corner mic gets too explosive on cymbals.
- Nudge the corner room mic into phase against the snare before committing to EQ. If the snare gets smaller when you blend it in, fix timing first.
- In the mix, bring it up until the snare and toms feel wider and nastier, then back it off slightly. If you can clearly hear the corner mic as its own source, it is probably too loud.

### Parallel Drum Smash

`uaudio_distressor -> Soundtoys DevilLoc -> uaudio_verve_essentials`

- Crush this hard and blend underneath the clean drum bus.
- This is a strong option when the shells feel too polite.

### Drum Reverb Send

Option 1: `uaudio_pure_plate -> FabFilter Pro-Q 3`

Option 2: `uaudio_capitol_chambers -> FabFilter Pro-Q 3`

Option 3: `ValhallaVintageVerb -> FabFilter Pro-Q 3`

- `uaudio_pure_plate`: best starting point for snare in straightforward rock.
- `uaudio_capitol_chambers`: bigger, more live-room depth.
- `ValhallaVintageVerb`: easier to tune darker or longer without getting grainy.
- EQ the return so the reverb supports the kit without cloudy low mids.

### Drum Bus

`uaudio_api_2500 -> uaudio_sound_city_studios -> uaudio_ampex_atr-102_tape`

Alternative: `uaudio_ssl_g_bus_compressor -> uaudio_studer_a800`

- `uaudio_api_2500` is the more aggressive rock option.
- `uaudio_sound_city_studios` can add attitude and room realism if the close mics feel too dry.
- `uaudio_ampex_atr-102_tape` gives the finished bus a more cohesive, record-like finish.

## Clean Guitars Recorded With Reverb

Because the guitars were already tracked with reverb, the priority is usually control and forward midrange, not adding more space.

### Main Clean Guitar Chain

`FabFilter Pro-Q 3 -> uaudio_la3a -> uaudio_neve_1073 -> Soundtoys SieQ`

- `FabFilter Pro-Q 3`: high-pass, remove muddy lows, tame harsh pick zones.
- `uaudio_la3a`: smooth, stable level control that keeps the guitar natural.
- `uaudio_neve_1073`: add presence and body with broad moves.
- `Soundtoys SieQ`: final sweetening if the part still feels flat.

### If The Reverb Is Too Washed

`RX 11 De-reverb -> FabFilter Pro-Q 3 -> uaudio_la3a`

- Use `RX 11 De-reverb` lightly before the rest of the chain.
- If you hit it too hard, the guitar will sound papery and disconnected.

### Cleaner, More Hi-Fi Pop-Rock Version

`FabFilter Pro-Q 3 -> FabFilter Pro-C 2 -> uaudio_oxide_tape -> soothe2_x64`

- `FabFilter Pro-C 2`: transparent leveling.
- `uaudio_oxide_tape`: a little density and softening.
- `soothe2_x64`: last-resort control for upper-mid glare from the printed reverb.

### Wider Stereo Texture Chain

`FabFilter Pro-Q 3 -> uaudio_la3a -> uaudio_studio_d_chorus -> Soundtoys EchoBoyJr`

- Use this on a duplicate, a double, or a dedicated effects bus.
- Avoid stacking this on the main guitar if the printed reverb already fills the sides.

### Guitar Bus

`uaudio_helios_type_69 -> FabFilter Saturn 2 -> uaudio_ssl_g_bus_compressor`

- `uaudio_helios_type_69`: broad upper-mid shape for presence.
- `FabFilter Saturn 2`: gentle saturation to make the guitars feel denser.
- `uaudio_ssl_g_bus_compressor`: light glue only.

## Bass

### Solid Rock Bass Chain

`uaudio_610_b -> uaudio_ua_1176ln_rev_e -> uaudio_pultec_eqp-1a -> uaudio_little_labs_vog -> FabFilter Pro-Q 3`

- `uaudio_610_b`: useful if the bass needs thickness before compression.
- `uaudio_ua_1176ln_rev_e`: clamps down the front edge and keeps the note shape firm.
- `uaudio_pultec_eqp-1a`: add lows and a little top definition.
- `uaudio_little_labs_vog`: tune the fundamental carefully; small moves matter.
- `FabFilter Pro-Q 3`: clean up mud and make room for the kick.

### Rounder Bass Chain

`uaudio_manley_preamp -> uaudio_teletronix_la-2a_gray -> uaudio_hitsville_eq -> uaudio_studer_a800`

- Better when the bass part should bloom instead of punch.
- Works well for supportive, less aggressive rock arrangements.

### Bass With More Grind

`FabFilter Pro-Q 3 -> uaudio_distressor -> Soundtoys Decapitator -> FabFilter Pro-MB`

- `uaudio_distressor`: shape the aggression first.
- `Soundtoys Decapitator`: add edge so the bass reads on smaller speakers.
- `FabFilter Pro-MB`: keep the low mids from swallowing the guitars.

### Split Bass Approach

Low band: `uaudio_teletronix_la-2a_silver -> uaudio_pultec_hlf-3c`

Mid or dirt band: `uaudio_ua_1176_rev_a -> Soundtoys Decapitator -> FabFilter Pro-Q 3`

- This is a strong move if one bass track needs both sub stability and audible grit.

### Bass Bus

`uaudio_teletronix_la-2a_gray -> uaudio_ampex_atr-102_tape`

- If the bass is already controlled, keep the bus simple.

## Fast Starting Presets By Goal

### Punchier Drums

`uaudio_api_2500` on drum bus, `uaudio_dbx_160` on kick, `uaudio_ua_1176ln_rev_e` on snare, `Soundtoys DevilLoc` in parallel.

### Bigger Clean Guitars Without More Reverb

`uaudio_la3a`, `uaudio_neve_1073`, `FabFilter Saturn 2`, then a touch of `uaudio_studio_d_chorus` on a side texture bus.

### Bass That Cuts Through Dense Guitars

`uaudio_ua_1176ln_rev_e`, `Soundtoys Decapitator`, `FabFilter Pro-MB`, then `uaudio_little_labs_vog` very carefully.

## Notes For Balance

- If the clean guitars already have a lot of printed ambience, keep drum room and guitar widening from fighting each other.
- If the bass disappears when the guitars come in, add more upper-mid grind before adding more subs.
- If the drums feel small, try parallel compression or room enhancement before adding more top end.
- If the mix starts getting cloudy, pull back reverb returns and low-mid saturation first.
