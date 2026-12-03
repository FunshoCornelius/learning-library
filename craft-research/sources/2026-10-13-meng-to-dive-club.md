# Meng To on Dive Club: the moving baseline

- **Video:** "Meng To - Codex superpowers for designers", Dive Club (host Ridd), posted 2026-06-30. 35:43.
- **Link:** https://youtu.be/SznrOQYiahg
- **Read:** 2026-10-13, from YouTube's auto-captions. Thread T17: this is the video the user remembered.
- **Scope of these notes:** only the parts about slop, taste and craft. The interview is mostly about his tool-building workflow; those notes live in `builder-tools/sources/2026-10-13-meng-to-dive-club.md`.
- **Transcript:** not stored. Pull it again with DataForSEO `serp_youtube_video_subtitles_live_advanced`, `video_id: SznrOQYiahg`.

## The moving baseline [12:44]

- A skill is a large prompt, closer to a style guide: which fonts, how to steer the model away from slop.
- His warning: chase the trends and you become slop soon. Today's baseline is Inter, purple gradients and the like, which would have impressed people five years ago. He expects serif fonts and the animations models always reach for to be next.
- "Always be a step ahead" of the baseline, like chess.
- [13:47] The only way to stay ahead is to spend the last 10%.

## The starting point is you [13:47]

- He uses "my memory": everything on his computer from years of work. Fonts he knows, files he made, past Figma designs, past code. He hands those to the model as the starting point.
- His reasoning: when the starting point is you, the output stops being slop, because you're not.
- For people without an archive: take screenshots of what you like and start from those.
- [28:39] About half his prompts reference another chat, page or folder of his own. Starting a new iOS app, he points at the folder of his Mac app. Iterating, he says "make this in the style of that button on that page".

## Product knowledge is the moat [14:51]

- If you don't know your product deeply, someone else will do what you're doing in one prompt three months from now.
- Nobody can rebuild his video editor (Dream Cut) in one prompt, because it holds thousands of iterations and features. He puts it at 10,000+ prompts per project.
- [15:53] His rebuild started from existing open-source video editor libraries. The last 10% is the features no library has: drag and drop, repositioning, small growing dots inspired by Apple. "You will never find something like this in an existing library", because it comes from your own experience of watching good work.
- [18:02] He spends most of his time testing and reporting bugs to the model precisely. Edge cases the model can't find on its own.

## A bigger model needs a bigger prompt [24:22]

- His claim: ask the strongest current model for "a beautiful landing page" and you get the same page an older, cheaper model gives. A short prompt doesn't use the extra intelligence.
- To use it, give it a lot: context, the sections you want, saved preset prompts, the `design.md`, an HTML preview or screenshot of the reference. "Otherwise, there's no point."

## The editor [20:08]

- "The best people are the editors." He sees himself as an editor more than someone who starts from scratch. Same conclusion as Katie Dill's recommendation 3, reached from the solo-builder side.

## How this sits with the other sources

Three sources, three angles, one finding:

- **Qureshi:** slop is low information, because a short prompt puts little in.
- **Meng To:** a stronger model can't fix a short prompt, and your own archive is the information that makes output yours.
- **Katie Dill:** improve your inputs with your point of view and source material.

Meng adds the time dimension, which is what the user remembered. Any taste rule that anyone can install becomes the baseline, and the baseline becomes slop. His answer is the same as the "ours vs general" split in `process.md`: what stays ahead is what only you have (your archive, your product knowledge, your last 10%), not a better list of general rules.

One thing to note about our own setup. The "taste skill" he mentions is a general taste rule set that anyone can install. Several of our installed design skills are the same kind. By our own process they count as general rules: useful for setting a floor, and they will date.

Where I'd push back: "always be a step ahead" still treats taste as a race along the trend line. Racing ahead of the trend is still following it. The more durable move is in the same interview: start from your own work and your own product knowledge, which aren't on the trend line at all.
