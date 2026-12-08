---
name: long-video-editing
description: "Use when making a long-form YouTube video (16:9, 1280x720) with a presenter host, kinetic text, diagrams, and a product segment in the middle. Runs a 6-stage workflow — setup, style, stills, animation test, storyboard, final edit — with review-sheet QC before the full render."
---

# Long Video Editing

Make a long-form educational video that holds attention, teaches something real, and — when
the video has one — sells one product honestly in the middle. Length follows the topic and
the product segment, not a clock: a video is as long as it needs to be.

This skill is the editing layer. It pairs with `shorts-editing` for vertical Shorts/Reels and
`thumbnails` for the thumbnail. Do not mix the long and Short formats. Run the stages in
order, and never skip the style test, the storyboard, or the QC review loop.

## Customise this first

Before using this skill on a real video, fill in your own values. Everything marked
"default" below is an example you can change.

- **Hosts:** define your own two hosts (see "Define your hosts"). The defaults here are
  placeholders, not real people.
- **Colours:** navy `#0B1F4B` / gold `#F5B301` (default). Change to your brand colours and
  use them consistently everywhere.
- **Fonts:** Archivo (display) + Inter (body) (default). Bundle the font files locally
  with the project — do not rely on the render machine fetching fonts from the internet.
- **Voice:** pick ONE consistent text-to-speech voice for all narration in a video.
  Record every scene of one video in ONE session, back to back, same voice, speed and
  style. Never mix two voices in one video.
- **Render accounts:** choose your own render route (see "Render routes") and put your
  own account details in your own private configuration — never in this skill file.
- **Product:** one product per video at most. Decide it before scripting, and verify its
  price and claims from the vendor before you record anything.

## The method in brief

The workflow below summarises, in our own words, a six-stage editing method for working
with an AI assistant. The stage structure is adapted from Zeel Jain's editing workflow —
source: https://zeeljain.com/youtube/editing-with-claude (read it there; do not copy its
prompts verbatim). The visual grammar — kinetic text, a six-beat structure, restrained
sound effects, and review-sheet quality control — comes from open Remotion-based
short-form tooling. The presenter layout (host only at the start and the end) is the
other half of the method. The six stages:

1. **Setup** — project, assets, word-level timestamps.
2. **Style** — scene-by-scene script, then a written style guide.
3. **Stills** — three test stills, approved before anything moves.
4. **Animation test** — a 5–10 second sample, locked as the master.
5. **Storyboard** — every scene planned; the photo count locks here.
6. **Final edit** — build, sound, export, QC loop.

## Define your hosts

This skill assumes two fictional presenter hosts. Define yours before your first video
and keep them identical in every video, photo and thumbnail.

- **HOST_FEMALE — female host, around 65.** The main presenter. She appears on camera
  only at the hook (start, about 6 seconds) and at the CTA (end, about 6 seconds). Peer
  age to an older audience: old enough for authority, young enough to look active and
  aspirational.
- **HOST_MALE — male co-host, around 67.** He appears in exactly ONE scene as silent
  B-roll only — side profile, doing an activity, never facing the camera, mouth closed,
  muted, about 4–5 seconds. He is never a talking head and is never lip-synced to the
  female narration voice.

Keep your hosts' look consistent: same faces, same hair, same style, same clothing
palette in every video. If a generation changes a host's face, hair or skin noticeably,
regenerate it. Use your image/video tool's saved character reference feature to keep the
same faces — reference the saved character, do not retype a plain name.

Hosts are fictional characters. They never pose as doctors or financial advisers, never
claim a personal cure or personal experience ("this cured my sleep"), and vendor claims
are always framed as "the brand says…".

## Presenter rules

- **Host only at hook + CTA.** During voiceover, show diagrams, photos and animations
  that illustrate the words — no host photos, no still images of people mid-video.
- **6-second lip-sync cap.** Any on-camera lip-synced host clip must never exceed 6
  seconds. After 6 seconds, cut to background/diagrams while the voice continues.
  Longer lip-sync shows its flaws.
- **Confident body language.** Head high and upright, direct eye contact with the lens,
  hands visible at waist/chest level, open palms when explaining, one deliberate gesture
  per idea. Never: hand near the face or chin, hand supporting the chin, looking down,
  hands hidden or in the lap. Never a wave — a wave is a greeting, and the CTA is a
  confident close, not a greeting.
