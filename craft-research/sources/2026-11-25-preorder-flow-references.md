# Pre-order flow: references and principles

- **Asked:** 2026-11-25, by the user, for the Technocrat storefront pre-order flow ("a design backed by research"; Pinterest, Dribbble and other sources; no Mobbin).
- **Read:** 2026-11-25. GOV.UK Design System and NN/g pages fetched with `curl` and read as text. Pinterest and Dribbble browsed in the user's Chrome (Dribbble's human check was passed by the user). Contact sheets built from the search results, then the strongest tiles saved here.
- **Not read:** Baymard's order-tracking guidelines are paywalled; only the free summary articles were read. Firecrawl had 0 credits (resets 2026-12-10). The Pinterest search for tailor order cards returned no pins.
- **Pictures:** `img/2026-11-25-preorders/` (01 to 15).

## Sources

| Key | Source | Link |
|---|---|---|
| GOVCONF | GOV.UK Design System, "Confirmation pages" | https://design-system.service.gov.uk/patterns/confirmation-pages/ |
| GOVSTART | GOV.UK Design System, "Help users to start using a service" | https://design-system.service.gov.uk/patterns/start-using-a-service/ |
| GOVQ | GOV.UK Design System, "Question pages" | https://design-system.service.gov.uk/patterns/question-pages/ |
| NNG | Nielsen Norman Group, "Status Trackers and Progress Updates: 16 Design Guidelines" | https://www.nngroup.com/articles/status-tracker-progress-update/ |
| BAYMARD | Baymard Institute, order tracking research (free summaries) | https://baymard.com/blog/integrate-tracking-info |
| LABOR | Buell & Norton 2011, and Buell, Porter & Norton 2021 (operational transparency) | `2026-10-14-operational-transparency.md` |
| DRIB-MS | Dribbble help, "What are project milestones" and "Kickoff payments" | https://help.dribbble.com/en/articles/11062074-what-are-project-milestones |
| COMMISSION | Art commission terms (Saatchi Art buyer guide, Artfinder, sample artist agreements) | https://support.saatchiart.com/hc/en-us/articles/5257919791259 |
| REPAIR | Watch repair intake forms (Movado, Xeric) and a jewellery repair-ticket guide | https://jmsdevlab.pages.dev/blog/jewelry-repair-ticket-system.html |

## What the principle sources say

### The start page (`/preorders`)

1. **Just enough to decide.** GOVSTART: a start point should "give the user just enough information to help them understand what the service does and whether it will meet their need", with a name "that reflects the problem it solves".
2. **Cost and time up front.** GOVSTART: include "how much it costs to use the service and roughly how long it will take".
3. **Other ways in.** GOVSTART: "include details of other ways to access the service – for example, by phone".
4. **One button, words that match the action.** GOVSTART: a button "with text that's consistent with the action you're asking users to take"; a secondary action is a plain link.
5. **No eligibility essay.** GOVSTART: "Avoid using the start point to provide complex eligibility information. Instead, ask questions inside the service."

### The form (`/preorders/new`)

6. **Group related questions under a statement.** GOVQ: start with one question per page, but "If you need to ask for multiple related things on a page, use a statement as the heading." Our form is short and the customer is signed in, so three statement-headed groups on one page is the GOVQ exception, not a breach.

### The confirmation

7. **Reference, what happens next and when, contact.** GOVCONF: the page "must include: a reference number, if there is one; details of what happens next and when; contact details for the service; links to information or services that users are likely to need next".
8. **It gets bookmarked.** GOVCONF: "Some users will bookmark the confirmation page as a form of receipt." So the confirmation and the tracker should be the same URL.

### The tracker (`/preorders/[reference]`)

9. **Latest update first.** NNG: "Present the latest update prominently, so users can find it first."
10. **Plain words, not backend codes.** NNG: "Backend codes and internal jargon, such as 'fulfilled' or 'label created', mean nothing to the user." Our backend status is literally `FULFILLED`.
11. **Manual events go quiet.** NNG guideline 10: where "employees must manually create and edit events", users are "left in the dark between periods of no update"; "set expectations for the wait time". All our status changes are staff actions.
12. **Keep the history.** NNG guideline 11: previous updates help users "remind themselves how long certain steps took".
13. **Push links to pull.** NNG guideline 13: "Progress updates should provide a direct link to detailed tracking information." Our 10 customer emails have none: backend ask 54, issue #310.
14. **Same truth as the phone line.** NNG guideline 12: if callers get better answers than the tracker, users stop trusting it.
15. **Showing the work raises trust.** LABOR: dated evidence of effort raises perceived value; Boston residents sent with a photo of their request being handled submitted 60% more requests.
16. **What users look for.** BAYMARD: tracking open orders is the most important self-service feature, "primarily order status and arrival date". We have no arrival date field, so the page must say so plainly rather than leave a blank.

### Money in stages

