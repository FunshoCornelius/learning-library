# Meng To on Dive Club: building your own tools

- **Video:** "Meng To - Codex superpowers for designers", Dive Club (host Ridd), posted 2026-06-30. 35:43.
- **Link:** https://youtu.be/SznrOQYiahg
- **Read:** 2026-10-13, from YouTube's auto-captions.
- **Scope:** the workflow and tool-building parts. The slop and taste parts are in `craft-research/sources/2026-10-13-meng-to-dive-club.md`.
- **Caveat:** model and product names (GPT 5.5, Composer 2.5, GPT Image 2, Fable 5, Mythos) are as he said them in June 2026, through auto-captions. His model rankings will date fastest.

## One workspace for everything [01:04]

- He moved from Cursor to Codex. All his projects live there, including non-code work like podcast prep. He no longer opens Figma to design, only to look at old work.
- He feeds it things he wants to keep: "watch this video, pull the main points, fold in Paul Graham's essays, and apply that philosophy when we write together". That's the same move as this research folder.

## Build your own tools [06:22]

- "Designers have to build their own tools because the tools that we have are never good enough."
- His example is a local Notion clone that runs over markdown files on disk. Files the agent writes show up in the UI. It has drawing on slides, speaker notes and version history.
- Why local: Notion's AI only works online, while agents work best on local files. The host adds that he doesn't want his content trapped in a cloud product.
- [09:31] The payoff he didn't plan for: building the tool shows you new ways to work. Each section of a doc becomes context for image generation, so an image block needs no prompt. A cover image comes from the section it sits in, then turns into a perspective mock-up, then a video, all in one flow.
- [10:38] He works by discovery, not blueprints. For a solo builder, that's the speed advantage.

## Preset prompts [07:26]

- He keeps a UI of preset image prompts gathered over years. One example turns a flat design into a perspective mock-up, which he says lifts it out of slop territory.

## Plugins vs skills [11:42]

- Plugins and integrations are like Figma plugins: deep integrations built by companies (computer use, Granola, Canva, Figma, Remotion for video, Hyperframe, voice and avatar tools). Install the ones that match your own workflow.
- Skills are prompts, often large ones, closer to a style guide.

## Talking to the model [14:51]

- Almost every prompt starts with a screenshot. Codex has a shortcut that sends the active window. Annotating a region beats describing where it is.
- Use your voice. You speak three to five times faster than you type, so you include the details you'd skip when typing.
- A core skill now is describing a bug in exactly the words the model needs.
- He writes 0% of his code now, up from 5% about 18 months earlier.
- The host's habit: if he's watching a loading state, he should be running another agent. Parallel polish passes beat waiting.

## Images first, then HTML [21:12]

- He explores UI with an image model first, then converts the screenshot to HTML. He says most of the 5,000 templates on his site are made this way now.
- The flow: content or PRD, bullet points, then generate a landing page or hero image with a taste skill, then build from it.

## Motion from video [23:46]

- To get an animation right, his team gives the model a video of the motion and asks how to prompt it. The model supplies the vocabulary you lack.
- The host does the same for shaders: he asks Claude to interview him and write the prompt he can't write.

## design.md, agents.md and memory [26:04]

- `design.md` is a designer's style guide, the years of trained instinct, in one file a model can read. Colours, type, spacing, radii, surfaces. He credits Google with pushing the format to standardise accessibility and composition.
- His claim: a strong model uses it well, a weak one doesn't understand it.
- `design.md` matters most at the start of a project. During fast iteration he references specific pages and screenshots instead.
- `agents.md` is read on every prompt, so he keeps it thin. He also calls project-level versions `runbook.md` or `workflow.md`.
- After a good result he tells the agent "remember this", and it saves the pattern to that project's `agents.md`.

## Model choice [31:49]

- Start on medium reasoning (cheaper, faster, good enough), go to extra-high for hard builds. A fast model suits focused single-project work.

## Close [32:53]

- "Endless curiosity" about your own workflow, because it keeps changing and needs attention.
- He says he has never worked this hard or built this much solo. Your editors, designer, coder and assistant are all agents now.

## How it compares to what we already do

We're closer to his setup than it might seem. The BCL `docs/` folders, the work log, the standup decks and the memory files are a local markdown knowledge base that agents read and write, which is the core of his Notion clone. What we don't have is the UI on top, or the presets: saved, named prompts for things we do over and over.

His split of `design.md` (start of project), `agents.md` (thin, every prompt) and "remember this" (project patterns) maps onto our `DESIGN.md`, `CLAUDE.md` and memory files. We do the same thing; he states the rule for what goes where more clearly than we have.
