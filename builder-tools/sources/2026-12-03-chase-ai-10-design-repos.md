# Chase AI: 10 GitHub repos for designing with Claude

- **Video:** "Seriously, Watch This Before You Design Anything With Claude Again", Chase AI, posted 2026-11-29. 10:27.
- **Link:** https://youtu.be/N-vO8lhdxS4
- **Read:** 2026-12-03, from YouTube's auto-captions. Shared by the user to learn from.
- **Sponsor:** SerpApi, about [2:30] to [3:35]. We already pull live YouTube and Google data through DataForSEO, so it adds nothing for us.
- **Bias:** three of the repos are his own (Site Clone, Animate, Blender to Web: all `cth9191`). He also sells a Claude Code course.
- **Transcript:** not stored. Pull it again with DataForSEO `serp_youtube_video_subtitles_live_advanced`, `video_id: N-vO8lhdxS4`.
- **Repos checked 2026-12-03** with `gh api`: all 12 exist. Stars are rounded.

## His definition of slop [0:00]

- Not the 2024 purple gradient. "I just mean the average AI output. That is what AI slop is these days." This matches Katie Dill's zombie UI (`../../craft-research/sources/2026-10-13-katie-dill-zombie-ui.md`).

## 1. The big three anti-slop skills: Impeccable, Taste Skill, Hallmark [0:00 to 2:30]

All three cover the whole design process, not one component. How he picks:

- **Site already built → Impeccable** ([pbakaus/impeccable](https://github.com/pbakaus/impeccable), ~121k stars, Apache-2.0). The reason is the in-browser editor: select a component and see versions A, B, C next to the original. "For someone who kind of needs to see all these design things visually, this is huge." **We have it**, with the live mode set up.
- **New site, want something off the beaten path → Taste Skill** ([Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), ~125k, MIT). "Furthest away from the average output", and strong on big-image heroes. **We have it, current**: `design-taste-frontend` tracks `skills/taste-skill`, and its folder hash matched the repo on 2026-12-03. Twelve other skills we installed from this repo on 2026-07-27 (`gpt-taste`, `stitch-design-taste`, `design-taste-frontend-v1`, `imagegen-frontend-*`, `redesign-existing-projects` and more) point at folders the repo no longer has, so they will not get updates.
- **New site, want templates to pick from → Hallmark** ([Nutlope/hallmark](https://github.com/Nutlope/hallmark), ~66k, MIT). About 50 templates; you can edit after. **Not installed.**

## 2. /awwwards and /jury [3:35]

- [juliobsz/skills](https://github.com/juliobsz/skills) (~1.7k, MIT). `/awwwards` builds an award-style site. `/jury` grades it like the Awwwards panel.
- **The useful idea is the gate:** if the jury scores it below 8/10 across several categories (he does not say whether that is any one or the average), it sends the site back to be rebuilt. "Not just kind of rolling the dice and getting something quote-unquote creative that just really isn't it."

## 3. Site Clone (his) [4:30]

- [cth9191/site-clone](https://github.com/cth9191/site-clone) (~270, MIT). Give it a URL; it breaks the site into base parts and rebuilds it as a template, so Claude works from the real site, not a screenshot. Then edit hero, CTA, footer with your copy.
- He says the point is "to use it as inspiration", not to plagiarise. The repo says "near pixel-identical rebuild".

## 4. React Bits [5:14]

- [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) (~53k, licence listed as NOASSERTION, so read it before shipping). 200+ animated components (buttons, scroll bar, nav), installed through the shadcn MCP.
- Micro-level. All code, so tune intensity, speed and colours to the site, so it "doesn't look like I just grabbed it from some third-party thing".

## 5. Awesome DESIGN.md [5:59]

- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (~132k, MIT). DESIGN.md files scraped from big brands (colours, fonts, spacing). DESIGN.md got popular with Google Stitch.
- His image: it turns a site like Stripe "into a LEGO set". "If you want a website's design language and not the website itself."

## 6. Oil Motion [6:58]

- [oil-oil/oil-motion](https://github.com/oil-oil/oil-motion) (~3.2k, MIT). Scroll-driven and mouse-reactive animation. Give it a video or a set of images and it makes the scroll animation.

## 7. Animate (his) [7:15]

- [cth9191/animate](https://github.com/cth9191/animate) (~2.7k, MIT). Motion made in code: JavaScript draws stills, FFmpeg stitches them, Playwright checks the result looks right. No image or video model.
- Combine with 6: make a code "video", then turn it into a scroll animation with Oil Motion.
- Not the same as our installed `animate` skill, which is Emil Kowalski's (`emilkowalski/skills`).

## 8 and 9. AnyMachine and Blender to Web [8:16]

- [apekshik/anymachine](https://github.com/apekshik/anymachine) (~1.4k, MIT): prompt or reference image → working Blender machine (hinges, legs, hydraulics). Claude drives Blender through the Blender MCP or headless Python.
- [cth9191/blender-to-web](https://github.com/cth9191/blender-to-web) (~230, no licence file, his): Blender model → Three.js on the page. A real 3D object the user can turn and pull apart, not a scroll animation.

## 10. Blueprint [9:26]

- [Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint) (~370, MIT). A floor plan or sketch → a walkable 3D house in Blender. He calls it niche.

## His close [10:00]

- The newest Claude models are good at design on their own, "but there are always some skills ... that just kind of put it over the edge".

## Against our own process

- **Site Clone and Awesome DESIGN.md pull against `../../craft-research/process.md`.** Our zombie check fails a page whose shape is "lifted from one reference site". Our rule is to steal from many sources and write down the reason for each one (`../../craft-research/sources/2026-10-15-steal-like-an-artist.md`). Use them to study one site's parts, or as one item on a swipe board, not as the starting template. *(my reading)*
- **The /jury gate is the strongest idea here.** Step 5 of our process already asks for a separate critique pass. A scored gate with a pass mark and an automatic redo makes that pass hard to skip. The risk: a jury grades against "award-site" taste, which is the next average. Our own point of view must set the categories.
- React Bits, Oil Motion and the Blender tools are parts, not process. Their rule is the same as ours: tune every part to the site, or it reads as bolted on.

## Threads

- B6 and B7 in `../README.md`.
