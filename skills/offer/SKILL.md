---
name: offer
description: Turn a product or service into a concrete offer a buyer can say yes or no to, and design the wedge offer that sells a product too big to buy cold. Use when asked to write an offer, price or package something, design an entry offer, lead magnet or free assessment, or "sell the thing that sells the thing".
---

# Offer

Input: a product or service and who it is for. Output: the offer in one sentence, its six answers, and the test that shows whether anyone takes it.

An offer is what the buyer gets and gives, stated so plainly that weak wording cannot sink it. Describing the product is a different job. Facts about the product come from the user or its docs; an answer nobody has yet is written `OPEN`, and an `OPEN` answer is a decision for the user.

## Steps

1. **Name the buyer and the outcome.** One person (a role at a kind of organization) and the result they are buying, in words they would use about their own work. Done when the outcome sentence contains no feature and no name of the technology.

2. **Answer the six questions the buyer asks.** One line each:
   1. What outcome am I buying?
   2. What is it worth to me, in money, time or risk?
   3. How fast do I get it?
   4. What do I have to do or hand over?
   5. Why would I believe it works?
   6. What happens if it does not?

   Done when each has an answer with its source or `OPEN`.

3. **Decide whether it needs a wedge.** The product needs one when a first purchase asks the buyer for trust, integration work, a budget line or a change of habit before they have seen any value. If the six answers already describe something a stranger could buy this week, skip to step 5 and say so.

4. **Design the wedge.** A smaller first offer that leads to the product. It passes only when all five hold; write the line for each:
   - **Useful alone.** The buyer is better off even if they never buy the product.
   - **Self-selecting.** Only people with the problem want it.
   - **Measures the gap.** Its result states, in the buyer's own numbers, what the product would change.
   - **Honest about the interest.** The buyer is told up front what the seller sells and why the wedge is cheap or free. A wedge that reads as neutral advice and ends in a pitch fails here.
   - **Deliverable by hand.** The first five need no tool built.

   Then run the six questions of step 2 on the wedge itself; a buyer weighs handing over data or access exactly as they weigh a price. Done when all five lines and six answers are written, or the wedge is rejected with the line it failed and the next candidate is tried. Three rejected candidates in a row is the finding: report it.

5. **Write the offer in one sentence.** Shape: `For <price>, <what is done> within <time>, delivering <the thing they hold at the end>; <what happens if it falls short>.` Then the ask: the single next action the buyer takes. Done when the sentence can be read cold by someone outside the field and they can say what they would get.

6. **Set the test.** How many named people get the offer, by what date, and what counts as a yes: a payment, then a commitment of data or time, then nothing; "looks cool" counts as no. Include the result that means stop. Done when the count, the date and the stop result are written.

## Output shape

Report in this shape. Copy built on the offer (a post, an outreach message, a landing page) is a separate pass with `writing-marketing`.

```
Buyer: <role at kind of organization>
Outcome: <what they are buying>
Six answers: <one line each, source or OPEN>
Wedge: <the first offer, or "not needed: <why>">
  Useful alone / Self-selecting / Measures the gap / Honest about the interest / Deliverable by hand
Offer: <the one sentence>
Ask: <next action>
Test: <n> people by <date>; yes = <what>; stop if <result>
Open decisions: <each OPEN, as a question for the user>
```
