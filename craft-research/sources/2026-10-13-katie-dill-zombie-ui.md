# Katie Dill (Stripe): zombie UI

- **Talk:** "How to scale intent, quality, and artistry with AI", Lenny and Friends Summit, San Francisco, 2026-09-10. Posted 2026-09-25 on Lenny's Podcast.
- **Link:** https://youtu.be/GLvFTMtw4Jk (21:48)
- **Read:** 2026-10-13, from YouTube's auto-generated English captions. Names below come from those captions, so their spelling is unchecked (see `threads.md`).
- **Transcript:** not kept here. To pull it again, call the DataForSEO tool `serp_youtube_video_subtitles_live_advanced` with `video_id: GLvFTMtw4Jk`, `location_name: United States`, `language_code: en`.

## The argument in one paragraph

The post-war building boom copied modernism's look without its principles, and we got decades of interchangeable "zombie buildings". AI is a second building boom. Three things push it the same way: models return the most probable answer, so the past and the popular; a first draft looks finished long before it is; and work that cheap feels disposable, so nobody owns it. Her four answers: hold a point of view, encode your standards into the tools that build, refuse to confuse done with good, and spend the time AI saves on making something new.

## The three watch points

1. **Probable, not original.** [01:45] A model tells you what has worked and what is in style. It is weak at what is specific to your brand and your user's context. Her example: a Korean barbecue restaurant site that reads like a SaaS landing page.
2. **The temptation of done.** [02:33] The microwave burrito. Ninety seconds from hungry to lunch, so you forgive that it's nearly inedible. A prompt gives you rounded corners and drop shadows in seconds, and that polish hides whether it solves the problem or stands apart from anything.
3. **Disposable work.** [03:21] Easy work gets treated as throwaway. Nobody asks who maintains it.

Together they produce zombie UI: monotonous, vacant, or uncared for.

## What care looks like (her examples)

- [04:09] Grok's animated mascot: personality.
- [04:58] A calendar app whose browser tab shows today's date. Small, and it shows the builder thought about you.
- [04:58] Link's agent wallet ships troubleshooting for problems an AI agent will hit while buying. It anticipates the user's context even when the user is an agent.

## Recommendation 1: have a point of view

- [05:48] "If you don't, AI will give it for you." Define what the brand is to you, what it is to users, who you want to be to them, and what they care about. That becomes your standard.
- When building is spread across many people and agents, ownership gets diffuse and it's easy to hand the decisions to the model.
- Stripe's value is optimism. It shows up in colour, in how they write, in what they write about, and in what they ship for entrepreneurs.
- [06:38] The crit story. A colleague asked "what's the quality standard for something made with AI?" Her answer: the same one. Users don't care how it was made, only whether it's good. That crit ended with 17 fixes to one ad (softer edges, smaller bubbles, a touch more frost). Stripe now uses "Pepsi bubbling" as a verb for that level of finish.
- [07:26] The bar: go one level deeper than the customer can see. Not perfection.
- [08:15] How to build a point of view: get good at noticing. Notice what users need and want, not just what they say. Notice what makes things great or "meh" in the products you use, and in other fields (art, science).

## Recommendation 2: encode your standards into the machine

- [09:05] Humans won't be in every decision. Interfaces get built with no designer present, agents fix things overnight, generative UI gets assembled live for users.
- Old design systems could leave gaps because a designer in the room filled them. New ones must write the decisions down.
- [09:57] "The object of design is no longer the screen. It is the system itself."
- Gutenberg cut about 290 distinct characters (widths, abbreviations, ligatures), not 52, so justified text wouldn't get rivers of white space. The system was extensible and opinionated enough that machine output read as handmade.
- [10:45] "The old system scaled consistency, but the new system needs to scale intent."
- Stripe's path, and the most practical part of the talk:
  - First try: an MCP server over their design docs. Not specific enough. Three people with the same prompt got three different results.
  - Now: a CLI built on the design system. It feeds the AI the right docs at the right step (to avoid context rot), and it lives where builders already work.
  - [11:33] The big change: it ships full templates and flows, not just components and atoms. The system knows how the product is meant to behave as a whole. Far more opinionated than before.
- She calls this the baseline, not the goal, and quotes Christopher Alexander: a system "can satisfy every rule and still be dead".
  - **Correction (2026-10-14, T2):** those words aren't in Alexander's writing as far as I can find. The idea is his. Quote his own versions instead, listed in `2026-10-14-christopher-alexander.md` section 1.

## Recommendation 3: refuse to confuse done with good

- [12:22] The filter used to be built into the process. Twenty ideas, staff for one, then prune along the way. Now you can build all twenty in a week. Good: you react to real things instead of debating hypotheticals. Bad: all the filtering now happens after the build, when "no" is much harder to say.
- [13:10] So the editor role matters most now. Who looks end to end and asks whether we're building a whole?
- "Unlearn that built means done and that done means good."
- The editor's main move: experience it as a user would. Does it solve the problem? Does it match how the user thinks about it? Is it coherent? Things that look good alone often fall apart once strung into the journey.
- Editing isn't only yes or no. Ask whether it's fully formed and how to push it to complete.
- [13:58] Nabeel Qureshi's essay on great art (spelling from captions, unchecked): unexpected details, deeper meaning under the surface, continuous themes that tie the whole together. These are the things AI is bad at, so they're where the human goes.
- [14:49] What offends about AI slop is the sense the details don't matter: "the cup is green but may as well have been blue". An editor is accountable for every decision, which means every pixel.
- [14:49] The summit's opening animation: a 3D model, animated with AI help. Version 1 was fine and slightly jerky. Version 56 had realism and life. AI made a scene that complex and that many viewpoints affordable, and it still took 56 rounds of scrutiny.

## Recommendation 4: unleash creativity and artistry

- [16:28] AI can manufacture monotony, and it's also the biggest creative catalyst we've had. When everyone can build, standing out gets harder and matters more.
- Today's AI interfaces (chats, charts, CLIs) are not the peak of interaction design. "It is time to invent new interfaces. It is time to invent new aesthetics." Compare multi-touch, the synthesizer.
- [18:08] Stripe's "Built to Grow" cover: a human marbler made the art, AI tuned colours and lines. Human judgement, scaled by the tool.
- Tactics:
  - **Improve inputs.** Not "a website for my Korean barbecue". Say what you believe, what good is, what you care about. Attach your source material.
  - **Stress outputs.** Don't fall for the burrito. Push one step further, and use adversarial agents to critique, while you keep pushing too.
- [18:56] The hard part is culture. Cookie-cutter patterns are safe. If you lead a team, don't just say "use AI", give them room to explore. "Protect the strange."
- [19:45] AI lowers the cost to make things. Spend some of the savings on making something special. Using it only to make the same things faster wastes the interesting part. "Raise the ceiling, not just the floor."

## Close

- [20:34] Ruskin on Gothic architecture: no two buildings alike, not even two columns. Each detail shows the hand and mind of its maker.
- Users aren't impressed that you animated something with three.js in 30 minutes. They're impressed when you solve their problem and when small touches show you saw their needs coming.

## My read

The talk is strongest on recommendation 2 and 3, because those have a mechanism. "Have a point of view" and "be creative" are true but easy to nod at. The Stripe CLI detail is the one to steal: their docs-over-MCP attempt failed the same way a long DESIGN.md fails us, and what fixed it was shipping templates and whole flows, not more prose. The editor point lands hard for us too. We build fast with agents and a page is "done" when `next build` is green, which is exactly the built-means-done mistake she describes.

What she skips: how to tell taste from habit, and what an editor does when the deadline says ship. Both go in `threads.md`.
