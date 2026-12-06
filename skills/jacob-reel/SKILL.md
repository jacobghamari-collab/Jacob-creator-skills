---
name: jacob-reel
description: Build an @jacob.creator.ai Instagram reel end to end in Jacob's locked V3/MCP style — direction, sample modeling, code-driven motion, cover, caption, launch plan and the QA gate — whenever Jacob asks for a reel.
---

# Jacob Creator AI Reel

Build a reel for @jacob.creator.ai that proves capability, is worth saving, and looks like nobody else's. Use this skill whenever Jacob asks for a reel, a reel idea, a reel preview, or a reel fix for the studio page.

- This skill covers studio reels for @jacob.creator.ai only. For the Earth/Moon children's series use the animation short-film skill instead, and for a client reel confirm that client's own rules first.
- The page priority is proving capability and keeping the page alive and visibly excellent, not revenue. Sell the output and the problem solved, not the AI tool used. Every reel shows the problem, what was done, and what the viewer can learn. Slogan: «هوشمند خلق کن».
- Teach less, create more. Education is light and funnel-only; the page must not become a teaching page. Content mix: 30% brand/portfolio, 25% education, 25% creative/experimental, 20% services + CTA.
- Never present an unverified stat, result, portfolio claim or number as fact. Results only with valid data and a stated timeframe. Prices and timelines only as Jacob confirmed them. When you have no record, say you do not know.
- Never write «Claude» in any studio post, caption, hashtag or script. The assistant, its memory and the brand are «میوز».

## The gates before you start

- Write the direction in 2–3 lines and get Jacob's approval before building any image or video. A preview is made and sent first; the full build only after he approves it.
- No image or video generation at all unless Jacob and Muse have jointly reached a conclusion and Jacob explicitly approves that render. Prefer no-quota builds first, never regenerate a rejected path, and batch approved generations.
- Jacob sees everything before it publishes. Never schedule an Instagram post via the API unless he confirmed that exact post AND that exact time in the same turn AND was told in that same turn it cannot be cancelled afterwards. Default: publish immediately, or hand him the file and caption to schedule in the app himself.
- Before promising any publish, check the live publish route first. If Instagram is disconnected or the Telegram token is dead, say so plainly and hand Jacob the ready file and caption for manual sending instead of claiming a publish.
- Check every output against its own law before showing it, and report the check in one line. Never show a failing output. A rejected path is never retried. When stuck, say so at once.

## 1. Direction first

- Write the direction in 2–3 lines: the one main message, the reel type, the visual identity family, and the music track by name. Every reel gets a fitting trending track, named at direction time; never one track for all reels and never a silent reel.
- Get Jacob's approval on the direction before building anything. Then build a preview first and deliver it together with its full caption and its launch story plan in the same delivery, never a pointer to a separate document.
- State the topic plainly in the direction. If the topic cannot be said in one plain sentence, it is not ready to build.

## 2. Model the samples

- Use `reel_sample_modeling`: open two or three proven successful reels for the same kind of reel before you build anything. Use reels Jacob sent first, then trending reels in the same format.
- Name exactly what you borrow from each sample before you build, such as the hook shape, the cut rhythm, the tap zoom, the typed text or the music sync.
- State plainly which borrowed craft your build method cannot reach before you build, rather than after publishing. A slideshow of still frames with a slow zoom is not a reel.
- Approved sample models: the two @mehdihaghpanah reels in `~/workspace/jacob-creator/reel_models/mehdihaghpanah_2reels.md`. Borrow from them: one idea per frame and at most two lines; one coloured word per line; a step progress bar showing position; hard cuts with staggered in-beat entry (title, then visual, then explainer); a hook that is a question or a promise with a visual sample in the first 3 seconds, not a text-only card; the tutorial itself is the motion, the product only shown not explained; a dual ending CTA (save + comment keyword).
- Check the three part-2 faults FIRST, before any build: the reel must look distinct from the previous reel (livelier colours, simpler text, never the same identity twice in a row); the text must be slow enough to read; the topic must be stated plainly with no jargon.
- The samples are music-only, but Jacob's reels add a narrator. Borrow the rhythm and the frames, not the silence: keep on-screen text to titles, put the full explanation in the voiceover.

## 3. Structure the reel

