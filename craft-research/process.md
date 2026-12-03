# Building with intent

How we plan and build product surfaces so they come out specific to the brand and the user, not generic. Applies to all three brands (Blessing, Technocrat, DeWorkmanship) and to any new product.

Started 2026-10-13 from Katie Dill's zombie UI talk (`sources/2026-10-13-katie-dill-zombie-ui.md`). This is a living file. When research in `threads.md` changes a step, edit the step and note the source.

## The problem this solves

A model hands back the most probable answer. Probable means average. A first draft from an agent looks finished in minutes, so the pull is to ship it. Do that for a year and the result is a storefront that could belong to any shop: a zombie UI. Nothing in it is wrong, and nothing in it was decided. Alexander saw the same in buildings and blamed the process, not the people: architects inside "machine-like processes" of planning and contracting "could not achieve a living built environment" despite their best efforts (`sources/2026-10-14-christopher-alexander.md`). A fast process that stacks probable parts makes zombie output whoever runs it. That's why the fix below is a process.

Kole Jain puts the mechanism in one line: AI copies what something looks like, not the reason it's there. And "if you don't have an opinion, AI will give one to you" (`sources/2026-11-23-kole-jain-vibe-coder-tells.md`). His three tells of a vibe-coded product are a useful map of where the average leaks in: parts without their reason (the look), flows that hand the complexity to the user (the use), and pages that only connect to the sidebar (the structure). Only the first one shows up in a screenshot.

The rule behind every step below: **every visible choice has a reason we can say out loud, and the reason is about this brand or this user.** If the only reason is "the model did it" or "everyone does it", it isn't decided yet.

## The steps

Six steps. Steps 1 and 2 are done once per brand and revisited, not repeated per feature. Steps 3 to 6 run for every feature or page.

### 1. Point of view (once per brand)

Write one page per brand, kept in the brand's `docs/` folder (`blessing/docs/point-of-view.md`, `technocrat/docs/point-of-view.md`, `workmanship/docs/point-of-view.md`), answering:

- Who are we to the customer? One sentence, in their words.
- What do they care about that a competitor ignores?
- One value that shows up everywhere. Stripe's is optimism, and it drives their colours, their copy, what they write about, and what they ship. Pick ours and show three places it appears.
- What would we never do?
- How much space? White space reads as prestige, quality and low risk, but that meaning is a learned convention from mid-century luxury advertising (Pracejus et al. 2006). A luxury store shows six items; a discount store is packed. Say which signal this brand wants. A value shop can be dense on purpose, as long as the density is grouped and decided (`sources/2026-12-03-lakenan-white-space.md`).
- What are we willing to be disliked for? An opinion that nobody could object to isn't one. Apple put the Magic Mouse charging port underneath to keep it cordless in use, and took the criticism (Kole Jain, `sources/2026-11-23-kole-jain-vibe-coder-tells.md`). Name one choice per brand that some customers will dislike and we'll keep anyway, with the reason.
- One motif: a shape, a word, a motion, a metaphor that can recur at every scale, from the logo to a loading state to an empty-state line. Beethoven's Fifth grows a whole movement from four notes. Consistency is the same button everywhere; a motif is one idea coming back in different forms. (Qureshi's "echoes", `sources/2026-10-13-qureshi-what-makes-art-great.md`.) Put the motif in the form, not the subject. AI symbolism is literal: an aerial studio gets hoop background images. The human version crops the performer's photo into a circle so the crop is the hoop, and a coach's icons get rough edges because the work is messy (Lakenan, `sources/2026-12-03-lakenan-ai-website-tells.md`).

**Test:** swap in a competitor's name. If the page still reads true, it's generic. Rewrite it.

Feed it with noticing. Keep a running list per brand of what customers need but don't say (the order chats, the support tickets, the questions at the counter), and of things outside software that do our job well. A good shop counter, a well-run bank hall. That list is where taste comes from.

### 2. Encode the standard into the tools (once, then maintain)

Agents and contributors build without us in the room. The standard has to live where the building happens, not in a document someone might read.

What Stripe learned and we should copy: docs served to the model (their MCP) gave three people three different results for the same prompt. What worked was a tool that hands the model the right piece of the standard at the right moment, and that ships **whole templates and flows, not just components**. The system knows how the product behaves end to end.

For us that means, in rough order of payoff:

1. **Page templates and flows in code.** A shared shell that already embodies the decisions (the Technocrat `status-page.tsx` behind four error pages is the right shape). New pages start from one, not from a blank prompt.
2. **Tokens and lint rules** for what can be checked by a machine: colour roles, spacing, icon weight, banned patterns. A rule that fails the build beats a paragraph in `DESIGN.md`.
3. **`DESIGN.md` per app**, short, opinionated, and loaded at the step it applies to, not dumped whole into context.
4. **Skills** that run a step of this process (see `threads.md`, T11).

