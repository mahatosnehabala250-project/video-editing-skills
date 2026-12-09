# Video Editing Skills

A set of four AI-agent skills for making YouTube videos and Instagram
carousels end to end: long-form videos, vertical Shorts/Reels, the
thumbnails that get them clicked, and the Instagram carousels that
teach the workflow. Each skill is a `SKILL.md` file — an instruction
set your AI coding agent reads and follows when you ask it to make a
video or a carousel.

## Who this is for

Creators who make educational YouTube videos with a presenter
host, kinetic text and diagrams, and (optionally) one affiliate
product per video. You bring your own hosts, brand, voice and
render accounts; the skills bring the method.

## What's inside

| Skill | What it does |
|---|---|
| `skills/long-video-editing/` | Long-form video (16:9, 1280×720). 6-stage workflow — setup, style, stills, animation test, storyboard, final edit — with kinetic text, a six-beat structure, review-sheet QC, a presenter host only at the hook and CTA, and a StoryBrand product segment in the middle. |
| `skills/shorts-editing/` | Vertical Short / Reel (9:16, 1080×1920, 62–68 seconds, never under 60). 8 scenes, voice-frame lock, host only at hook + CTA, diagrams in the middle, one brief product mention at the end. |
| `skills/thumbnails/` | Thumbnails for both formats (16:9 long, 9:16 Short). One emotion, at most 3 elements, 3–5 words max, text that complements the title instead of repeating it, plus the 1-second phone-size test. |
| `skills/instagram-carousel-post/` | Instagram carousel (4:5, 1080×1350) that teaches an AI video-editing workflow, Zeel-style: reference-first generation, image-generator slides only, branding that follows the post's topic (official logos only, never generator-invented), QC checklist, caption + hashtags, and posting with verification. Includes the brand guideline and a lessons-learned file from the first carousel. |

## How to install

### Option A — manual copy (works everywhere)

Copy a skill folder into your agent's skills folder:

- **Claude Code:** `~/.claude/skills/<skill-name>/`
- **Muse:** your `custom-skills/` folder
- **Other agents using the open skill format:** the agent's
  skills directory (check its docs — the folder layout is the
  same: one folder per skill, containing `SKILL.md`)

Example:

```bash
cp -r skills/long-video-editing ~/.claude/skills/long-video-editing
```

### Option B — one-command install (once published)

After this repo is published on GitHub, install with the
skills CLI (replace `<owner>/<repo>` with the real repo):

```bash
npx skills add <owner>/<repo>
```

Public repos are also picked up automatically by skill
directories such as skills.sh — no separate upload needed.

## How to customise (do this before your first video)

Each skill starts with a "Customise this first" section. The
checklist, in short:

1. **Hosts** — define your own two hosts (female main presenter,
   male silent B-roll co-host). Give them names, ages, looks and
   saved character references in your image tool. The skills use
   `HOST_FEMALE` / `HOST_MALE` placeholders — replace them.
2. **Colours and fonts** — set your brand colours (defaults:
   navy `#0B1F4B` / gold `#F5B301`) and fonts (defaults: Archivo
   + Inter). Bundle font files locally.
3. **Voice** — pick ONE text-to-speech voice and record each
   video's narration in ONE session. Never mix voices.
4. **Render accounts** — choose your render route (local
   Remotion, a cloud notebook / free-GPU route, or your own
   server) and configure your own accounts privately. The
   skills contain placeholder commands only — no real accounts.
5. **Product** — one product per video at most, price and claims
   verified with the vendor before recording.

## How to use

Ask your agent in plain language, for example:

- "Make a long video about [topic] using the long-video-editing
  skill."
- "Make a 65-second Short about [topic] using the
  shorts-editing skill."
- "Make a thumbnail for [video title] using the thumbnails skill."
- "Make an Instagram carousel teaching [workflow] using the
  instagram-carousel-post skill."

The agent reads the matching `SKILL.md` and follows it — including
the stages, the QC loop, and the compliance checklist (AI
disclosure, paid-promotion tick, affiliate disclosure, no
cure/disease claims).

## What this is NOT

- Not a video editor app — these are instructions for an AI
  agent that drives your own editing setup (Remotion, your
  voice tool, your render route).
- Not a guarantee of views — the method is proven in practice,
  but results depend on your topic, title, thumbnail and
  consistency.
- Not financial or medical advice — the skills are built for
  educational content. Keep every video educational first, with
  the product in the middle and the CTA at the end.

## Credits

- **Zeel Jain** — the six-stage editing workflow structure is
  adapted from Zeel's editing method:
  https://zeeljain.com/youtube/editing-with-claude
- **Donald Miller / StoryBrand** — the product-segment framework
  (SB7) is summarised from StoryBrand.
- **Craig Hewitt** — the thumbnail principles are adapted from
  the `thumbnail-design` skill:
  https://github.com/thecraighewitt/skills/tree/main/youtube/thumbnail-design

## License

MIT License — see [LICENSE](LICENSE).
