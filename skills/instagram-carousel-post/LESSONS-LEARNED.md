# Lessons Learned — Muse Carousel (Zeel-style, 9 Dec 2026)

Every mistake made while building the 10-slide Instagram carousel for
@mrinmoy_455 (posted 9 Dec 2026, media 17960017749277335). Read this
before making the next carousel. Do not repeat any of these.

## 1. NEVER build slides with PIL / self-editing
- The user called the PIL-built slides the worst, cheap-looking,
  "khud edit kiya lagta hai". PIL carousels (final/ and final-v3/) were
  rejected outright.
- RULE: slides are made ONLY with the image generator. No PIL slide
  building, no PIL text patching on generated slides.

## 2. Never patch text with PIL
- Tried covering "Claude" with "Muse" using PIL on Step 4/6. Coordinates
  were wrong, text overlapped, both images got worse. Deleted the files.
- RULE: if text is wrong, regenerate the slide. Never patch.

## 3. Image-generator edit does NOT fix a copied word
- Asked the generator to edit Step 4 changing only "Claude" to "Muse".
  Result still said "Ask Claude". One more edit attempt, same result.
- RULE: do not waste turns on edit-to-fix-word. Regenerate from scratch.

## 4. A reference image copies its text verbatim — including "Claude"
- Passing Zeel's original slide as reference made the generator copy
  "Claude" into Step 4 and Step 6 three times, despite explicit
  "write Muse, never Claude" instructions in the prompt.
- FIX THAT WORKED: generate WITH the Zeel reference AND repeat the exact
  Muse sentence in the prompt ("The body text must read 'Ask Muse to
  create…'"), plus "The word Claude must not appear anywhere".
  That produced v6, which was correct.
- RULE: when using a reference image, always quote the exact replacement
  sentence in the prompt. Never trust "replace X with Y" alone.

## 5. Do not simplify Zeel's content
- v2 slides dropped content: Step 1 had only 2–3 items instead of 4,
  Step 2 missed items, Step 4 was "easy work". User: "step one to tum
  ekdum lazy ki tarah kiye ho".
- RULE: include EVERY panel, chip, bullet and footer line from the
  original step. Lazy = rejected.

## 6. Do not copy Zeel's mistakes
- Zeel's Step 5 and Step 6 footers repeat the Step 4 footer line — her
  copy-paste error. We did NOT copy it (Step 5 footer: "Storyboard locks
  everything.").
- RULE: copy the layout and content, not the errors.

## 7. Claude branding must never appear where Muse belongs
- Mistakes made: orange starburst/monsters, "Claude Code" on the setup
  slide, Meta infinity logo used instead of the Muse "m", "Ask Claude"
  in body text.
- RULE: Muse = lowercase blue handwritten "m" (#0081FB gradient), blue
  only accent, never orange. See INSTAGRAM-BRAND-GUIDELINE.md.

## 8. Presenter rules (the user)
- NEVER a blazer/coat — maroon polo t-shirt only.
- Natural face-to-body proportion — he is slim/healthy (see full-body
  cricket photos 9 Dec 2026). Never an oversized face.
- Cover v2 flaw: handle still read @zeeeljain. Always QC the handle.

## 9. Check every face is the user
- Step 3 first version showed a different man's face in all three
  frames. Regenerated with the user's photo as identity reference.
- RULE: visual-QC every face on every slide before showing the user.

## 10. Step 3 identification error
- First said Zeel's Step 3 talking-head frame was Zeel herself. Wrong:
  it is a sample man / 3D grey character, not Zeel. Corrected only after
  downloading and visually comparing the original.
- RULE: verify a person in a reference image by looking at it, never
  guess from the caption summary.

## 11. Text clipping
- Step 4 v6: "animations" clipped to "animati" at the right edge;
  "Step 4:" and "Muse" rendered blue instead of brown. User accepted it
  as a small mistake, but it should have been caught in QC.
- RULE: QC reads every word on every slide, including edges, before
  delivery. List flaws honestly instead of hiding them.

## 12. Caption said "Link in bio" but bio had no link
- The carousel was posted before any bio link existed.
- RULE: add the bio link BEFORE posting, never after.

## 13. No music on the post
- post-feed (instagram-cli) has NO music/audio flag. Music on a carousel
  can only be added in the Instagram app at posting time. A published
  post cannot be edited to add music.
- RULE: decide music BEFORE posting. If music matters, post from the
  app, or make the next one a Reel (video + audio). Never promise music
  from the CLI route.

## 14. Privacy: day-job colleagues must not see the side business
- The user works a day job and does not want colleagues to know about his
  side work. He declined a business bio link for this reason.
- RULE: no business/side-work links on personal profiles unless he
  explicitly approves. Bio framing = learner/explorer ("Building with
  AI, in public"), never "for small businesses".

## 15. Bio changes need his pick first
- A bio rewrite was sent for approval without showing options first and
  was declined. Showing 3 options (A/B/C) first worked — he picked C.
- RULE: propose bio options in chat, change only after he picks one.

## 16. Voice-typed messages get misread — confirm before generating
- Misread Gujarati/Hindi voice text twice (Jolly/crown confusion) and
  asked the wrong thing. Cost turns and trust.
- RULE: if a voice-typed message is ambiguous, ask with tap-options
  (one short question, named choices) BEFORE generating anything.

## 17. Work with automation and code, not manual revision
- User instruction 9 Dec 2026: do video-editing work with automation
  and coding, not by hand-revising everything one by one.
- RULE: batch/generate via scripts and prompts, QC in a loop, do not
  hand-edit slides.

## 18. Branding follows the topic — use the OFFICIAL logo and mascot
- The "Let Muse" post wrongly carried Claude text/photos because the
  reference was a Claude post. Lesson: the brand in the slides must
  match the post's own topic, never the reference post's brand.
- RULE: for any brand/company (Muse, Claude, or anything else),
  download its OFFICIAL logo/image from Chrome (official site) and use
  that exact file — never a generic or generator-invented logo. If the
  brand has an official character/mascot (Muse → Jolly), use its photo
  too. Verify the logo visually before using it, and save it in the
  brand folder for reuse.
