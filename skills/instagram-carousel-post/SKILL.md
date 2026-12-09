# Instagram Carousel Post — Muse Workflow

**Skill name: instagram-carousel-post.** The repeatable method for making
and posting a Zeel-style Instagram carousel on @mrinmoy_455. Built from
the 9 Dec 2026 carousel (posted, media 17960017749277335). Read
`LESSONS-LEARNED.md` (in this folder) and
`INSTAGRAM-BRAND-GUIDELINE.md` (in this folder)
before starting — every rule below exists because breaking it got a
slide rejected.

## When to use

Any Instagram carousel for @mrinmoy_455: workflow carousels, AI tool
carousels, tips carousels. Do NOT use for Retire Smart (separate channel,
separate rules).

## 0. Draft first, post later

Show the full draft to the user first. Post ONLY after he explicitly
says post. Never post a carousel on your own initiative.

## 1. Reference first

- Get the reference carousel's original images (e.g. from the Instagram
  embed `display_url`s) into `~/workspace/zeel-carousel-draft/<name>-original/`.
- Read every slide visually. Record for each slide: header, step label,
  headline, body text (exact), every panel/chip/bullet, footer.
- Do NOT copy the creator's mistakes (e.g. Zeel's Step 5/6 footer
  repeated the Step 4 footer — her copy-paste error; do not copy it).
- Verify any person in a reference frame by looking at the image, never
  by guessing from a caption summary.

## 2. Generate slides — image generator ONLY

- NEVER build slides with PIL or any self-editing. NEVER patch text with
  PIL. If text is wrong, regenerate the slide.
- Generate with the reference slide as the image input AND the full text
  in the prompt. When the reference contains a word that must change
  (e.g. "Claude" → "Muse"), quote the EXACT replacement sentence in the
  prompt ("The body text must read 'Ask Muse to create…'") and add
  "The word Claude must not appear anywhere". A bare "replace X with Y"
  fails — the generator copies the reference text verbatim.
- Prompt must include: 4:5 portrait, white/cream background, dark brown
  bold all-caps headline, brown body/footer, Muse blue #0081FB accent
  only, no orange, handle @mrinmoy_455, and the full step content —
  EVERY panel, chip, bullet, footer. Never simplify.
- Presenter: maroon polo t-shirt only, never a blazer/coat; natural
  face-to-body proportion; user's photo as identity reference for any
  face. Jolly (muse-brand/jolly-plain.png) sits on the timeline/frame
  where the reference character sat.
- Branding: lowercase blue handwritten "m" only, never the Meta infinity
  logo, never Claude orange/starburst/monsters. See the brand guideline.

### Branding rule — the topic decides the brand (learned 10 Dec 2026)
- Branding always follows the post's topic: a "Let Muse Edit Your
  Video" post uses ONLY Muse branding; a "Let Claude Edit The Video"
  post uses ONLY Claude branding. Never mix two brands in one post.
- For ANY brand/company in a post (Muse, Claude, or anything else):
  download its OFFICIAL logo/image from Chrome (the brand's official
  site — e.g. ai.meta.com/muse — or Wikimedia Commons for the logo
  file) and use that exact file. Never use a generic or
  image-generator-invented logo — the generator invents wrong logos.
- If the brand has an official character/mascot, use its photo too:
  Muse → Jolly (cream furry character, your saved Jolly image (see the brand guideline));
  Claude → no mascot, orange starburst logo only. Same rule for any
  other brand: official mascot photo if one exists, otherwise logo only.
- Verify the downloaded logo visually before using it (shape, colour,
  letter). Save it in the project's brand folder so it is reused next
  time instead of re-downloaded.

## 3. QC every slide (before showing the user)

Read each generated image visually and check:
- [ ] Handle is @mrinmoy_455 (not the reference creator's).
- [ ] The word "Claude" appears nowhere. "Muse" is spelled right.
- [ ] Every word readable, including at the edges (no clipped words
      like "animati").
- [ ] Every face is the user's face.
- [ ] All panels/chips/bullets/footers from the reference are present.
- [ ] Colours: cream/white, dark brown, blue accent only, no orange.
- [ ] No blazer/coat, correct face proportion.
- List flaws honestly to the user instead of hiding them. A small flaw
  he accepts is fine; a hidden flaw is not.

## 4. Normalise for posting

- All slides must be the same aspect ratio. Centre-crop to 4:5 and
  resize to 1080x1350 (script it — automation and code, not manual
  edits). Save to `~/workspace/zeel-carousel-draft/post-final/` as
  `01-…jpg` … `NN-….jpg` in display order.

## 5. Bio link BEFORE posting

- If the caption/CTA says "Link in bio", the bio link must already
  exist. Check with `instagram-cli profile` first.
- Privacy: NO business/side-work links on the personal profile
  unless the user explicitly approves. Bio framing is learner/explorer
  ("Building with AI, in public"), never "for small businesses".

## 6. Music — decide before posting

- `instagram-cli post-feed` has NO music/audio flag. A carousel posted
  via CLI cannot carry music, and a published post cannot gain music
  later.
- If music matters: post from the Instagram app, or make it a Reel.
  Never promise music on the CLI route.

## 7. Caption

- Hook + steps + "Comment MUSE and I'll send you the full workflow on
  GitHub. Link in bio." + hashtags: #Muse #AIVideoEditing #VideoEditing
  #AIWorkflow #Vibecoding #AIAutomation #BuildInPublic #LearnAI
  #ContentCreator #EditingWorkflow. Under 2,200 characters.
- Positioning words: AI programmer, AI video editor, automation, coding.
  Never plain "video editing" alone.

## 8. Post and verify

- Account: @mrinmoy_455, user_fbid 17841406090644758.
- `instagram-cli post-feed --account-id <fbid> --file <01> --file <02> …
  --caption '<caption>'` — files in display order, no retries.
- Verify with `instagram-cli post --account-id <fbid> --id <media_fbid>`
  and confirm media_type carousel + caption before telling the user it
  is live. Report the result only from a successful verification.
- Best posting time: 6–9 PM IST (audience peak).

## 9. After posting

- Record the media ID, date, and final file list in MEMORY.md (carousel
  bullet) and in LESSONS-LEARNED.md if anything new went wrong.
- Reply to "Comment MUSE" comments with the GitHub link only if the user
  asks — never message people on his behalf without his go-ahead.
