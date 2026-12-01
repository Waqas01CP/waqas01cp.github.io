---
type: state
description: What exists right now for the portfolio site, what is blocked and on whom, and where the proof is. Where to start, then checked against the code and data.
status: current
---

# STATE

**Verified against commit 554b4d5, the last commit before this file's
update, 2026-12-01T13:16Z, by the implementing session.** This is
the only line in this file that names a commit. Created 2026-09-23T01:00Z by the
architecture chat, from the new-project setup procedure in the operator's cross-project Working
Method, which lives in his private vault and is deliberately not linked from
here.

This file is where to start, not where to stop. It outranks memory. It does
not outrank the code or the data: where a row disagrees with them, the row
is stale; report it and correct it.

Organised by task, not by session.

## How to read a row

STATUS is DONE, PARTIAL or PENDING. DONE only when built and exercised,
never when merely examined.

Evidence is [VERIFIED] (exercised and observed) or [BELIEVED] (reasoned
from reading, not run). Unmarked means believed.

Proof is a commit, a decision record or a log filename. Never a file path.

## How to maintain it

Update the affected rows in the same commit as the work. A commit that
completes a task without updating its row is incomplete.

When a row becomes DONE, move it to `docs/reference/completed.md` in the
same commit. Never delete one.

When a blocker clears, remove it from Blocked in the same commit and record
the clearing in the task's row.

Update the verified-against line whenever you touch this file.

## Headline

**2026-12-01: Portfolio Site ends Oct 2026 and Portfolio Gallery Nov
2026, from the master, for the operator's push. Lighthouse failed this page
and the live page alike at medium load.** Before that:

**2026-11-27: the master's new counts for the job aggregator (62
decision records, five audits) on the page, at Waqas's request, for his
push; pushed and live, checked 2026-11-28. The CV PDF rebuilt with 62, checked
and committed. Lighthouse at light load passes, TBT 33 ms.** Before that:

**Brief 16, 2026-11-09, pushed and live, checked: the files
people read name employers as the site's readers, the records call the
second audience academic readers; Rahzaan ends in Aug 2026, with the
master's changes of 2026-11-06 and the CV PDF to match; his decisions of
2026-11-06 recorded (ADR-0001, ADR-0002, ADR-0007, CLAUDE.md). Every
standing check passes, but Lighthouse failed this page and the live page
alike at medium load, and passed at light.** Before that:

**2026-11-05: Brief 15 merged and live; LinkedIn's preview works, its
description lengthened to 141 characters and an author tag added, on
main for the operator's push. Rahzaan's end date, Aug 2026, his decision,
waits on the master.** Before that:

**Brief 15, 2026-11-04, on the branch brief-15-projects: three new
projects (the ChatGPT Deep Research case study, Portfolio Gallery,
Portfolio Site), the summary, five skills lines and the degree's dates
from the master, and the CV PDF; the timeline's layout changed so five
projects at once stay legible, his choice; ADR-0013 supersedes ADR-0008;
a link preview for LinkedIn, the site's own address allowed in its tags
only, his exception. Every standing check passes. For his push, pull
request and merge.** Before that:

**Brief 14, 2026-10-23: gates F and G enforce scope floor lines 7, 9
and 10 at every commit, proven in a scratch clone with every gate rerun;
AGENTS.md points other coding agents to CLAUDE.md; CLAUDE.md is 198
lines, five procedures moved word for word into docs/reference/. The
page is unchanged; Brief 13, Part 5 checked live. Committed, for the
operator's push.** Before that:

**Brief 13, Part 5, 2026-10-22: from Waqas's screenshots, the timeline
to scale from 1060 px (his portrait monitor gets the desktop timeline),
"In depth" on its own line when a card's actions wrap, and the reading
marker kept off the axis labels; every standing check passes, with three
new ones. Committed, for the operator's push.** Before that:

**Brief 13, Parts 1 to 4, 2026-10-21: CLAUDE.md's three blocks; the "In
depth" button no longer stranded (W1), the certificate cards' cue on
touch (F3), no current mark without a script (F17); "operator" and
"seat" out of every file outside the records; a layout check and a
measured contrast check added to the standing checks; floor lines 7, 9
and 10 investigated; a Start here for people and AI agents. Every
standing check passes; Lighthouse at light load. Committed, for the
operator's push. Part 5 waits on his screenshots.** Before that:

**Brief 13, Part 0, 2026-10-21: the master's new role wording on the page
(the summary, the job aggregator's role line, the footer) and the new CV PDF;
every standing check passes, Lighthouse at light load. Committed, for the
operator's push. Parts 1 to 5 follow.** Before that:

**The first audit, 2026-10-21: cold and read-only, of 27013c5 and the
live site, its report committed unchanged (`logs/audit/2026-10-21-first-audit.md`).
The live site is sound and traces to the master; 22 findings, none
blocking, each routed in `logs/2026-10-19-role-wording.md`, round 6.**
Before that:

**Brief 12, 2026-10-21: gate A refuses the whole briefs folder, its
README included; the briefs folder is off the repository (2bf8e41). An
audit brief is written for a cold, read-only audit of the repository and
the live site; its reports go in `logs/audit/`.** Before that:

**Brief 11, 2026-10-20: the load levels are decided (ADR-0009
Changes, 2026-10-20); `CAPABILITIES.md` names the Chrome versions
beside the memory finding. Records only; the page did not change.**
Before that:

**Brief 10, 2026-10-19: this machine's load measured against
Lighthouse. With memory freed the page passes ADR-0009 (live LCP 1,670
ms, TBT 63 ms); under the load of Brief 9's sets it failed, and memory,
not CPU, separates the two. Light, medium and heavy are proposed in
Report 10, for the operator to decide.** Brief 9's work is live,
every file checked. Before that:

**Brief 9, 2026-10-19: the master CV's role wording of 2026-10-18
on the page (the summary, a skills item, the job aggregator's role line
and two bullets), the trace passing against it, no "seat" on the page;
the new CV PDF checked and committed. Committed, for the operator's
push.** Brief 8's work is live, every file checked. Before that:

**Brief 8, 2026-10-15: the footer carries the master CV's Portfolio
Footer line, word for word, its repository address a link to this
repository (ADR-0008 Changes, 2026-10-15); the content trace requires
it. Committed, for the operator's push.** Brief 7's work is live. Before
that:

**Brief 7, 2026-10-12: gate C refuses a Markdown header GitHub would
refuse to read; the design-system draft's reserved-name fonts removed;
research 0005 written. Committed, for the operator's push. The page did
not change.** Brief 6's work is live, every file checked. Before that:

**Brief 6, 2026-10-11: the CV PDF added, with its download link in the Intro
and the footer, and the master's changes of 10 and 11 Oct on the page;
committed, live once the operator pushes.** The Commands section now lives in
`docs/reference/commands.md`. Before that:

**The styled site is live, with Brief 5's fix.** Brief 3 rebuilt the approved Claude Design prototype in the
generator: one page, the eight sections of ADR-0008, every item from the
master CV, styled to ADR-0011, with every word in the first response.
Brief 3's and Brief 4's commits, with the chat's 8909ec5, were pushed from
this clone at 2026-10-07T10:25:54Z; no session log records that push, and
it came before the screen-reader speech test its row waited on. The live
page was fetched at 10:31Z and is byte-identical to 8909ec5's output.

ADR-0009 keeps `content-visibility` on the sections on one condition: in
full accessibility mode, the tree at load matches the page without the
rule. 8909ec5's page failed it: a screen reader's tree at load held the
five collapsed "In depth" panels at 360 px, and at both widths the "No
lanes selected." line and the hidden theme's contact marks. Brief 5 makes
everything hidden inside the sections also `aria-hidden`. The operator
pushed it at 11:41:22Z; the live site serves its exact bytes, and on the
live site the tree matches at 360 and 1366 px, both themes, scripts on
and off, in Chrome 154 and Edge 154. The operator's NVDA run passed the
checks at load and showed words run together wherever pieces of one line
are separate boxes ("WaqasSharif", "Dec 20255-Day"); c97b99e adds
visually hidden spaces there, live since 15:40Z (its first deployment
never started; the next push, eaee932, deployed it). On that page the
operator's NVDA test passed in Chrome, and the deferred speech test is
closed. What waits is the chat's (Blocked, below).

A small Python generator builds the page from two content files
(ADR-0006), fails on a missing source, a missing proof link, a tier out of
order or shortened text that is not a cut of its source, and records the
month the page is as of. `tools/check_content.py` traces the built page to
the master CV. Eleven decisions are in force; ADR-0005 is superseded by ADR-0010, and
ADR-0008 by ADR-0013. Seven repository gates guard
every commit and push (ADR-0007), two of them for scope floor lines 7, 9
and 10; they enforce only in a clone where
`core.hooksPath` is set. How the repository got here is in the session
logs, not in this file.

## Documents

No open rows. Finished ones are in `docs/reference/completed.md`.

## Repository

No open rows. Finished ones are in `docs/reference/completed.md`.

## Build

| Task | Status | Evidence | Date | Proof |
|---|---|---|---|---|
| No open rows. Finished ones are in `docs/reference/completed.md`. | | | | |

## Blocked, and on whom

| Item | Blocked on | Who | Since |
|---|---|---|---|
| Lighthouse at medium load: this page and the live page fail ADR-0009 alike (TBT medians 258 and 231 ms on 2026-11-09; 567 and 587 ms on 2026-12-01), pass at light (183 and 156; 33 and 25 on 2026-11-27, a quieter machine) | The architecture chat, to decide what follows | Chat | 2026-11-09 |
| The push of 554b4d5 and its records; then the live check | The operator | Operator | 2026-12-01 |

## Known unverified

- CSS `animation-timeline` is marked Limited availability by MDN and is not
  Baseline, checked 2026-09-23. Any use is progressive enhancement only.
- GSAP's licence text has not been read, only its pricing page.
- vis-timeline's keyboard accessibility, latest release, and mobile
  behaviour.
- The remaining open checks are listed in `docs/research/0002`, section
  "Not verified".

- Whether the Design artifact type keeps version history, and whether a
  shared link opens without a Claude account. Its standalone HTML export
  exists and was opened locally by Brief 3's session; the handoff to
  Claude Code through its MCP server was not available to that session.
- Lighthouse figures come from this machine and the chat's container,
  which disagree on what content-visibility saves: TBT 31 ms with it and
  176 without here, pooled medians; 6 and 41 in the chat's. ADR-0009
  names neither machine; since 2026-10-06 a fail on either is a fail.
  Not measured on a real 2020 to
  2022 phone. On the live site, compressed by GitHub Pages, from this
  machine on 2026-10-07: TBT medians 138 and 95 ms (LCP 1721 and
  1739 ms), against 41 ms for the same bytes served locally in the same
  set. It meets ADR-0009 with a narrower margin; one run of ten reached
  208 ms. Served locally with gzip, TBT stays near 30 ms, so the gap is
  the real network path, not compression; not investigated. A change
  that adds HTML bytes moves Lighthouse's simulated LCP in steps by size
  alone when served uncompressed (150 ms for 1.4 kB on 2026-10-07), and
  not when gzipped.
- Gate C's header check covers known patterns only: a badly quoted value
  passes it and fails on GitHub (ADR-0007 Changes, 2026-10-12; PyYAML
  rejected three such cases the check passed, 2026-10-12).
- The joins check's defeat, the page at 6812c4f, finds 59 joins at 360 px on
  2026-10-11 where `docs/reference/standing-checks.md` records 45 from
  2026-10-07; 58 at 1366 px both times. Not explained.
- The model of NVDA's lines that the joins check uses was checked against
  one capture, NVDA with its laptop layout at desktop width. Other
  versions, widths and screen readers may join or break lines
  differently.
- Why axe sometimes reports 22 contrast failures on the certificate cards
  at 1366 px, device dark, as loaded, with content-visibility: Brief 4,
  2 of 21 runs (0 of 9 without the rule); the chat, 0 of 20; Brief 5, 1 of
  20 on the page as built and 1 of 40 on its own page, each the first run
  after a browser started. axe read the card's text against its lime
  hover layer, ratio 1.64. Not caught on a screenshot. Bounded, not
  explained.
- The tree-at-load parity holds in headless Chrome 154 and Edge 154, on
  the live site (and in Chrome 154 locally on Brief 6's page, 2026-10-11), and NVDA 2026.2 in Chrome was heard reading it on
  2026-10-07. NVDA in Edge, other screen readers, Firefox, Safari with
  VoiceOver and phones are not measured, and why Chromium
  ignores `hidden` and CSS in a skipped section is inferred from the
  measurements, not read in its source.
- The knot's worker on Safari: OffscreenCanvas in a worker is documented
  for recent Safari but was not run there. A browser without it shows no
  knot. `content-visibility` and `:has()` were exercised in Chrome only.
- Whether the Vercel and MERJ crawler findings, measured Dec 2024, still
  hold. Re-measuring is not possible without a live site; the site's own
  server logs would check it after launch.
- Whether Anthropic's on-request fetcher behaves as ClaudeBot does. Not
  separately identified in the source.
- Every claim in the Portfolio Handoff of 2026-09-22 that was read in the
  architecture chat but not re-read since. Fifteen contradictions were found
  in that handoff and reported; they are listed in that chat, not here.
