# Instrumental Rock Guitar Mixing In Ableton Live 12

This guide is for the specific case where:

- there are 2 guitar parts
- one is rhythm and one is lead
- each guitar only has 1 performance
- each performance was recorded with 2 different microphones
- the song is instrumental, so the lead guitar can take the center more aggressively than it would in a vocal mix

The core idea is simple: treat each guitar performance as one guitar sound with two mic options, not as a stereo pair to be spread hard left and right.

## Main Strategy

- Blend the 2 mics for each guitar into one solid mono guitar sound.
- Pan the finished rhythm guitar wider.
- Keep the lead guitar near the center.
- Use delays, reverbs, and subtle width effects to create side energy instead of splitting the mic pair wide.

If you hard-pan the two mics from the same take, you usually get a phasey and hollow image instead of a convincing stereo guitar sound.

## Recommended Stereo Layout

Good starting points:

- Lead guitar: center, or slightly off-center at `10R`
- Rhythm guitar: `60L` to `75L`

If the mix leans too hard to the rhythm side:

- keep the dry rhythm guitar where it is
- widen the lead ambience, not the dry lead itself
- use a stereo reverb or delay return to fill the opposite side

For an instrumental rock song, the lead is usually the focal point that a vocal would normally occupy. That means the lead can sit in the middle without feeling crowded.

## Ableton Live 12 Session Setup

For each guitar, keep the two microphones on separate audio tracks first.

### Rhythm Guitar

- `Rhythm Mic A`
- `Rhythm Mic B`
- route both tracks to a group named `Rhythm Guitar BUS`

### Lead Guitar

- `Lead Mic A`
- `Lead Mic B`
- route both tracks to a group named `Lead Guitar BUS`

### Return Tracks

- `GTR Short Room`
- `GTR Stereo Delay`
- `GTR Width FX`

### Panning

- keep `Rhythm Mic A` and `Rhythm Mic B` centered while you blend them
- keep `Lead Mic A` and `Lead Mic B` centered while you blend them
- pan the `Rhythm Guitar BUS` after the blend is working
- keep the `Lead Guitar BUS` centered or only slightly off-center

This keeps the mic relationship stable and prevents fake width from causing phase problems.

## Step 1: Blend The Two Mics On Each Guitar

Start by muting one mic and listening to the other on its own.

For the rhythm guitar:

- choose the mic with the better bite, definition, or pick attack as the main mic
- blend the second mic in only until it adds body, thickness, or smoother mids

For the lead guitar:

- choose the mic with the best sustain, focus, and upper-mid presence as the main mic
- blend the second mic in only until notes feel fuller or less sharp

Watch for these warning signs when both mics are up:

- the low mids disappear
- the guitar sounds smaller instead of bigger
- the pick attack gets blurry
- the top end becomes harsh and smeared at the same time

If that happens, check polarity and timing between the two mic tracks before you start EQing.

## Step 2: Build The Rhythm Guitar Tone

The rhythm guitar is your width anchor. Since there is only one rhythm performance, make it feel wide by placement and ambience, not by splitting its mics apart.

### Rhythm Guitar BUS Chain

`FabFilter Pro-Q 3 -> uaudio_la3a -> FabFilter Saturn 2 -> uaudio_ssl_g_bus_compressor`

- `FabFilter Pro-Q 3`: high-pass enough to stay out of the bass and kick, clean up low-mid mud, and tame harsh upper mids.
- `uaudio_la3a`: smooth level control without flattening the guitar too much.
- `FabFilter Saturn 2`: gentle saturation for density and sustain.
- `uaudio_ssl_g_bus_compressor`: very light glue only.

Suggested starting moves:

- high-pass roughly in the `70` to `100 Hz` area, depending on the guitar and tuning
- check `200` to `400 Hz` for mud
- check `2 kHz` to `4.5 kHz` for bite versus harshness
- compress lightly, just enough to keep the rhythm stable
- use low saturation, not obvious distortion

If the rhythm needs more aggression:

`FabFilter Pro-Q 3 -> uaudio_ua_1176ln_rev_e -> Soundtoys Decapitator -> FabFilter Pro-Q 3`

- use the `uaudio_ua_1176ln_rev_e` for more forward attack
- use `Soundtoys Decapitator` very lightly so the guitar gets denser without becoming fizzy
- use the second `FabFilter Pro-Q 3` only for cleanup after saturation

## Step 3: Build The Lead Guitar Tone

The lead guitar is the center voice in this arrangement. Keep it fuller, more forward, and slightly more polished than the rhythm.

### Lead Guitar BUS Chain

