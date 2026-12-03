# Nabeel S. Qureshi: What makes art great?

- **Essay:** "What Makes Art Great? Some notes toward an answer", 2026-05-03.
- **Link:** https://nabeelqu.substack.com/p/what-makes-art-great. An interactive version at https://nabeelqu.co/what-makes-art-great lets you click through the layers of Sonnet 15.
- **Read:** 2026-10-13, in full. Thread T1.
- **Correction to the talk notes:** the "cup is green but may as well have been blue" line is Qureshi's. Katie Dill was quoting him. Her summary of his three markers is close but loose; his own terms are surprise, echoes and depth, plus a closing point about lived experience.

## The question

AI writes code and passes olympiad maths, yet he knows of no interesting AI poem or essay. Why? He splits it into "what makes a text good?" and "why is that hard for AI?", and mostly answers the first.

## 1. Surprise

- Slop is easy to compress. A cliché vase of flowers can be summed up as "a New Yorker cartoon of a vase of flowers". A great painting of one can't be summed up at all; you have to see it. Great work has high information content.
- So a short prompt makes slop because **you put very little information in**. The model can only fill the rest with the probable.
- High information means surprising. His first claim: great art is not predictable or obvious.
- The brain predicts as it reads. Where everything fits a known pattern it registers dullness. A broken expectation that is satisfying to resolve gives pleasure.
- Henrik Karlsson's example of bad prose, "an interesting and exciting finding": "exciting" is what anyone (or any model) would guess after "interesting", so it adds nothing.
- Surprise works at every level: word or colour choice, grammar (Shakespeare's garden-path lines that make you reparse), plot, form. Alexander's Fra Angelico exercise: cover the black of the door and the robe and the painting loses its pull. That black is the surprising choice.
- **Defamiliarisation.** Tolstoy describes ordinary acts as an outsider would, so you see them fresh.
- Great works keep breaking their own form, so there's no recipe for the next one: "the next great work never looks like the last one".
- But you can't fix AI writing by asking it to be more surprising. The most surprising sequence is random noise, and noise isn't art.

## 2. Echoes

- The details of great work relate to each other. They cohere at many levels at once, like Persian rugs or the rose windows at Chartres.
- Second claim: great art holds many overlapping layers of echoes.
- Surface echoes: rhyme, assonance. Deeper ones: Beethoven's Fifth, where the opening four-note motif recurs through the movement stretched and slowed until the whole thing feels grown from one seed.
- Hidden echoes: trains all through *Anna Karenina* (Nabokov), the number three in *The Metamorphosis*, birds in *Macbeth*, "ear" and its variants 84 times in *Hamlet*. Whether intended or not, they give a work the rightness of a tree or a field.
- He breaks Sonnet 15 into six systems running at once: rhyme, a When/When/Then syntax that cuts across the sonnet's 4+4+4+2 form, a plant metaphor resolved by the last word ("ingraft"), and three sound threads.
- The test of enough layering: changing any one word does violence to the whole.
- Echoes must be surprising and numerous, not obvious. Rhyme in the wrong hands sounds childish.
- Alexander (footnote) calls it a "family resemblance" among the elements of anything with deep life, everything related and you can't quite say why.
- This is the second reason AI struggles: it has to surprise **and** keep many patterns coherent across the whole work, not just locally.

## 3. Depth

- Third claim: great art holds more meaning than can be paraphrased. Rereading keeps finding more, and never all of it.
- Layering creates a combinatorial number of readings. Stephen Booth glosses one line of Sonnet 40 seven ways.
- Opposed readings in one work: Satan in *Paradise Lost*, *Parasite*, a "Straussian" reading.
- Mystery: good art is a bit under-explained (Auerbach on Abraham, whether Hamlet is mad).
- Gene Wolfe, via Gwern: good literature can be reread with increased pleasure.

## 4. And yet

- Ezra Pound: great poetry is language "charged with meaning to the utmost possible degree". Charged means surprising, layered and deep.
- Something is still left over. It's the weight of a person having lived or imagined something and set it down. "AI cannot experience things for you." That's why he expects human art to keep going and even get better.

## What this means for building products

This essay is about poems, but three of its ideas carry straight over, and one needs care.

**Compression is the best zombie test I've found.** If one generic sentence ("a clean electronics store with a hero banner and product grid") could regenerate the page, it's slop. The page carries no information beyond its category. It also explains why "improve your inputs" is the strongest of Katie Dill's tactics: the brief, the point of view and the references are the information. A two-line prompt can't produce a specific page, because the specifics were never put in.

**Echoes are what a design system should be for.** Most systems make things consistent: the same button everywhere. That's rhyme, the childish kind. Echoes are one motif that recurs at different scales and in different materials. The shape in the logo comes back in a loading state, a word from the brand voice in an empty state, a motion curve shared by the cart and the checkout. Stripe's parallelogram is this. Beethoven's motif is the model: one seed, grown through the whole. The swap test follows from it. Change one element on a page arbitrarily. If nothing gets worse, that element isn't knit in yet.

**Depth maps to the tenth visit.** Wolfe's reread-with-pleasure becomes reuse-with-pleasure. A product with depth keeps giving the regular customer something the first-time visitor didn't see: the shortcut, the remembered preference, the detail that only makes sense once you know the shop.

**Surprise needs care in software, and Qureshi doesn't cover this.** A poem can make you reparse a line. A checkout that makes you reparse a button loses the sale. Surprise belongs in voice, imagery, motion and the detail nobody asked for. It doesn't belong in where the controls are or what they do. Navigation and buying should be boringly predictable, so the surprise has somewhere stable to sit.

**"And yet" is our strongest card.** A model can't have stood behind a computer shop counter for twenty years. Our brands have real shops, real streets, real staff and real customers. Real photos, real stories and our own words carry the weight Qureshi means. Generated stand-ins can't. This backs the existing rule that every design needs real photo references.
