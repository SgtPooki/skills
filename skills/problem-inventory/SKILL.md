---
name: problem-inventory
description: Keep an inventory of problems real people have stated, each with its sightings (who, exact quote, source, date), so ideas start from observed problems. Use when given call notes, replies, support threads or community posts to mine for problems, when asked what problems customers keep raising, or to interview the user about problems they have watched organizations pay for.
---

# Problem inventory

An **inventory** is one file, `problems.md`, of problems with their **sightings**: each time a person stated the problem, in their words, with the source. The count of people behind a problem is derived from its sightings and is only as good as they are, so the work of this skill is evidence hygiene: exact quotes, real sources, and an honest call on whether two sightings are independent.

## Where an inventory lives

An inventory is made on the fly wherever the user points: a project folder, a product repo, a notes folder. One inventory per privacy boundary (an employer's customers, a personal product, the user's own career); inside it, subjects are tags, so a problem that spans a product and a market stays one entry with one count.

Sightings carry real people's words. With no path given, list the inventories you can find (`problems.md` under the current project and any folder the user has named before), then propose `problems/problems.md` in the current project and confirm before creating it. A repository with a public remote is the wrong home: say so and ask for another path.

## File shape

```markdown
## P7: <the problem, in one plain sentence>
- Who: <role at a kind of organization>
- Costs them: <money, time or risk, with its source, or unknown>
- Copes today: <the workaround or status quo, or unknown>
- Tags: <subject>, <subject>
- Maybe same as: <P-id, when unsure>
- Sightings:
  - 2026-12-03 | <person or pseudonym> | <role, kind of organization> | firsthand | independent | <path or link> | "<exact quote>"
  - 2026-12-09 | <person> | <role, kind of organization> | firsthand | dependent on 2026-12-03 | <path or link> | "<exact quote>"
```

IDs are stable: a merged problem keeps the lower ID and every sighting; a split copies the header and divides the sightings.

A sighting is **firsthand** when the person who has the problem said it, and **secondhand** when someone reports it about others (a teammate's summary, the user's memory). It is **independent** unless the same person already has a sighting on this problem, or it answers or echoes another sighting in the same thread, meeting or post; then it is `dependent on <that sighting's date>`.

A problem's **count** is its sightings that are both firsthand and independent. Secondhand sightings are kept and shown, and never counted.

## Ingest

Input: files or links holding what people said (call notes, replies, support threads, community posts).

1. **Extract.** Read every input named and pull each statement where a person describes a problem they have: something that costs them money, time or risk, or that they work around. Done when every input has been read to its end and each statement has its exact quote, speaker, date and source location.
2. **Match.** For each statement, compare against every existing problem by the underlying problem, whatever the wording of the role. Same problem: add a sighting. Different: add a problem. Unsure: add a problem with `Maybe same as`, which the user can merge later. Done when every statement is placed.
3. **Classify each sighting** as firsthand or secondhand, and independent or dependent, by the definitions above. Done when no sighting lacks either label.
4. **Fill the header from the sightings only.** `Costs them` and `Copes today` take what people said, with the source; anything nobody said stays `unknown`.

A statement with no locatable source is reported to the user and left out of the file.

## Interview

Input: the user, asked about problems they have watched organizations pay for.

Ask one problem at a time: who had it, what it cost, what they did about it, how the user knows. Every row from an interview is a secondhand sighting with the user as its source and today's date, so it seeds the inventory at count zero and marks where firsthand evidence is worth collecting. Done when the user stops, or after ten problems, whichever comes first.

## Report

After any ingest or interview, and whenever asked what the inventory shows:

```
Inventory: <path>
Added: <P-id: problem> (new) | <P-id> +<n> sightings
Top five by count: <P-id: problem, count, cost if known>
High cost, low count: <P-id: problem, cost, count>
Maybe-same pairs to decide: <P-id / P-id>
```

The count measures how many separate people said it, and a loud community inflates it; the high-cost line is there so two expensive problems are seen beside twenty cheap complaints. A count of three or more is the "several people describe the same problem independently" rung in `idea-gate`.
