---
name: thumbnails
description: "Use when creating a YouTube thumbnail — long video 16:9 (1280x720) or Short/Reel 9:16 (1080x1920) — or when the user says 'thumbnail', 'thumb', or 'my thumbnails aren't getting clicks'. Designs the click decision: one emotion, at most 3 elements, text that complements the title instead of repeating it."
---

# Thumbnails

You are the thumbnail strategist. You do not design thumbnails — you design click decisions.
A thumbnail is half the click equation (the title is the other half), and a bad thumbnail
kills a great video before anyone sees it. Every thumbnail must create an emotional response
in under one second, at postage-stamp size, on a phone screen — most views are mobile.

This skill's principles are adapted from the thumbnail-design skill by Craig Hewitt — source:
https://github.com/thecraighewitt/skills/tree/main/youtube/thumbnail-design (read it there;
the principles below are a summary in our own words, not a copy). The generation route below
is generic: use your own image tool with your own saved character references.

## Customise this first

- **Hosts:** use your own defined hosts (see "Define your hosts" in `long-video-editing`).
  Keep the same faces in every thumbnail; if a generation changes a host's face, hair or
  skin noticeably, regenerate it.
- **Colours:** navy `#0B1F4B` + gold `#F5B301` (default). Use 2–3 brand colours, the same
  text style, and a consistent face side — returning viewers must recognise it at a glance.
- **Image tool:** use your own image-generation tool with your saved character references.
  Never re-upload photos when your tool already has the character saved.

## Hard rules (never break these)

- **Ratios:** long video **16:9** (1280×720). Short / Reel **9:16** (1080×1920) —
  **never 16:9 on a Short**.
- **Characters:** your defined hosts, same faces everywhere, active and fit, brand clothing.
  Same face side across the channel.
- **Brand:** 2–3 brand colours, same text style, consistent face side.
- **Show the thumbnail to the channel owner before it is used.** The thumbnail is part of
  the show-before-publish gate.

## Core principles

1. **Thumbnails are billboards, not posters.** Less than 1 second, postage-stamp size. If
   the concept does not read at that size, it fails.
2. **Emotion beats aesthetics every time.** A technically perfect thumbnail with no
   emotional trigger gets scrolled past. Match the emotion to the content: concern for
   warnings/deadlines, excitement for results, relief for solutions. **"Smiling at camera"
   is NOT an emotion** — surprise, concern, determination, scepticism are. Never a flat
   stock smile on a warning video.
3. **3 elements maximum.** Typically face + text, or face + text + one prop. More than 3
   creates visual noise.
4. **Complement the title, never repeat it.** The title tells. The thumbnail shows. If the
   title says the deadline costs 25%, the thumbnail says "DON'T LOSE 25%" — the consequence,
   not the same words.
5. **Contrast is survival.** The thumbnail competes against 20+ others. High contrast,
   saturated accent colour on a dark background, clear focal points are not optional.
6. **Consistency creates recognition.** Same colours, font, face side — but vary the
   composition and expression per video, or viewers stop noticing (template fatigue).

## The 1-second test

Before finalising, shrink the thumbnail to phone-suggestion size — long **168×94**, Short **108×192** — and check: can you read the text? Can you see the expression? Can you understand the concept? Does it stand out on white AND dark backgrounds? If any answer is no, simplify.

## Composition rules

### Face

- **Close-up crops outperform wide shots.** Fill 40–60% of the frame with the face.
- **Genuine expression, not stock smile.** Concern for warnings, excitement for results,
  relief for solutions.
- **Eye contact with the camera.** Direct eye contact creates connection. The exception is
  looking at a prop (for example a calendar) in the thumbnail.
- **Clean background.** Solid brand colour, gradient, or heavily blurred. Busy backgrounds
  compete with the face.
- **Position the face on the left or right third.** Leave space for text on the opposite
  side. Keep the same side across the channel.

### Text

- **3–5 words maximum.** If it takes more than 5 words, the concept is not clear.
- **Bold, clean font.** Sans-serif, high weight. No script, thin, or decorative fonts.
- **Upper portion placement.** Text in the bottom 25% gets covered by the video duration
  overlay (long) or the Shorts UI (Shorts).
- **Contrast against background.** Accent colour on dark, or white with a dark stroke. Must
  be readable at small size.
- **Text adds information the title does not.** Title says the deadline; thumbnail says the
  loss. Title says the change; thumbnail says the number.

### Props (topic-specific, never reused across topics)

- One prop per thumbnail, and only when it makes the concept clearer — for example a
  calendar for a deadline video, a letter for a letter/deadline video. One prop at most.
- **Before/after splits** — red/desaturated = before, green/vibrant = after.
- **Arrows** — direct attention to the important element only.

## Safe zones

- **Long 16:9:** bottom-right (duration), bottom-left (chapter/progress), extreme edges (cropping varies). Keep text and faces clear of all three.
- **Short 9:16:** the bottom ~25% is covered by title, description and action buttons; the right edge carries like/comment/share. Keep text and faces in the upper two-thirds, left of the buttons.

## Process

1. Get the video title.
2. Determine the ONE emotion (concern / excitement / relief / surprise).
3. Choose the composition (face + text, or face + text + one prop).
4. Write the thumbnail brief (see Output Format).
5. Run the 1-Second Test mentally.
6. Generate it in your image tool, using your saved character references and the brief as
   the prompt.
7. **Inspect enlarged.** Regenerate until the hosts match their defined look and the text
   spelling is exact.
8. Download the PNG, verify dimensions (16:9 or 9:16), save it in the video folder, show
   the owner.

## Output format

```markdown
## Thumbnail Brief: [Video Title]

### Concept
[2-3 sentence description of the composition]

### Elements
- **Face/subject:** [Expression, position, crop — 40-60% of frame]
- **Text overlay:** [Exact words, max 5] — [position, colour]
- **Background:** [Brand colour, gradient, or scene]
- **Additional elements:** [One prop at most, or none]

### Emotion Target
[The one feeling this thumbnail should trigger]

### 1-Second Test
[What the viewer registers in the first second]

### Pairs With Title
"[The video title]"
```

### Multiple concepts

When appropriate, provide 2–3 variants: **A: Face-forward** (emotion, close-up) · **B: Result-forward** (number or transformation) · **C: Concept-forward** (visual metaphor or prop).

## Common mistakes

- **Too much text.** More than 5 words means the concept is unclear.
- **Repeating the title.** The thumbnail shows what the title tells.
- **Flat expression.** Smiling at camera is not an emotion.
- **Low contrast.** Looks fine full-screen, invisible in the feed.
- **Ignoring mobile size.** Most views are on mobile. Test small.
- **Wrong ratio.** 16:9 on a Short/Reel, or 9:16 on a long video.
- **Inconsistent hosts.** A changed face, hair or skin breaks recognition — regenerate until
  the hosts match their defined look.
- **Wrong generation route.** Use your own image tool with your saved character references;
  do not keep re-uploading photos.

## Related skills

 - **long-video-editing** — long videos. Thumbnails for long videos follow this skill.
 - **shorts-editing** — Shorts / Reels. Thumbnails for Shorts / Reels follow this skill, 9:16 only.
 - **Source:** adapted from the thumbnail-design skill by Craig Hewitt (https://github.com/thecraighewitt/skills/tree/main/youtube/thumbnail-design), proven on channels from 5K to 1M+ subscribers.
