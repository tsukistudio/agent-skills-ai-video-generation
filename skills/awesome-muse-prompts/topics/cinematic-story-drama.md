# Cinematic Story & Drama

Film-grade AI video prompts for dramatic storytelling, expressive character acting, and cinematic framing. The 8 curated prompts in this collection are all [Muse Video](https://www.museaigen.com/models/muse-video), and in practice they are quiet emotional shorts rather than sci-fi or suspense: a girl in rainy paddy fields, windblown gazes by a pine, seaside youth-film look-backs, a single tear in snow, a blue-hour mountain portrait, and a harbor stroll. Watch the HD results and try them online at the [full collection gallery](https://www.museaigen.com/gallery/topics/cinematic-story-drama).

Each entry below gives the aspect ratio, tags, structure, and links; the full verbatim prompt text lives in the detail files listed at the end — open the one for the prompt you are actually using.

## Patterns worth reusing

- **Time-coded shot scripts.** Most prompts break 10–15 seconds into named shots with exact time ranges (down to frame numbers in the two pine prompts), so camera movement, gaze, and light changes land on cue instead of drifting.
- **One emotional beat, restrained acting.** A tear released by eye contact, a look back at a friend's call, hair clearing from the eyes — each prompt builds to a single quiet moment, and the portrait prompts explicitly ban sobbing, waving, smiling for camera, or fixing hair.
- **Wind and hair as the drama.** In the pine, Kamakura, and Sanya prompts, hair has weight, inertia, and occlusion: roots move first, tips last, strands veil then reveal the face. The same physics is specified for dresses, earphone cords, and necklaces.
- **First-frame lock where a reference image exists.** The Kamakura (`@图片1`) and Sanya (`@Image1`) prompts pin identity, outfit, and composition to the reference and forbid face drift, outfit changes, and identity swaps.
- **Audio specified, lip-sync banned.** Humming, rain and a buffalo bell; a healing song as background score with lips closed; City Pop accents on the hair whip; or no music at all, only wind, waves, and fabric.
- **Negative prompts close most of the long prompts:** no text, subtitles, or watermarks; no face distortion, extra fingers, hair clipping, looping background, slow motion, or beauty-filter skin.

Note on overlap: "Windblown Hair by the Pine: Three Gazes" and "Two Glances in the Forest Breeze" describe the same scene, subject, outfit, and shot timings — the second in much longer prose. Pick one; do not merge them.

## The 8 prompts

### 1. Girl Herding Buffalo in the Rain
`16:9` · #Cinematic #Retro #Close-Up · [Gallery](https://www.museaigen.com/gallery/girl-herding-buffalo-in-rain) · [Source](https://x.com/yangleiocx3/status/2106341712100532723)
15 seconds, one continuous take, no cuts. Soft overcast drizzle and mist over 1990s southern-Chinese paddy fields. A 16-year-old girl with a red-string braid, white cotton shirt, and straw sandals leads a water buffalo along a mossy irrigation ditch, holding a lotus leaf as an umbrella (0–7s), climbs onto its back and lies back (7–11s), then gazes at the sky as the camera rises overhead until she is a dot in the green fields (11–15s). Audio: soft humming, rain, brass buffalo bell, distant birds. Mood: serene, healing, slowed-down summer.
Full prompt: `cinematic-story-drama-rural-coastal.md`

### 2. Windblown Hair by the Pine: Three Gazes
`4:3` · #Cinematic #Portrait #Close-Up · [Gallery](https://www.museaigen.com/gallery/windblown-hair-pine-three-gazes) · [Source](https://x.com/nanajiang8888/status/2134660621287514525)
10 seconds, 960×720, 30fps, frame-numbered. A young adult East Asian woman in a pale-pink knit cardigan (reference `#F2C4CE`) over a white lace-neckline dress leans by a pine on a dappled forest path; a passerby in a white tank stays out of focus in the woods on frame-left. Structure: first eye contact in shade as wind parts her hair (0–4.607s), a profile turn toward the woods in sudden bright sky (4.607–7.042s), then a closer low-angle eye contact ending in a dissolve (7.042–10s). Healing song as background score, no lip-sync. Hair, fabric color shifts, exposure lag, and focus distances are all pinned down frame by frame; prompt 8 is the same scene in longer prose.
Full prompt: `cinematic-story-drama-windblown-pine-1.md` and `cinematic-story-drama-windblown-pine-2.md`

### 3. Kamakura Seaside Tram Station Girl Glances Back
`16:9` · #Cinematic #Handheld #Coast · [Gallery](https://www.museaigen.com/gallery/kamakura-seaside-tram-station-girl-glances-back) · [Source](https://x.com/mzixioxio155612/status/2133007196929904952)
10 seconds, 1280×720, 24fps, first frame locked to `@图片1`. Japanese youth-film mood after a summer shower at a Kamakura-style seaside tram station: mint-green posts, wet platform, sea on frame-right. A woman about 23 in a lemon-yellow knit top, navy pleated skirt, and white wired earphones looks back four ways — slow curious turn, walking toward camera toying with the earphone cord, a sudden hair-whipping turn, then a side-on head tilt closing into eye contact. Friend-with-a-compact-camera handheld feel; Mandarin pop with City Pop touches; she never speaks or sings along.
Full prompt: `cinematic-story-drama-kamakura.md`

### 4. Cinematic Single Tear Extreme Close-Up in Snow
`16:9` · #Close-Up #Cinematic #Winter Snow · [Gallery](https://www.museaigen.com/gallery/cinematic-single-tear-snow-closeup) · [Source](https://x.com/Yobert88ace/status/2132077102908457431)
Locked extreme close-up, 10 continuous seconds, no cuts. Downcast dry eyes for 3 seconds; at 3s she raises only her eyes to camera and a single tear spills and races down her cheek in the same motion, catching warm side light. She holds the gaze, composed and unreadable — no sobbing, frowning, lip movement, or second tear. Black cap, freckles, fine blowing snow, dark green background. The shortest prompt here; a model of one precisely timed beat.
Full prompt: `cinematic-story-drama-snow.md`

### 5. Blue Hour Snow Mountain Cinematic Portrait
`16:9` · #Cinematic #Winter Snow #Portrait · [Gallery](https://www.museaigen.com/gallery/blue-hour-snow-mountain-cinematic-portrait) · [Source](https://x.com/DrizzleNotes/status/2132303114103652691)
12 seconds, three shots, 35mm grain. Blue hour at a snow-mountain ski resort: cobalt sky, pinkish-purple afterglow, amber valley lights, a warm-lit cabin. A young Asian woman in a grey-blue beanie and puffy down jacket, cold-flushed nose and cheeks, looks at camera (0–4s), turns to profile toward the valley lights (4–8s), then turns back as the camera pushes into close-up (8–12s). No dialogue or music — wind, rustling fabric, soft breathing. Warm tones restricted to cabin, lights, lips, and nose tip.
Full prompt: `cinematic-story-drama-snow.md`

### 6. Sanya Beach White Dress Youth Short Film
`16:9` · #Coast #Cinematic #Portrait · [Gallery](https://www.museaigen.com/gallery/sanya-beach-white-dress-youth-film) · [Source](https://x.com/mzixioxio155612/status/2132295006194975215)
About 10 seconds, 1280×720, 24fps, first frame locked to `@Image1`. Yalong Bay, Sanya: turquoise sea frame-left, coconut grove frame-right, dappled palm shade. A woman about 23 in a cream-white spaghetti-strap maxi dress with a silver seashell necklace makes eye contact under the palm, turns toward the sea as wind veils then clears her profile, then a tighter low-angle second gaze in bright skylight. Smartphone-shot authenticity, natural exposure shifts, no music — sea breeze, waves, palm fronds, fabric.
Full prompt: `cinematic-story-drama-rural-coastal.md`

### 7. Summer Stroll at an Old Southern Fishing Harbor
`4:3` · #Cinematic #Coast #Sunset · [Gallery](https://www.museaigen.com/gallery/southern-old-fishing-harbor-summer-stroll) · [Source](https://x.com/RockTheWind/status/2115990283431395718)
10 seconds, real-time, one continuous long take. Golden-hour walkway in a lived-in old fishing harbor in southern China: faded blue-green walls, potted plants, wind chimes, peeling railings, a corner shop, moored boats. A woman in her twenties in an off-white cotton-linen shirt, beige shorts, and flat sandals steps out of a half-open door and strolls forward; the camera moves from front-side to rear-side and follows her, restrained handheld rise and fall. Warm, languid, nostalgic; no cuts, subtitles, or UI.
Full prompt: `cinematic-story-drama-rural-coastal.md`

### 8. Two Glances in the Forest Breeze
`4:3` · #Portrait #Close-Up #Cinematic · [Gallery](https://www.museaigen.com/gallery/forest-breeze-two-glances) · [Source](https://x.com/Allin1828/status/2132009122144948408)
The long-form version of prompt 2: same 10 seconds, 960×720, 30fps, same pink cardigan (`#F2C4CE`) and white dress by the pine, same three shots and timings, same healing song with no lip-sync — written out in far more prose detail, section by section (character/dress, forest/light/camera, each shot, ending/sound, continuous motion and exclusions). Use it when the model benefits from maximal specification; use prompt 2 for the tighter version.
Full prompt: `cinematic-story-drama-forest-breeze-1.md`, `cinematic-story-drama-forest-breeze-2.md`, and `cinematic-story-drama-forest-breeze-3.md`

## Detail Files

All in this `topics/` folder; open with `muse.read` only when using that prompt. Together they hold every full prompt verbatim.

- `cinematic-story-drama-rural-coastal.md` — full prompts for Girl Herding Buffalo in the Rain, Sanya Beach White Dress Youth Short Film, and Summer Stroll at an Old Southern Fishing Harbor. Open for a rural, beach, or harbor youth-film prompt.
- `cinematic-story-drama-windblown-pine-1.md` — Windblown Hair by the Pine, part 1: setup, character, hair, dress, forest/light/camera, Shot 1 (0.000–4.607s). Open first when using prompt 2.
- `cinematic-story-drama-windblown-pine-2.md` — Windblown Hair by the Pine, part 2: Shots 2–3, ending/audio, continuous motion and exclusions. Open with part 1; together they are the complete prompt.
- `cinematic-story-drama-kamakura.md` — full Kamakura Seaside Tram Station prompt: first-frame lock, four look-back shots, hair physics, audio, negative prompt. Open for a seaside look-back prompt.
- `cinematic-story-drama-snow.md` — full prompts for Cinematic Single Tear Extreme Close-Up in Snow and Blue Hour Snow Mountain Cinematic Portrait. Open for a snow close-up or winter portrait.
- `cinematic-story-drama-forest-breeze-1.md` — Two Glances in the Forest Breeze, part 1: setup, character/dress, forest/light/camera. Open first when using prompt 8.
- `cinematic-story-drama-forest-breeze-2.md` — Two Glances in the Forest Breeze, part 2: Shot One and Shot Two (0.000–7.042s). Open with parts 1 and 3; together they are the complete prompt.
- `cinematic-story-drama-forest-breeze-3.md` — Two Glances in the Forest Breeze, part 3: Shot Three, ending/sound, continuous motion and exclusions. Open with parts 1 and 2.
