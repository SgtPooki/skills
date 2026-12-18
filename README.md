# skills

Reusable AI agent skills for Claude Code, Cursor, Codex, and other agents.

## Install

```bash
npx skills add SgtPooki/skills
```

This installs all skills via [vercel-labs/skills](https://github.com/vercel-labs/skills). Cursor, Codex, and other universal agents get skills automatically. Claude Code and other agents can be selected during install.

For non-interactive installs:

```bash
npx skills add SgtPooki/skills --yes
```

For global install (available in all projects):

```bash
npx skills add SgtPooki/skills -y -g
```

## Available skills

### peer-review

Cross-agent review for specs, plans, code changes, pull requests, and design decisions using Cursor, Codex, and Claude CLI agents.

```
/peer-review cursor Review this spec for completeness
/peer-review codex What's wrong with this API design?
/peer-review claude Review this PR for edge cases
/peer-review Review this spec          # sends to all available agents
```

Keeps the reviewer different from the authoring agent — if Claude wrote the work, it reviews with Cursor or Codex, and vice versa.

### organization

Run a named team of agents with fixed roles and keep a reusable record of it, so "check with my QA team" runs the same roster every time. A record says what each seat needs (shell, network, a browser, a repo); the lead of a run picks the CLI and model for each seat. `bin/run-role` runs one role on one agent CLI (claude, codex, agy, cursor-agent, omp), read-only, with the role file as the prompt preamble.

```
"check with my QA team on https://example.com"
"spin up a review board for this plan"
skills/organization/bin/run-role accessibility-auditor codex "Audit ./index.html"
```

Ships 51 roles: 44 are exact copies from [agency-agents](https://github.com/msitarzewski/agency-agents), [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) and [awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) (MIT; sources and commits in `roles/SOURCES.md`), 7 are hand-written. Team records are plain markdown in a folder of your own (`~/.organizations/` or `$ORGANIZATIONS_DIR`); `examples/qa-team.md` is one to copy. Needs at least one of the five CLIs on PATH and `timeout` (GNU coreutils; `brew install coreutils` on macOS).

### beads

Layer [beads](https://github.com/steveyegge/beads) (`bd`) on top of GitHub Issues to give multiple agents (Claude, Codex, Cursor, Gemini) a local, atomic, conflict-free task queue. GitHub Issues stays canonical for specs and `fixes #N` commit closure; beads handles claim races, PR-review lifecycle, and worktree discipline.

```
/beads                  # show ready work + protocol reminder
/beads init             # bootstrap beads in a new repo (install, init, GH sync, hooks)
/beads claim <id>       # atomic claim + create isolated worktree
/beads ship             # walk through the PR-review lifecycle
/beads protocol         # print the full agent protocol
```

Enforces a shared multi-agent workflow: set `BEADS_ACTOR` per agent, work each implementation bead in a dedicated `git worktree`, never force-release a stale claim without audit, never put a bead ID as a commit closure reference (`fixes #N` stays canonical).

### fund-filecoin

Unblock anyone who needs **FIL + USDFC** on Filecoin **mainnet** to pay for Filecoin Onchain Cloud (FOC) storage — filecoin-pin, the Synapse SDK, FilCDN, or anything on Filecoin Pay. A tool-agnostic, human-in-the-loop walkthrough an agent can follow to get both tokens into a wallet, using `cast` (Foundry), web swaps/bridges, or aggregator APIs.

```
"I need USDFC to use filecoin-pin"
"fund my Filecoin wallet"
"swap my USDC to FIL and USDFC"
"insufficient balance for storage"
```

Checks existing balances first, then routes to the right path: exchange withdrawal, or the reliable cross-chain shape — **bridge to native FIL (Squid), then swap FIL→USDFC *on* Filecoin (Sushi)** — and hands off to the tool's own Filecoin Pay deposit step. Programmatic `cast` + aggregator-API recipes (with Permit2 handling and recovery from stuck bridges) live in `references/`.

### dx-audit

Audit the developer experience of a library or tool you maintain across four surfaces — CLI, programmatic library/API, server/service, and GitHub Action — with measurable checks, clean consumer fixtures, and remediation-oriented scoring.

```
/dx-audit                       # auto-detect surfaces, audit all
/dx-audit cli api               # audit only the named surfaces
/dx-audit ../some-other-repo    # audit a checkout elsewhere
```

Runs in a **static tier** (docs + source + cheap live probes) by default, or a **fixture tier** (clean-room runs of the published artifact against a testnet) for real TTFS/success/error metrics. Tests the **published artifact** (not monorepo source) to catch DX bugs that hide in the gap between them. Writes a scored `report.md`, deterministic `scorecard.json` (via `scripts/score.mjs`), and a prioritized `remediation-plan.md` to a temp dir (`$TMPDIR/dx-audit/<repo>`), never polluting the audited repo. Detailed P0/P1/P2 checklists, metrics, the 0/1/3/5 rubric with `na`-for-scope handling, report templates, and a CI rollout harness live in `references/`.

### unit-test-quality

Grades unit tests in a diff, PR, or file against NEVER and ALWAYS rules, with extra process checks for AI-written tests. Every finding cites a rule ID, a location, and a fix.

```
/unit-test-quality review the tests in this PR
```

### quick-fix

Solves one issue with the smallest correct diff, then loops it through unit-test-quality, code-standards-review, and ponytail-review until nothing is left to resolve. Only then does it open plannotator-review. It never commits or pushes.

```
/quick-fix 479
```

### idea-gate

Gates a business idea on market evidence before any prototype is built: who has the problem, the highest rung of evidence with a source, the population that can buy this year, the trigger, and the cheapest experiment that could prove it wrong with its kill criteria. Ends in EXPERIMENT, BUILD, PARK or DROP.

```
/idea-gate a tool that verifies backups can be restored
```

### offer

Turns a product into an offer a buyer can say yes or no to (six answers, one sentence, a test), and designs the wedge offer for a product too big to buy cold.

```
/offer managed backup service for small law firms
```

### problem-inventory

Keeps an inventory of problems real people have stated, each with its sightings (who, exact quote, source, date). Ingests call notes, replies and threads, or interviews you; the count of people behind a problem comes from sightings that are firsthand and independent. Makes an inventory wherever you point it and refuses a public repo.

```
/problem-inventory ingest notes/2026-12-03-call.md
/problem-inventory interview me about my time at <company>
```

### review-stack

Runs every review skill on one diff and merges the results into one report: reflect and anti-slop first for code written in this session, then code-standards-review (or review-pr for a PR), anorth-review, unit-test-quality, and ponytail-review. It then runs writing-core, anti-slop, and my-voice on the prose. Reviews of someone else's change are report only.

```
/review-stack           # local diff
/review-stack 482       # a PR
```

Needs the skills it routes to installed, including [anorth/agent-skills](https://github.com/anorth/agent-skills) for anorth-review and reflect, and the ponytail plugin.

### lockfile-merge

Brings a branch up to date with its base when `pnpm-lock.yaml` or `package-lock.json` conflicts: merge the base, take the base's lockfile, regenerate it with `pnpm install` or `npm install`, and finish the merge. It never rebases or hand-edits conflict markers.

```
"update this branch from main"
"the lockfile conflicts after merging staging"
```

### writing-core (+ writing-docs, writing-spec, writing-community, github-writing, writing-marketing)

A family of writing skills for agent-drafted prose. `writing-core` is the always-on layer: it routes to the right scenario skill, sets the audience dial, and gates every draft through `scripts/writingcheck.py` — a Vale-backed linter (vendored configs, error-only blocking) plus structural checks for AI tells like single-bullet lists and closing summaries.

```
writing-core        router + non-negotiables (BLUF, no fabricated specifics, anti-slop) + writingcheck gate
writing-docs        persistent docs: README, tutorial, how-to, reference (Diátaxis, minimalism, state-oriented)
github-writing      issues, PR descriptions, review comments, commit messages (change-oriented)
writing-spec        ADRs, RFCs, requirements (MADR, testable requirements, C4 — mode-gated)
writing-community   release notes, announcements, changelogs (changelog-first, breaking changes surfaced twice)
writing-marketing   persuasion copy: pitches, cold email, promo posts (awareness stages, honest-persuasion gate)
```

Check any draft:

```bash
python3 skills/writing-core/scripts/writingcheck.py writing-docs docs/page.md
echo "$PR_BODY" | python3 skills/writing-core/scripts/writingcheck.py github-writing -
python3 skills/writing-core/scripts/writingcheck.py --selftest   # golden fixtures
```

Requires `vale` for full lexical checks (`brew install vale`); degrades to reduced checks with an explicit `VALE_MISSING` notice when absent. Sources behind the rules (deliberately pre-LLM-era: Gopen & Swan, Carroll, Diátaxis, ISO 24495-1, Kimble's plain-language studies) are cataloged in `writing-core/references/sources.md`.