`FabFilter Pro-Q 3 -> uaudio_teletronix_la-2a_gray -> uaudio_neve_1073 -> uaudio_oxide_tape`

- `FabFilter Pro-Q 3`: remove rumble, low-mid cloud, and any painful resonance.
- `uaudio_teletronix_la-2a_gray`: smooth sustain and note leveling.
- `uaudio_neve_1073`: broad midrange shaping so the lead stays present.
- `uaudio_oxide_tape`: subtle finish that helps the lead feel more record-like.

Suggested starting moves:

- high-pass around `80` to `120 Hz` depending on how full the recording is
- cut low-mid buildup if the lead gets woolly
- keep enough upper mids for note definition
- compress more smoothly than the rhythm, not more aggressively

If the lead needs more edge and excitement:

`FabFilter Pro-Q 3 -> uaudio_ua_1176_rev_a -> uaudio_neve_1073 -> Soundtoys SieQ`

- `uaudio_ua_1176_rev_a` makes the lead feel more urgent
- `Soundtoys SieQ` is useful for final sweetening if the lead still feels flat

## Step 4: Create Width With Sends, Not Mic Panning

Because you only have one take of each part, the width should come from effects around the guitars.

### Return: GTR Short Room

Option 1: `uaudio_pure_plate -> FabFilter Pro-Q 3`

Option 2: `ValhallaVintageVerb -> FabFilter Pro-Q 3`

- use a short decay
- roll out lows on the return
- keep it subtle so the dry guitar stays forward

Use this more on the rhythm guitar than on the lead if the rhythm side feels too dry and narrow.

### Return: GTR Stereo Delay

Option 1: `EchoBoyJr -> FabFilter Pro-Q 3`

Option 2: `ValhallaDelay -> FabFilter Pro-Q 3`

- keep feedback low to moderate
- filter the return so it does not clutter the middle
- use this primarily on the lead guitar to create size without pushing the dry lead off-center

### Return: GTR Width FX

`LittleMicroShift -> FabFilter Pro-Q 3`

Alternative: `MicroShift -> FabFilter Pro-Q 3`

- use this very lightly
- keep this on a return or duplicate effects bus, not on the main dry guitar bus
- high-pass and low-pass the return so only the width layer remains

This is the safest way to make the single rhythm take feel bigger without wrecking mono compatibility.

## Ableton Live 12 Template Settings

Use this as a practical starting template rather than a rigid preset. The point is to get to a balanced guitar picture fast, then adjust by ear.

### Return Track: GTR Short Room

Plugin chain: `ValhallaVintageVerb -> FabFilter Pro-Q 3`

Suggested starting settings:

- mode: a short room or chamber style algorithm
- decay: about `0.6` to `1.0 s`
- pre-delay: about `10` to `20 ms`
- mix: `100%` wet on the return
- tone: slightly dark rather than bright
- in `FabFilter Pro-Q 3`, high-pass around `180` to `250 Hz`
- in `FabFilter Pro-Q 3`, low-pass around `5` to `7 kHz`

Send starting points:

- `Rhythm Guitar BUS`: about `-18 dB` to `-15 dB`
- `Lead Guitar BUS`: about `-21 dB` to `-18 dB`

Use this return to make the guitars feel placed in a space without hearing obvious reverb tails.

### Return Track: GTR Stereo Delay

Plugin chain: `EchoBoyJr -> FabFilter Pro-Q 3`

Suggested starting settings:

- sync delay to song tempo
- start with an eighth-note or dotted-eighth feel
- feedback: about `10` to `20%`
- mix: `100%` wet on the return
- keep the delay darker than the dry lead
- in `FabFilter Pro-Q 3`, high-pass around `200` to `300 Hz`
- in `FabFilter Pro-Q 3`, low-pass around `4.5` to `6 kHz`

Send starting points:

- `Lead Guitar BUS`: about `-16 dB` to `-12 dB`
- `Rhythm Guitar BUS`: usually `off`, or extremely low around `-24 dB` if you want a little depth

This return is mainly there to make the lead feel larger while the dry lead stays near the center.

### Return Track: GTR Width FX

Plugin chain: `LittleMicroShift -> FabFilter Pro-Q 3`

Suggested starting settings:

- keep the effect subtle
- mix: `100%` wet on the return
- choose the gentler spread setting first
- in `FabFilter Pro-Q 3`, high-pass around `250` to `350 Hz`
- in `FabFilter Pro-Q 3`, low-pass around `4` to `6 kHz`

Send starting points:

- `Rhythm Guitar BUS`: about `-24 dB` to `-18 dB`
- `Lead Guitar BUS`: usually `off` at first

