---
name: organization
description: Stand up a named team of subagents (a "placement company", "docs startup", "review board") and keep a reusable record of it. Use when he asks to spin up a team, company, startup or panel of agents, or to run one again ("check with my X team", "productionize this", "QA this").
---

An **organization** is a named team of subagents with fixed roles, stood up for a recurring purpose. Its **record** is one file that lets the same team be started again without redesign.

Records live in `~/code/tools/claude-productivity/organizations/<slug>.md`. `README.md` there indexes them, one line each.

Reusable roles live next to this file in `roles/<role>.md`, written once and shared by every team. `bin/run-role <role> <claude|codex|agy|cursor-agent|omp> <task text or file> [model]` runs one on another CLI, read-only.

## Steps

1. **Look for the record.** Read `organizations/README.md`. Match the ask against each record's purpose and its `Triggers:`. If an organization already fits, open its record and go to step 4 with its roster. Done when you can name the record you are reusing, or say none fits.
2. **Design the roster.** Three to six roles. For each: the seat (whose eyes it reads with), its inputs (file paths, links), its one deliverable, and where the deliverable is written. Point the role at a file in `roles/` or an existing skill when one fits, and name the CLI it runs on. Give each role a brief that stands alone: a fresh agent with only that brief can do the work. Order the roles: which run in parallel, which wait on another's deliverable. Done when every role has all four parts and a brief.
3. **Write the record before running**, from the template below. Done when the file exists and `README.md` lists it.
4. **Run it.** Spawn the roles per the order. For `Runs on: claude`, spawn a subagent told to read its role file first; otherwise call `bin/run-role`. Hand each agent its brief verbatim plus this run's specifics. Private material stays local: a role that searches the web gets no names, employer or personal details in its queries.
5. **Report through the Inbox**, in the thread for that work: what each role produced, with files attached, and the decisions that are his.
6. **Log the run in the record**: date, the ask in his words, what each role delivered (paths), what he changed or rejected, and any brief you edited because a role got it wrong. Edit the brief in place so the next run starts from the fixed one. Done when the run log has today's entry.

## Record template

```markdown
# <Organization name>

Purpose: <one sentence: what it is for and for whom>
Triggers: <phrases of his that mean this team, quoted>
Private: <yes/no; if yes, where its output may and may not go>
Output folder: <path>

## Roster

### <Role name>
- Seat: <whose eyes>
- Role: <role file in roles/, or existing skill name>
- Runs on: <claude|codex|agy|cursor-agent|omp>
- Inputs: <paths, links>
- Deliverable: <one thing> at <path>
- Runs: <first | in parallel | after <role>>
- Brief:
  > <the full prompt, standing alone; with a Role, only what the role file does not say>

## Run log

### <YYYY-MM-DD>
- Ask: "<his words>"
- Delivered: <role: path, one line each>
- Changed or rejected by him: <what, and why if he said>
- Brief fixes: <role: what changed>
```