- Build on the reusable template v4 in `~/workspace/jacob-creator/motion/template_v4.html`: copy the file and fill only the `CONFIG` block. Duration is `10 + 4 × N` seconds, where N is the number of steps (3–6). CONFIG holds baseScene, hook lines and accent, steps with n/title/demo/foot, proof scene and lines, and cta num/line1/line2/action.
- Hook, 3 seconds: 1–2 lines, one line may be gold. The value must land in the first 3 seconds — a concrete, tangible thing the viewer actually gains, such as a checklist, a method or a tool. A slogan is not value, and a save CTA on a slogan is empty.
- The hook holds at most two lines and one idea. If the hook needs more words, cut words, never add time.
- Steps, 4 seconds each: title first, then the typed demo, then the gold foot line and progress dots. Teach an educational reel step by step along the real settings path; never replace the exact steps with a schematic summary. Before building, verify every button label and settings path against the live app; if a label differs, fix the step. Never teach from memory. For app-tutorial steps, zoom the demo panel onto the tapped control. If a step overflows its 4 seconds, cut in this order: the foot line first, then the demo text, then the title words. Never cut the voiceover or rush the read.
- Proof, 3 seconds: the scene turns luxury, a green proof tick pops, then two proof lines (the second gold). Proof and demo only ever use emerald `#19A17A`.
- Proof lines must cite a real, checked source. Never invent a statistic or a case study to fit the rhythm. For a how-to reel, proof is the live demo of the finished result on screen, not a statistic.
- CTA, 4 seconds: two lines (the second gold), the comment keyword, and the signature. Every reel has exactly one comment keyword and a ready DM text. Cold audience keyword is «تحلیل», warm audience keyword is «میوز»; «احیا» and «مدیریت» stay wired as before. Auto-replies only for prepared verbatim texts; anything else is a draft for Jacob, never auto-sent.
- One main message per reel. Readable subtitles throughout. Format is 1080×1920, 9:16, 30 fps. Target 3–5 reels a week; the standing cap is 2–3 a day, a cap and not a goal.
- No direct Ilam mention in the post, the caption or the image. Ilam businesses are the audience through distribution only.

## 4. Build code-driven motion

- Motion is code only: the template v4 HTML timeline rendered with chrome-headless-shell 131 over CDP (`render_template_v4.js`, `?drive=1`, `window.seek(t)` per frame, 30 ms settle, JPEG quality 88). Remotion is the parallel stack for heavier work. Never deliver PIL stills as a reel.
- Motion grammar: text builds word by word; step cards slide in with ease, never a dry pop; zoom on the impact point; cut every 2–4 seconds; scenes stay synced to the narration. Never use linear easing for spatial movement.
- One accent per line, and empty space is part of the design. When in doubt, remove an element instead of adding one.
- Persian kinetic typography: the browser shapes Persian natively (HarfBuzz), so use the logical-order string with Vazirmatn via `@font-face` and `dir="rtl"`. Never split Persian into characters — split by word only, or animate the whole line, or joining breaks and letters disconnect. Never use `letter-spacing` on Persian; use kashida or scale instead. Keep `line-height` at 1.5 or more, leave at least 0.25 em padding on `overflow:hidden` masks so dots and diacritics are not clipped, and wrap Latin words and numbers in `<bdi>` or `unicode-bidi: isolate` so RTL does not reorder them.
- On-screen numbers use Persian digits (۳ قدم). Latin digits appear only inside code or technical tokens.
- Voiceover is narrator-driven until a live test has proven Persian lip-sync on a talking face. Test the voiceover first, then build: Gemini TTS (Leda) is the standing first choice; compare any rival against Leda on the same standard sentence. Write numbers as words, normalise ي/ك to ی/ک, and keep ZWNJ.
- Background music stays steady and low with no jumps between sentences. Music and voiceover are mixed only after the raw render audio is confirmed to contain every VO clip.
- Time the voiceover to the cuts: if a line overruns its section, shorten the line, never stretch the section.
- Listen to the full voiceover once before mixing. If it sounds robotic, re-record it with shorter sentences and natural pauses.
- Use only music from the approved library or a rights-cleared track. Never bake in an unlicensed rip of a trending song. Until a written approved-music list exists, the direction names the track and where it comes from, and Jacob's approval of the direction is the rights check.
- Compose with the motion skills, do not duplicate them: use `claude-motion-design` for the code pipeline, `emil-animate` to build a specific animation, `emil-choreograph` to sequence multi-element motion, `emil-animation-vocabulary` to name an effect precisely, `emil-animation-performance` when motion stutters or drops frames, and `emil-review-animations` to review motion code before approval. Use `muse-video-crew` for pre-production planning (script, storyboard, creative package) only — it never renders. Use `muse-video-prompt-skill` only for AI-video clips, only with Jacob's explicit approval and quota, and never promise face-lock.
- The design skills are not video tools: `taste-skill`, the uizze family and `affectui` are for companion web pages and UI surfaces only, never for the video itself. `impeccable` may critique and polish the cover and the visual world before publish, and `make-interfaces-feel-better` may polish overlays and caption UI.

## 5. Cover, caption, launch story

