---
name: shorts-editing
description: "Use when making a vertical Short or Reel (9:16, 1080x1920, 62-68 seconds) with a presenter host at the hook and CTA, diagrams in the middle, and one brief product mention at the end. Host on camera only at the start and end; everything else illustrates the words."
---

# Shorts Editing

Make a vertical Short / Reel that hooks in the first second, teaches one clear thing, and
ends with one brief product mention. Long videos use the separate skill `long-video-editing`
— do not mix the two.

## Customise this first

Before using this skill on a real Short, fill in your own values. Everything marked
"default" below is an example you can change.

- **Hosts:** define your own two hosts — see "Define your hosts" in `long-video-editing`.
  The defaults here are placeholders: HOST_FEMALE (female host, around 65, main presenter)
  and HOST_MALE (male co-host, around 67, silent B-roll only).
- **Colours:** navy `#0B1F4B` / gold `#F5B301` (default).
- **Fonts:** Archivo (display) + Inter (body) (default). Bundle the font files locally —
  do not rely on the render machine fetching fonts from the internet.
- **Voice:** pick ONE consistent text-to-speech voice for all narration. Record every
  sentence clip of one Short in ONE session, back to back, same voice, speed and style.
  Never mix two voices in one Short.
- **Render accounts:** choose your own render route (see "Render") and keep your own
  account details in your own private configuration — never in this skill file.

## When to use

Use this skill for every Short / Reel. A Short that breaks any locked rule below is not
shippable. The workflow is the same 6 stages as the long video (setup → style → stills →
animation test → storyboard → final), in the presenter format defined below. The stage
structure is adapted from Zeel Jain's editing workflow — source:
https://zeeljain.com/youtube/editing-with-claude (read it there; do not copy its prompts
verbatim).

## Locked format

### (a) Length — 62–68 seconds, never under 60

Target 62–68 seconds. Under 60 seconds is a defect. 8 scenes is the proven shape for about
63 seconds. Never go under 45 seconds even when testing shorter cuts.

### (b) Visual mix

- **Base style:** brand colours, one continuous global Ken Burns zoom (about 1.00→1.08,
  never resets), a short crossfade (around 14 frames) between photos, platform-logo CTA.
- **Count-up animation** for number-led topics as ONE scene only — never the whole video.
  A count-up clip must start at the fade start (not the scene start) or a blank frame
  appears at the boundary; clamp it to its last frame past its length.
- **Beat-sync:** hero pops and scene cuts land on the music beats; the progress bar pulses
  on every beat.
- **Native pops only.** Do not use a motion library your render environment cannot run —
  rebuild pops natively in Remotion.
- **Fill the frame.** Visuals must fill the frame and feel rich. Check mid-scene frames
  for large empty areas in QC.

### (c) Voice-frame lock (mandatory)

- Write the script SCENE BY SCENE first, one sentence per scene, each sentence saying
  exactly what its scene shows.
- Generate narration as SEPARATE clips, one per sentence, all in the ONE voice, all in ONE
  recording session.
- Measure each clip's real duration and set each scene's duration from its own clip (clip +
  about 0.5 s hold). A sentence's audio must START exactly when its scene starts and must
  NEVER play over a different scene. Each clip lives INSIDE its own scene.
- The CTA line is spoken DURING the CTA scene, never before it. CTA scene max 6 seconds,
  with voice.
- Narration must cover at least 80% of the video, and no silent stretch may exceed 3 seconds.
- **One voice throughout** — a voice change mid-Short is a defect.
- Before mixing, measure the loudness of every clip and re-record any outlier IN THE SAME
  SESSION. Volume normalisation does not fix a tone change.

### (d) Images — minimum 6 DISTINCT photos, one per scene

- One photo per photo scene, no photo reused inside the same video. The count-up scene is
  the only non-photo scene.
- Generate photos directly in 9:16 vertical. Fresh generation first; reuse an existing photo
  only when it truly fits the topic.
- Text is added by script, never by the image generator — never ask the image generator to
  spell words or numbers.

### (e) Captions