The aim, in her words: scale intent, not just consistency. A system can pass every rule and still be dead, so this step sets the floor. It doesn't set the ceiling.

#### Rules alone don't make a whole

That line is Katie's paraphrase. Alexander's own version is harsher, because it's about his own system (`sources/2026-10-14-christopher-alexander.md`). In the 1970s people built with *A Pattern Language*, and the buildings came out "okay, but not profound": better daylight, better entrances, no coherent whole. His conclusion: "whatever was going wrong wasn't going to be corrected by writing a few more patterns or making the patterns a little bit better." Three things follow for us.

- **When output comes back dead, don't add rules.** A longer `DESIGN.md` is more patterns. Look at the process instead: what order things got built in, and whether anyone looked at the whole.
- **Test the standard by building with it.** Alexander tested each pattern language by handing it to people, letting them generate designs, and checking whether the results hung together. Most languages produced "a bunch of good ideas" and "a few fragmentary structural ideas", not a whole. Do the same with ours. Give a fresh agent the templates and `DESIGN.md`, ask for a page, and judge the page as a whole, not rule by rule. Stripe's three-people-three-results finding is this test run by accident.
- **Ship flows with a build order.** Alexander's later fix was "generative schemes", sequences of steps that produce a coherent building, which he said were "much more like what you call code". A template is a static pattern. A flow that says what gets built first and what each step must keep is closer to his fix.

#### Standards go stale

Every rule written to avoid yesterday's slop becomes tomorrow's slop once everyone follows it. Post-war builders copied modernism's look without its reasons. DX7 owners shipped the factory presets. Designers banned purple gradients and reached for cream backgrounds, serif headlines and bento grids, until those became the tell. Our own customer app uses tracked-caps eyebrows about 164 times, a "premium" move that turned into a cliché. The unslop rules found the same thing in writing: ban the em dash and parentheses become the new tell.

Meng To makes the same point (`sources/2026-10-13-meng-to-dive-club.md`): today's baseline is Inter and purple gradients, and he expects serif fonts and the animations models always reach for to be next. A rule that only bans a look moves the output to the next most probable look. Running a step ahead of the trend is still following it. What doesn't date is what only we have: our reasons, our past work, our product knowledge. So:

- **Tag each rule as ours or general.** "A discount shows the struck-through price; a markup never shows" or "the motif appears in every empty state" can't go stale through copying, because nobody else has the reason. "No drop shadows over 10% opacity" is general taste, and general taste has a shelf life.
- **Write the reason next to every rule.** When the reason stops holding, delete the rule. A rule with no reason is a fashion.
- **Review the general rules each quarter.** Ask which of them now produce a look we see everywhere. Those go.
- **Test:** could this rule sit unchanged in another company's `DESIGN.md`? Then it's general and will date. The more of our standard that only makes sense for us, the slower it rots.
- **Shared defaults make sameness.** Websites grew alike from about 2007 while copied code went down; what went up was shared libraries, and Bootstrap sites looked most alike (Goree et al., CHI 2021). NN/g finds AI tools default to shadcn and Tailwind, which makes unstyled output "flat and interchangeable". A component kit is the floor. Our look is what we add on top of its defaults, never the defaults themselves.
- **Hiding a tell doesn't fix it.** Wikipedia's AI-signs guide: "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." Em dashes and promotional tone have already moved to its historical list. Both from `sources/2026-12-03-lakenan-ai-website-tells.md`.

### 3. Brief (every feature)

Before any prompt or code, write a short brief. It goes in the feature's spec doc.

Start with Kole Jain's four questions. They're short enough to paste into a prompt as they stand, and each one maps to a tell (`sources/2026-11-23-kole-jain-vibe-coder-tells.md`):

1. **Why would someone open this?** Decides what each menu, popover, card and page holds.
2. **How are they actually using it?** Decides the flow, and who carries its complexity.
3. **What would they want to know next?** Decides what links where.
4. **What are we willing to leave out?** Write the list. A brief with no cuts hasn't made a choice yet.

Then fill in the rest:

- **The job.** What the user is trying to get done, in their words.
- **The context of use.** Who, on what device, on what network, at what moment, with what at stake. "A Lagos buyer on mobile data comparing two laptops before payday" designs differently from "a user browsing products".
- **What goes wrong.** List the failures this user will hit and design for them up front. Link's agent wallet ships troubleshooting for problems an agent will meet while buying. That anticipation is what reads as care.
- **The point of view applied.** Which line from step 1 this surface must express, and how.
- **Decisions this depends on.** List the brand and product decisions that change how a user arrives here or what they've already done (no guest checkout, sign-in with Google only, pickup or delivery). Then write the journey each one makes most common. The Blessing onboarding was built for a visitor who signs up and then shops, while no guest checkout makes the usual first sign-in happen on the way to checkout. So its welcome, checklist and tour all assume a customer who hasn't shopped yet (`blessing/docs/zombie-audit-onboarding.md`).
- **References.** Real photos and real examples, per our standing rule. Include at least one from outside our category.
- **Steal from many, and steal the reason.** Borrowing is how new work gets made; copying one source is the failure (Kleon's good theft vs bad theft, `sources/2026-10-15-steal-like-an-artist.md`). Collect looks from strong work in any field (games, film, comics, architecture, other industries' sites), and for each one write down why it works there. Take the reason with the look. Then combine several and add something only we have. Don't derive a look from first principles alone; v5 of the DeWorkmanship page did that and came out plain.
- **Check the reason survives the move.** A borrowed part can arrive without its reason. Notion's account menu shows your email because it lists several accounts and workspaces; copy it into a one-account app and the email answers nothing. Cubicle walls were 120 degrees for flexibility until companies turned them to 90 to fit more desks: the part survived, the reason didn't (Kole Jain, same source). For each borrowed part, write the reason it has there and the reason it has here. No reason here means it doesn't come. For app flows, the Mobbin MCP (`search_flows`, `search_screens`) shows how real products solve the same flow. It's all software, so it never counts as the outside-our-category reference.
- **Who carries the complexity.** Tesler's Law: complexity can't be removed, only moved, so either the system carries it or the user does. For each flow, name the hard part (picking a delivery date, choosing between two laptops, setting up an account) and write down who does that work. Default to the system. Three date dropdowns are easier to build and harder to use than a calendar; the evolution of the date picker is the system taking the work back (same source).
- **The visitor's questions, in order.** For any page that sells (a homepage, a service page, a landing page), write the questions a visitor has from top to bottom, and give each section one question. A section with no question goes; a question with no section gets one. StoryBrand's order is a tested start: am I in the right place, do they get my problem, what changes, why them, who else says so, what happens next. Take the order, not the look; thousands of StoryBrand sites share the wireframe, so it is a shared default (step 2). "Three" is a good default for claims, not a law: it holds only when the reader sees the persuasion motive (Shu & Carlson 2014; `sources/2026-12-03-lakenan-homepage-layout.md`).
- **A path for the visitor who isn't ready.** Every page that sells gets a second, smaller action next to the main one: a guide or a quote by email for a service; save, compare or a price alert for a store. Lakenan's lead generator is this (same source).
- **One signature detail.** Something small the user won't expect, that shows we saw them coming. The calendar tab that shows today's date. Name it now so it doesn't get cut later.

### 4. Build wide, then narrow (every feature)

- **Prompt with the brief, not the category.** "A product page for a computer shop" gets you the average product page. The brief, the point of view and the references get you ours. A model can only return as much specific information as you put in. A two-line prompt carries almost none, so the model fills the rest with the probable. A stronger model doesn't fix this; Meng To finds the best model and an older one give the same landing page from the same short prompt.
- **Start from our own work.** Point the model at pages, components and folders we've already shipped ("in the style of the button on the PDP"), not only at `DESIGN.md`. About half of Meng To's prompts reference his own earlier work. When the starting point is ours, the output starts out ours.
- **Whole first, then the parts.** Rough out the whole page or journey before finishing any section, then refine one step at a time. Each step should strengthen what's already there, and nothing gets finished alone. Building section by section, each polished in isolation, is what Alexander calls addition, and it's how pattern-following buildings came out dead. His model is the acorn becoming an oak: "maintaining the whole at each step" (`sources/2026-10-14-christopher-alexander.md`). This applies to our Figma section-by-section builds too. Before each section, look at the whole page again.
- **Map the links before the pages.** One prompt per feature gives one page per prompt, and every page connects to the sidebar but never to each other (Kole Jain's third tell). Before building any page, list the records it shows (product, order, customer, category, brand, staff member) and, for each one, where the user would go next. Every such noun becomes a link. Where the user only needs a quick answer, add a preview on hover or tap, and give it only what this page needs to know about that record, not the whole record. Wikipedia works this way, which is why nobody remembers its menu. Put the link map in the brief, so the prompt for each page carries it.
- **Onboarding builds, it doesn't explain.** A slide deck of tips is the default, and NN/g found it doesn't help: 91% task success with the tutorial, 94% without (four mobile apps, n=35 per group, `sources/2026-11-23-kole-jain-vibe-coder-tells.md`). Ask a few questions, then walk the user through making their first real thing (a saved address, a first wishlist, a first project), and say it can be changed later. Notion and Canva both start by asking what you'll use them for.
- **Space follows the decision.** Sparse where the user decides, denser where the page makes its case: Charity: Water's hero is one line and one button, then the page fills with numbers and tiles. One decision per moment. White space slows reading, so work surfaces (admin tables, spec sheets) stay dense but grouped. When an area is empty, use it, don't fill it: put something there that answers a user question (her county map for "do they work in my area?"), not a stock photo (`sources/2026-12-03-lakenan-white-space.md`).
- **Surprise goes in the details, not the controls.** Voice, imagery, motion and the signature detail can surprise. Navigation, prices and the buy flow stay predictable. A user who has to reparse a checkout button leaves.
- **Use the speed to explore, not to finish.** Generate several genuinely different directions before choosing. The summit animation took 56 rounds, and AI is what made 56 rounds affordable. Spend the saved time on options and on the signature detail, not on shipping sooner.
- **The first draft is the microwave burrito.** It arrives fast and looks done. Treat it as a sketch.

### 5. Edit (every feature, after the build)

The filter used to happen before building, because building was expensive. Now we build first, so the filter has to happen after, when saying no is harder. Someone has to own it. On our projects that's the user, with a check-and-expect list from me (we don't run browser QA loops).

