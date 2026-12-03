# Kole Jain: the three tells of vibe-coded software

- **Video:** "Why everyone can tell you're a vibe coder", Kole Jain, posted 2026-11-20. 8:52.
- **Link:** https://youtu.be/NHOCPS1G1xw
- **Read:** 2026-11-23, from YouTube's auto-captions. Shared by the user as a model of how a senior designer thinks.
- **Sponsor:** Mobbin (the plug runs about [5:05] to [5:30]). Read the Mobbin advice with that in mind. We already have the Mobbin MCP connected (`search_flows`, `search_screens`), so the tool itself costs us nothing to try.
- **Figma files from the video:** https://kolejain.com/resources?scrollTo=vibe-coder-tells
- **Transcript:** not stored. Pull it again with DataForSEO `serp_youtube_video_subtitles_live_advanced`, `video_id: NHOCPS1G1xw`.

## The claim [0:00]

- You can spot a vibe-coded card at once and still can't say why. AI writes good code, so the gap isn't code.
- [0:28] There are three tells, and only the first is about how the design looks. The other two are about how it works and how it fits together.
- His one-line version [2:46]: "AI is really good at copying what something looks like, but not the reason why it's there."

## Tell 1: parts without their reason [0:34]

- **The arrow that points down on a menu that opens up.** Arrows point to where something will appear. The account menu used to be a dropdown. When the account button moved to the bottom of the sidebar, the menu could only open upward, but the arrow stayed, because by then it meant "there's a menu here", not "down". Copying that is harmless, because the convention carries its own meaning now.
- **[1:10] The email at the top of the account popover.** In our version it's noise: I know my email, and my name already tells me I'm signed in. In Notion the same email sits above two workspaces and a second login, so it answers "which account am I in?". Copy the email without the multi-account case and the reason is gone. "Now the reason why it's there actually starts to matter."
- **[1:42] The cubicle.** Herman Miller's Action Office (1960s) had walls at 120 degrees and sit-or-stand desks, built for flexibility. Companies turned the walls to 90 degrees to fit more people per floor; he says about 40 million Americans worked in cubicles by the 1990s. "When you take the parts of something designed for one purpose and reshape them to fit somewhere else ... the parts survive, but the reason behind it doesn't always." (Dates and the 40 million figure not checked.)
- **[2:21] The fix: ask what someone expects when they open it.** In a task tracker the account menu should hold away status, pause notifications and switch workspace. Help already has its own icon, so it leaves the menu. A coding tool or an interior design tool gets different items and different styling, "not based on what 10 others look like, but based on what the user actually needs".

## Tell 2: flows that hand the complexity to the user [2:58]

- **Date picker.** Three dropdowns look simpler than a calendar. To pick "this Friday" with dropdowns, the user has to work out today's date and count forward. The calendar shows the answer. Dropdowns came first because they were easier to build; calendars took over around the 2010s. The evolution moved work from the user onto the builder.
- **[3:33] Tesler's Law.** Larry Tesler (credited with cut, copy and paste): complexity can't be removed, only relocated. "Either the system carries it or the user will have to."
- **[3:53] Onboarding.** The vibe-coded default is a modal with slides: "all telling and no showing".
- **[4:11] The evidence.** Nielsen Norman Group: users who went through the tutorial succeeded 91% of the time, users who skipped it 94%. **Checked 2026-11-23:** the study is real (https://www.nngroup.com/articles/mobile-tutorials/), four mobile apps, n=35 per group. Note that it tested deck-of-cards mobile tutorials, which is narrower than "onboarding" in general. NN/g's wider position is "skip it when possible" and prefer contextual help (https://www.nngroup.com/articles/onboarding-tutorials/).
- **[4:27] The better version.** Ask a few questions (which features, which departments), walk the user through setting up their first real project, and say it can all be changed later so they never feel locked in. "A bad onboarding explains your product and a good one builds it into what the user actually needs." [4:57] Notion and Canva both open by asking what you'll use them for and tailor the workspace.
- The hard part is choosing the few things that matter and dropping the rest, which is why vibe-coded apps rarely get it right.

## Tell 3: pages that only connect to the sidebar [5:37]

- A task page that looks fine. To see who else is on the task's project: remember the project name, go to Projects, find it, open it. Four clicks, and the task is gone from view.
- [6:03] Wikipedia's menu: almost nobody can picture it, because nobody uses it. Nearly every noun in an article is a link to the next thing you'd want, so you never go back to a menu.
- [6:24] Why vibe-coded apps miss this: "every prompt usually becomes a page". Each prompt built one feature, so every page connects to the sidebar and never to each other.
- **Fix 1:** the nouns become links. The project and the owner on a task are links, so the user moves detail page to detail page and skips the sidebar.
- **[6:49] Fix 2:** hover previews, Wikipedia's second trick. A quick answer without leaving the page.
- **The preview is shaped by where it opens.** The project card on a task shows only what a task needs to know about its project (who's assigned, status, team), not everything about the project.

## The opinion [7:15]

- What each tell has in common: AI chose the content of the popover, chose builder simplicity over user simplicity in the date picker, and chose a product structure around the features asked for, not the work the user does.
- [7:39] "If you don't have an opinion, AI will give one to you." Unless instructed otherwise, the product comes out as the average of the training data.
- [7:56] The Magic Mouse is the opposite. Apple wanted a clean, cordless feel, weighed that you rarely charge a mouse, and put the charging port underneath: form over function. Right or wrong, "they took all these details and formed an opinion on how their product should work. An opinion that they were willing to be disliked for."
- [8:22] **Before you prompt, answer four questions:**
  1. Why would someone open this?
  2. How are they actually using it?
  3. What would they want to know next?
  4. What are you willing to leave out?

## What this adds to our process

Most of this agrees with what `process.md` already says (every choice has a reason; steal the reason with the look). What's new:

- **A reason can fail to travel.** "Steal the reason" asks us to write the reason down. This adds a second check: does that reason still hold in our product? Notion's email has a reason in Notion and none in a single-account app.
- **Complexity is a budget someone pays.** Tesler's Law gives the edit pass a question it didn't have: in this flow, who carries the work, the system or the user?
- **Per-feature prompting makes islands.** Our process plans per feature, which is exactly the failure in tell 3. We need a step that maps how pages link to each other before building any one of them.
- **Onboarding builds, it doesn't explain.** Backed by NN/g data, not only taste.
- **The four questions.** A short, memorable brief that fits in a prompt.
- **An opinion is something you'll be disliked for.** A sharper test for the point of view than "what would we never do?".
