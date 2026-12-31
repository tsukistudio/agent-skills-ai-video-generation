# agent-skills-ai-video-generation

Generate video AI: Kling, Higgsfield, ComfyUI, prompt video, UGC ads.

Kumpulan 24 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (24)

| Skill | Deskripsi |
|---|---|
| [ai-ugc-ad-video](skills/ai-ugc-ad-video/SKILL.md) | Open-source alternative to Arcads: AI UGC ads with an AI actor holding your real product. Casts a creator whose age matches the claim in the room where the problem happens, writes a phone-real script  |
| [awesome-muse-prompts](skills/awesome-muse-prompts/SKILL.md) | Perpustakaan prompt gambar/video Muse (132 prompt, 9 topik) dari github.com/museaigen/awesome-muse-prompts. Pakai saat user minta contoh prompt video/gambar, gaya selfie vlog, fashion close-up, dance, |
| [comfyui](skills/comfyui/SKILL.md) | Referensi ComfyUI (Comfy-Org/ComfyUI), engine generate gambar/video/audio AI lokal berbasis node graph. Pakai saat merancang workflow diffusion lokal (Flux, SDXL, Wan, LTX-Video, dsb.), workflow JSON  |
| [happy-wan](skills/happy-wan/SKILL.md) | Guide to Alibaba's HappyWan video model on varg (happy_wan and happy_wan_prime): 45-second videos with sound in one generation, standard or Prime, which mode runs for which attachments (text, a first  |
| [higgsfield-faceless-video](skills/higgsfield-faceless-video/SKILL.md) | Create a finished faceless explainer, documentary, illustrated story or children's music video, or edit a previously created faceless video. Use when: "make a faceless video", "create a narrated expla |
| [higgsfield-generate](skills/higgsfield-generate/SKILL.md) | Generate images/videos/3D assets/audio via Higgsfield AI. Defaults: GPT Image 2.6 for images, animated GIFs and SVG, Seedance 2.5 for video, Nano Banana 2 for cartoon characters, Marketing Studio for  |
| [higgsfield-soul-id](skills/higgsfield-soul-id/SKILL.md) | Train a Soul Character — a personalized model on a person's face that Higgsfield uses for identity-faithful image and video generation. Use when: "create my Soul", "train my face", "make my digital tw |
| [higgsfield-video-explainer](skills/higgsfield-video-explainer/SKILL.md) | Compatibility entry for the former video explainer skill. Use when: the user explicitly invokes higgsfield-video-explainer or continues its existing workflow. NOT for: new generic explainer requests,  |
| [kling-4-action-montage](skills/kling-4-action-montage/SKILL.md) | Turn three or four key frames into a 30-second action montage with Kling 4 (kling_v4): a breakdance battle, BMX or skate tricks, a scooter or bike chase through traffic, parkour or a sports highlight, |
| [kling-4-keyframe-film](skills/kling-4-keyframe-film/SKILL.md) | Make a cinematic short film, music video or story video with Kling 4 the way it works best: beat sheet, a cast and look reference, every key shot made as a still on GPT Image 2.5, then one 30-second K |
| [kling-4-prompting](skills/kling-4-prompting/SKILL.md) | How to prompt Kling 4 (Kling 4.0, kling_v4) for cinematic AI video that does not look like AI slop: let a strong image model compose every shot, then give Kling 4 two to four key frames and a short di |
| [muse-video-prompt](skills/muse-video-prompt/SKILL.md) | Prompt engineering workflow skill for Muse built-in video generation (Muse Video 2, up to 30s per generation): six-part prompt templates → generation → multi-segment stitching → frame verification. Mu |
| [varg-ad-library-remix](skills/varg-ad-library-remix/SKILL.md) | Turns winning competitor ads from the Meta Ad Library, TikTok Creative Center, Kalodata or FastMoss into new ad angles for your own product, without copying them: rank ads by winner signals (running 3 |
| [varg-ad-localize](skills/varg-ad-localize/SKILL.md) | Turns one video ad into versions for 8+ TikTok Shop and Meta markets on varg: transcreates the script per market (hook, slang, claims, units, local price and currency from an offer card, each line fit |
| [varg-ad-variants](skills/varg-ad-variants/SKILL.md) | Turns one winning video ad into 20 ad variants that Meta's Andromeda and TikTok treat as different creatives: tag the winner with varg video_analyze, plan two layers (about 7 new concepts that each ch |
| [varg-ai](skills/varg-ai/SKILL.md) | Generate AI videos, images, voiceovers and music with one varg API key. Text- and image-to-video on Seedance 2.5, Kling 4, Veo 3.1 and Wan 3; images and edits on Nano Banana 3, GPT Image 2.6 and FLUX  |
| [varg-birthday-video](skills/varg-birthday-video/SKILL.md) | Turns a name, an age and a few photos into a personalized AI birthday video on varg: a song that sings their name, their photo coming to life as they blow out the candles, a "then and now" montage, an |
| [varg-mascot-jingle-ad](skills/varg-mascot-jingle-ad/SKILL.md) | Turns a product into a singing mascot ad on varg: the product itself as a claymation, plush or 3D-family-film character with a face built for lip-sync, a 15-30 s jingle with the brand name in the hook |
| [varg-music-video](skills/varg-music-video/SKILL.md) | Directs an AI music video or a song-driven promo end to end on varg, the way the most-watched AI music videos are made: measure the song (beat grid, word timings), pitch the concept, cast and lock cha |
| [varg-occasion-video](skills/varg-occasion-video/SKILL.md) | Turns a few photos and the details of an occasion into an AI video on varg: a wedding or birthday invitation and save-the-date that unfolds (the names and date printed right), a Christmas, New Year, D |
| [varg-podcast-video](skills/varg-podcast-video/SKILL.md) | Makes podcast-style and two-character dialogue videos on varg with AI characters who stay the same in every angle: an empty studio set, one wide master shot built from character references, close-ups  |
| [varg-tryon-video](skills/varg-tryon-video/SKILL.md) | Turns a flat-lay or product photo of clothing into a try-on video on varg: clean the garment photo, dress a model photo in it with Bria Virtual Try-On (or a Nano Banana / GPT Image edit for harder gar |
| [varg-unboxing-video](skills/varg-unboxing-video/SKILL.md) | Turns product photos into an unboxing or ASMR video ad on varg: hands-only, top-down or POV, the box tapped, opened and the product lifted out and switched on, with native ASMR sound (taps, crinkle, l |
| [varg-video-prompting](skills/varg-video-prompting/SKILL.md) | How to prompt varg's video, image, voice and music models so shots come out right on the first or second take: the working loop (references, look bible, environment master, character sheets, approved  |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
