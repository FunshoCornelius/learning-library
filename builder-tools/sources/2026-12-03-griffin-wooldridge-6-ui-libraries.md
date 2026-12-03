# Griffin Wooldridge: 6 UI libraries that make AI designs look custom

- **Video:** "6 UI Libraries That Make AI Designs Look Custom", Griffin Wooldridge, posted 2026-12-03. 6:45.
- **Link:** https://youtu.be/EDSh-qFHUQA
- **Read:** 2026-12-03, from YouTube's auto-captions. Shared by the user to pick component libraries for the Pricewire dashboard.
- **Sponsor:** Mobbin, about [2:45] to [3:21] and again at the end. We already have the Mobbin MCP connected.
- **Part 1** (shadcn, Radix, Base UI) is a separate video: https://youtu.be/zsCGS-Yzjnw. Not read.
- **Transcript:** not stored. Pull it again with DataForSEO `serp_youtube_video_subtitles_live_advanced`, `video_id: EDSh-qFHUQA`.

## The claim [0:00]

"When AI designs every component and section on its own from scratch, the whole thing usually turns out to be complete slop." His fix: specialised libraries for the parts, so the agent does not invent every component.

*(my reading)* This is the opposite risk to our process note on shared defaults (`../../craft-research/process.md`, step 2, "Shared defaults make sameness"). A library raises the floor and also makes products look alike. It helps only for the parts where sameness is fine (a data table, a switch), not for the parts that carry the brand.

## The six, with what I checked

| Library | What it is, per the video | Checked 2026-12-03 | Fit for us |
| --- | --- | --- | --- |
| **BoardUI** [0:34] | Dashboards and AI products. "19 beautifully designed charts" and "over 100 components", shadcn-style copy and paste, a free MCP server, some paid templates | boardui.com: 105 components, 19 chart cards, 10 Pro templates, Tailwind v4. GitHub `BoardUI/boardui`: **MIT**, ~1.4k stars, pushed 2026-11-26. `npx boardui@latest init` installs `react-aria-components`, `tailwind-merge` and `@remixicon/react`, writes its own theme, and expects **Inter**. MCP: `npx -y boardui@latest mcp` | Good for dashboard parts (data table, sidebar, chart cards). Do not run `init` in an app that already has its own primitives, icons and font |
| **Bencho** [1:14] | Playful drag, swipe, hold and fling interactions, some with sound made in the browser. ~40 free blocks, paid tier with MCP | Not checked | Personality for consumer UI, not a work tool |
| **React Bits** [1:58] | Animated type, cards, backgrounds. Free. "Be selective": "too many effects can quickly become distracting" | Not checked (licence open in builder thread B7) | Landing pages only |
| **Animate UI** [3:21] | Motion for everyday controls: tabs, buttons, accordions, dropdowns, toggles, sidebar. Works with shadcn, free | animate-ui.com: animated drop-in primitives for **Radix**, Base UI and React Aria, built with Motion; swap the import. GitHub `imskyleen/animate-ui`: ~5.2k stars, pushed 2026-11-30. Licence is **MIT + Commons Clause**: free to use inside an app, even commercially; not free to sell or redistribute the components themselves. The video's "completely free and open source" is not quite right | Good for any Radix app. Check the Commons Clause before using it in something we sell as a component kit |
| **Skiper UI** [4:07] | Crafted, visually distinctive cards, galleries, navigation, transitions. Many top parts paid | Not checked | Marketing pages |
| **affectUI** [4:46] | Components for AI agents: an "autonomy dial", rewinding agent actions, multi-agent views, human approvals | Not checked | Only for agent products |

## How he combines them [5:37]

1. Mobbin first, "to find references for the layout and user flows". "The structure comes from apps that already work, and the polish comes from the libraries."
2. Then pick libraries by what you build: BoardUI for dashboards, Animate UI for everyday interactions, the rest for "visually distinctive moments".
3. "The key is to use these libraries selectively, so the entire product still feels cohesive rather than like a collection of unrelated components."

*(my reading)* Point 3 is Alexander's "a bunch of good ideas" without a whole (`../../craft-research/sources/2026-10-14-christopher-alexander.md`). Six libraries in one product is the assembly he warns about. One base system, plus parts taken from a library and restyled to it, keeps the whole.

## What we did with it

- Pricewire (2026-12-03): the user wants the Blessing brand **tone** and a dashboard feel, but "I don't mean they should look alike": Pricewire keeps its own look. They chose to **pick parts and keep our stack** (Radix, shadcn-style, Solar icons). BoardUI is a source for the data table, sidebar and chart cards, restyled to Pricewire's own tokens; no `boardui init`. Animate UI for tab, switch and sidebar motion.
- Lesson for briefs: "fit our brand" can mean tone (voice, quality, colour family) or look (the same screens). Ask which before building.
