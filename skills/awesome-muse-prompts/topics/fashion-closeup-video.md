# Fashion Close-Up Videos

Cinematic fashion and portrait close-up AI video prompts: editorial lighting, night-street atmosphere, expressive macro camera work. 14 curated Muse Video prompts; full prompt text lives in the detail files listed at the end, grouped by pattern. HD results and try-online: [museaigen gallery](https://www.museaigen.com/gallery/topics/fashion-closeup-video).

Pick the pattern first, then open only that prompt's detail file and adapt subject, place and language to the job. The long prompts are frame-accurate reproductions of a reference clip — borrow their structure and beats, not their whole text, for an original piece.

## Patterns that recur

- **Identity lock.** Half the prompts feed a reference image or first frame and lock face, hair and outfit across every shot, with a written fallback outfit only when no reference exists (subway). A negative prompt (face swap, distortion, extra fingers, watermark) usually closes the prompt.
- **Rack focus → push-in → turn away.** Start heavily defocused with the background legible, rack focus onto the eyes, push in slowly to an extreme close-up, hold a glance back, then close the eyes and turn to a back view. White-hat snow (10 s) and twilight scarf (15.37 s) run the same beats; the twilight one is the longer, crowd version.
- **Wind template.** Lowered eyes, hair veiling the face, eye contact discovered as strands slide away, a turn to profile, then a closer low-angle second eye contact and a blurred zoom-out. The streetlamp and Lolita prompts share exact timings (shots at 0–4.607 s, 4.607–7.042 s, 7.042–9.851 s, blur 9.851–10.000 s); the snowy-pine prompt is the same arc condensed to a paragraph.
- **Hair as physics.** Finest strands lift first, heavy masses lag half a beat, every occlusion of the eyes traces back to prior strand motion; directions are viewer-relative and stated once, then held. Auto-exposure is told to lag across brightness jumps.
- **Real skin, no plastic.** Pores, blemishes, lip lines, baby hairs and slight makeup creasing are specified, with over-smoothing and beauty-filter looks in the negatives. Where music plays, lips usually stay closed — no lip-sync, no subtitles.
- **Anchoring.** Long prompts pin framing with frame numbers, timestamps and eye-position percentages (e.g. eye line ~28% of frame height) so the generator holds composition through the move.

## The 14 prompts

Handheld and everyday — detail file `fashion-closeup-video-handheld.md`:

- **Realistic Subway Car Storyboard Short** (9:16, #Portrait #Handheld #Cinematic) — 10 s, five hard-cut shots in a subway car (leaning by door, seated crossed legs, holding pole, milk tea, bent-leg lean), cuts on the music beat, identity locked from a headshot plus three-view outfit reference.
- **Maid Twintail Bathtub Wink Video** (9:16, #Portrait #Handheld) — the short one: 5 s, white lace maid dress on a bathtub edge, smile, head tilt, one wink, phone-shot feel.
- **Heiress-Style White Gown Try-On** (9:16, #Portrait #Handheld) — sequined silver-white gown in a white living room; lift skirt, walk two or three steps to camera, tuck hair, glance at the mirror, settle. Long avoid-list.
- **Night Street Handheld Cardigan Portrait** (9:16, #Fashion #Night #Portrait) — 10 s text-to-video on an empty night road, frontal phone light, arms folded, one hard cut matched to a turn at ~3.77 s, strictly no music. The only prompt here with no source post linked.

Snow portraits — detail file `fashion-closeup-video-snow.md`:

- **Snowfield White Beret Slow Glance-Back** (9:16, #Portrait #Winter Snow #Close-Up) — one continuous slow turn ~40° away and back while the camera steps in to a close-up; white beret, scarf, twin braids, blue wool coat. No cuts, no music.
- **Snowfield White-Hat Portrait: Rack Focus & Turn** (9:16, #Portrait #Winter Snow #Close-Up) — 10 s, 1440×2560, 60 fps; defocused opening, focus lands on eyes ~1.3 s, push-in, three-quarter glance back, eyes close ~8.75 s, ends on back view. White fur hat, cable-knit scarf, cobalt down jacket.
- **Breezy Handheld Portrait by Snowy Mountain Pine** (4:3, #Winter Snow #Portrait #Handheld) — ~10 s condensed wind template by a pine: downcast eyes, look up through hair, turn toward the snow, low-angle second look. Off-white tweed sweater, khaki skirt.
- **Snow Town Woman in Hat, Gentle Eyes Closed** (16:9, #Winter Snow #Portrait #Close-Up) — 9 s, 24 fps, one continuous medium close-up; head tilts left ~10–12°, returns, eyes close from ~8.35 s. Freckles, dark brown wool hat with bow, deep blue-green plush-collar coat, falling snow.

Windblown fairground, frame-accurate — one detail file each:

- **Girl Looking Back by an Amusement Park Streetlamp** (4:3, #Portrait #Close-Up #Cinematic) — 10 s, 960×720, 30 fps; light apricot chiffon dress (local colour #F6C6D8), silver necklace, flags and carousel behind. Detail file `fashion-closeup-video-windblown-streetlamp.md`.
- **Windblown Lolita Close-Up Under Fairground Streetlamp** (4:3, #Portrait #Close-Up #Handheld) — same timings and staging, cream satin Lolita dress (#F5EFE6) with vintage red ribbons (#A62626), twin tails. Detail file `fashion-closeup-video-windblown-lolita.md`.

Editorial and extreme close-up:

- **Twilight Rack-Focus Portrait Turning Away** (16:9, #Fashion #Cinematic #Close-Up) — 15.37 s, 2560×1440, 60 fps; grey-taupe coat and camel/cream floral scarf before a twilight crowd, rack focus, push-in, turn away. Detail file `fashion-closeup-video-editorial.md`.
- **Fashion Event Flash Extreme Close-Up** (9:16, #Fashion #Close-Up #Portrait) — 15 s editorial micro-orbit around the face at a fashion event/auto show, 2–3 brief photographer flashes, imperfect real skin. Same detail file as above.
- **Close-Up Elongated Face Deadpan Tilt Stare** (9:16, #Creative Style #Close-Up) — 10 s uncanny close-up: face length-to-width ~1.3× the reference, added length under the eyes and in the chin, deadpan stare, slow diagonal tilt. Detail file `fashion-closeup-video-deadpan.md`.
- **Macro Beauty Eye to Fiery Red Lips** (9:16, #Fashion #Close-Up #Cinematic) — 9 s, 720×1280, 30 fps, one shot: macro gray-blue eye, long closed-eye pause, diagonal pan down to fiery red lips and fingers at the mouth corner, two gentle lip partings. Detail file `fashion-closeup-video-macro.md`.

## Detail Files

Full verbatim prompt text, with each prompt's gallery link, aspect ratio, tags and source post. Open with `muse.read` only the file for the prompt being adapted:

- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-handheld.md` — subway storyboard, maid wink, gown try-on, night-street cardigan.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-snow.md` — white beret, white-hat rack focus, snowy pine, snow town.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-windblown-streetlamp.md` — apricot-dress streetlamp prompt, frame-accurate.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-windblown-lolita.md` — Lolita streetlamp prompt, same timings.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-editorial.md` — twilight rack-focus turn-away and fashion-event flash.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-deadpan.md` — elongated-face deadpan stare.
- `~/workspace/custom-skills/awesome-muse-prompts/topics/fashion-closeup-video-macro.md` — macro eye to red lips.