- Sentence cards timed to the MEASURED clip boundaries (never character-proportioned
  estimates), with a gold underline sweeping across the clip's measured duration.
  Word-level timestamps may be collected for spot-checks, but do not use them for per-word
  captions if your transcriber collapses spoken numbers (for example "two thousand
  ninety-five" becoming "$2,095") — sentence boundaries are the honest measured unit.
- Captions slow + smooth: the outgoing caption fully fades BEFORE the incoming appears;
  fade+scale entrances only, NO bottom-to-top pop. Callout/text pop-ups hold until readable
  (minimum about 2.5 s).
- Keep key text out of platform UI: top 14%, bottom 35%, sides 6%. Count-up-scene captions
  sit at the BOTTOM, clear of the clip's own title and progress bar.

### (f) Product

- ONE brief product mention at the END (CTA scene) + link in the description, with the
  disclosure in the description text only. Never a hard pitch at the start. The product
  photo is ALWAYS the vendor's ORIGINAL photo (never remade by AI); show the price clearly.
- Even in one brief mention, it carries the StoryBrand beats (see "StoryBrand — Shorts"
  below): problem + villain, guide, plan, product, price, one consequence, dream +
  From → To, direct + transitional CTA.

### (g) QC before posting (mandatory)

- Extract frames every ~5 seconds and at every scene boundary, LOOK at them, and check
  the audio.
- Per-scene volume check: every scene's voice segment must measure narration present, every
  hold-tail must drop to music-only, with the drop landing exactly at each clip's measured end.
- Spot-check at least 3 timestamps that the spoken words match the numbers/text on screen
  at that second.
- Narration coverage at least 80%, no silent stretch over 3 s, CTA spoken during the CTA
  scene, no blank frames at scene boundaries, no caption overlap. Fix and re-render until clean.

## Presenter style

The host appears, speaks, then DISAPPEARS while the voice keeps going over visuals that
EXPLAIN the topic.

- **HOST_FEMALE ONLY, at the START (about 5–6 s, the hook) and at the END (about 5–6 s,
  CTA)** — about 10–11 seconds total host on screen.
- **HOST_MALE: ONE silent B-roll scene only** — side profile, doing an activity, never
  facing the camera, mouth CLOSED, muted, about 4–5 seconds, then the diagram takes over.
  He is B-roll, not a talking head; no lip-sync is needed or wanted. If a clip shows him
  facing camera or speaking, do NOT use it. Everywhere else: no male host, no host photos.
- **During voiceover: NO host photos, NO still images of people, NO person/model photos at
  all.** Show ONLY what the voice is saying — the visuals must illustrate the words
  themselves (the calendar, the cap, the timeline, the comparison, the checklist, the phone
  number) as animated diagrams, charts and count-ups. Whatever the voice says, THAT thing
  appears on screen.
- **Heavy animation, full frame:** kinetic typography, icon pops, transitions, progress
  animations, animated bars/cards.
- **Lip-sync matters whenever the host is on screen:** every host bit MUST be lip-synced
  with a free lip-sync tool (for example MuseTalk). Try your first-choice GPU route first
  (for example a cloud notebook), and a second GPU route in parallel if you have one. First
  VERIFIED clip wins. Watch each host bit: mouth matches words, no splash on lips, no seam,
  no warping, face intact. Never reuse a clip that repeats the hook pose for the CTA — the
  CTA needs its own clip.
- **6-second lip-sync cap:** the host on camera lip-synced for at most 6 seconds in any
  scene — after 6 seconds cut immediately to background/diagrams while the voice continues.
- **Photo-only fallback:** if no host video clip can be made, complete the Short with PHOTOS
  ONLY in this same method — the female host's confident portrait at the hook + CTA, the
  male host's photo as the silent B-roll, diagrams/photos in the middle. A photo-completed
  Short on time beats a perfect Short that never ships.
- **Confident body language:** head high, direct eye contact, hands visible, one deliberate
  gesture per idea, genuine smile (eyes + mouth). Never hands in pockets, crossed arms, hand
  under chin while speaking, or looking down. Never a wave — a wave is a greeting, and the
  CTA is a confident close, not a greeting.
- **Same bones as the long video:** 62–68 seconds, word-timed captions (one idea per scene),
  in-house music bed clearly audible, bottom progress bar only, one brief product mention at
  the end + disclosure in the description, full QC gates before any publish. Stage 3 style
  test (3 stills) and Stage 4 animation test before the full build; Stage 5 storyboard LOCKS
  host-vs-diagram scenes and host-bit timings.
- **Detail rules that keep catching mistakes:** pills/labels are content-sized so text never
  clips; numbers appear TOGETHER as one equation (for example "12 × $209.40 = $2,512.80"),
  never as staggered pops that strand one element alone.

## StoryBrand — Shorts (compressed)

The same StoryBrand framework as the long video (see `long-video-editing`), compressed into
62–68 seconds — one line / one visual per beat, mapped to the scenes. Source: the StoryBrand
framework (SB7) by Donald Miller.

- **Hook (first scene) — CHARACTER + PROBLEM + VILLAIN:** one want, the problem on its
  feeling level (internal — name the emotion plainly), and ONE villain (the root cause,
  personified frustration, never a competitor). The hook line + visual + on-screen text
  carry all three.
- **Middle — GUIDE (empathy + competency) + PLAN (3 steps):** empathy first ("we know what
  it feels like…"), then competency (one proof point, a number). The plan is 3 steps the
  viewer takes, shown as diagrams/cards in the middle scenes — one card per step or one
  spoken line.
- **Product mention (CTA scene) — PRODUCT + PRICE + AVOID FAILURE + DREAM + CTA:** product
  (what + how, one line, "the brand says…"), price (original vendor photo + BIG price),
  ONE concrete consequence if they do not act, the DREAM (after-state in one line,
  "imagine…" + From → To in a few words), direct CTA (purchase ask, 2–4 words) +
  transitional CTA (the free checklist, "link in description"). The product photo is ALWAYS
  the vendor's ORIGINAL photo.

## Hook rules

A hook is 3 layers working together — the VERBAL line + the VISUAL first frame + the
ON-SCREEN text. Viewers decide in about 1.2–1.8 seconds. A sharp line over a flat opening
frame is half a hook; design all three. Spoken hook = one breath, 10–15 words, NO greeting,
start talking immediately, a specific number = pattern interrupt.

**Visual hook rules (every Short's first scene):**

- Medium CLOSE-UP (chest to top of head), camera at eye level, looking DIRECTLY into the
  lens. Looking away or down signals uncertainty and kills authority.
- MOVEMENT in frame 1 — never start sitting still. Step toward the lens, walk in from the
  side, lean in, start mid-gesture (hands never in lap), hold the PROP that is the topic.
  Trim everything before the movement; the first frame IS the movement.
- Face in focus, eyes open, non-neutral expression, subject filling the frame, clean
  background. Never: mid-word mouth shapes, motion blur, wide shots where the host is small.
- One change inside the first second (a cut or a movement).
- On-screen text appears in the first 0.5 seconds.

**Five proven visual hook moves (pick one per Short, avoid repeating the same one twice
in a row):**

1. Top Down — overhead angle, doing an action.
2. Side Sit — slide or sit into the frame from the side, turning to face the camera as you
   begin speaking.
3. Close Turn Out — start very close to the lens, then pivot/step back into the speaking
   position.
4. Swipe Down — a hand wipe downward past the lens to reveal the scene.
5. Sit Back — start tight/close to the lens, then lean back into the seat as you deliver
   the first line.

**Default hook:** close-up lean-in + prop. Medium close-up, direct eye contact, leaning
slightly toward the camera, holding the topic's prop and raising it slightly toward the
camera on the first beat. It combines close-up + eye contact + movement + prop + confident
energy.

**Topic-specific hook prop:** the hook's visual must be built for THIS video's topic — never
reuse another video's hook prop. Before generating any hook clip, name the topic's own object
or number and use THAT as the prop.

**End rule:** the END of a Short needs no hook — normal confident speaking is right (smiling
host bit, open-palm welcome, upright posture — no waving).

**Titles:** every Short gets its own Short-specific title and hook — never reuse the long
video's title verbatim. Write the Short title from the Short's own hook line. A good
first-line shape is a counted list plus one concrete figure (for example "Three numbers you
need") — and the video must deliver exactly that many numbers.

## Render

- Local render, for example:
  `npx remotion render src/index.ts <Composition> <output>.mp4 --codec h264 --crf 17 --overwrite`
  1080×1920, H.264 + AAC, CRF 17.
- If the stock render fails in your environment (for example a headless-browser block), use
  a Chrome DevTools Protocol pipe script, or render on a cloud notebook / free-GPU route
  with the provider's API or CLI. Example shape only — fill in your own accounts and paths:
  `render.py --staging <staging-dir> --composition <Composition> --output <path>/render.mp4 --timeout-mins 90`
  Cloud renders are silent — audio is mixed in locally afterwards.
- Upload to YouTube Shorts AND as a Reel on your Page in the same slot, via the upload API
  (never a browser sign-in). Set the SAME custom thumbnail as the long video on the Reel so
  the feed never shows a black box.

## Compliance checklist (do this for every Short)

1. **AI disclosure:** the description carries the line "This video uses AI-generated visuals
   of fictional characters and AI narration." AND the "AI use — Yes" box is ticked in YouTube
   Studio. The upload API cannot set this tick — do it in Studio, signed in with your
   channel's manager account. For Reels, the same disclosure goes in the caption text.
2. **Paid promotion:** tick "includes paid promotion" in Studio for every Short with an
   affiliate product, plus the affiliate disclosure in the description.
3. **No cure/disease claims,** no claims contradicting health authorities, no
   personal-experience claims by the characters.
4. **Education first:** one brief product mention at the end — not a pure ad.

## What this skill does NOT change

- Your base template files (never edit them).
- The Long Video skill (`long-video-editing`) — different format, same house style, brand
  core and product rules.
- Your product list — one product per video, verified rates and prices only.