- **Fast start.** Movement in frame 1. No slow turn from behind, no sitting still. The
  hook clip is energetic from the first frame.
- **Topic-specific hook prop.** The hook's visual must be built for THIS video's topic
  — never reuse another video's hook prop. Before generating any hook clip, name the
  topic's own object or number and use THAT as the prop: a deadline video uses a calendar
  with the date circled; a letter/deadline video uses a letter; a tax video uses a tax
  form. A hook prop carried over from another topic is a defect, not a reuse.
- **End card.** Split end card: left side a recap checklist on the brand colour, right
  side the host video in a bordered rounded frame (the video plays in that frame while
  the CTA voice continues).

## Lip-sync

Use a free lip-sync tool (for example MuseTalk). Try your first-choice GPU route first
(for example a cloud notebook), and a second GPU route in parallel if you have one. The
first VERIFIED clip wins. Verify every clip by watching it: mouth matches the words, no
splash or seam on the lips, no warping, face intact. 6-second cap on every on-camera
clip, no exceptions. If lip-sync fails, do not wait — use the photo-only fallback below.

## Photo-only fallback

If a host video clip cannot be made — the clip tool fails, or lip-sync fails — do NOT stop
the video. Complete the WHOLE video with PHOTOS ONLY, in this same method: the female
host's confident portrait at the hook and CTA, the male host's photo as the silent B-roll,
diagrams/photos in the middle, the narration voice playing throughout. A photo-completed
video on time beats a perfect video that never ships.

**Portrait-crop trap:** portrait photos (taller than wide) used in a 16:9 frame with
`objectFit: "cover"` and no position set will show only the middle of the portrait — the
face can be cropped out entirely. In the photo fallback, set the image position top-biased
(for example `objectPosition: "center 10%"`) so the face stays in frame. Always check the
hook and CTA stills for the FACE before the full render. Frame the hook image as a medium
close-up, face large and centred, filling the screen — a small portrait with lots of
headroom looks wrong.

## Locked house style

- **Motion:** one consistent transition grammar — hard cuts plus a short crossfade (around
  14 frames), continuous slow Ken Burns zoom that never resets mid-video, spring/ease-out
  curves, never linear. Entrances animate opacity + translateY + scale together; stagger
  3–6 frames.
- **Voice:** ONE voice throughout, recorded in ONE session (see "Customise this first").
  Before mixing, measure the loudness of every clip — any clip more than about 2 dB off
  the batch average must be re-recorded in the same session. Volume normalisation in the
  mix does not fix a tone change.
- **Brand core:** the viewer is the HERO, the channel is the GUIDE (empathy first, then
  competency with proof points and real numbers). The product is the tool that takes the
  hero to the solution. Never feel like selling. The viewer must finish feeling
  "I understand this now."
- **Pacing:** substantial content (mechanisms, studies, official numbers where relevant);
  the payoff — the single most valuable number or answer — lands in the first 30–60
  seconds. The on-screen image changes with the voice every 3–5 seconds and always
  matches what is being said. A visual change can be a callout card, punch-in/zoom,
  caption change or diagram highlight — not only a new photo. The photo count is decided
  at Stage 5 (Storyboard), never before.

## Product segment — StoryBrand in 8 beats

The product segment sits in the MIDDLE of the video, after educational value and trust
have been earned, with a short CTA reminder at the end. Never open with a hard pitch.
Give it real time and detail — a proper slot, not a rushed mention. Use whatever style,
photo and animation makes it sell clearly.

This segment follows the StoryBrand framework (SB7) by Donald Miller, summarised here in
our own words. The beats, in order:

1. **Character + problem (three levels + one villain).** The viewer is the hero, with one
   want. Name the problem on three levels — external (the tangible problem), internal
   (how it makes them feel — name the emotion plainly; this is what drives a purchase),
   philosophical (why it is just plain wrong). Name ONE villain — the single root cause,
   personified as a frustration (confusion, hidden fees, a penalty, sleepless nights),
   never a competitor by name.
2. **Guide (empathy + competency).** The channel is the guide, never the hero. Empathy
   FIRST ("we know what it feels like…"), then competency — proof points with real
   NUMBERS, never fabricated.
3. **Plan (3 steps).** A concrete 3-step plan — never five — the steps the viewer takes,
   in plain verbs.
4. **Product — what + how + the science.** What the product is, how it works, explained
   with its mechanism and evidence, one point at a time, in spoken order, each with its
   visual. Present vendor claims as "the brand says…" — never a character's personal cure
   or testimonial, never a guaranteed outcome.
