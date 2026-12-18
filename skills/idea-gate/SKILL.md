---
name: idea-gate
description: Gate a business idea on market evidence before any prototype is built. Use when the user proposes building a product to sell, asks "is this worth building", or wants a business idea evaluated or ranked.
---

# Idea gate

Input: a business idea in the user's words. Output: a one-page gate with a verdict, in the reply.

The gate buys evidence, and a prototype is evidence only of what can be built. Every claim on the page carries a source (a link, a quote, a named person, a number with its origin) or the word `unknown`. An `unknown` is a finding; a guess written as a fact fails the gate.

## Steps

1. **Restate it market-first.** Three sentences: who has the problem (a role at a kind of organization), what they do about it today (the status quo, including doing nothing), and what the status quo costs them in money, time or risk. Done when none of the three names the technology the idea is built on.

2. **Place it on the evidence ladder.** Claim the highest rung that has a source, and cite it.

   | Rung | Evidence |
   |---|---|
   | 0 | The user or people they asked think it is a good idea |
   | 1 | People complain about the problem in public |
   | 2 | Several people describe the same problem independently |
   | 3 | People have built workarounds |
   | 4 | People spend money on the problem today |
   | 5 | Someone commits data or engineering time to a pilot |
   | 6 | Someone signs a purchase commitment |
   | 7 | Someone pays |
   | 8 | Customers renew, expand or refer |

   Done when the rung is stated with its source, plus the single piece of evidence that would move it up one rung.

3. **Count the population.** Narrow from everyone who could have the problem to those who can buy this year, one line per filter with a count and its source or `unknown`: has the problem, feels it enough to pay, has a budget, is unhappy with the status quo, can adopt it, is reachable through a channel the user already has, would buy within six months. Done when every filter has a count or `unknown`, and the channel for the first ten customers is named along with any unfair access the user has to it (former colleagues, a community, an existing audience).

4. **Name the trigger.** The event that turns the problem from tolerated to urgent (a bill jump, an outage, an audit finding, a vendor price change, a key person leaving) and where that event can be seen from outside. Done when one trigger and one place to watch for it are named, or `unknown`.

5. **Design the cheapest experiment that could prove the idea wrong.** Default to selling and delivering by hand: a message, a payment link and the user's own work come before code. State the ask, how many people get it, and what counts as a yes by rung (a payment outranks a pilot commitment, which outranks interest). Then the kill criteria, fixed before the experiment starts: hours cap, money cap, end date, and the results that mean continue, change direction, or stop. Done when someone could run the experiment tomorrow from the page and tell at the end date which of the three results they got.

6. **Give the verdict.** One of:
   - **EXPERIMENT**: run step 5. The default for rungs 0 to 4.
   - **BUILD**: only at rung 5 or above, or when the open question is whether the thing can be built at all; say which.
   - **PARK**: name the trigger or evidence that would reopen it.
   - **DROP**: name the filter or rung that sank it.

## Output shape

```
Idea: <one line>
Who / status quo / cost: <step 1>
Evidence: rung <n>: <source>. Next rung needs: <evidence>
Population: <filter: count (source)>, one per line
First ten customers: <channel>, <unfair access or none>
Trigger: <event>, seen at <where>
Experiment: <ask> to <n> people by <date>; yes means <what>
Kill criteria: <hours> h, $<money>, ends <date>; continue if <x>, change if <y>, stop if <z>
Verdict: EXPERIMENT | BUILD | PARK | DROP: <one sentence>
```

The rung stands on its own line and is never folded into a score: a high score on rung 0 is still rung 0.

After an EXPERIMENT verdict, the `offer` skill writes what is put in front of people.
