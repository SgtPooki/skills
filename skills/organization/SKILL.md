---
name: organization
description: Run one of the user's named teams of agents (design team, QA team, engineering team, infra team, GTM team, product launch team) or stand up a new one, and keep a reusable record of it. Use it, instead of making up your own roster, when the user says "check with my X team", "ask my CTO", "ask my mentor", "QA this", "QA this site", "bash on this", "test the preview", "productionize this", "is this ready to ship", "is this deployable", or asks to spin up a team, company, startup, panel or review board of agents.
---

An **organization** is a named team of subagents with fixed roles. Its **record** is one file that lets the same team be started again without redesign.

- Records: `~/.organizations/<slug>.md`, or `$ORGANIZATIONS_DIR/<slug>.md` when that is set, indexed one line each in `README.md` there. They are the user's own and are not part of this skill. No folder yet: make it with an empty `README.md`; `examples/qa-team.md` next to this file is a made-up record to copy from (drop its note paragraph).
- Roles: `<skill folder>/roles/<role>.md` (`<skill folder>` is the folder this file is in), one file per role, shared by every team.
- Launcher: `<skill folder>/bin/run-role <role> <cli> <task file> [model]` runs one role on one CLI, read-only, and prints its report to stdout. No record names a CLI or a model: you give each seat one for the run (step 4.3). `[model]` overrides the CLI's own configured model.
- What each CLI can do through the launcher (facts about the tools, not an assignment). claude, agy, cursor-agent, omp: shell, network, and a browser driven from the shell (when Playwright or `agent-browser` is installed; check before giving out a `browser` seat); writes are held back by instruction only; 10, 8, 10 and 40 minutes. codex: a read-only sandbox, so no `shell` (only commands that write nothing, not even to a scratch folder), no network, no browser; 10 minutes. omp seats run at thinking level low (measured faster on a local model with the same findings); omp's model is `[model]`, else `modelRoles.default` in `~/.omp/agent/config.yml`, and it is **local** (runs on this machine) only when that starts with `ollama/` and ollama itself runs here. A local model runs one seat at a time.
- Library roles are exact copies of upstream files, listed in `roles/SOURCES.md`. Never edit their wording and never ask a reviewer to judge it; to update one, copy the file again and change the commit there. Our own rules (read-only, what to skip, the report shape) go in the seat's `Brief:`. Only roles marked hand-written in SOURCES.md are ours to change.

**If you are a small local model** (omp on an ollama model), you have 20 minutes for a team run, so follow the steps below with these cuts and do not plan at length before acting:
- Apply the record's skip rules first, then run at most three seats: the first three left that the record runs `first` or `in parallel` and that step 4.3 gives to another CLI (fewer when it leaves fewer; a seat it marks NOT RUN stays NOT RUN). Leave out the later seats, the build seats and the lead's own live checks, and name what you left out in the summary.
- Start the three in one shell command, in the background as step 4.5 shows, each on a CLI you picked in step 4.3. Never omp through `run-role`: it would queue behind you on the same GPU.
- Copy each `Brief:` as written, fill the placeholders, add the record's rules. Do not reword briefs (cleaning one for step 4.2 is not rewording). No retries (skip the rerun rules in 4.6): report a failed seat as failed.
- Read the three reports, then in one turn write five lines to `<output folder>/summary.md`, give the same five lines as your answer, and add the run-log entry (steps 5 and 6).

## Steps