5. **Price.** Show the price clearly — the ORIGINAL vendor product photo on one side, a
   BIG price beside it. The product photo is ALWAYS the vendor's original photo — never
   remade by AI, never a wrong-looking product.
6. **Avoid failure (stakes).** Name 2–3 concrete negative consequences if the viewer does
   NOT act — a pinch of salt, not fear-mongering. Only consequences the product genuinely
   helps avoid.
7. **The dream (success + transformation).** Show what life looks like AFTER — let the
   viewer imagine the after-state ("imagine…"). State the transformation explicitly:
   From ____ To ____. This is the dream, not a promise — never a guaranteed result, never
   a cure claim.
8. **CTA (direct + transitional).** Direct CTA — the purchase ask, 2–4 words, imperative,
   with product + price on screen and the link in the description. Transitional CTA — the
   free valuable thing (for example a free checklist) that earns trust. Disclosure in the
   description text only, never spoken.

**Product rules:** one matched product per video; the main product segment is in the middle
plus a short CTA reminder at the end. Say the problem → solution OUT LOUD. After any edit
or remake, CHECK the product looks exactly the same and all text on it is unchanged. Never
use customer photos or testimonials without the vendor's written permission. Product photos
and videos are generated in the DESTINATION ratio (long video 16:9). Write detailed prompts
— lighting, camera, lens, mood, setting, model, composition, colours, style. Never a short
or vague prompt.

## The 6 stages in detail

### 1. Setup

- Start from a copy of your Remotion project template. Never modify the template itself;
  make a new composition per video.
- Audit footage and assets: resolution, fps, codec, duration, audio. Flag variable-frame-
  rate footage and make constant-frame-rate working copies.
- **Word timestamps:** generate captions from real word-level timestamps (for example with
  a local speech-to-text tool such as Whisper). Never use character-proportioned estimates.
- Render a 5-second test with picture and audio, and confirm sync to the frame.

### 2. Rough cut + style

- There is no talking-head cut list. Instead: write the scene-by-scene script first (one
  sentence per scene), then the scene plan. Never change what the script says to fit a
  design.
- Keep the house style in one file (for example `STYLE_GUIDE.md` in the video's asset
  folder). Cite the reference for every rule. Separate what was seen from what was assumed.
- Hard rules: clean educational visuals, high-legibility captions, restrained motion, clear
  diagrams. The story is the message; graphics support, never compete. Every animation
  must explain something or guide the eye. Nothing purely decorative.

### 3. Style test — three stills before anything moves

- Render three stills with real lines from the video: 1) photo + captions, 2) full-screen
  text/number scene, 3) explanatory diagram (for example a count-up chart).
- Captions 2–4 words per line, high contrast, clear of faces.
- Review the stills at phone size, not just laptop size. Do not animate until the stills
  are approved.

### 4. Animation test — 5–10 seconds

- Build a 5–10 second sample from the approved stills: synced captions plus one
  explanatory animation. Every element is an editable Remotion component. Spring or
  ease-out, never linear. Visuals appear 2–3 frames before the word they illustrate.
  Hold text long enough to read.
- Render WITH dialogue so design, motion, caption timing and pacing can be judged
  together. Lock the sample as the master reference: record exact fonts/sizes, easing,
  durations in frames, transitions and caption timing. Every future scene must match
  unless explicitly approved otherwise.

### 5. Storyboard

- Plan every scene before building: time range, spoken words, photo or graphic, animation
  + timing, assets (available or missing), sound cues. The final photo count locks HERE.
- The first 1.5 seconds must hook: strongest line, bold visual, no slow intro. Change
  something on screen every 3–5 seconds. Leave quiet beats between dense sections. Flag
  missing assets before building.

### 6. Final edit, sound, export

- Build the approved scene plan in Remotion, following the style guide and the locked
  sample exactly. Captions come from the corrected transcript on the edited timeline.
  Mark any remaining placeholders clearly.
- **Captions:** rebuild from word timestamps at about 3 words/second. The outgoing caption
  fully fades BEFORE the incoming appears; fade+scale entrances only, no bottom-to-top pop.
  Minimum hold about 1.7 seconds; the last card holds to the end.
- **Callouts:** text pop-ups must hold until readable — minimum about 2.5 seconds by word
  count. A pop-up the viewer cannot finish reading is a defect.