- Cover law: no cover publishes without all three baked into the image, inside the reel safe zone (x 160–880, y 200–1400): a hook line, a CONCRETE value point (a checklist, method or tool the viewer gains), and a clear CTA. A bare photo or a Jana still alone is not a cover. The visual must be V3 identity, never a generic stock photo. Never put a text panel over Jana's face — the text card goes below the chin.
- Caption law: Hook, then Value, then Takeaway, then CTA, then the brand signature «هوشمند خلق کن ✦ Jacob Creator AI». The caption must not merely repeat the slide text. A caption with no CTA is not publishable. Use 3–5 precise, relevant hashtags only. Claims about management carry the fixed phrase «با نظارت صاحب پیج». The comment keyword appears in the first two lines as well as the CTA, because Instagram truncates the caption.
- Before previewing a new post, check the new cover beside the last three grid covers for light/dark rhythm, layout family and small-size readability. Rotate layout families and never put two of the same family in a row; keep one cover in four light; never repeat a question title. At paper stage, check the cover title against the last three cover titles for repeats; the beside-image check happens once the cover file exists.
- The launch story carries the post link with the sticker inside the story safe zone, never below y 0.78 of the 1080×1920 frame and clear of baked text. Deliver the launch story plan with every preview. The plan has three parts: one line of story text, the visual (a cover frame), and the sticker text with its position.
- Tone for every text: Jacob's own voice — short, direct, colloquial, first-person, simple, «رو» instead of «را», no slogans or advertising language. Never give Jacob numeric coordinates as placement instructions; describe placement by the visible anchor on the frame.

## 6. The QA gate on the final file

- Run `~/workspace/jacob-creator/qa.sh <file.mp4>` on the FINAL file before showing it to Jacob. Exit 0 is a pass; exit 1 fails on any check. Never send a broken or silent file.
- Geometry is a hard fail: resolution must be exactly 1080×1920 or 720×1280, SAR must be 1:1, DAR must be 9:16 (ffprobe). Fix a wrong SAR with a scale, crop and `setsar=1` re-encode, never a bare `setsar=1` on a non-square file.
- Audio-stream presence is a hard fail: the file must contain an audio stream.
- Loudness is reported, not gated: target about −14 LUFS for reels with true peak below −1 dBTP.
- Silence is a hard fail: any silence gap of 0.5 seconds or more at −50 dB fails the file. For breathy or quiet voiceover use −40 dB instead.
- Per-second RMS is a hard fail: any full second with RMS below −50 dBFS fails the file (the final partial second is ignored; for quiet narration use −60 dBFS). Compare the RMS table against the scene list — every scene that should carry voiceover must show it. This is the check that catches a silent reel.
- Measure the final file per second and confirm the voiceover is present in every scene segment before delivery. Check factual claims with an expert source (Gemini) before building, not after complaints. Re-check the delivered file yourself: a subagent's "verified" report is not verification.
- Before publishing, check sample and display aspect ratio with ffprobe; never copy a preview into a publish with `-c:v copy` without verifying SAR is 1:1.
- Run the full pre-publish checklist in `references/pre-publish-checklist.md` and report the check in one line before showing the reel.
- After publish, record the retention drop-off second, saves and shares, and feed the drop-off second into the next direction.

## When the build breaks

- If the headless Chrome render fails, check the font load and the timeline page first, then re-render only the failed scene.
- If the voiceover mispronounces a word, rewrite the line (numbers as words, diacritics where needed) and re-record it. Never ship a mispronounced line.
- Never ship a broken render. When stuck, say so at once instead of retrying silently.

## 7. Identity locks

- V3 identity: dark tech grid blended with warm cinematic luxury — «آموزش گریدی، نمایش لوکس». Palette 1 «طلای زنده + آبی سلطنتی»: base `#0B1824`, panel `#1B2A4A`, bright gold `#F5D77A`, deep gold `#C9A24B`, text `#FFFFFF`. V2 palette still stands: Obsidian `#0B0D10`, Warm Ivory `#F2F0E9`, Graphite `#23262D`, Champagne `#C8B28A` as accent only.
- Deep Burgundy `#48131B` is educational only (5–10%), as a block, panel or accent line — never burgundy text on dark; ivory or champagne text on burgundy panels. Emerald `#19A17A` is proof and demo only. No neon, no cyberpunk, no bright red, no flashy glow or gradient.
- Typography: Vazirmatn Black for display and headlines, Vazirmatn Regular for body, outline step numbers, champagne step pill.
- Jana: by default no Jana still photo in reels — the grid must not become all Jana. When Jana is needed, use her moving VIDEO, not a still, unless Jacob himself explicitly says still. The visual identity must stand WITHOUT Jana. Generate Jana only with the approved reference pack in `~/workspace/jacob-creator/jana_refs/`; new outputs are not canonical until Jacob approves them. The perfume product image is dropped entirely and must never be reused anywhere.

## Compose with other skills

- Start every reel with `reel_sample_modeling` (study proven reels, name the borrowed craft).
- Plan with `muse-video-crew` (pre-production only) and check the cover, caption, safe zone and brand with `visual_content_preflight` before approval.
- Build motion with `claude-motion-design` plus the `emil-*` motion skills; polish the cover and visual world with `impeccable`.
- Use `taste-skill`, the uizze family and `affectui` only for companion web pages, never for the video itself.
- Use `muse-video-prompt-skill` only for AI-video clips with Jacob's explicit approval and quota.
- Get a second opinion from Gemini on factual claims before building and on the final numbers before sending.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build a shorter reel that fully teaches one trick with real motion, rather than a longer reel that summarises several tricks as stills.
- When the available build method cannot reach the sampled craft, say so before building and offer the closest honest alternative, such as a narrator-driven rebuild.