1. **Look for the record.** Read the records folder's `README.md` and match the ask against each record's purpose and `Triggers:`. When one fits, open it and go to step 4. Done when you can name the record, or say none fits.
2. **Design the roster** (no record fits). Three to six roles. For each: the seat (whose eyes it reads with), its inputs, its one deliverable and where it is written, the role file or existing skill it uses, what it needs (`Needs:`, never a CLI or model), and a brief that stands alone. Do not write a second role file for a job an existing one does. For a QA ask, `<skill folder>/examples/qa-team.md` is a roster to start from. Order them: which run in parallel, which wait on another.
3. **Write the record before running**, from the template below, and add it to `README.md`.
4. **Run it.**
   1. **Prepare.** First check that you can write the output folder and, when a seat will go through it, start `run-role` (with no arguments it prints its usage and exits 2), and reach the network when this run needs it (your first fetch of the target is the check: no extra request to it); if not, stop and say what is blocked, do not improvise a team. Make the record's output folder and a scratch folder (under `/tmp` or your session's scratch space); when the output folder exists already, use the first free of `-run2`, `-run3`, ... everywhere. Add today's run-log entry to the record now (the ask, the folder), so a run that is cut leaves a trace. Read the ask for limits (a page budget, "home page only", read-only), then do the record's "before the run" prep inside them. Fetch each page once here; later checks reuse the copy or spend the budget. With a page budget, fetch only the URL in the ask and count that load.
   2. **Decide privacy.** Read the record's `Private:` line and say whether it applies to this target. When it does:
      - Private inputs may need special handling, and that is your call per seat: hand it the originals, give it a cleaned copy, keep it in your own session or on a local model, or ask the user when you are unsure. Say in the summary what each seat was given. Add this line to every seat's task: "Put no name, employer, customer, product or personal detail from this task into a web search."
      - **Cleaned copy.** Copy each input into a folder under `/tmp` whose path names no repo, employer or customer of the user (their user name in the home path cannot be hidden from a CLI on this machine; the rest can) and replace, with one placeholder per thing (`[NAME]`, `[EMPLOYER]`, `[CUSTOMER-1]`, `[CITY]`): names of people, employers, customers and the user's own companies or products; email, phone, street and city; links, handles and repo names that lead to the user; passwords, tokens and keys (a seat that needs one stays with you or a local model). Clean the seat's task the same way (a brief may name a private repo path), and any report from another seat before it is handed over. Then `grep -i` the copies, their file names and the task file for each part of each original on its own (first name, last name, company stem, product, customer, repo name, domain, handle) and fix what is left. The seat's task names only paths under that folder, never the output folder or a repo, and says "Read only the files this task names"; start its `run-role` call from that folder.
      - **An input that cannot be cleaned** (personal facts all through, a whole repo, a page behind a login): write a short extract with only what that seat needs and nothing personal, or keep the seat in your own session or on a local model.
   3. **Order the seats and give each a CLI.** Order as the record says: `in parallel` together; `after ...` and `last` wait; a seat whose `Runs:` says `skip when ...` or `only when ...` is skipped when that applies, and the report says so. Then give each seat that is left a CLI by these rules, in order, and write the table (seat, CLI, model or "default", why) into the run-log entry before any seat starts:
      - **What the user said for this run wins** ("run it on codex and my local model"): use only those, with the model they named as `[model]`. If none of them can do a seat, stop before starting any seat and ask: name the seat, why, and which CLI could do it. Never quietly use one they left out, your own included. What step 4.5 makes yours (`Role: none`, a `(skill)`, a seat that edits the target) stays yours: check its `Needs:` against your own session's tools, not the launcher's.
      - **Drop what cannot do the seat:** a CLI not on PATH (`command -v`), and one that lacks a word in the seat's `Needs:` by the facts above (`browser` needs shell and network too; `repo (read-only)`: any CLI, prefer one that cannot write; `nothing special` and `private input` drop no CLI: step 4.2 and the record's own rule place a private seat). When no launcher CLI is left for a seat and the user named none, the seat is yours if your own session has the tools.
      - **A local model gets a seat only when the user names it or you judge the input too private for outside CLIs:** it runs one seat at a time, so its seats run one after the other.
      - **Then pick freely.** Different CLIs give independent reads, which can be worth it when seats review the same thing; it is not required. A brief that asks for a different model than another seat's gets one, or the report says it was not met.
   4. **Write each seat's task**: the record's rules from its header paragraphs, the seat's `Inputs:` as real paths, and its `Brief:` with every `<placeholder>` filled. Name each file the seat is to read; never "everything in the folder".
      - **A placeholder the ask does not answer:** fill it from the target (the fetched page, the repo), drop a check the target has nothing for (no form, no API), and state what you assumed. Ask the user only when the target itself is missing.
      - **Several seats reviewing one document:** number its items once (R1, R2, ...) and ask each seat for one row per ID with the same columns (a `document-reader` seat keeps its own short shape and cites the IDs).
      - **A limit in the ask** (page loads, time, money) covers the whole run, your prep and final checks included, unless the user says per seat. A page load is any request for a page by any tool (GET or HEAD, curl or a browser; reloads and error pages count, assets do not). "Home page only": no other page is requested.
      - **Splitting a page budget:** a seat that can work from the fetched copy gets the copy and the line "do not load the live page". Each seat that must load the live page gets its own whole number in its task, with the definition of a page load above (a reload counts), so that your loads plus theirs equal the limit. Never a "shared" number. When the limit is too small, the seats left over work from the copy and mark what needs the live page NOT TESTED.
   5. **Run each seat** by the first rule that matches. Only the first word of `Role:` counts.
      - `Role: none`: the seat is you. Do its brief and write its deliverable.
      - `Role:` marked `(skill)`: run that skill in your own session. No Skill tool: read that skill's `SKILL.md` and follow it.
      - The seat changes the target itself (edits the repo, the site, a running system): run it as a subagent told to read the role file first, or do it yourself with that file open. Never through `run-role`. A seat that only writes its report, scripts and screenshots into the output or scratch folder is not this case.
      - The seat got your own CLI, or is yours because no launcher CLI could take it: do it yourself with the role file open when you cannot spawn subagents; otherwise spawn one told to read `<skill folder>/roles/<role>.md` first and write its report to the deliverable path, with this guard in its prompt word for word: "You are the role in the file you just read. Do the task yourself and write your full report to <deliverable path>. Read-only against the target: write nothing except that report, plus scripts and evidence in folders the task names. Do not call other agent CLIs (claude, codex, agy, cursor-agent, omp), not even to reproduce something. This is a one-shot run and the Task wins over the role: ignore any role step that conflicts with the Task, calls another agent, or waits for an answer (state what you assumed); a check that needs a tool you do not have is NOT TESTED, or BLOCKED where the role says to stop."
      - Anything else: write the task to `<scratch folder>/<seat>.task` with a quoted heredoc (`cat > file <<'EOF'`), then run `<skill folder>/bin/run-role <role> <cli> <scratch folder>/<seat>.task [model] > <deliverable path>`, with the model from step 4.3 quoted as the fourth argument unless the table says "default". Always a file, never inline text. Seats started together in the background each leave their exit code when they fail: `(<skill folder>/bin/run-role ... > <deliverable path> || echo $? > <deliverable path>.rc) &`, then `wait`. Seats that share a local model run in order instead: one background command that runs them one after another (`for seat in ...; do run-role ...; done`), so you are told once, when the last one ends.
   6. **Check each deliverable.** A non-zero exit (124 is the time limit; for a seat started in the background, an `.rc` file exists and holds the code), an empty file, or a file with a line that starts with `BLOCKED` in its first five lines (some CLIs print progress lines first) is a failed seat: rename it `<deliverable path>.failed`, delete its `.rc` file and record why. Retry once (a retry that fails too is renamed `.failed2` and the seat is reported failed): a seat that hit its time limit (empty or cut-off, whatever the exit code) reruns on another CLI that step 4.3 allows and is not a local model (none: no rerun); a `BLOCKED` seat reruns only if you can give it what it lacked (a file or a fact: same CLI; a tool: a CLI that has it); anything else reruns on the same CLI; a rerun gets only the page loads its first try did not use (a cut-off try that does not say: count its whole share as used, and the rerun works from the copy). Done when every seat that was not skipped has a deliverable or a line saying why not.
