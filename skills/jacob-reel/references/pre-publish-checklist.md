# Pre-publish checklist — @jacob.creator.ai reel

Run every item on the FINAL file before showing the reel to Jacob. Any fail stops the delivery.

## Direction and samples

- [ ] Direction written in 2–3 lines (one message, reel type, identity family, music track by name) and approved by Jacob.
- [ ] Music track and its source recorded; Jacob's approval of the direction is the rights check until a written approved-music list exists.
- [ ] Every button label and settings path verified against the live app; steps fixed where labels differ.
- [ ] 2–3 proven reels opened; borrowed craft named per sample (hook shape, cut rhythm, tap zoom, typed text, music sync).
- [ ] Build method's ceiling stated before building; no still-frame slideshow delivered as a reel.
- [ ] Part-2 faults checked first: identity distinct from the previous reel; text slow enough to read; topic stated plainly.

## Structure

- [ ] Template v4 timing: hook 3 s, steps 4 s each, proof 3 s luxury, CTA 4 s; duration `10 + 4 × steps`.
- [ ] Value lands in the first 3 seconds; save-worthy element is concrete (checklist, method, tool).
- [ ] One comment keyword set, DM text ready, funnel keyword correct («تحلیل» cold, «میوز» warm).
- [ ] One main message; readable subtitles; 1080×1920, 9:16.

## Cover and caption

- [ ] Cover carries hook + CONCRETE value + CTA, all inside the safe zone (x 160–880, y 200–1400).
- [ ] No text panel over Jana's face; text card below the chin; V3 identity, never a generic stock photo.
- [ ] Caption follows Hook → Value → Takeaway → CTA → signature; has a CTA; 3–5 hashtags; no «Claude» anywhere.
- [ ] Comment keyword appears in the first two lines as well as the CTA.
- [ ] New cover checked beside the last three grid covers (rhythm, family rotation, readability).
- [ ] Launch story plan ready: one line of story text, the visual, the sticker text and its position (never below y 0.78).

## Voice, music, identity

- [ ] Narrator-driven (no talking face) unless lip-sync was proven by a live test.
- [ ] Voiceover tested first (Gemini Leda first choice); music steady and low, no jumps between sentences.
- [ ] V3 palette and accent rules kept (burgundy educational only, emerald proof only, no neon).
- [ ] Jana rules kept (moving video only, identity stands without her, perfume image never reused).

## QA gate (`qa.sh` on the final file)

- [ ] `qa.sh` exits 0: geometry 1080×1920 (or 720×1280), SAR 1:1, DAR 9:16.
- [ ] Audio stream present; loudness about −14 LUFS, true peak below −1 dBTP.
- [ ] No silence gap ≥ 0.5 s at −50 dB; no full second with RMS below −50 dBFS (final partial second ignored).
- [ ] Voiceover present in every scene segment; raw render audio contained every VO clip before mixing.
- [ ] Factual claims checked with Gemini before building; ffprobe SAR verified before any publish.
- [ ] Check reported in one line to Jacob before showing the reel.