17. **One stage at a time; the last stage is "whatever is left".** DRIB-MS: "a client can only pay for one milestone at a time", and the final milestone "is automatically calculated based on the remaining project budget". Our model matches: a commitment fee, then the balance.
18. **The deposit is the commitment, agreed in writing first.** COMMISSION: typically 30 to 50% up front to secure the slot, a review step before the work goes ahead, the balance "before delivery or pickup", all agreed in writing. REPAIR: "we will NOT do any work until you contact us"; "approval of the Service Estimate is required". In both trades, nothing is charged before the customer has seen a number.

## The swipe file

For each picture: why it works there, and whether the reason survives the move to a Technocrat pre-order.

| # | Picture | Why it works there | Survives the move? |
|---|---|---|---|
| 01 | Korean courier tracker (Pinterest) | Dates and times sit in their own large left column, so the eye runs down time first, then reads the event. | **Yes.** Every event we have is timestamped. Time-first answers "how long has this taken?" (NNG 12). |
| 02 | UPS shipment page (Pinterest) | The one thing you want, the delivery date, is the biggest text. The rail below is quiet. | **Partly.** We have no arrival date. The thing the customer wants on our page is "what do I do next, and by when": the `payBy` date takes this slot. |
| 03 | Timeline with stage durations (Pinterest, @uixfahad) | A coloured bar shows how long each stage took, so a slow stage is visible without reading. | **No, not now.** A bar of durations only works with many events. Ours has four to eight. Kept for later. |
| 04 | Steps with a time on each (Pinterest) | Each step carries "1-2 days", so the reader knows the size of the wait. | **Yes, if the owner gives us times.** GOVSTART asks for "roughly how long". Without confirmed times, the label is left out, never guessed. |
| 05 | Invoice with a large "Status: PAID" (Pinterest, Strun Creative) | The outcome is a stamp, read before any line item. | **Yes, small.** "Paid" or "Under review" as a stamp on each payment row reads faster than a pill in a table. |
| 06 | Ticket with a tear-off stub (Pinterest) | The stub is the part you keep; the number on it is the claim. | **Yes.** The `PRE-` code is the customer's claim (the confirmation email says "Keep this code"). Present it as the stub of the page, with copy. |
| 07 | Department-store floor directory (Pinterest) | Large floor numbers, plain labels, one line per floor; you find "where am I" at a glance. | **Yes.** Four stages read as four floors: large, plain, the current one marked. |
| 08 | Pillar numerals, "Aufgang 1 / 2" building signage (Pinterest) | One huge numeral says which entrance you are at; the detail is small under it. | **Yes.** The current stage number can be large and the rest quiet (the "you are here" rule). |
| 09 | "Pay in full" sheet (Pinterest) | Three lines (to, pay on, fee) above one large amount. Nothing else competes. | **Yes.** A payment request is exactly that: who to pay, by when, how much. Reuse the checkout transfer step's account block. |
| 10 | Dribbble 27537412 "Track your order" | Four stages; the current one opens to show its sub-states. | **Yes.** Our four statuses hold the payment steps as sub-states (fee requested, receipt sent, confirmed). |
| 11 | Dribbble 25138796 "Grocery Replacements" | The shop proposes a change inside the order; the customer accepts or rejects it there. | **Partly.** Our customer cannot "accept terms" (no endpoint); paying the fee is the acceptance. The proposal (price, fee, pay-by) still belongs inline in the history, not in a separate inbox. |
| 12 | Photo: scanner on a carton label (Pinterest stand-in) | A code on a box proves this box is someone's. | **Yes, as a stand-in.** Shoot brief: a sourced item arriving at Kodesho Street, the `PRE-` code written on the carton. Needs the owner's yes before we promise it in copy. |
| 13 | Photo: hands passing a box (Pinterest stand-in) | The handover is the end of the wait. | **Yes.** Shoot brief: the Ikeja counter handing a sourced item over. `public/assets/company/handover.webp` is the interim. |
| 14 | Photo: doorstep handover (Pinterest stand-in) | Delivery as a person, not a status. | **Optional.** Only if delivery, not pickup, is the common end. |
| 15 | Photo: staff at a laptop beside cartons (Pinterest stand-in) | The search happens at a desk; the boxes are the result. | **Yes.** Shoot brief: a Technocrat buyer on the phone to a manufacturer, cartons behind. Shows the work (LABOR). |

## Patterns seen and rejected

- **The receipt look** (thermal paper, barcode, torn edge; Pinterest 1, 4, 9, 10, 14 in the ticket search). It is a current trend (Receiptify and its copies), and Blessing's pre-order already uses a "docket". Technocrat must not look like Blessing.
- **The three-icon "How it works" row** (most of the how-it-works search). Swap any service's name in and it still reads true: a zombie pattern (`process.md`, zombie check 1).
- **Route maps, origin to destination** (Dribbble Packsy, boarding passes). We have no origin field, and an invented route would be invented proof.

## Open for the owner

These change the copy and cannot be guessed:

1. The usual commitment fee (the emails call the deposit a "commitment fee").
2. Rough wait times: from request to price, and from payment to arrival.
3. Where Technocrat sources from (manufacturer direct, distributors, import), in words we may print.
4. What Technocrat will not source.
5. Whether staff can write the `PRE-` code on the carton (photo 12 and the signature detail).