5. **Report** in the chat: what each role produced and on which CLI and model, the file paths, which seats were skipped, rerun or NOT RUN, and the decisions that are the user's.
6. **Log the run in the record**: date, the ask in the user's words, what each role delivered (paths), what the user changed or rejected. When a role got a brief wrong, edit the brief in place so the next run starts from the fixed one. A run log is history, not rules: a lesson that still holds goes into a brief or the header, and nothing under `## Run log` binds the next run.

## Record template

```markdown
# <Organization name>

Purpose: <one sentence: what it is for and for whom>
Triggers: <the user's phrases that mean this team, quoted>
Private: <yes/no; if yes, where its output may and may not go>
Output folder: <a folder, never a file; each `Deliverable:` names its file under it>

## Roster

### <Role name>
- Seat: <whose eyes>
- Role: <role file name without .md | skill name (skill) | none for the lead> (a note may follow in parentheses)
- Needs: <one or more of: shell, network, browser, repo (read-only), private input; or nothing special> (a note may follow in parentheses)
- Inputs: <paths, links>
- Deliverable: <one thing> at <path>
- Runs: <first | alone | in parallel | after <role> | last | round <n>>; may add `, in parallel`, `after he picks`, `each round`, `skip when <condition>`, `only when <condition>`
- Brief:
  > <the full prompt, standing alone; with a Role, only what the role file does not say>

## Run log

### <YYYY-MM-DD>
- Ask: "<the user's words>"
- Seats: <seat: CLI, model or "default", one line each>
- Delivered: <role: path, one line each>
- Changed or rejected by the user: <what, and why if they said>
- Brief fixes: <role: what changed>
```
