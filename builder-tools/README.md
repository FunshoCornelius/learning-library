# Builder tools

How we build our own tools and workflows around agents: local knowledge bases, saved prompts, and how we talk to models. Separate from `craft-research/`, which is about what we build. This track is about how we build it.

Started 2026-10-13 from Meng To's Dive Club interview. Not urgent. Pick it up when a workflow pain is worth fixing.

## Files

| Path | What it holds |
| --- | --- |
| `sources/` | One notes file per thing read or watched, dated. Notes and short quotes only. |

## Threads

Status is `open`, `in progress`, `done` or `dropped`. Put findings in `sources/<date>-<slug>.md` and log the session below.

| ID | Thread | Why it matters to us | Status |
| --- | --- | --- | --- |
| B1 | What tool would we build first? Our `docs/` folders, work log, decks and memory are already a local markdown base that agents read and write. Find the repeated pain that a small UI over it would fix. | Meng's point is that building the tool shows you new ways to work. We have the data layer already. | open |
| B2 | A preset prompt library: saved, named prompts for jobs we repeat (product photo cleanup, hero comps, standup deck slides, Figma handover). | Reusable presets turn one good result into a repeatable one, and they hold our own taste instead of a generic skill's. | open |
| B3 | Inputs beyond typing: screenshots with annotations, voice, and video for motion ("how should I prompt this animation?"). | The model gets more of what we mean per minute of effort. | open |
| B4 | What goes where: `DESIGN.md` (start of a project), `CLAUDE.md` (thin, read every turn), memory ("remember this" for project patterns). Write our own rule down. | We already do this without a stated rule, so things land in the wrong place. | open |
| B5 | Image-model-first UI exploration, then screenshot to HTML. Compare with our `imagegen-frontend-*` skills and Figma-first flow. | Fast way to explore several directions before code, which is step 4 of the craft process. | open |
| B6 | A scored critique gate like `/jury` (juliobsz/skills): read how it scores, then write our own version with categories from each brand's point of view, a pass mark and an automatic redo. | Makes step 5 of the craft process hard to skip, without grading toward award-site taste. | open |
| B7 | Refresh and compare our design skills: Taste Skill is current; the 12 skills from its old layout were removed 2026-12-03 (backup with the old lock file in `~/.agents/skills-removed/2026-12-03/`); try Hallmark once (installed 2026-12-03, commit `04977e1`, `-g`; `sloplint.mjs` runs, with `--render` since `puppeteer-core` 26.0.0 went in globally; it triggers on any new build, so it competes with `impeccable` and `design-taste-frontend`); decide whether React Bits (check its licence) or Oil Motion fits a real page. | Out-of-date skills give out-of-date output; more skills than we use is noise. | open |

## Session log

- **2026-10-13.** Split off from craft research. Wrote `sources/2026-10-13-meng-to-dive-club.md` and threads B1 to B5.
- **2026-12-03.** Moved into the learning library. Watched Chase AI's 10 design repos for Claude (captions via DataForSEO); checked all 12 repos with `gh api`. Notes in `sources/2026-12-03-chase-ai-10-design-repos.md`. Craft `process.md` step 5 gained the scored-gate idea. Added B6 (our own jury gate) and B7 (refresh design skills).
- **2026-12-03.** Watched Griffin Wooldridge, 6 UI libraries (captions). Checked BoardUI (MIT; its `init` swaps font, icons and primitives) and Animate UI (MIT + Commons Clause). Used for Pricewire: pick parts, keep our stack, own look in the Blessing tone. Notes in `sources/2026-12-03-griffin-wooldridge-6-ui-libraries.md`.
