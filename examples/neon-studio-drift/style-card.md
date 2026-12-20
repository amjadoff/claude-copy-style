# Style card: Neon Studio Drift

**Copied from:** "173 style recipe card.mp4" (@amjad.mp4), 0:00 to 0:54
**In one sentence:** A night-time 3D studio where the camera drifts slowly between glowing screens, one neon word on a synthwave grid carries each idea, and a dark glass "Claude" panel in the lower half shows the proof.

## The look

- **Canvas:** a dark navy room (#090A14, 64 % of every frame), lit purple from the screens and warm amber from a desk lamp.
- **Palette:** background #090A14, panel #0F1426, type #F5EFE6 (warm white), neon gold #FFC94A, neon magenta #B44CFF / pink #FF78DC, deep violet #32269E for the grid and glow. Gold points at things (the spoken word, the key number).
- **Type:** heavy rounded Arabic, very bold, Noto Kufi Arabic 900 (the reel's own font, so an exact match). Latin bits (Claude, hex codes) in Inter 700.
- **Shapes and surfaces:** big rounded glass panels (radius about 32 px on a 1080 px-wide frame), 1 px light border at 8 %, soft inner glow; small swatches with 14 px radius.

## The motion

- **How things arrive:** the neon word scales up from about 85 % with a slight overshoot in 0.5 s (back-out), glow blooms in over 0.3 s; panel rows slide up 24 px and fade in, 0.35 s each, 0.12 s apart.
- **How things leave:** a soft fade under 0.3 s, never a hard pop.
- **The camera:** a slow, even push or drift the whole time (about 85 px a second), never fast, never still.
- **Between shots:** soft dissolves; a few hard cuts on the beat.

## The rhythm

- **Pace:** 16.6 big changes a minute, a shot every 3.4 s on average, 0.73 s shortest, 8.4 s longest hold (from `study/cuts.json`).
- **How long a graphic stays up:** 2 to 4 s.
- **How busy:** two layers at most: the neon word (or 3D scene) on top, the glass panel below.

## The layout

- **Where things sit:** caption line at 14 % from the top, centred; the scene fills the top half; the glass panel sits in the lower 47 %, 5 % margins left and right.
- **Size of the main type:** the neon word is about 9 % of the frame height; captions about 2.6 %.
- **The person:** the hook only (0:00 to 0:06): face in the bottom half, scene on top. After that, no person.

## Signature moves (three at most)

1. **Neon word on the grid:** one word glows gold-to-magenta on a purple synthwave floor, scales in with overshoot when it's said, then the next word replaces it.
2. **Glass Claude panel:** a dark rounded panel with a small "Claude" header fills the lower half and shows the proof: swatches pop in one by one, a counter or a bar fills on the beat.
3. **Gold word caption:** one white line at the top; the word being said turns gold with a thin gold underline that slides under it.

## What this editor never does

No bright white backgrounds, no fast whips or shakes, no more than one neon word at a time, no busy stock footage.

## Left out of the example

The real 3D room, desk and camera drift (WebGL scenes, not a web-page graphic), and the HeyGen face in the hook: the example uses a stand-in panel there.
