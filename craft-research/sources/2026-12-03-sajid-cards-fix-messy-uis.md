# Sajid: cards as the easy fix for messy UIs

- **Video:** "The Easy Way to Fix Messy UIs", Sajid (iamsajid.com), posted 2026-12-02. 8:45.
- **Link:** https://youtu.be/FAGDMbL5SHQ
- **Read:** 2026-12-03, from YouTube's auto-captions. Shared by the user to learn from.
- **Limits:** captions only, so I did not see the screens. Where he says "one line of CSS" without naming it, the property below is my reading and is marked *(my reading)*. Check the video before quoting those as his.
- **Transcript:** not stored. Pull it again with DataForSEO `serp_youtube_video_subtitles_live_advanced`, `video_id: FAGDMbL5SHQ`.

## The claim [0:00]

- Three headings, each with a perk and a price. Fonts, colour and hierarchy are good, and it is still hard to process. Add a box and it gets easy.
- "That's all a card is. Everything about one thing grouped together." [0:15]
- His close [8:39]: cards are the easiest way to fix messy UIs, if you know what you are doing.

## Rule 1: if a card needs its box to hold together, fix the layout first [0:20 to 0:47]

- A box makes anything look organised. A list of same-size labels with the same gap still fails inside a box. The box was not fixing anything.
- YouTube needs no boxes. The thumbnail has its own edge, and the text under it has a proper layout, so you still read it as a card.

## What counts as a card [0:49]

- A Figma pop-up has every card style (rounded corners, a different shade, a border, a shadow). Paste it on another page and it means nothing, because it is a menu.
- **Test:** "If a chunk still makes sense on another page, it's a card." A border or a different colour does not make something a card.

## Rule 2: the strongest card goes on the most interactive element [1:09]

- On a busy booking page only two things have a box, and the form is the real card because it is the only thing you use.
- The info box gets a thin border, only to separate it. The form gets a lighter shade and a shadow so it pops out.
- So there are levels of card: border only (separate) < shade + shadow (act here).

## Radius is a brand choice, not a size rule [1:37]

- Vercel uses 6 px on most cards. Stripe uses 8 px on a very wide card. Apple uses 28 px on a tile less than half that width.
- "Bigger cards don't get bigger corners." Sharper reads as serious, rounder as friendly. Pick one that fits the product.

## Nested radius [1:56]

- Same radius on an outer and an inner card leaves an uneven gap at the corners, because the two corner circles have different centres.
- The known formula: **inner radius = outer radius − padding.** It gives one shared centre.
- It breaks on most cards, because padding is usually bigger than the radius. Radius 12, padding 24 → −12 → square corners. (He says "−2" in the captions; the sum is −12.)
- When the gap is big, the eye cannot compare the two corners, so just use what looks right. He tries 8 (Notion) and 12 (common on Airbnb).
- One line does both: `border-radius: max(8px, calc(var(--outer) - var(--pad)));` *(my reading of "max just picks whichever number is bigger")*. Small gaps get the formula; big gaps get the floor.

## Rule 3: pick radius and padding together [3:15]

- A very big radius with small padding makes content poke out of the corner. Big corners eat the space the content sits in.
- **Start with padding at least as big as the radius.**
- Smoother, Apple-icon corners: "a new CSS property". *(My reading: `corner-shape: squircle`. Check browser support before use; it was Chromium-only when last checked.)*

## Optical padding [3:28]

- Equal padding on four sides still looks bigger on top, because each text line sits in a box taller than its letters (line height adds to the padding).
- One line trims the line box to the letters. *(My reading: `text-box: trim-both cap alphabetic`. Check Firefox support.)*

## Rule 4: answer the worry beside the button [3:54]

- Right before a click users get nervous: "Am I paying the second I press this?" Answer it under the button.
- The other worry is hidden fees and taxes later. Answer it in advance.
- Costs one line: "Cancel anytime" on a pricing card, "No card needed" on a sign-up form.
- [4:26] The booking form follows you down the page (`position: sticky`), so the button is there the moment you decide.

## Rule 5: for every field on a browse card, ask if someone would still click without it [4:40]

- Most people design a browse card by shrinking the detail page. Nobody reads all that while comparing six other rooms.
- Delete each field where the answer to "would users still click without this?" is yes.
- Box or no box: adding a box made the photo smaller. Take padding off the photo and keep it on the text. Go further and drop the box: more room for text, and it still reads as a card because the image has its own edge (the YouTube way).

## Browse card details [5:35]

- Let content shrink when it must, but never let the image squash. Always show a placeholder when there is no image or it has not loaded.
- No ratings yet? Do not show 0 and do not hide it. Tell the truth: "New listing".
- An icon on top of a photo (the bookmark) disappears on some images. Use a dark fill with a white edge, or the reverse, or put it in a circle, so it works on the brightest and darkest media.
- You cannot put a button inside a link, and the whole card should be clickable. So the button sits on top of the card, not inside it. *(My reading: the stretched-link pattern. The title link's `::after` covers the card, and the button is a sibling with a higher `z-index`.)*
- [6:19] In a grid, the gap between rows must be bigger than the gap between columns *(my reading; YouTube's grid has the bigger gap between rows)*. He uses exactly double, the same as YouTube.

## Rule 6: a card won't upgrade the design by itself [6:25 to 6:58]

- SaaS stat card: emphasise the one number users want, add context to it, put the rest in a column layout, emphasise those numbers too, add a progress line, then polish with depth and round corners.
- The "before" was also a card, but without design and hierarchy.

## Rule 7: picking with your eyes → cards; comparing numbers or reading names → rows [7:00]

- Find the cheapest flight in a card layout, then in rows. People compare in a column much faster, even if it is less pretty.
- YouTube shows the same videos as a grid when you browse (the thumbnails sell) and as rows when you search (you read titles).
- Ask what the user is doing right now. Spotify does both on one page: you pick an album by its cover and a song by its name.

## Pricing cards [7:36]

- Without a cue you read three prices, then three headings, then the features.
- A filled button on one card says there is one obvious next step. A coloured border marks it as the chosen one. A lighter shade makes it pop. The decision is half made before you read a word.
- Real copy breaks the line-up: one longer description pushes its price and button down. The usual fix, `margin-top: auto`, pushes buttons to the bottom, but it fails when features sit under the button.
- [8:13] **Subgrid** makes all cards share the same rows, so everything lines up. *(Typical code: the parent grid defines the rows; each card sets `display: grid; grid-row: span N; grid-template-rows: subgrid`.)*

## Size sets the reading order [8:20]

- Four same-size blog cards: where do you start? Make one bigger and it says "read me first". His thumbnail uses four cards in different sizes for that reason.
- Bigger cards can also change their layout with the room they get. *(Container queries fit this.)*

## What we take from it

- Two items for the zombie check in `../process.md`: the box test (rule 1) and the strongest-card test (rule 2).
- Thread T21 in `../threads.md`: run the seven rules on our product cards, pricing and stat tiles.