- **Benefits get a visual:** when narration names a benefit, the product slides to one
  side and the benefit's photo appears on the other side (split layout, about 40/60).
- **Features** pop one by one beside the product, in spoken order, each with a leader line
  + dot pointing at the product.
- **Zoom + sparkle:** stronger punch-ins on key beats, zoom-out beats to breathe, native
  sparkles. Do not use a motion library your render environment cannot run — rebuild pops
  natively in Remotion instead.
- **End CTA shows product + price:** when narration says "buy" or "link in description",
  the product photo AND the price must be on screen.

## Render routes

Pick the route that fits your setup. All three are valid; the render itself is SILENT —
narration is mixed in afterwards, never in the Remotion render.

- **Local render:** `npx remotion render` from your project. If your environment blocks the
  stock render (for example a headless-browser navigation block), use a Chrome DevTools
  Protocol pipe script instead.
- **Cloud notebook / free GPU (for example Kaggle or Colab):** package a SLIM staging
  directory (code + photos + fonts + captions only, no audio files), upload it with the
  provider's API or CLI, and render there. Example shape only — fill in your own accounts
  and paths: `render.py --staging <staging-dir> --composition <Composition> --output <path>/render.mp4 --timeout-mins 90`
  First render to finish wins if you run two accounts in parallel. If a render fails, read
  the log tail, fix, and re-run.
- **Your own server / VPS:** copy the same slim package to your server, install dependencies
  there, render with the Remotion CLI, and fetch the finished file back through a file host
  that does not ask the recipient for phone verification. Deliver the finished MP4 file
  itself, never a temporary link that demands verification.

Budget roughly 45–50 minutes for a full 6–7 minute video on a free-CPU cloud route; a
capable server is much faster. Verify the render (frame count, duration, 1280×720) before
mixing audio.

## Sound

- Music 12–18 dB under the dialogue, ducking when the voice speaks; lift only in pauses
  and transitions. Cut music changes on the beat at scene changes. Sound effects only
  where a graphic needs emphasis, felt-not-heard (peak at or below −30 dBFS). No whooshes.
- The music bed must ALWAYS be longer than the dialogue — a bed that ends early leaves a
  silent tail. Check the tail in every mix.
- Default to an in-house synthesised ambient bed (licence-clean) at about 15 dB under
  dialogue. If the video's mood is different (travel, celebration, urgent news), change the
  bed to fit the mood and note the choice + reason in the cue sheet. Never use a track with
  an unverified licence.
- Mix to −14 LUFS integrated, −1 dBTP true peak. Give a cue sheet (timestamp, track/effect,
  purpose).

## Export

- 1280×720, H.264, CRF 17–18, yuv420p, 30 fps, AAC 320k at 48 kHz. Set the frame count
  explicitly (never use a shortest-stream flag, so the end hold stays full).
- Save with an SRT caption file.

## QC — mandatory render → look → fix → re-render loop

Extract frames every ~5 seconds and at every scene boundary, and LOOK at them. Check:
spelling and numbers, safe zones, caption sync to the frame, audio coverage at least 80%,
no silent stretch over 3 seconds, at least 3 spoken-vs-on-screen timestamp checks, no black
frames, end card complete. Also run the review-sheet check: generate the review sheet, cuts
and cover images plus a report, and READ them before the full render. Apply corrections
exactly as noted; change nothing not mentioned. Each version gets a changelog. After every
round, pull the general rule behind each correction into the style guide as Do / Don't
entries with an example, so the same mistake never repeats.

## Compliance checklist (do this for every video)

1. **AI disclosure:** the description carries the line "This video uses AI-generated visuals
   of fictional characters and AI narration." AND the "AI use — Yes" (altered or synthetic
   content) box is ticked in YouTube Studio. The upload API cannot set this tick — do it in
   Studio, signed in with your channel's manager account.
2. **Paid promotion:** tick "includes paid promotion" in Studio for every video with an
   affiliate product, plus the affiliate disclosure on screen and in the description.
3. **No cure/disease claims,** no claims contradicting health authorities, no
   personal-experience claims by the characters.
4. **Education first:** product in the middle, CTA at the end — not a pure ad. Multiple
   products across videos are allowed; each needs its own disclosure.

## What this skill does NOT change

- Your upload route (API upload, never a browser sign-in for uploads).
- The Shorts skill (`shorts-editing`) — different format, same house style, brand core
  and product rules.
- Your product list — one product per video, verified rates and prices only.
