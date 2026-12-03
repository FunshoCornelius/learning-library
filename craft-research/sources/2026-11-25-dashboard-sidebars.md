# Modern dashboard sidebars: form, layout, look and feel

- **Asked:** 2026-11-25, by the user, right after the admin "Users" group shipped (Blessing `e4f6686`, Technocrat `8a04e8c`). Goal: decide how the Blessing and Technocrat admin sidebars should look and work.
- **Read:** 2026-11-25, from the design systems' own guidance pages (primary sources), plus screenshots of live sidebars. Pages fetched with `curl` and read as text.
- **Not read:** Material 3's site and Atlassian's side-nav page render only with JavaScript, so `curl` got no text. For Material I used Google's own component doc on GitHub instead. Firecrawl was out of credits and Mobbin needs a paid plan, so there are no Mobbin screens here.
- **Pictures:** `img/2026-11-25-sidebars/` (01 and 02 shadcn blocks, 03 Linear's app sidebar from its home page hero).

## Sources

| Key | Source | Link |
|---|---|---|
| APPLE | Apple Human Interface Guidelines, "Sidebars" (page changed 2026-06-08) | https://developer.apple.com/design/human-interface-guidelines/sidebars |
| NNG | Nielsen Norman Group, "Left-Side Vertical Navigation on Desktop: Scalable, Responsive, and Easy to Scan" | https://www.nngroup.com/articles/vertical-nav/ |
| FLUENT | Microsoft Fluent 2, Nav, usage | https://fluent2.microsoft.design/components/web/react/core/nav/usage |
| CARBON | IBM Carbon, UI shell left panel, usage (site source on GitHub) | https://github.com/carbon-design-system/carbon-website/blob/main/src/pages/components/UI-shell-left-panel/usage.mdx |
| PRIMER | GitHub Primer, NavList | https://primer.style/product/components/nav-list/ |
| M3 | Material Components for Android, NavigationDrawer.md | https://github.com/material-components/material-components-android/blob/master/docs/components/NavigationDrawer.md |
| SHADCN | shadcn/ui, Sidebar (the primitive both admins use) | https://ui.shadcn.com/docs/components/sidebar |

## What the sources agree on

### Form: how deep, how grouped

1. **Two levels at most.** APPLE: "In general, show no more than two levels of hierarchy in a sidebar." FLUENT: "Nav only supports one level of nesting" and "Navs can be organized with up to two levels of hierarchy." CARBON: "The left panel does not support three tiers of navigation. If you have additional content to display beneath a sub-menu, use tabs within the page." PRIMER is the outlier: "Use up to 4 nesting levels—reconsider your navigation design if you need more."
2. **A parent row is a toggle, not a link.** PRIMER: "Only the top-level items act as toggles, not links." CARBON: sub-menus "are denoted with a chevron and expand when clicked, pushing the other items down." FLUENT: "Nav categories act as accordions."
3. **Group a long list.** APPLE: "Group hierarchy with disclosure controls if your app has a lot of content." PRIMER: "Use groups to simplify navigation in long lists. For visual sections without semantically grouping items in a nested ul, use dividers." CARBON: use the left panel "if there are more than five secondary navigation items."
4. **Short group labels.** APPLE: "use succinct, descriptive labels to title each group. To help keep labels short, omit unnecessary words."
5. **Order by importance, and keep the order.** FLUENT: "Prioritize the most important categories people might want to get to first. Try to keep your app's nav in a consistent order."
6. **Let people shape it.** APPLE: "When possible, let people customize the contents of a sidebar." FLUENT allows one hover action per item, "useful for actions like pinning."

### Layout: width, hiding, where things go

7. **Width about 256 to 280 px.** FLUENT: "By default, Nav is set to 260 pixels wide. At 640 pixels screen width, it becomes an overlay drawer." M3: max width `280dp`. SHADCN: `SIDEBAR_WIDTH = "16rem"` (256 px), mobile `18rem`.
8. **Visible by default, hideable on demand.** APPLE: "Consider letting people hide the sidebar" and "Avoid hiding the sidebar by default to ensure that it remains discoverable." SHADCN ships `Ctrl+B` / `Cmd+B` to toggle, and three collapse modes: `offcanvas`, `icon`, `none`.
9. **The trend is one control that shrinks to a rail, not a separate drawer.** M3: "The navigation drawer is being deprecated in the Material 3 expressive update ... use an expanded navigation rail, which has mostly the same functionality of the navigation drawer and adapts better across window size classes." SHADCN's `collapsible="icon"` is the web version of the same idea (picture 01).
10. **Do not put critical things at the bottom.** APPLE: "Avoid putting critical information or actions at the bottom of a sidebar." (The account menu at the bottom is still the common pattern: SHADCN blocks 07 and 08 both do it, pictures 01 and 02.)
11. **Left side, left-aligned text.** NNG: "users look at the left half of the screen 80% of the time", and centred labels create "a jagged edge that undermined the visual scanning benefit".

### Look and feel

12. **Labels always, icons as support.** NNG: "in navigation, a word is worth a thousand pictures"; hiding labels makes users "most likely to simply ignore the navigation". FLUENT: "Nav doesn't support an icon-only layout." Both allow a middle way. NNG: an icon-only state "where the default is showing the text label, and hiding it is optional) may be a realistic compromise for applications used every day."
13. **Icons on categories, plain children.** FLUENT: "use icons with nav category labels. They create additional visual emphasis and differentiate nav categories from the nav subitems within them." The SHADCN blocks do exactly this: children are plain text on an indent line, with no icons (pictures 01 and 02).
14. **Icon colour must mean something.** APPLE: "Make sure any sidebar icon colors you choose serve a clear purpose ... if you use them sparingly, fixed colors can help clarify the meaning of an icon or draw attention to it."
15. **Show the current page even inside a closed group.** FLUENT: "If a nav sub-item is the active page and the category is closed, the selection indicator will display on the nav category." PRIMER marks the current item with `aria-current="page"`.

## What the pictures show (current products)

- **shadcn sidebar-07 (01):** brand or team switcher at the top, sentence-case muted group labels ("Platform", "Projects"), a chevron on the right of each parent, children as plain text on a thin indent line, and the user at the bottom. It collapses to an icon rail.
- **shadcn sidebar-08, inset (02):** the same list, but the page sits in a rounded card that floats on the sidebar's colour. The sidebar and the canvas read as one surface, and the content reads as a sheet on it. Support and Feedback are small links above the user.
- **Linear (03):** personal items first, with no group heading (Pulse, Inbox, My issues, Reviews). Then the group headings themselves collapse ("Workspace ▾", "Favorites ▾"), so there is no extra parent row. Search and "new" sit in the sidebar header. The contrast is low and the icons are small, so the nav stays quiet and the content carries the colour.

## Our sidebar today, against this (both admins, 2026-11-25)

| Point | Ours | Verdict |
|---|---|---|
| Depth | Two levels (group label, then parent, then child) | Matches 1. |
| Parent rows | Toggles with a chevron, never a link | Matches 2. |
| Width | `16rem` | Matches 7. |
| Default state | Parents start open since today | Matches 8. |
| Group labels | `uppercase tracking-wide` ("CATALOG", "SYSTEM") | Breaks our own `DESIGN.md` ("no all-caps tracked eyebrows") and differs from every reference (sentence case). |
| Child icons | Every child has its own icon | Differs from 13: children with icons compete with their parent. |
| Closed parent with the current page inside | No mark on the parent, so the location is lost when someone collapses that group | Gap against 15. Matters more now that parents start open and people close them by hand. |
| Hiding on desktop | **Blessing:** the trigger is `lg:hidden`. `Ctrl+B` does hide it (the primitive keeps the shortcut), but nothing tells anyone, and its primitive allows only `"offcanvas" \| "none"` (ADR-0010). **Technocrat:** already has an icon rail, collapsed from the header chevron (ADR-0016). | Blessing is partly against 8 and 9. Technocrat matches 9; port its rail to Blessing rather than build a new one. |
| Personal items | "My" things are spread (Rewards will have "My rewards" inside a page) | Linear puts personal items first. A small "Me" block (My rewards, Chat inbox, Notifications) is worth a test. |
| Search | Topbar placeholder for ⌘K, not built (needs a backend endpoint) | Linear and many others put search in the sidebar header. Not blocking. |

## Candidate changes, in the order I would take them

1. **Sentence-case group labels** (Catalog, Sales, Customers, Marketing, System). One class change in each admin. It obeys our `DESIGN.md` and matches every reference.
2. **Mark a closed parent that holds the current page** (FLUENT rule 15): the parent row takes the active text colour and a small dot, and only while it is closed.
3. **Drop the child icons** and use the indent line for children (rule 13, pictures 01 and 02). This is a bigger visual change, so it needs a look in both themes first.
4. **Icon rail on desktop, Blessing only.** Technocrat has one (ADR-0016). Port that by hand (read ADR-0010 and ADR-0016 first), and name `Ctrl+B` in the tooltip. Every row already has `tooltip={item.title}`.
5. **Inset variant** (picture 02). This is a look decision for the designer, because ADR-0009 has the sidebar follow the theme with a maroon tint.
6. **Personal block first** (Linear). Wait until Rewards ships, so that there are enough personal items.

Items 1 and 2 were built the same day (Blessing `5c9886b`, Technocrat `221633a`). In Technocrat the mark also shows on the icon rail, where only the bold glyph is visible. Items 3 and 4 were built the same day too (Blessing `1e51c06`, Technocrat `54f26d3`): child rows lost their icons in both admins, Blessing got Technocrat's icon rail, and `Ctrl+B` now toggles the rail at `lg`+ in both. Items 5 and 6 were built the same day as well (Blessing `5c060d6`, Technocrat `6c25fcd`): the inset shell in Blessing only (Technocrat keeps the full-bleed canvas its Figma frames draw, user decision), and a "You" group with "My uploads" in both. The "You" group also needed one rule the references take for granted: only the most specific matching link is active.