This should feel like side support, not a second audible guitar.

### Bus Output Starting Levels

These are only balance references so you can get moving quickly:

- `Lead Guitar BUS`: set as the focal point first
- `Rhythm Guitar BUS`: usually `1` to `3 dB` lower than the lead if the lead is carrying the melody full-time

If the rhythm part is doing more harmonic heavy lifting in a section, bring it up until the side feels strong, then stop before it starts pulling attention away from the lead.

### Ableton Workflow Order

1. Blend each pair of mic tracks in mono.
2. Insert the guitar bus chains.
3. Set bus panning: lead near center, rhythm wider.
4. Bring up `GTR Short Room` first.
5. Add `GTR Stereo Delay` to the lead.
6. Add a tiny amount of `GTR Width FX` only if the rhythm still feels too narrow.
7. Check the mix in mono before committing to more width.

If mono playback suddenly makes the guitar smaller or duller, the width return is too loud or the two original mics are not lining up well enough.

## Practical Ableton Live 12 Mix Recipe

### Rhythm Guitar

- blend the 2 mics until the tone feels complete
- route both to `Rhythm Guitar BUS`
- pan the bus to about `65L`
- send a little to `GTR Short Room`
- if needed, send a very small amount to `GTR Width FX`

### Lead Guitar

- blend the 2 mics until the sustain and note focus feel right
- route both to `Lead Guitar BUS`
- keep the bus centered
- send to `GTR Stereo Delay`
- send a little to `GTR Short Room`

This gives you:

- a center focal point from the lead
- side energy from the rhythm placement
- extra stereo spread from effects returns instead of unstable mic panning

## Frequency Role Split

To stop the two guitars from masking each other, give them slightly different jobs.

### Rhythm Guitar

- let it carry more side energy and more low-mid support
- keep enough upper mids for attack, but do not let it dominate the center

### Lead Guitar

- let it carry more center energy and upper-mid focus
- keep enough body to sound full, but do not let it get cloudy

If the lead disappears, add presence before adding more width.

If the rhythm feels small, add ambience before adding more top end.

## Sample Full Setup Using Your Available Plugins

### Rhythm Guitar Mic Tracks

Mic tracks: `FabFilter Pro-Q 3`

- use only corrective EQ here if needed
- do not build the full tone on the individual mic tracks unless one mic is badly uneven

### Rhythm Guitar BUS

`FabFilter Pro-Q 3 -> uaudio_la3a -> FabFilter Saturn 2 -> uaudio_ssl_g_bus_compressor`

Pan: `65L`

Sends:

- small send to `ValhallaVintageVerb`
- tiny send to `LittleMicroShift` return if needed

### Lead Guitar Mic Tracks

Mic tracks: `FabFilter Pro-Q 3`

- use light cleanup only

### Lead Guitar BUS

`FabFilter Pro-Q 3 -> uaudio_teletronix_la-2a_gray -> uaudio_neve_1073 -> uaudio_oxide_tape`

Pan: `C`

Sends:

- moderate send to `EchoBoyJr` or `ValhallaDelay`
- small send to `ValhallaVintageVerb` or `uaudio_pure_plate`

## If The Mix Feels Lopsided

Because you only have one rhythm performance, one side may feel heavier.

Try these in order:

1. Add a little more stereo delay or room to the lead guitar.
2. Add a very small width return on the rhythm guitar.
3. Move the rhythm slightly inward, for example from `70L` to `55L`.
4. Automate effects wider in bigger sections instead of changing the dry pan too much.

Do not fix this by hard-panning the two mics from one performance to opposite sides.

## If You Want A More Produced Modern Rock Version

### Rhythm Guitar BUS

`FabFilter Pro-Q 3 -> uaudio_ua_1176ln_rev_e -> FabFilter Saturn 2 -> Ozone 11 Exciter`

- use `Ozone 11 Exciter` very lightly and only if the rhythm still feels too plain

### Lead Guitar BUS

`FabFilter Pro-Q 3 -> uaudio_teletronix_la-2a_gray -> Soundtoys SieQ -> uaudio_oxide_tape`

### Lead Delay Return

`EchoBoy -> FabFilter Pro-Q 3`

- set the delay so it supports sustained notes and transitions without stepping on fast phrases

## Final Rule Of Thumb

- two mics on one take are for tone blending
- rhythm gives width
- lead gives focus
- width comes from panning the finished guitar buses and adding stereo effects around them

That approach will usually sound bigger, clearer, and more stable than trying to fake stereo by splitting the two mic tracks wide.
