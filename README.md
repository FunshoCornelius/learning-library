# Learning library

Notes on the videos, talks, articles and references I share to learn from, and the working process they feed. One place, versioned, usable from any project or machine.

## Layout

| Path | What it holds |
| --- | --- |
| `craft-research/` | What we build and how good it is: design craft, anti-"zombie UI", UI patterns. `process.md` is the output; `threads.md` is the open questions; `README.md` has the session log. |
| `builder-tools/` | How we build: our own tools, prompts, agent workflow. Threads and log in its `README.md`. |
| `*/sources/` | One notes file per resource, named `<yyyy-mm-dd>-<author>-<slug>.md`. Images under `sources/img/<date>-<slug>/`. |
| `skill/SKILL.md` | The agent skill that reads and updates this library. |

Add a new track folder (same shape: `README.md`, `sources/`) only when a resource fits neither track.

## Add a resource

1. Read or watch the whole thing. For YouTube, pull the captions with DataForSEO `serp_youtube_video_subtitles_live_advanced` (`video_id`, `location_name: "United States"`, `language_code: "en"`, `subtitles_language: "en"`).
2. Write `<track>/sources/<date>-<author>-<slug>.md`. Start with link, author, publish date, read date, length, and how it was read (captions, full text, summary). Mark sponsors.
3. Put a timestamp or section on each point. Notes and short quotes only. Do not store full transcripts.
4. Mark anything you inferred and did not see as *(my reading)*. Check claims that carry numbers.
5. If a point changes how we work, edit the track's `process.md` (or `README.md`) and cite the source file.
6. Add open questions to the track's threads. Add a line to the track's session log and a row to the index below.
7. Commit and push.

## Index

| Date read | Source | Track | Notes |
| --- | --- | --- | --- |
| 2026-10-13 | Katie Dill (Stripe), zombie UI talk ([video](https://youtu.be/GLvFTMtw4Jk)) | craft | [notes](craft-research/sources/2026-10-13-katie-dill-zombie-ui.md) |
| 2026-10-13 | Meng To on Dive Club, the moving baseline ([video](https://youtu.be/SznrOQYiahg)) | craft | [notes](craft-research/sources/2026-10-13-meng-to-dive-club.md) |
| 2026-10-13 | Meng To on Dive Club, building your own tools (same video) | builder | [notes](builder-tools/sources/2026-10-13-meng-to-dive-club.md) |
| 2026-10-13 | Nabeel Qureshi, "What Makes Art Great?" ([essay](https://nabeelqu.co/what-makes-art-great)) | craft | [notes](craft-research/sources/2026-10-13-qureshi-what-makes-art-great.md) |
| 2026-10-14 | Christopher Alexander, why a rule-following system can still be dead | craft | [notes](craft-research/sources/2026-10-14-christopher-alexander.md) |
| 2026-10-14 | Operational transparency research (Buell and others) | craft | [notes](craft-research/sources/2026-10-14-operational-transparency.md) |
| 2026-10-15 | Austin Kleon, *Steal Like an Artist* | craft | [notes](craft-research/sources/2026-10-15-steal-like-an-artist.md) |
| 2026-11-23 | Kole Jain, "Why everyone can tell you're a vibe coder" ([video](https://youtu.be/NHOCPS1G1xw)) | craft | [notes](craft-research/sources/2026-11-23-kole-jain-vibe-coder-tells.md) |
| 2026-11-25 | Dashboard sidebars: Apple, NN/g, Fluent 2, Carbon, Primer, Material, shadcn, Linear | craft | [notes](craft-research/sources/2026-11-25-dashboard-sidebars.md) |
| 2026-11-25 | Pre-order flow references: GOV.UK, NN/g status trackers, Baymard | craft | [notes](craft-research/sources/2026-11-25-preorder-flow-references.md) |
| 2026-12-03 | Sajid, "The Easy Way to Fix Messy UIs" ([video](https://youtu.be/FAGDMbL5SHQ)) | craft | [notes](craft-research/sources/2026-12-03-sajid-cards-fix-messy-uis.md) |
| 2026-12-03 | Jennie Lakenan, "What Gives AI-Generated Websites Away?" ([video](https://youtu.be/eqrWkPWr8d0)) and the 12 sources she cites | craft | [notes](craft-research/sources/2026-12-03-lakenan-ai-website-tells.md) |
| 2026-12-03 | Jennie Lakenan, white space has four jobs ([video](https://youtu.be/SJI-vAgW_m4)) and its sources | craft | [notes](craft-research/sources/2026-12-03-lakenan-white-space.md) |
| 2026-12-03 | Jennie Lakenan, homepage layout ([video](https://youtu.be/UujL8SANUis)), checked against StoryBrand, NN/g and the research behind her claims | craft | [notes](craft-research/sources/2026-12-03-lakenan-homepage-layout.md) |
| 2026-12-03 | Chase AI, 10 GitHub repos for designing with Claude ([video](https://youtu.be/N-vO8lhdxS4)) | builder | [notes](builder-tools/sources/2026-12-03-chase-ai-10-design-repos.md) |
| 2026-12-03 | Griffin Wooldridge, 6 UI libraries that make AI designs look custom ([video](https://youtu.be/EDSh-qFHUQA)), BoardUI and Animate UI licences checked | builder | [notes](builder-tools/sources/2026-12-03-griffin-wooldridge-6-ui-libraries.md) |
| 2026-12-11 | Promo video for a website: Google ABCDs, NN/g video usability, Meta sound-off, Wistia length data, Schwartz's awareness stages, reference galleries | craft | [notes](craft-research/sources/2026-12-11-promo-video-copy-references.md) |

## Set up on a new machine

```sh
gh repo clone FunshoCornelius/learning-library ~/learning-library
# Windows (cmd): link the skill so Claude Code and other agents find it
mklink /J %USERPROFILE%\.agents\skills\learning-library %USERPROFILE%\learning-library\skill
mklink /J %USERPROFILE%\.claude\skills\learning-library %USERPROFILE%\.agents\skills\learning-library
# macOS/Linux
ln -s ~/learning-library/skill ~/.claude/skills/learning-library
```