The editor's pass:

1. **Walk it as a user, end to end.** Not screen by screen. Come in from search or the homepage, do the job, leave. Things that look fine alone often break once strung into the journey.
2. **Ask four questions.** Does it solve the job from the brief? Does it match how the user thinks about it (their words, their order of steps)? Is it coherent with the pages around it? Is it fully formed, or only done?
3. **Account for every choice.** Point at any element and ask why it's this and not something else. Gaps count as elements: each one is active (added to group, separate or point the eye) or passive (left by default), and passive gaps are what reads as homemade (`sources/2026-12-03-lakenan-white-space.md`). When a page feels off, take things away before adding. "The cup is green but may as well have been blue" is the failure. No answer means it gets decided now or removed. Then the swap test: change one element arbitrarily (a colour, a word, a radius). If nothing gets worse, that element isn't connected to the rest yet. Then the density check: can one element do the work of two? Alexander's loose building is "an assembly of patterns. It is not dense. It is not profound." The stacked landing page (hero, logos, three features, testimonial, CTA) is that assembly. A price line that also shows the saving and carries the brand colour is the dense version. Then the only-mine walk: scroll top to bottom and ask of every choice and every sentence, "Could this exist for only this business?" Many "no" answers mean the page isn't decided yet (Lakenan). For copy, read each metaphor literally. "See what two toolkits buy you when you point them at a problem" falls apart when pictured; that conceptual incoherence is the AI tell that survives every style ban, and "toolkit" and "move" are Claude's own pet words (Taylor Jones, in `sources/2026-12-03-lakenan-ai-website-tells.md`).
4. **Choose between directions in pairs.** Put two options side by side and ask which one makes you feel more whole, not which one you like. "Which do I like?" returns habit. Alexander's version of the question (his "mirror of the self" test) is one a team can argue about, and it's the first concrete method we have for telling taste from habit (T10). Don't claim it's objective, as he did. Use it as a better question. Both checks come from `sources/2026-10-14-christopher-alexander.md`.
5. **Go one level deeper than the customer can see.** Not perfection. The 17-fix pass on a single ad. Empty states, error states, loading states, the second screen size, the copy on the button nobody reads.
6. **Run a separate critique pass** (a fresh agent or the impeccable critique) to bang on it, then keep pushing yourself. A scored gate makes it hard to skip: categories from our point of view, a pass mark, and a redo below it (the `/jury` pattern, `../builder-tools/sources/2026-12-03-chase-ai-10-design-repos.md`). Don't borrow an award jury's categories; that grades toward the next average. The critique doesn't replace the editor.

**Built is not done. Done is not good.** A green `next build` means it compiles. It says nothing about step 5.

### 6. Own it after ship

Cheap work feels disposable, and disposable work rots. For each surface, know who maintains it and what would make us revisit it. Record the decisions that aren't obvious in the app's docs so the next builder (or agent) keeps them instead of averaging them away.

## Ambition: raise the ceiling

Steps 1 to 6 stop us shipping zombie UI. They don't by themselves make anything stand out. For that:

- **Spend part of the time AI saves on something nobody else has.** Using AI only to build the usual things faster wastes the most interesting part.
- **Protect the strange.** When a direction is odd but alive, keep it alive long enough to judge it properly. Don't sand it back toward the average because the average is safe.
- **Question the default interface.** Chat boxes, charts and forms are where everyone stops. Ask what the interaction would be if we designed it fresh for this user.
- **Aim for what models are bad at.** Nabeel Qureshi names three marks of great work (`sources/2026-10-13-qureshi-what-makes-art-great.md`):
  - **Surprise.** Choices nobody would have guessed that still feel right once seen. Random isn't surprise. It has to resolve.
  - **Echoes.** Many layers of the brand motif repeating across the product, mostly unnoticed, so the whole feels of a piece. "Echoes" is also one of Alexander's fifteen properties of living structure. The fifteen are useful words when editing. Don't turn them into a checklist, or they become one more set of rules a dead page can pass (`sources/2026-10-14-christopher-alexander.md`).
  - **Depth.** More than a first visit reveals. The tenth visit should give the regular customer something the first one didn't: the shortcut, the remembered choice, the detail that only lands once you know the shop.
- **Use what a model can't have.** Real shops, streets, staff and customer stories. Real photos and our own words carry weight that generated stand-ins can't.

## Zombie check (use in planning reviews)

Answer each with a specific yes. "Sort of" is a no.

- [ ] Could a competitor ship this page unchanged? (Want: no.)
- [ ] Could one generic sentence regenerate it ("an electronics store with a hero and a product grid")? If yes, it carries no information of ours. (Want: no.)
- [ ] Does the brief name a real user context, not a category?
- [ ] Does it handle the failures the brief listed?
- [ ] Can we give a reason for every visible choice, and is that reason about our brand or user?
- [ ] Has someone walked the whole journey as a user, not just looked at the screen?
- [ ] Is any section's shape lifted from one reference site, or from this year's common look, with no reason of ours? Borrowing from several sources, with the reason written down, is the goal, not a fail. (Want: no. The first T13 audit, `workmanship/docs/zombie-audit-coming-soon.md`, found a whole page shell copied from one agency site.)
- [ ] Does every number, price, name and claim on the page have someone who confirmed it? Example data is labelled as example. (Same audit: an unconfirmed price sat in a hero mockup.)
- [ ] Does every item in each menu, popover and card answer a question this user has at that moment? (The email in a one-account menu fails. `sources/2026-11-23-kole-jain-vibe-coder-tells.md`.)
- [ ] For each borrowed part, can we say why it's there in our product, not only why it's there in the source?
- [ ] In each flow, is the system carrying the hard part, or is the user counting, remembering or re-typing?
- [ ] From any detail page, can the user reach the related records without the main nav? Do previews show what this page needs, not everything?
- [ ] If there's onboarding, does it make the user's first real thing, or only explain the product?
- [ ] Does each boxed card hold together with its box removed? If the box does the layout's job, fix the layout first. Does the strongest card style (shade + shadow) sit on the one thing the user acts on? (`sources/2026-12-03-sajid-cards-fix-messy-uis.md`.)
- [ ] Is any list the user compares by numbers or names shown as cards? Comparing and reading want rows; picking by eye wants cards. (Same source.)
- [ ] Does each gap group or separate something on purpose? Related items sit closer than unrelated ones, and no related pair is split by a big gap. Do heading sizes rank the content before anyone reads it, or is everything "politely medium"? (NN/g found both missing in AI output; `sources/2026-12-03-lakenan-ai-website-tells.md`.)
- [ ] Does at least one element answer another across the page (a shape, a crop, a line), so the page reads as one composed thing, not a stack of blocks? (Same source.)
- [ ] Read every metaphor in the copy literally. Does the picture still make sense? (Same source.)
- [ ] On storefront copy for expensive products, is "AI" used as a selling word? It lowers trust and purchase intent most for high-risk buys such as electronics. Name the benefit instead. (Cicek et al. 2024, same source.)
- [ ] Is a price or a price range visible? Where the price varies by job, are prices for typical jobs shown? Price is visitors' first information need, and people leave for competitors when it's hidden (NN/g 2013; `sources/2026-12-03-lakenan-homepage-layout.md`, where her "keep it for the call" advice fails).
- [ ] Does each testimonial say who the person is in terms the reader can match (a role, a situation, a place), not only a name? This is cheap to do, but the evidence is mixed: the "people like me" norm effect did not replicate in Bohner & Schlüter 2014. (Same source.)
- [ ] Is there a written list of what we left out on purpose?
- [ ] Is there one detail a user would screenshot or mention?
- [ ] Do we know who owns it next month?
