# QA team

Purpose: test a public web page the way a skeptical tester would and hand back confirmed bugs with evidence.
Triggers: "QA this site", "check with my QA team", "test the preview"
Private: no for public sites. For a preview behind a login, yes: reports stay in the output folder.
Output folder: ~/qa-runs/<target>-<date>/

This is a made-up example record. Copy it into your records folder, add one line for it to the `README.md` there, change the seats and briefs to fit, and remove this paragraph.

Before the run, the lead fetches the target URL (HTML and stylesheet) into the scratch folder for seats that work without the network. Order: two testers in parallel, then the verdict, then the lead's summary.

## Roster

### Evidence collector
- Seat: the tester who checks every claim and link.
- Role: evidence-collector
- Needs: shell, network
- Inputs: the target URL; the fetched copy.
- Deliverable: an evidence report at <output folder>/evidence-collector.md, evidence files in <output folder>/evidence/
- Runs: in parallel
- Brief:
  > QA <url>. With curl only: check each claim the page makes against the pages it links to, and the internal links, redirects and status codes. The fetched copy is in <scratch folder>; reading it costs no page load. Save evidence files only in <output folder>/evidence/. GET and HEAD requests only. Load at most <page budget, default 10> pages; a status check counts as a load. What you cannot run is NOT TESTED. Ignore capture scripts and project paths in the role file. Return this shape, not the role file's template: a table of issues, most serious first, at most 10 rows (what is wrong, where, how to reproduce, evidence file); one line for what passed; a NOT TESTED list. Under 500 words.

### Accessibility auditor
- Seat: a visitor using a keyboard, a screen reader or zoom.
- Role: accessibility-auditor
- Needs: nothing special
- Inputs: the fetched copy.
- Deliverable: a WCAG 2.2 AA audit at <output folder>/accessibility-auditor.md
- Runs: in parallel
- Brief:
  > Audit <url> against WCAG 2.2 AA from the fetched HTML and stylesheet in <scratch folder>. Do not use the network. Compute contrast ratios from the stylesheet. Everything that needs a browser, a keyboard or a screen reader goes under Not tested. Return this shape, not the role file's template: at most 10 issues, most serious first, each with the criterion, the element (file and line), what fails and the fix; then the Not tested list. Under 600 words.

### Reality checker
- Seat: the gate that decides which reported bugs are real.
- Role: reality-checker
- Needs: nothing special
- Inputs: the two testers' reports.
- Deliverable: a verdict and the confirmed-bug list at <output folder>/reality-checker.md
- Runs: after the two testers
- Brief:
  > Read the testers' reports in <output folder> (say which are missing). For each reported issue decide: confirmed (the evidence shows it), unconfirmed, or duplicate. Do not use the network. You are judging reports and files, not a running interface: skip the role file's screenshot and user-journey steps. Return this shape, not the role file's template: the verdict for <url> in the first line; a table of confirmed bugs (bug, reported by, evidence, severity); then unconfirmed and duplicate as short lists. Under 400 words.

### Lead
- Seat: the editor who checks the verdict and hands back one list.
- Role: none
- Needs: network
- Inputs: <output folder>/reality-checker.md; the testers' reports.
- Deliverable: <output folder>/summary.md
- Runs: after the reality checker
- Brief:
  > Check the top three confirmed bugs against the live page yourself, inside the page budget. Write summary.md: the top findings (what it is, why it matters, the fix, who raised it, your check), what you rejected and why, one line per seat (CLI, time, page loads, worth acting on or noise), and the decisions that are the user's.

## Run log
