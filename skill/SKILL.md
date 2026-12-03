---
name: learning-library
description: The user's personal learning library at ~/learning-library (private GitHub repo FunshoCornelius/learning-library). Use when the user shares a video, talk, article, thread or reference "to learn from", asks to store or document what was learned, asks what we learned before about a topic, or plans UI/design or agent-workflow work where past learnings apply (craft-research/process.md, zombie check).
---

# Learning library

The library lives at `~/learning-library`. It is a git repo; the remote is the private GitHub repo `FunshoCornelius/learning-library`.

## Before you start

1. If `~/learning-library` is missing, run `gh repo clone FunshoCornelius/learning-library ~/learning-library`.
2. Run `git -C ~/learning-library pull --ff-only`, so you build on the latest notes from other machines.
3. Read `~/learning-library/README.md`. It has the layout, the add-a-resource steps and the index.

## When the user shares a resource

Follow "Add a resource" in the README. The key rules:

- Read or watch all of it before you write. For YouTube, pull captions with DataForSEO `serp_youtube_video_subtitles_live_advanced`. Captions have no pictures, so mark anything you inferred as *(my reading)*.
- One notes file per resource in `<track>/sources/`, with link, dates, timestamps and short quotes. No full transcripts.
- If a point changes how we work, edit the track's `process.md` and cite the note.
- Update the track's threads, the track's session log and the index in the top `README.md`.
- Commit with a short message such as `Add notes: <author>, <title>` and push. The repo is private, so pushing needs no extra approval.

## When planning design or workflow work

Read `craft-research/process.md` (and its zombie check) or `builder-tools/README.md`, and apply what fits. Cite the note you used.

## Project-specific work stays in the project

Audits of a real product, brand points of view and briefs belong in that project's own `docs/`. Only general learnings and the process go here.
