---
type: log
description: "Briefs 9 to 11, and the briefs folder taken off the repository. The master CV's role wording of 2026-10-18 carried onto the page by script (the summary, a skills item, the job aggregator's role line and two bullets); the trace passing again against the master; no \"seat\" on the page; the new CV PDF checked and committed; CAPABILITIES.md's build table relabelled by what each role did. Brief 8 confirmed live. Brief 10: this machine's load measured against Lighthouse; the quiet set passes ADR-0009; light, medium and heavy proposed from the measurements. Later rounds: Brief 11; the briefs folder off the repository; Brief 12; the first audit; Brief 13; Brief 14, gates for floor lines 7, 9 and 10, AGENTS.md and CLAUDE.md under 200 lines; Brief 15, three new projects, ADR-0013, a link preview."
status: current
---

# 2026-10-19 (UTC): The role wording

Model: Claude Opus 5.5 (claude-opus-5-5). HEAD at start: 809fa14, the
chat's, pushed; origin/main also at 809fa14. The working tree held one
uncommitted change, `cv/Waqas_Sharif_CV.pdf`, the new site CV placed by
the operator. HEAD at end: the commit carrying this log. Mode: mutating.
Brief: 9. Previous log: 2026-10-15-footer-line.md.

The session ran from about 14:00Z on 2026-10-19 (19:00 local). It
continues the conversation that ran Briefs 5 to 8.

## What was asked

Brief 9, which is never committed, so its substance is here. The master
CV changed on 2026-10-18 at 21:33Z to the operator's clarified
description of his role. The chat measured the trace against it on
2026-10-19: 373 traced, 4 not traced, FAIL.

1. Bring `site.json` and `items.json` to the master, with the cut rules
   as before; show the trace passing, and its defeat.
2. The longer summary and the eight-item skills line: layout at 360 and
   1366 px and the standing checks; say what moved.
3. A search of the built page finding no "seat".
4. The new CV PDF: check it as in Brief 6, and its MD5,
   03a9be1dd2a404b482aebd71aebafb15; commit it on its own, after the
   content; both download links still resolving to it.
5. The role rule in the seat's handoff, replaced: no wording may imply
   he cannot code, or that the AI designed the work; the difference from
   other ways of building shown by evidence, never by a stated contrast;
   "seat" kept to records, logs and `CLAUDE.md`, never on the site, the
   CV or public text about him.
6. `CAPABILITIES.md`, this seat's lane: the build table's rows relabelled
   by what each did. The chat rewrites the role section and README's
   "How this project is run" after this commit.

## Live, Brief 8

[VERIFIED] At 2026-10-19T14:04:34Z, 24 live files (the page, everything
under `static/`, the CV PDF and the design-system draft) byte-identical
to HEAD 809fa14 by SHA-256; the footer line and its link on the live
page. Defeat: the same check against a18919d, the commit before the
footer, reports `index.html` and `static/site.css` as different.

## The content

[VERIFIED] The master and the copy of it this seat traced on 2026-10-16
differ in five lines. A script diffed each word by word and replaced the
changed region, with the least context that occurs exactly once in the
content, by the master's new text; the skills line became its group's
list. Nothing was retyped.

| Master line | Where on the page | Change |
|---|---|---|
| Professional summary | The Intro's lede, `site.json` `summary` | "sets the architecture, the engineering trade-offs and the standards, and directs AI seats that implement and audit to them" becomes "designs the architecture and the algorithms, makes the engineering trade-offs, and directs coding agents that implement to written specifications, verifying their work through automated tests, mutation testing and independent audits" |
| AI-Native Development | Skills, `site.json` | An eighth item, "Directing and Reviewing Coding Agents" |
| Job aggregator, italic line | The item's layer 2, `items.json` | "the blueprint, the architecture, ... AI seats wrote the code and the audits" becomes "the design, the algorithms, ... Claude Code writes the code to specifications I approve" |
| Job aggregator, method bullet | Its depth, bullet 05 | "four-seat" to "four-role", "every seat" to "every role", "read-only seat" to "read-only reviewer" |
| Job aggregator, review bullet | Its depth, bullet 06 | "the AI seats missed" to "the coding agents missed" |

The page changes in exactly these five places. It grew by 179 bytes, 51
gzipped.

**Trace.** [VERIFIED] 378 blocks, 0 not traced; summary 1 of 1, skills
lines 10 of 10, italic-line sentences 17 of 17, bullets 28 of 28; PASS.
Defeats, each exit 1:

- the page before this change: 373 traced, 4 not traced, the chat's
  measurement reproduced;
- "coding agents" made "AI agents" in a copy of the master, the copy
  differing only at line 85: 1 not traced, bullets 27 of 28;
- the new skills item removed from a copy of the page: skills lines 9 of
  10.

Control, the page unchanged: exit 0.

**No "seat".** [VERIFIED] A case-insensitive search of the built page: 0
hits. The page before the change: 6.

**Build twice:** identical across the 14 generated files.

Commit 33bbff9. The PDF follows in its own commit, d053c17.

## What moved

Measured in headless Chrome against the page before, light and dark, under
reduced motion; screenshots of the Intro and Skills at both widths.

- **The summary** grows by one line at 1366 px (304 to 332 px high) and
  three at 360 px (508 to 588 px).
- **The new skills item** wraps to two lines at both widths, as
  "Architecture Decision Records (ADRs)" and the Pandas item already do.
  At 360 px the AI-Native Development card grows by 60 px; at 1366 px its
  row of four cards, which take the tallest card's height, grows by 51
  px.
- **Nothing else changes shape;** what follows shifts down. The page is
  78 px longer at 1366 px and 140 px longer at 360 px. No horizontal
  overflow at either width.

## The standing checks, on the new page

One harness at a time, headless, each defeat first, 14:09Z to 14:40Z.
Chrome 154.0.8037.98, Edge 155.0.4283.62, each read from its file.

| Check | Defeat case, result | The page |
|---|---|---|
| Tree at load, full mode | 0403c68 against its reference: 4 of 4 loads differ | 32 of 32 loads match the page without the rule |
| Tree at load, default mode | The planted Intro paragraph: 1 node added | 32 of 32 loads add no node |
| Keyboard | Close hiding before moving focus: 58 of 60 | 60 of 60 |
| axe-core 4.14.0, 360 and 1366 px, light, device dark, switched dark, as loaded and all open | Planted faint text and an image without alt: violations in 12 of 12 cells | 0 violations in 12 of 12 cells |
| Anchors | The rule without its `:has(:target)` undo: 75 of 132 landed | 132 of 132 |
| Joined words, NVDA model | 6812c4f: 58 at 1366 px, 59 at 360 px, in Chrome and Edge | 0 at both widths, in both |

**The summary and the new skills item, as the NVDA model reads them,**
at 1366 and 360 px: the summary one line, every space present; the item
"Directing and Reviewing Coding Agents" one line, though it wraps on
screen.

**Lighthouse: not passed this session.** Lighthouse 13.5.0, default
mobile, five runs each, interleaved, served locally without compression.
Two sets:

| Set | Variant | LCP median | CLS | TBT median | TBT runs |
|---|---|---|---|---|---|
| 1, ending 14:40Z | This page | 2,286 ms | 0 | 361 ms | 436 613 361 212 236 |
| 1 | The page before it, 809fa14 | 2,352 ms | 0 | 300 ms | 300 200 268 378 509 |
| 1 | Defeat: a 600 ms script | 2,106 ms | 0 | 1,922 ms | fails |
| 2, 14:41Z to 14:48Z | This page | 2,552 ms | 0.031 | 515 ms | 529 515 454 458 730 |
| 2 | The page before it | 2,517 ms | 0.031 | 580 ms | 580 658 512 630 420 |
| 2 | Defeat | 2,282 ms | 0 | 2,249 ms | fails |

Both pages fail ADR-0009's 200 ms blocking-time limit in both sets, and
in the second its 2,500 ms paint limit. The page before it is the same
bytes that measured LCP 2,258 ms and TBT 29 ms on 2026-10-15. Measured,
not a cause: before the second set, with no harness of this seat
running, the machine's CPU load read 62%, with the operator's Chrome (21
processes), VS Code and Notepad among the busiest. During the second set
it read 10 to 71%, median 42%, in 30 samples, but those samples include
Lighthouse's own browser, so they do not measure other programs; the
first draft of these records said they did.

**A third set, 2026-10-19T19:46Z to 19:51Z (2026-10-20 local),** after the
operator closed his programs; his Chrome's main process and Notepad
still ran but used 0.3% and 1.0% of the machine over 20 s. This page:
LCP 2,451 ms, CLS 0, TBT 427 ms (runs 908 280 429 427 224); the page
before it: 2,366 ms, 0, 317 ms (243 377 675 317 46); the defeat 2,008
ms. Both fail again.

What was ruled out, measured: the laptop was plugged in, on the Balanced
plan with no power-saving overlay. Lighthouse's own speed index for the
machine (`benchmarkIndex`, median per variant) was 1,741 to 1,859 in the
third set against 1,631 to 2,032 on 2026-10-15, so the machine was not
slower on its short benchmark; yet on the same bytes, every main-thread
category took 2.5 to 4 times as long (style and layout 199 to 485 ms,
script evaluation 45 to 205 ms, long tasks 1 to 3 per run against 2 to
7). A slowdown even across every category points at contention during
the page's work, not at the page.

What was found, not tested as the cause: another Claude Code session, in
the operator's job-aggregator repository, was running mutation testing
(`tools/mutate.py`, which reruns that project's test suite repeatedly)
from 2026-10-19T17:53Z, through the third set. This seat did not touch
it. Whether anything like it ran during the first two sets is not known.

Within each set the two pages overlap run for run, so no set shows a
cost of the change; but ADR-0009 counts a fail on any machine, so
Lighthouse stays open until a set passes with no other sustained load.

## The CV PDF

[VERIFIED] The operator placed it; the CV chat built it. 58,639 bytes,
MD5 03a9be1dd2a404b482aebd71aebafb15, as the brief states; SHA-256
be4f9102...0ad2be.

**Its name on disk was lower case,** `waqas_sharif_cv.pdf`, where git
tracks `cv/Waqas_Sharif_CV.pdf`. On this Windows checkout git matches
names without case, so a commit would still have stored the tracked name,
but Brief 6's check exists because the host matches with case: the live
site answers 404 for the lower-case name. The file was renamed on disk to
the tracked name, its content unchanged (MD5 rechecked).

Brief 6's 15 checks, pypdf 6.20.0 and xpdf's pdftotext 4.00, after the
rename: 14 pass. One A4 page (595 by 842 pt); Title "Waqas Sharif CV",
Author "Waqas Sharif", no other properties, no XMP block; 4 fonts, all
embedded (Carlito Bold, Regular, Italic; OpenSymbol); 3 links, each to an
address in the master's header, each answering 200 on a GET at
2026-10-19T14:11:28Z with no redirect; tagged; text extractable, 608
words; no em or en dash; no UC Davis certificate; no phone number; 41
numbers, every one in the master. The one fail is the probe for this
machine's user name, which is "waqas", as in Brief 6: 5 occurrences, all
required fields (Author, Title and the three link addresses), none a
path form.

Defeat: the doctored copy, rebuilt from this PDF, fails 13 of the 15,
each on its planted fault, as in Brief 6.

The new wording, searched in the text joined across line breaks: the
summary's "designs the architecture and the algorithms, makes the
engineering trade-offs, and directs coding agents", the skills item, and
"Claude Code writes the code to specifications I approve" present; "AI
seats", "four-seat" and the old summary wording absent; no "seat",
"vibe", "operator" or "routing". Defeat: the PDF before it fails 8 of
these checks. One check, the old italic line's "the blueprint, the
architecture, the trade-offs and the decisions are mine", is absent from
both, so it has no defeat; the earlier CV never carried that sentence.

Both download links on the built page, the Intro's and the footer's,
point to `/cv/Waqas_Sharif_CV.pdf`, the path git tracks; served locally,
it returns the new file's MD5.

## The brief's claim about gate B

"Until this is fixed, gate B refuses every commit, the chat's included."
[VERIFIED] It does not. Gate B rebuilds the staged source and compares
the staged output; it never reads the master. Run on the index as it
stood, 809fa14's content with the master already changed: gates A, B and
C passed, exit 0. The trace runs by procedure before a content commit,
not as a gate.

## CAPABILITIES.md

This seat's lane. The build table: "Seat" becomes "Role"; rows labelled
"Architecture and direction", "Decisions and briefs: a Claude chat",
"Implementation: Claude Code", "Design prototype: Claude Design". His
row's "corrected the seats" becomes his account of 2026-10-19: he
reviewed the design, the logic and the tests and had them corrected. The
design row now says Claude Design built the prototype from his six
reference sites and the content pack, and he reviewed it (ADR-0011). The
stack's AI tooling row, the file's header lines and the Highlights label
no longer say "seat". Left for the chat: its role section, its Highlights
line on "a second seat", and README's "How this project is run".

## Decisions this seat took, and why

- **The master's changes applied by a word diff against the last traced
  copy,** not retyped, and each replacement required to occur exactly
  once, so a wrong match fails rather than edits two places.
- **The CV's on-disk name restored to the tracked case,** a rename only,
  since a later `git add` from a case-sensitive tool could otherwise
  carry the lower-case name.
- **"Seat" removed from the rest of this seat's lane in
  `CAPABILITIES.md`,** beyond the table the brief names, because the
  rule covers public text about him and interviewers read that file.

## Errors this seat made

- A wording-check script crashed printing a bullet character to the
  console; rerun with the environment's encoding setting, which `-I`
  ignores, it crashed again. The checks it had already printed stood;
  the lines it was printing were read from the text file instead.

- The first draft of these records said the CPU was "10 to 71% busy
  with other programs" during the second Lighthouse set; those samples
  include Lighthouse's own browser. Corrected above and in
  `CAPABILITIES.md` and `STATE.md` before the push.

## What is next

- Lighthouse, five each, with no other sustained load (the job
  aggregator's mutation run finished): this page against the page
  before it. Until then, ADR-0009 is not shown met for this round.
- The operator's push; then the live check of this round.
- The chat: the role section and README, after this commit.
- For him: listing the site in emmabostian/developer-portfolios.

# Round 2, 2026-10-19 (UTC): Brief 10, the machine's load against Lighthouse

The session continued into Brief 10, pasted by the operator. HEAD at the
round's start: 12084bc, the chat's, pushed.

## Brief 9 live

[VERIFIED] At 2026-10-19T19:57:34Z, after the operator's push of
33bbff9 to bec7623: 24 live files byte-identical to HEAD by SHA-256; the
live page has the new summary, the new skills item and the review
bullet, and 0 hits for "seat"; the live CV PDF's MD5 is
03a9be1dd2a404b482aebd71aebafb15. The check's defeat, an older commit,
was shown earlier this session.

## What was asked

Brief 10, which is never committed. The operator's decision of
2026-10-19: a Lighthouse set counts only at light or medium load on this
machine; a set at heavy load is void and repeated once the load falls;
at medium the set is run, not deferred; every result is reported with
its level and compared only within it; a fail at light or medium is a
fail. Where the levels begin and end is not decided: the operator chose
to set them from measurement. Measure under the job aggregator's
mutation run (another Claude session, not to be stopped, slowed or
changed), then quiet, then optionally at controlled loads between; report
raw numbers, the quiet set against ADR-0009, and proposed levels with
their basis. The chat writes the ADR-0009 row; the operator decides.

## How it was measured

`cpu10.ps1` (scratchpad): Windows' counters once a second for 60 s,
`\Processor(_Total)\% Processor Time`, `\Memory\Available MBytes` and
`\Memory\Pages/sec`; then committed memory, and the processes using most
CPU over 5 s and most private memory. Memory was added after the first
phase showed it mattered; the first phase has CPU only. A Lighthouse set:
13.5.0, default mobile, five runs each, interleaved: the live page, the
same bytes served locally without compression, and the 600 ms defeat.
Each run's TBT, LCP, CLS and `environment.benchmarkIndex` were kept. A
reading during each set includes Lighthouse's own browser and is
reported only as that.

## The machine

7.7 GB of RAM, a commit limit of 31.7 GB, 12 logical processors, plugged
in, Balanced power plan. Microsoft Defender's scanner (`MsMpEng`) used
6 to 10% of the machine in most readings; Windows Update's background
download and Disk Cleanup appeared from 21:48Z, at up to 8% and 6%.

## The sets

Medians over the 60 s before each set.

| Set, UTC | Chrome | CPU | Available memory | Pages/s | Committed | Live TBT, LCP | Local TBT, LCP | Defeat TBT | ADR-0009 |
|---|---|---|---|---|---|---|---|---|---|
| Under the mutation run, 21:14 to 21:19 | 154 | 38% (mean 42.7) | not recorded; 235 MB at 21:22 to 21:23, 139 MB at 21:28 to 21:29 | not recorded; 13,539 and 13,833 then | 30.9 and 31.0 of 31.7 GB then | 516, 2,143 | 350, 2,455 | 2,117 | fails |
| Quiet, 21:58 to 22:02 | 155 | 34.9% | 850 MB | 5,969 | 22.9 GB | 63, 1,670 | 42, 2,255 | 1,854 | passes |
| Controlled: 6 of 12 cores busy, 22:09 to 22:13 | 155 | 77% | 444 MB | 7,581 | 22.7 GB | 25, 1,607 | 73, 2,256 | 1,826 | passes |
| Controlled: 600 MB held, with the 6 cores still busy until 22:22:44, 22:19 to 22:23 | 155 | 51.3% | 716 MB | 16 | 22.7 GB | 45, 1,667 | 33, 2,255 | 1,790 | passes |
| Controlled: 850 MB held, 22:30 to 22:34 | 155 | 32.7% | 994 MB | 6,834 | 23.1 GB | 36, 1,654 | 39, 2,257 | 1,850 | passes |

Runs, TBT in ms, in order:

- Under the mutation run: live 784 628 312 516 305; local 246 483 350 414 331; defeat 1949 1933 2117 2167 2148. benchmarkIndex 1,077 to 2,062.
- Quiet: live 280 74 63 0 11; local 36 64 42 25 43; defeat 1814 1888 1859 1852 1854. benchmarkIndex 1,703 to 2,313.
- 6 cores: live 80 0 25 22 36; local 85 57 73 13 92; defeat 1852 1905 1762 1769 1826. Local benchmarkIndex 1,598 to 2,068.
- 600 MB: live 156 76 45 20 38; local 94 33 59 13 26; defeat 1790 1766 1795 1760 1823.
- 850 MB: live 36 12 47 44 15; local 53 36 39 37 60; defeat 1893 1907 1850 1761 1764.

Every JSON report and every reading is kept in the scratchpad,
`load10/`.

**The quiet set passes ADR-0009** for the live page (LCP 1,670 ms, CLS 0,
TBT 63 ms) and the local copy (2,255 ms, 0, 42 ms); the defeat fails in
every set. That answers Brief 9's open Lighthouse check. The local
figures match 2026-10-15's (2,255 ms, 49 ms) on Chrome 154.

## What the numbers show

- **Memory, not CPU, separates the failing set from the passing ones.**
  CPU before the failing set (median 38%) was within the range of the
  passing ones (33 to 77%); the controlled load at 77% CPU passed.
  Available memory near the failing set was 139 to 235 MB with
  committed memory at 97 to 98% of its limit; every passing set had 444
  MB or more and 72 to 73%. In the failing set every main-thread
  category took 2.5 to 4 times as long as on 2026-10-15 (Brief 9's
  third set), as paging to disk would cause.
- **What was holding memory under the mutation run,** private memory at
  21:22Z: VS Code 8.1 GB over 42 processes, Claude 4.3 GB over 17,
  `vmmem` 3.0 GB (the virtual machine behind Claude Cowork, in the
  operator's account), Chrome 2.9 GB over 28. The mutation run's own
  processes held about 0.05 GB. With Cowork's machine and Chrome closed,
  committed memory fell from 31 to 22.3 GB.
- **`benchmarkIndex` does not separate them:** 1,077 to 2,062 in the
  failing set against 1,598 to 2,313 in the passing ones.
- **Not reproduced:** holding 600 or 850 MB did not bring available
  memory near the failing level; Windows paged other programs out and
  kept 556 to 1,032 MB available. A larger hold was not run: it would
  have pushed the whole machine into paging and slowed the job
  aggregator's session, which the brief forbids.
- **Paging per second is too noisy to place a boundary:** a median of
  16 in one passing set and 7,581 in another.
- **Chrome changed version mid-round:** it updated from 154 to
  155.0.8059.85 when the operator closed it, 21:48Z; the failing set ran
  on 154, the passing ones on 155. The 154 passes of 2026-10-15 give the
  same local figures as the 155 quiet set.

## Proposed levels, for the operator and the chat

Read over the 60 s before a set, with `cpu10.ps1`'s counters; available
memory first, because it is what separated the results.

- **Light:** available memory 800 MB or more, CPU median 40% or less.
  Basis: the quiet set (850 MB, 34.9%) and the 850 MB set (994 MB,
  32.7%), both passing.
- **Medium:** available memory 440 to 800 MB, or CPU median 40 to 77%.
  Basis: the 6-core set (444 MB, 77%) and the 600 MB set (716 MB, 51%),
  both passing. 77% is the highest CPU measured.
- **Heavy, void:** available memory under 440 MB, or committed memory
  over 90% of its limit, or CPU over 77%. Basis: the failing set (139 to
  235 MB, 97 to 98% committed). The 440 MB edge is the lowest passing
  reading; the true edge lies somewhere between 235 and 444 MB and is
  not measured. The 90% edge lies between 73% (passing) and 97% (failing)
  and is not measured. Above 77% CPU nothing was measured, so it is
  heavy until measured.

Each edge can be refined by any set run near it, since every set now
records the reading.

## Errors this seat made, Brief 10

- The first local server was started with a name that is not a variant
  directory and answered 404; caught by a request before any set ran.
- The first quiet attempt filtered out Lighthouse's error and left two
  headless Chrome processes; found, stopped by their Lighthouse profile,
  and the cause (Chrome's first launch after its update) found by a
  probe run.
- The CPU load's worker processes do not carry the script's name, so
  the stop script stopped only their parent and reported "0 left", a
  check that could not fail. The workers ran on until their own
  deadline, 22:22:44Z, into the 600 MB set, which is reported as a
  combined point.
- A first draft of the CAPABILITIES.md limit said the four failing sets
  ran at 139 to 235 MB available; only the last was followed by a
  memory reading, minutes after it. A first draft of the highlight said
  the cause was found; it is indicated, not reproduced. Both corrected
  before the commit.

## What is next

- The chat: Report 10; the ADR-0009 row on the levels, from it.
- The operator: deciding the levels.
- For him: listing the site in emmabostian/developer-portfolios.

# Round 3, 2026-10-20 (UTC): Brief 11, Report 10's close-out

The session continued into Brief 11, pasted by the operator, after the
Claude Code process exited with code 3221226505 (0xC0000409, a fail-fast)
partway through the first attempt; nothing had been written. Its log
showed event-loop stalls of about half a second with thousands of major
page faults each, which fits the memory pressure of round 2; the cause of
the exit is not tested. HEAD at the round's start: 750faec, the chat's,
pushed. It adds ADR-0009's Changes row of 2026-10-20, read this round:
the level is the worse of the memory and CPU readings over the minute
before a set; committed memory and the Chrome version are recorded but
set no level.

## What was asked

1. `CAPABILITIES.md`: beside the memory finding, the Chrome versions;
   and the highlight's "battery and machine speed were ruled out by
   measurement" kept only where a measurement supports each part.
2. The handoff: next actions to ADR-0009's levels; the portfolio-gallery
   review no longer this seat's (the gallery is public; reviews come
   through the chat); the listing merged (pull request 4350); the site
   not to go on his master CV.
3. Records only; the standing checks a records-only change needs.

## What was done

- **Chrome versions.** Added to the limit and the highlight: the four
  failing sets of 2026-10-19 ran on Chrome 154, the passing ones on 155
  after it updated itself at 21:48Z; against that, 154 passed on
  2026-10-15 (local LCP 2,255 ms, TBT 49 ms; 155 quiet: 2,255 ms, 42 ms).
- **The highlight's claim, checked part by part.** Battery: read once,
  at about 19:53Z on 2026-10-19, plugged in, between the third and
  fourth failing sets; nothing was read for the first two, so "ruled
  out" became "plugged in when checked". Machine speed: Lighthouse's
  `benchmarkIndex` read 1,077 to 2,062 in failing runs and 1,598 to
  2,313 in passing ones, so the measurement shows the short speed test
  did not separate them, not that speed was ruled out; reworded to that.
- **The limit** also notes that since 2026-10-20 a set counts only at
  light or medium load.
- **STATE and the completed list.** The levels row closed into
  completed, with the listing (his account, through the chat) and the
  master-CV answer; the blocked rows they cleared removed.

## Checks

[VERIFIED] The page did not change: two builds as of 2026-10 left
`index.html` and `static/` byte-identical to the committed files; the
content trace against the master passes. No page check applies to a
change that leaves the built page as it was (`docs/reference/standing-checks.md`
covers changes to the built page). Gates on the commit.

## Errors this seat made, Brief 11

- None found this round.

# Round 4, 2026-10-21 (UTC): the briefs folder off the repository

Waqas Sharif's instruction in this session: the briefs folder must not
appear on GitHub. It still did, because `briefs/README.md` was tracked
and `.gitignore` ignored the folder's contents (`briefs/*`) with that one
file excepted. Git cannot re-include a file whose parent folder is
ignored, which is why the earlier rule was written that way.

## What was done

- `briefs/README.md` untracked with `git rm --cached`; the file stays on
  disk, outside the repository.
- `.gitignore`: `briefs/`, the whole folder, with a comment naming his
  instruction.
- `README.md`: the pointer "Why briefs are not committed" moved from
  `briefs/README.md` to `CLAUDE.md`, Briefs, which says the folder is
  gitignored.
- `MAP.md` regenerated: 40 documented files, the briefs README gone.

[VERIFIED] `git ls-files briefs` lists nothing; `git check-ignore`
reports `briefs/README.md` and `briefs/architecture.md` ignored by the
new rule.

## Left as it was, and why

- **Gate A** still refuses anything under `briefs/` except a README
  (`tools/gates.py`). With the README untracked the exception never
  applies; changing what the gate blocks is ADR-0007's, so it is left
  for the architecture chat. ADR-0007 says only that the briefs are never
  committed, which the change keeps.
- **`CLAUDE.md`'s gate table** ("anything in `briefs/` but its README")
  still describes gate A as it is.
- **History:** the README remains in commits before this one; removing
  it would rewrite pushed history, which this seat does not do.

# Round 5, 2026-10-21 (UTC): Brief 12, gate A and the audit brief

## What was asked

Brief 12, which is never committed. Part 1: ADR-0007 blocks "the
briefs" with no exception for their README; the exception lived only in
`tools/gates.py` and `CLAUDE.md`. Drop it, reword the gate's docstring and
refusal message to point to `CLAUDE.md`'s Briefs section, show the defeat
(the README staged with `-f` refused), apply the operator's approved
update block to `CLAUDE.md`'s gate table, and sweep for anything else
naming the README as tracked. Part 2: write the brief for a cold,
read-only audit seat (his Working Method, sections 2.2 and 6.5) covering
the wording about Waqas on every surface, an overall audit, and a full
visual pass of the live site; context, not conclusions; not naming a
visual issue he has seen. Part 3: the footer is the master's; change
nothing in it.

## Part 1

[VERIFIED] Before the change, `briefs/README.md` staged with `-f` passed
gate A: only gate C refused it, for a stale map. After it, the same
staging is refused by gate A by name, "briefs are working space and are
never committed (CLAUDE.md, Briefs)"; another brief staged with `-f` is
refused the same way; `CHAT_STATE.md` staged with `-f` is still refused.
Each case was unstaged afterwards. The docstring names the new defeat
case. `CLAUDE.md`'s row A reads "anything in `briefs/`".

The sweep: no current document names the README as tracked. Mentions
remain as history in logs, `docs/reference/completed.md` (a 2026-09-26
row) and two records' text (ADR-0001 and ADR-0006, which cite it as a
document); they are left as written and reported to the chat.

## Part 2

The audit brief is in `briefs/audit.md`, gitignored, and was given to
the operator as one paste-ready block. It carries the authority order and
the scope floor in full, the wording rules of 2026-10-19 in full, how to
get the master CV's path (from the operator, never stored), the machine
rules (ADR-0009's levels of 2026-10-20, closing Chrome and Claude Cowork
before Lighthouse, never his visible Chrome), the harnesses' tools and
where their rebuild notes are, and where the report goes. It names no
finding and no visual issue.

The report's home is new: `logs/audit/README.md`, an index modelled on
the job-aggregator project's (the operator's decision there of
2026-09-30, carried in his Working Method): one report per audit, its
format, what a report may never contain in a public repository, and that
the implementing seat commits it unchanged. `logs/README.md` points to it.

## Part 3

Nothing in the footer, the content or the page changed.

# Round 6, 2026-10-21 (UTC): the first audit committed

The audit seat ran the first cold, read-only audit of this repository and
the live site, from the audit brief, about 10:25Z to 11:45Z, and wrote
`logs/audit/2026-10-21-first-audit.md` and its index row. The operator
asked this seat to commit both unchanged with `STATE.md`, remove the
index's placeholder row, regenerate the map, and record what is done
with each of its 22 findings, routing F1 to the master CV's chat; F6,
F7, F12 and F11's open questions to the architecture chat; F10's scope
question and F16 to him; F2 as outside the repository.

## The report checked before committing

[VERIFIED] Read whole, 693 lines. No path into his private material: the
only addresses are public URLs already on the page or GitHub's public
API. No master text that is not on the live page: what it quotes (the
footer line, the job aggregator's role line, the summary's phrase) is on
the page. Nothing of a brief's beyond his wording rules, whose substance
is already public (`README.md` line 35). No em-dashes. Committed
unchanged; the only edit in `logs/audit/README.md` is the removal of the
"No audit yet." row, as the report itself asked.

## Each finding, and what is done with it

| Finding | Owner | What is done |
|---|---|---|
| F1, the footer names no author of the code (master text) | The master CV's chat, through Waqas | Routed. The footer is the master's Portfolio Footer word for word (ADR-0008 Changes, 2026-10-15); nothing on the site changes until the master does, and the trace will then require the new line |
| F2, the Streamlit "Live app" link opens a sleeping app | Outside the repository: Waqas's app | Routed to him. Whether to wake it, keep it awake, or change the link's text is his; a text change would come through the master |
| F3, certificate cards show no link cue on touch screens | This seat, on a brief (a visible change within ADR-0011) | Proposed for the chat's brief: show "View credential" where hover is not available, then the standing checks |
| F4, at 360 px the figure card covers part of "592" | This seat, on a brief | Proposed for the chat's brief: a layout fix at phone width, checked by screenshots at both widths |
| F5, research 0004 and a log imply he cannot write languages he lists | This seat, on a brief | Proposed: a dated annotation in research 0004 correcting it under the rule of 2026-10-19; the 2026-10-07 log is not modified, its correction a note in a later log |
| F6, portfolio-gallery public, `LICENSE` and `README.md` still call it planned | The architecture chat (ADR-0012) | Routed |
| F7, ADR-0004's gateable lines never built as gates | The architecture chat and Waqas | Routed: build the gates or amend the record |
| F8, axe leaves most contrast as "needs review" | This seat, on a brief | Proposed: a contrast check that can fail beside axe in the standing checks, with its defeat; ADR-0011's Confirmation wording is the chat's |
| F9, `README.md` says "operator", and a stale sentence on what is never committed | The "operator" line with F10's answer; the stale sentence this seat's, on a brief | Routed with F10; the sentence proposed for correction |
| F10, "seat" or "operator" in 21 files outside records, logs and `CLAUDE.md` | Waqas: which files count as records | Routed. After his answer each file goes to its lane |
| F11, `CAPABILITIES.md` behind in five places | Its open questions the chat's; its date line, CLS, dated counts and timeline order this seat's | Open questions routed; the rest proposed for the next records round, re-measured |
| F12, the decision index's Pending list | The architecture chat | Routed |
| F13, a local date written as UTC | This seat: its own error | Confirmed: round 4 above and its index row say 2026-10-21; the work was 2026-10-20 UTC (2bf8e41 at 22:38:01Z). Logs and index rows are not modified; this row is the correction. `.gitignore`'s comment date is proposed for the next round |
| F14, ADR-0002's Confirmation and `CLAUDE.md`'s "anywhere" | The architecture chat | Routed (not in the operator's list; a record and `CLAUDE.md`, so the chat's) |
| F15, `STATE.md` listed a push that had happened | This seat | Done: the row cleared in this commit. The lag is built in, since a commit cannot record its own push |
| F16, judgements on how the agent's part is phrased | Waqas; the role line and summary are master text; `CAPABILITIES.md` line 166 this seat's, lines 294 to 298 the chat's | Routed to him |
| F17, scripts off, the menu stays on "Intro" | This seat, on a brief | Proposed: no static current-section mark without the script |
| F18, the tree-at-load defeat built here fires at 360 px only | This seat, on a brief | Proposed: run the standing defeat (0403c68) at both widths and record where it fires |
| F19, the 600 ms defeat fails by LCP, not TBT | This seat, on a brief | Proposed: a defeat that blocks after first paint, so the TBT check is shown able to fail |
| F20, a stale code comment; `--page` missing from commands.md | This seat, on a brief | Proposed for the next round |
| F21, `.commitmsg/` leftovers | Waqas | Routed: the files are the chat's, deleted by him after their commits (commands.md); this seat does not touch them |
| F22, commit messages hold "seat" or "operator" | None | Reported only; history is not rewritten |

The audit's Lighthouse set counted at medium load and passed ADR-0009
on the live page (LCP 1,725 ms, CLS 0.031, TBT 113 ms).

## Errors this seat made

- F13, above: a local date written as UTC in round 4.

# Round 7, 2026-10-21 (UTC): Brief 13, Part 0, the master's new role wording

Brief 13 arrived pasted at about 21:30Z (2026-10-22 local). Before it,
the chat committed c25bf08 (the first audit's findings in its lane: F6,
F9, F11's waiting list, F12, F14, and F16 in its lane) and 9ad8c45 (a
README fix), and Waqas pushed both. His answers, given in this session
on 2026-10-21 and recorded here as round 6 said they would be: F2, leave
the Streamlit app asleep ("the streamlit on free plan has this so let it
be ... they can just click one button"); F10, STATE.md, docs/reference/
and docs/deferred/ count as records ("if not that then what else will
they be?"); F16, raised to the chat and the CV chat, in his words to
appear credible, never passive or defensive; F21, the `.commitmsg/`
folder deleted by him. The brief adds a fact from him: he used Claude
Code from Rahzaan onward, not before.

## Part 0: what was asked

The CV chat changed the master at 2026-10-21T21:19:18Z (file time), on
his approval, resolving F1 and F16: the summary's second sentence, the
job aggregator's role line, and the Portfolio Footer. Carry them onto
the page by script from a diff against the last traced copy; the trace
to pass, each defeat to fail; the footer's address to occur exactly
once. The new CV PDF, MD5 5a561a83664af0797039a67cbf7563d3, on disk in
lower case: checked as in Brief 6 and committed on its own under the
tracked name. The page's standing checks; Lighthouse by ADR-0009's
levels.

## Part 0: what was done

[VERIFIED] The master and the copy traced on 2026-10-19 differ in four
lines: the three above and the footer's italic note, which records the
revision and is not page text, so it was left out by name. The script
(Brief 9's, with that one skip) replaced each changed region with the
least context occurring once in the content. Each claim of the new
footer was checked against the repository before it went on: he
architected the site (the decision-maker on every record); he set its
look (ADR-0011: the prototype built from his six reference sites, which
he reviewed); its implementation delegated to Claude Code (README.md and
CAPABILITIES.md say the same); he tested it with a screen reader
(ADR-0010 Changes, 2026-10-07, his NVDA run). f2ce13f.

Trace: 378 blocks, 0 not traced; summary, footer, footer link and
italic-line sentences complete; PASS. Defeats, each exit 1: the page
before the change (3 not traced, exactly the three lines); "speed" made
"pace" in a copy of the master, the copy differing only at line 23 (the
footer, 0 of 1); the role line shortened in a copy of the page
(italic-line sentences 16 of 17). Control exit 0. The footer's address
occurs once in the line. Builds twice identical. No "seat" or
"operator" on the page.

The CV PDF. [VERIFIED] 5241916. It arrived as `cv/waqas_sharif_cv.pdf`;
renamed on disk to the tracked `cv/Waqas_Sharif_CV.pdf` (checked with ls
against git ls-files), MD5 unchanged. Brief 6's 15 checks: 14 pass, the
fifteenth the machine user-name probe, 5 occurrences, all required
fields, as before. One A4 page; Title and Author only; 4 fonts embedded;
3 links, each 200 with no redirect at 21:36:26Z; 613 words; no dashes;
41 numbers, all in the master. Its doctored copy fails 13 of 15. The new
wording present and the old absent, no "seat", "operator", "vibe" or
"routing", MD5 as given: 12 of 12; the PDF before it fails 5.

The standing checks, each defeat first, 21:38Z to 22:08Z. Chrome
156.0.8078.47 (it updated itself since 2026-10-19; read from its file),
Edge 155.0.4283.62. Tree at load: full mode 32 of 32 loads match, default
adds no node in 32 (defeats: 4 of 4 differ; 1 node added). Keyboard 60
of 60 (defeat 58). axe 0 violations in 12 of 12 cells (defeat 12).
Anchors 132 of 132 (defeat 74). Joined words 0 at 1366 and 360 px in
Chrome and Edge (defeat 58 and 59); the new footer and role line each
read as one line by the NVDA model.

Lighthouse at light load (ADR-0009 Changes, 2026-10-20): the 60 s before
read available memory median 1,124 MB and CPU median 22.9%, both light;
committed 24.0 of 31.7 GB. This page LCP 2,255 ms, CLS 0, TBT 42 ms
(runs 148 27 42 31 45); the page before it 2,255 ms, 0, 23 ms; the
600 ms defeat TBT 1,852 ms, failing. After the set: 1,385 MB, CPU 17.2%.

What moved: the summary's height is unchanged; the role line adds 24 px
to Projects and the footer about the same; the page is 47 px longer at
360 px and 48 px at 1366 px; no horizontal overflow.

## Errors this seat made, round 7

- A patch script written through a bash heredoc turned its escaped line
  breaks into real ones and failed to compile; nothing was written. The
  handoff's first tool trap, again; and a records command written the
  same way failed to parse, nothing run. Both rerun from files.
- A PDF wording script crashed printing a bullet character after every
  check had printed; rerun without that line.

# Round 8, 2026-10-21 (UTC): Brief 13, Parts 1 to 4

## Part 1: CLAUDE.md

[VERIFIED] 35b71fa. The three blocks Waqas approved on 2026-10-21, worded
to fit: Conventions, no absolute URL to the site's origin in the built
page, a document read apart from the site such as the CV PDF may give the
full address (ADR-0002 Changes, 2026-10-21); a new Audits section, reports
in `logs/audit/`, the audit seat writing its report and index row, this
seat committing them unchanged; and under Writing, where "operator" and
"seat" may stay: the decision records, the logs, STATE.md,
docs/reference/, docs/deferred/ and CLAUDE.md, everything else using his
name.

## Part 2: the first audit's findings in this lane

**W1, the stranded "In depth" button.** [VERIFIED] 78f13ce. The proof
links now wrap among themselves in the left column of a two-column grid,
and the button keeps the right column beside their last row. The button
had `margin-left: auto` in a wrapping flex row, so when the row wrapped
it went to a row of its own, pushed right. The approved look is kept,
the button at the right of the links; on the research card at 1366 px
the two links now stack, with the button beside the second.

**F3, the certificate cards on touch.** [VERIFIED] On a screen without
hover, `@media (hover: none)`, "View credential" shows from the start. An
emulated touch phone: opacity 1; the live page before the fix: 0; a
desktop with a mouse: 0 until hover, as designed.

**F17, the menu without a script.** [VERIFIED] The templates no longer
mark Intro as current; the script's observer marks the section in view
on load. Without a script: 0 links marked current, and the phone bar
reads "Sections"; the live page before: 2, and "Intro".

**F4 was not an overlap.** The first audit reported the probes card
covering the foot of "592" at 360 px; Report 12 repeated it and called it
wider, at 320 to 768 px, on the strength of a scan that measured the
font's box rather than the letters. Measured by ink and seen at 3x zoom
on the live page at 360 and 390 px: a clear gap, the digits' ink ending
18 px above the card's box at 390 px. A spacing fix made for it was
reverted before commit. What remains of F4 is the card's place between
"592" and "automated tests" below 1000 px, which `site.css` records as
the approved prototype's order (ADR-0011). Not changed; for Waqas.

**The layout check, a new standing check.** `layoutcheck.js`
(scratchpad; described in `docs/reference/standing-checks.md`): at nine
widths, 320 to 1920 px, scripts on and off, light, it finds text whose
ink is overlapped by other text or a painted box, an item stranded by
`margin-left: auto`, clipped text, and anything that scrolls the page
sideways, outside a named list of four deliberate cases. Its defeats,
each exit 1: the live page before the fix (12 stranded-button findings);
a copy with the probes card moved 70 px up over "592" (10 findings,
"592" overlapped at the phone widths). The fixed page, scripts on and
off: 0 findings outside the list.

**F8, a measured contrast check.** `contrastcheck.js`: every visible text
element's colour, with alpha and ancestors' opacity, against the nearest
solid background, WCAG 2 AA, light and dark, 360 and 1366 px. The page:
0 below AA; 17 elements at 360 px and 94 at 1366 px sit over a gradient
or in the floating bar and are counted as unmeasured, not passed. Defeat:
a `#c8c8c8` span planted in the Skills heading, 1.48:1 in light theme,
exit 1. ADR-0011's Confirmation still names axe; its wording is the
chat's.

**F18 and F19, answered by measurement.** The standing tree-at-load
defeat (0403c68) differs from its reference in all four cells, 360 and
1366 px, light and dark; the audit's own defeat fired at 360 px only. The
standing Lighthouse defeat, a 600 ms script at the end of the head, fails
by TBT (about 1,850 ms in every set since 2026-10-19), so it exercises
the TBT check; the audit's, at the top of the head, failed by LCP.
`standing-checks.md` now says both.

**F5, F9, F10, F13, F20.** [VERIFIED] d2003b2. Research 0004's passage
on languages reworded: the site is evidence of how he designs, directs
and verifies a build, not of which languages he lists, which is the
master's to say; a dated annotation says the earlier wording implied he
cannot code and is withdrawn; no language levels stated. The 2026-10-07
log's line ("Languages written by AI seats are not defensible as
skills") is corrected here, not edited there: it implied the same, and
is withdrawn under the rule of 2026-10-19. "Operator" and "seat" replaced
by his name, or by Claude Code for the implementer, in 34 places across
research 0002 to 0005, the design-system README, the content README, the
comments in `tools/check_content.py`, `tools/gates.py` and
`projects.html.j2`, `.gitignore` and `.gitattributes`; none remains in
those files. `.gitignore`'s comment on the chat's message files now says
Waqas makes those commits, as commands.md does (the audit's F21 note),
and its date is 2026-10-20 UTC (F13). `gates.py`'s Gate E comment points
to ADR-0007 Changes, 2026-09-26; commands.md gives `--page` (F20).

**CAPABILITIES.md, this lane.** The Design and AI tooling rows with
Waqas the subject: the visual system he chose, with his changes, from a
prototype built in Claude Design from his six reference sites (ADR-0011);
Claude Code, to which he delegates implementation, for speed. The build
table's prototype row reworded the same way. F11's numbers re-measured on
2026-10-21; live CLS given with its load level; the timeline in date
order.

**The standing checks on the page with these fixes**, 22:22Z to 22:52Z,
each defeat first: tree at load 32 of 32 full and no node added in 32
default; keyboard 60 of 60 (defeat 58); axe 0 violations in 12 of 12
(defeat 12); anchors 132 of 132 (defeat 76); layout check clean, scripts
on and off (defeats fail); joined words 0 in Chrome 156 and Edge 155 at
both widths (defeat 58 and 59). Lighthouse at light load (914 MB free,
CPU 20%): this page LCP 2,255 ms, CLS 0.0001, TBT 54 ms; Part 0's page
2,256, 0, 51; the defeat 1,852 ms TBT, failing. The trace passes, 378 of
378.

## Part 3: floor lines 7, 9 and 10, investigated

Nothing built; recommendations in Report 13. What was measured
2026-10-21: the shipped scripts write text in six places, all interface
labels (the section number and name, the scroll percentage, the
timeline's month chip, Pause and Play); the only extra script they load
is `/static/knot.js`, same origin; no storage, cookie or network API in
either; no external `src` in the page and no external `url()` or
`@import` in the stylesheet.

## Part 4: documents for a person and an AI

First-party sources read 2026-10-21: Anthropic's Claude Code memory docs;
OpenAI's Codex AGENTS.md docs; GitHub's Copilot repository-instructions
docs; Google's Gemini CLI context-file docs (updated 2026-06-18); the
agents.md site; llmstxt.org (v2, modified 2026-08-10). Built: a Start
here in README.md (388f618). Proposed in Report 13, not built: an
AGENTS.md, and a shorter CLAUDE.md (260 lines against the 200 Anthropic's
docs suggest).

## Errors this seat made, round 8

- F4: Report 12 repeated the audit's overlap and called it wider, from a
  scan that measured fonts' boxes; I also used that false overlap as one
  of the scan's two defeats. Found when an ink-measured scan stopped
  flagging it; settled by a 3x screenshot. The fix made for it was
  reverted before commit.
- The first ink-measured scan skipped "592" altogether: its rule for
  screen-reader-only text treated an element with `display: contents`
  (width 0) as hidden. Found when the planted overlap passed; fixed.
- The fixed page's copy for the first layout and screenshot runs still
  held the reverted spacing; refreshed from the build, and the layout
  check and the standing checks rerun on the true build.

# Round 9, 2026-10-22 to 23 (UTC): Brief 13, Part 5, his screenshots

## Brief 13, Parts 0 to 4, live

[VERIFIED] Waqas pushed fd73058. At 2026-10-22T22:40:16Z, 24 live files
byte-identical to the build by SHA-256; the live CV PDF's MD5
5a561a83664af0797039a67cbf7563d3.

## What he sent

Ten screenshots of the live site, light theme: eight from his portrait
monitor (a 1080 px wide screen at 100%, so a viewport of about 1065 px)
and two from his laptop (1920 px at 125%, about 1521 px). His questions:
why the portrait monitor is "treated as a mobile phone"; and that on the
laptop "the button is a bit off".

## What each showed, and what was done

- **The portrait monitor gets the phone's timeline.** The site never asks
  what device it is on; it reads the window's width. The to-scale
  timeline started at 1180 px, a threshold taken from the prototype's
  breakpoints (logs/2026-10-05-styled-site.md), so a 1065 px desktop
  window got the stacked list meant for phones. ADR-0003 Changes,
  2026-10-05, says the desktop timeline stays to scale. Asked, Waqas chose
  the to-scale timeline from about 1040 px (2026-10-22). Measured first:
  below 1180 a one-month card cut its title (the Crypto card's third line
  at 1065 px), and at 980 px words broke inside themselves
  ("Professional", "Specialization"). Done: the cards now grow past their
  months' height when a title needs the room (no change at 1180 px and up,
  where every title already fit), and the threshold is 1060 px, the
  narrowest width at which no card's word breaks: at 1040 and 1050 px
  "Specialization" still did. Below 1060, the stacked list. In the
  stylesheet (with its reason) and the script's `wideQuery`.
- **"In depth" on the laptop.** The W1 fix of 78f13ce kept the button in a
  right-hand column, so where a card's links and the button did not fit on
  one line, the links stacked and the button sat beside the second. Asked,
  Waqas chose: the links on one line, "In depth" at their right while all
  fit, and on the next line at the left when they do not. Done with a
  wrapping flex row, `justify-content: space-between`: a line holding the
  button alone starts at the left.
- **The reading marker over the axis labels** (his laptop screenshots:
  "Oct 2026" over the "2026" badge, "Aug 2025" over "Aug"). By design the
  marker follows a line 55% down the screen; it slid over the year badges
  and month labels. Done: a label or badge within 18 px of the marker
  fades while it is there.
- Seen and left as designed: the outline on cards the reading line
  crosses; the Pause button over the moving strip under the Intro.

## The checks

New, each shown able to fail (`docs/reference/standing-checks.md`):
- the layout check's **cut off** test, a line's ink past the box that
  clips it, and four more widths (1040, 1060, 1065, 1100): defeat, the
  timeline to scale from 960 px with fixed-height cards, 7 findings, the
  Crypto and Google Prompting titles cut off from 1024 to 1100 px;
- **words broken mid-word** (`wordbreak.js`), each word's own range on one
  line: defeat, that copy at 980 px, "Specialization" and "Professional"
  split; the page, 1060 to 1920 px, none. An earlier estimate by measured
  font widths missed "Professional" at 980 px and was replaced;
- **the reading marker** (`chipcheck.js`), with motion on, at 1065, 1180,
  1366 and 1521 px: defeat, HEAD's build, 10 of 10 labels visible under
  the marker at each width; the page, 0 of 10.

Every standing check on the final build, each defeat first, 2026-10-22
22:57Z to 2026-10-23 08:38Z (the machine slept partway): keyboard 60 of
60 (defeat 58); axe 0 violations in 12 of 12 (defeat 12); anchors 132 of
132 (defeat 75); the layout check 0 findings outside its list at 14
widths, scripts on and off (defeats 13, 11 and 7 findings); words and
marker as above; contrast 0 below AA (defeat 1.48:1); joined words 0 in
Chrome 156 and Edge 155 at both widths (defeat 58 and 59). The tree at
load crashed partway in that run ("Session closed" from the browser,
after 25 full and 24 default loads, all of them passing); rerun whole,
08:40Z to 08:43Z: full mode 32 of 32 loads match, default adds no node
in 32. Lighthouse at light load (1,154 MB free, CPU 8.3%, 08:32Z):
this page LCP 2,253 ms, CLS 0.0001, TBT 54 ms; HEAD's page 2,255, 0.0001,
51; the defeat fails (TBT 1,843 ms). Trace 378 of 378.

## Errors this seat made, round 9

- The first marker screenshots showed the Intro: a screenshot's clip is
  measured from the page's top, not the view's, so the scroll was left
  out; and the page scrolls smoothly when motion is on, so the shots fired
  before the scroll arrived. Both fixed before any conclusion was drawn.
- The first word-break probe estimated words' widths and missed one at
  980 px; replaced by each word's own range.

# Round 10, 2026-10-23 (UTC): Brief 14, the floor's gates, AGENTS.md, a shorter CLAUDE.md

**All three parts done.** Gates F and G enforce scope floor lines 7, 9
and 10 at every commit, each proven by its defeats and controls in a
scratch clone with every gate rerun, 73 of 73. AGENTS.md points other
coding agents to CLAUDE.md. CLAUDE.md is 198 lines, from 262, five
procedures moved word for word into `docs/reference/`, shown by a script
that fails on each of three defeats. The page is unchanged. Committed
for Waqas's push: a82dd6b, f8fd177, 20c8dca and this round's records.

## Read first

[VERIFIED] `git log`: the chat's 5746eda on ad2c52c, pushed; origin/main
at 5746eda. Its three Changes rows read: ADR-0007's (the gates below),
ADR-0011's (the measured contrast check in its Confirmation), ADR-0003's
(the timeline to scale from 1060 px). No other new commit.

His answers to Report 13, from the brief, 2026-10-23: build the three
gates; AGENTS.md as a pointer; CLAUDE.md under 200 lines; no llms.txt;
the CAPABILITIES.md lines about him stand. **F4 is closed:** "it looks
alright as it is", so the prototype's order, with the probes card
between "592" and its label below 1000 px, stays.

## Brief 13, Part 5, live

[VERIFIED] At 2026-10-23T13:00:46Z, 24 live files (the page, everything
under `static/`, the CV PDF and the design-system draft) byte-identical
to origin/main 5746eda by SHA-256; the live PDF's MD5
5a561a83664af0797039a67cbf7563d3. Defeat: the same check against
fd73058 reports `static/site.css` and `static/site.js`, the two files
f20451f changed. The brief said the live site was checked at ad2c52c;
this is this session's own check.

## Part 1: gates F and G (a82dd6b)

Measured before building: the shipped files held none of what G
refuses. The page's 30 absolute addresses are all on `<a href>`; the
stylesheet's three `url()`s are the local fonts; the scripts name no
cookie, storage or network interface. The word "fetch" is in the page
once, in prose ("a fetch skill"), so interface names are matched in
script code only.

What each gate checks, as built (ADR-0007 Changes, 2026-10-23):
- **F, line 7.** Gate B now hands F the page it has just built from the
  staged tree. Every string in `site.json` and `items.json`, markup
  stripped and entities read, must be in that page's readable text: its
  text, with script, style and template bodies and anything inside an
  element marked `hidden` left out, since only a script reveals those.
  A title is checked as its name and subtitle, split at the first ": "
  as `build.py` prints it. Keys never printed as written are named in
  the gate with their reasons (id, lane, route, date_style, start, end,
  source, from, item, no_proof, url); any other key is checked, so a new
  field counts as a claim until it is named. 244 strings on today's
  page, all present.
- **G, lines 9 and 10,** over the staged `index.html` and `static/`'s
  scripts and stylesheets: an absolute or scheme-relative address in
  any attribute but a plain link's `href`; in a stylesheet outside a
  comment; or in a quoted string in script code, the page's script
  bodies and inline handlers included. In script code: `document.cookie`,
  `cookieStore`, `localStorage`, `sessionStorage`, `indexedDB`,
  `sendBeacon`, `fetch`, `XMLHttpRequest`, `WebSocket`. Anywhere in those
  files: 33 known analytics hosts. The allowlist is empty; XML namespace
  names pass, since a browser never fetches them.

**My reading of the record, for the chat.** The row lists the elements
that may not carry an external address. G refuses one on any attribute
but a plain link's `href`, which covers every listed element and also a
link's `ping`, a form's `action` and the other link relations. In
scripts it refuses any quoted absolute address, not only a Worker's or
`importScripts`'s, so a script element's source set by script and
`import()` are caught; and `cookieStore` beside `document.cookie`.
Stricter than the row's list, never looser.

Cost: `tools/gates.py` 299 to 513 lines, standard library only (`json`,
`html`, `html.parser` added); a pre-commit run took 2.7 s here, timed
once before the harness.

**Proof, in a scratch clone** (a path with spaces, a local bare
repository as its only remote, the project venv copied in), through real
`git commit` and `git push`: `gate_tests14.py`, adapted from Brief 2's
`gate_tests.py` and `sabotage.py` to today's tree, every gate rerun.
**73 of 73, twice:** on the gates as first written, 12:09:53Z to
12:14:46Z, and on the final tree at 20c8dca, 12:53:15Z to 12:58:51Z,
with the same cases and verdicts. The script lives in the session
scratchpad, not in the repository.

| Gate | Defeats, each refused | Controls, each passing |
|---|---|---|
| All | | Today's tree passes A, B, C, F and G; the pass line names them |
| A | `CHAT_STATE.md` at two paths, a brief and `briefs/README.md` with `-f`, each by A alone; a template path, named with file, line and text; drive-letter paths, both slashes; the vault's root name by digest, both cases; the master's file name; a climb out | A climb that stays inside; prose naming the Working Method |
| B | A one-character edit to `index.html`, by B alone; the staged copy edited with the working tree correct; `items.json` not rebuilt; a stray file in `static/` | Rebuilt and staged; a commit with the clock a month ahead |
| C | A new Markdown file without the map, by C alone; the map regenerated but not staged; no description; an unquoted ": " | The map regenerated and staged |
| D | The map generator renamed; the venv moved; the gate script missing; `build.py` missing from the staged tree; the venv moved at push | |
| F | **The brief's: the subtitle rendered only into a data attribute,** by F alone, naming `items.json[rahzaan].title` 'AI Career Guidance Platform' and the job aggregator's; a field only in a `hidden` element; only in a script body | The same field in a data attribute and in the text; a bullet's inline markup |
| G | **The brief's: a Google Tag Manager script,** by G alone, on its `src` and as an analytics host; **`document.cookie` in `site.js`,** by G alone, naming `static/site.js` and its line; also `localStorage`, `fetch`, `sendBeacon`, a Worker from another host, a script's source set to another host, an external stylesheet, an iframe, an img, a link's `ping`, a CSS `@import`, a scheme-relative CSS `url()`, an inline handler that fetches, each by G alone | **The brief's: an external plain link;** an SVG namespace name in a script; an address in a CSS comment; "fetch" in the page's prose |
| E | A pushed `src/` change with no `STATE.md`, the remote unmoved; a new branch's first push the same | `STATE.md` only in the last commit; a docs-only push; the new branch with `STATE.md` last |
| Tier | A tier 3 item above Rahzaan | The same item below it |

Neutered, each defeat then got through: A, B, C, D (the hook made a
skip), E, F, G (the tag and the cookie) and the tier check.

Errors in the harness, each fixed before any result was used: the venv
copy ran past Windows' 260-character path limit in pip's caches, so it
is copied without pip, which the harness never runs; a passing control
left its edited template at HEAD for the cases after it, so controls
that change a file now drop their commit; the neutered tier case
patched `build.py` with Brief 2's indentation.

Documents: CLAUDE.md's gate table gained rows F and G and "Seven gates"
(the brief's update block), the hook's comment, `standing-checks.md`'s
Gates row, the gates' docstring. Also `cv/UPDATING.md`, gitignored, his
local how-to: the line it expects is now "gates A, B, C, F, G passed".

## Part 2: AGENTS.md (f8fd177)

It says what the repository is, that its instructions are in CLAUDE.md,
read first with its reading order, that README.md's Start here gives a
path for each kind of reader and that MAP.md lists every file. It holds
no rule, and says it moves if CLAUDE.md does. Header `type: instruction`,
as CLAUDE.md's; gate C passed. README.md names it in the AI agent row
and the documents table.

## Part 3: CLAUDE.md under 200 lines (20c8dca)

**The brief's three moves fell short.** Moving the hook blocks (25
lines), Briefs (12) and Audits (7) would have left about 224 lines; my
Report 13, P2, said they would bring it under 200, without counting.
Counted before any move; asked, Waqas approved two more sections on
2026-10-23: Decision records (17 lines) and the CAPABILITIES.md lanes
(11).

- Moved word for word, each to its own file under a header and a note
  of where it came from: `docs/reference/gates.md`,
  `decision-records.md`, `briefs.md`, `audits.md`,
  `capabilities-lanes.md`. In CLAUDE.md, one section, "Procedures in
  docs/reference/", after Commands, with a pointer line for each.
- Stayed: the authority order, the scope floor, the claim rules and the
  reading order, as the brief said; also Verification, Conventions,
  Committing and pushing, Heavy work and Writing.
- **The script diff** (`move14.py prove`): 262 lines before, 198 after
  (262 less 72 plus 8). Each moved block whole in its new file; each of
  its 53 non-blank lines exactly once there and nowhere left in
  CLAUDE.md; CLAUDE.md after, less the pointer section, equal line for
  line to CLAUDE.md before, less the five sections. Defeats
  (`move14_defeat.py`), each making it fail: a moved line reworded in
  its new home; a line that stays in CLAUDE.md changed; part of a moved
  line dropped. Control: the files as moved pass. A first structural
  check compared a diff's removed and added lines, and the diff paired
  blank lines across the edits (70 and 6 for 72 and 8); it was replaced
  by the exact comparison before any result was used.
- Pointers updated: README.md (the briefs, twice; `gates.md` in the
  Start here and the documents table), `.gitignore`'s comment, gate A's
  refusal message. Left: `completed.md`'s rows naming CLAUDE.md
  sections, which are history; the logs; ADR-0007's row of 2026-10-23,
  which puts the rows "in the gate table of `CLAUDE.md`", now in
  `docs/reference/gates.md`, the chat's to annotate.

## Standing checks

Records and tooling only: the page and its sources are unchanged since
5746eda (`git diff --stat` of `index.html`, `static/`, `src/`, `build.py`
and `requirements.txt`: empty), so no browser check is due. Every commit
passed A, B, C, F and G. One-dependency check: Jinja2 and pip. Content
trace: 378 of 378, against the master of 2026-10-21T21:19:18Z (its file
time).

## Errors this seat made, round 10

- Report 13's P2 promised CLAUDE.md under 200 lines from three moves;
  they leave about 224. Found by counting before moving, and put to
  Waqas.
- `standing-checks.md`'s new Gates row first pointed to a new log file;
  `logs/README.md` says one session, one file, so it points here. Fixed
  before the commit.
- The harness errors above.

# Round 11, 2026-11-04 (UTC): Brief 15 and its Addendum; Addendum 2

**Brief 15 and its Addendum done, on the branch `brief-15-projects`, for
Waqas's push and pull request.** Three new projects on the page and the
timeline, the summary, five skills lines and the degree dates from the
master, the CV PDF; ADR-0013 supersedes ADR-0008; a link preview for
LinkedIn. Two of his decisions in the session: the timeline's new
layout, and the site's own address allowed in the preview's tags only.
Addendum 2's update blocks are in the report, not in this repository.

## Read first

[VERIFIED] `git log`: the chat's 7f46cff and d48ebbe on 78e7770, pushed;
origin/main at d48ebbe. The CV PDF on disk, uncommitted: 58,302 bytes,
MD5 940c028c2849960786df2599adb3e97a, as the brief gives.

**The master had moved since the brief measured it.** The brief gives
MD5 d44cbe51dc72219b3673a634b0768e58 and a file time of 2026-10-31
21:41:49Z; on disk at the start of this round it was MD5
0d890070732caceaa8f1607aec8f1a0f, 195 lines, file time
2026-11-03T10:44:04Z. A diff against this seat's last traced copy
(2026-10-21) found only the lines the brief lists, so the change of
2026-11-03 sits inside them, most likely the new projects' wording. The
site carries the master as it now stands (CLAUDE.md: the master wins).

## His answers in the session, 2026-11-04

- The Addendum's full addresses: allowed in `og:url`, `og:image` and
  `twitter:image` only, gate G narrowed to exactly those, for the chat to
  record in ADR-0002 and ADR-0007 and a CLAUDE.md update block (he chose
  the recommended option over holding the Addendum).
- The preview's text: the page's own master text, the title and the
  headline, not the resume chat's wording, which the master does not hold
  (scope floor line 1).
- The timeline's layout (below): the fix, from screenshots and a
  prototype.

## The content (2c1b4c8)

By script from the master's own lines (`content15.py`, scratchpad), never
retyped. Its converters were first run against today's content from the
last traced master: the summary, every skills group, and every builds
item's bullets, italic line and links reproduced exactly, after one fix
(a skills split cut "Pandas (EDA, feature engineering)" at the comma in
its brackets). Then applied:

- The summary's new last sentence; five skills lines (Codex; Jinja2,
  HTML/CSS; Black-Box Testing, Failure Analysis; CI/CD, Accessibility
  Testing; GitHub Pages, Lighthouse, axe-core).
- Three items in Projects and on the timeline, 14 bullets between them:
  the ChatGPT Deep Research Provenance Case Study (Oct 2026, 4 bullets;
  Codex named as the master names it), Portfolio Gallery (Oct 2026 to
  Present, 6), Portfolio Site (Sep 2026 to Present, 4). Each `layer1`
  and `detail` a cut of its own text, which the build checks.
- The gallery's live link root-relative, `/portfolio-gallery/`: the
  master gives it on this site's host, which the build refuses absolute
  (ADR-0002), and the trace reads it so.
- Tier order as the brief gives it; the degree Oct 2022 to Jul 2026,
  rendered from its fields in the Intro, Education and the band.
- The CV PDF: Brief 6's checks, 14 of 15 as on 2026-10-19 (the fifteenth
  the known probe for this machine's user name, "waqas", his first name);
  one A4 page; "Oct 2022 to Jul 2026".

Trace: 467 of 467 blocks against the current master; every master
bullet (42), italic sentence (26), project link (11), skills line,
course and certificate on the page. Defeats, each exit 1: og:description
changed to text the master lacks; 75.4 to 75.5 in a new bullet; the case
study's last bullet cut; the gallery's link changed.

## The timeline (4e5f15c), his choice

Five builds now run at once in Sep to Nov 2026 (Rahzaan, the Job
Aggregator, both portfolio projects and the case study). The timeline
counted its columns for a whole lane, so every overlapping builds card
narrowed to a fifth: about 70 px at every desktop width, titles broken
mid-word ("Portfo lio Galler y", "Rahza an"), the Crypto card running
into the Concierge card. Prototyped in scratch: (a) columns counted per
group of overlapping cards, each card widening into the columns free in
its own months: Crypto and the 2025 pair back to full width, the newest
five still broken; (b) a, plus the Builds lane given more of the width:
clean from 1180 px, broken at 1060 to 1179 px and in Certifications;
(c) a, with Builds 2fr, the axis 88 px, Work 0.55fr, Certifications
1.1fr, and cards under 125 px in slightly smaller type: the word-break
check clean at 1060, 1100, 1180, 1280, 1366, 1521 and 1920 px, the
layout check clean at 14 widths. Waqas chose (c) from the screenshots.
Committed alone first, built on the old content, so each commit is a
fresh build of its own tree. No record fixes the timeline's widths; an
ADR-0003 row would have been its eighth.

## The records (d10c512)

- **ADR-0013 supersedes ADR-0008**: its eighth Changes row was the
  trigger. It carries every rule still in force, as amended by ADR-0008's
  seven rows, and records his decisions of 2026-10-31 and 2026-11-02: the
  tier order, this site and the gallery listed, research entries in
  Projects, and no open-source label, section or lane until his first
  code contribution to someone else's project merges or a project of his
  has real adoption. Its More Information names what was carried
  unchanged, carried as amended, changed and dropped as settled (the
  job-aggregator's "once it is in the master"; the open placement of the
  `opensource` lane; the page-weight budget, settled by ADR-0009).
  202 lines. ADR-0008 marked superseded, with a row saying so, which does
  not count toward the eight.
- ADR-0003, Changes, 2026-11-04: the Open source lane's bar raised to the
  same; its seventh row.
- The index: 0008 superseded by 0013, 0013 added; Pending's open-source
  item closed by ADR-0013.
- `completed.md`: a new row for the reversal of "this site on the master
  as a project", the old row kept as history; research 0004: a dated note
  under the evidence, which stands as gathered, and decision 5's answer.
- The bar's two statements, in `build.py`'s comment and
  `src/content/README.md`, follow.
- Written by this seat at the brief's instruction. CLAUDE.md's moved
  procedure says a seat may not retire a record; since 20c8dca it ranks
  with `docs/reference/`, below the brief, which is why the brief could
  ask it. Raised for the chat.

## The link preview (b213b6d)

`og:type`, `og:title` and `og:description` (the page's title and
headline), `og:url`, `og:image` with its width and height, and a
`summary_large_image` card. The full address is written once,
`SITE_ORIGIN` in `build.py`; the image's size is read from the PNG's own
header, and the build refuses a preview file that is not a PNG. Gate G
allows the site's own origin in `og:url`, `og:image` and `twitter:image`
only; another host there, or the site's origin in any other tag, is
refused. The content trace now reads `og:title` and `og:description`.

The image: the first screen at 1200 by 628 CSS pixels (1.91:1), device
scale 2, so 2400 by 1256; reduced motion; fonts loaded and 2.5 s for the
knot's first frame (`preview15.js`, scratchpad; the recipe in
`standing-checks.md`, "The preview image"). 1,244,041 bytes, under
LinkedIn's 5 MB. It shows the page's dark first screen: the page's own
default, light emulation notwithstanding.

Gate proof: `gate_tests15.py`, every gate rerun in a scratch clone of the
branch, **79 of 79**, 11:51:14Z to 11:58:05Z. New: the preview tags on the
site's own origin pass; refused by gate G alone, `og:image` on another
host, a canonical link on the site's own origin, the origin in
`og:see_also`, a tracker host in `og:url`; with the host check removed,
the defeat gets through.

## The standing checks, on the final page

Each defeat first, one harness at a time, headless with its own
profiles, 2026-11-04 12:08Z to 14:19Z: Tree at load in full mode matching the page without layout skipping in 32 of 32 loads, default mode adding no node in 32; keyboard 90 of 90; axe-core 0 violations in 12 cells; measured contrast 0 elements below AA in light and dark at 360 and 1366 px, with 17 and 105 over a gradient unmeasured; the layout check clean at fourteen widths, scripts on and off; no word of a timeline card broken from 1060 to 1920 px; the reading marker never over a label; anchors 150 of 150; no joined words at 360 and 1366 px in Chrome 156 and Edge 155; Lighthouse at light load (825 MB free, CPU 30.1% over the minute before, 14:13Z; Chrome 157; Waqas's own Chrome open, 20 processes): median LCP 2,260 ms, CLS 0.0001, TBT 74 ms; main's page 2,258 ms, 0.0001, 59 ms; the defeat fails (TBT 2,070 ms). A set at medium load before it (447 MB free, 12:55Z) failed both pages alike, TBT 713 and 580 ms, and is recorded as such.

Defeats, each failing: the tree check against the page at 0403c68 (4 of
4 loads differ) and a planted Intro paragraph (4 of 4 loads add nodes);
keyboard, the late-focus build, 58 of 60; axe, planted faint text and an
unlabelled image, all 12 cells; anchors, the rule without its undo, 74 of
132; layout, the stranded button (78f13ce's parent, 13 findings), the
overlap at "592" (11) and the timeline to scale from 960 px (7); words,
that copy at 980 px; the marker, fd73058's script; contrast, a planted
1.48:1 span; joins, the page at 6812c4f, 59 and 58. Keyboard counts 90,
not 60, and anchors 150, not 132: the three new projects add their
panels and targets.

A fresh clone of the branch builds byte-identical to its commit. The
page grows from 77,163 to 97,394 bytes, 14,941 to 19,039 gzipped.

[VERIFIED] Brief 14 live: at 2026-11-04T12:56:43Z, 24 of 24 live files
equal to main at d48ebbe.

## Errors this seat made, round 11

- The layout check's first defeat run used `btnD`, a scratch copy of the
  page after the fix it is meant to defeat; it passed, 0 findings. Found
  because a defeat that passes is wrong; the page at 78f13ce's parent,
  rebuilt from git, gave 13 findings as in round 9.
- A Python script sent through a bash heredoc wrote `build.py`'s PNG
  signature as raw control bytes, breaking the build; caught by the
  build's own failure, rewritten from a file. The trap is in the handoff.
- The gate harness of round 10 pushed `main` from a clone of this branch
  and failed at setup; the clone now points `main` at the branch's head.
- The contrast and joins defeats' counts were first cut by `tail -1`,
  and rerun to read them.

# Round 12, 2026-11-05 (UTC): the merge, the Post Inspector, Rahzaan's end date

**The merge is live, LinkedIn's preview works, and its two notes are
fixed on main for Waqas's push.** He merged Brief 15's pull request (#1,
1ce1f0f) and ran LinkedIn's Post Inspector.

## The merge, live

[VERIFIED] At 2026-11-05T10:52:55Z, 25 live files (the page, everything
under `static/`, the preview image among them, the CV PDF and the
design-system draft) byte-identical to origin/main 1ce1f0f by SHA-256;
the live PDF's MD5 940c028c2849960786df2599adb3e97a. Defeat: the same
check against d48ebbe reports the four files Brief 15 changed
(`Waqas_Sharif_CV.pdf`, `index.html`, `preview.png`, `site.css`).

## The Post Inspector, his screenshot of 2026-11-05

It showed the picture, the title "Waqas Sharif" and the address, with a
warning, "The description should be at least 100 characters long" (the
headline is 61), and "No author found". It also gave a publish date of
9/17/2026, which the page does not state as one; the only match is the
Job Aggregator's "since 17 Sep 2026", so LinkedIn appears to have taken
it from the text (believed, not tested). Its "Type: Article" differs
from the page's `og:type` of `website`; not investigated.

Fixed (0f16c48), his choices of 2026-11-05: `og:description` is the
summary's first sentence, master text, 141 characters, and the build
refuses a first sentence under 100; an `author` tag carries `site.name`.
The page's own description tag stays the headline. Trace 467 of 467.
Defeats: a page copy with words the master lacks in `og:description`
fails the trace (exit 1); a 21-character first sentence fails the build.

## His decisions in the session

- **Rahzaan ends in Aug 2026**, his decision of 2026-11-05. The master
  says "Feb 2026 to Present", and the site states only what the master
  does (scope floor line 1), so he chose the master first: the decision
  goes to the architecture chat and the resume chat, and the site
  follows by script once the master changes. Only the end date changes,
  unless a line says the work goes on. Lines on the site, all master
  text, that speak of Rahzaan in the present: the summary's "a deployed
  AI career guidance platform maintained through", bullet 1's "the
  platform is maintained through", bullet 5's "now my default method",
  and the "Live app" link. The live case study at `/Rahzaan/` gives no
  end date; it says "Deployed" and links the live app.
- **Changes go to main again, for him to push**, as before Brief 15. The
  brief's "on a branch from main; Waqas pushes and merges" is the
  gallery's practice; this repository has never required it, and
  CLAUDE.md does not.

## Addendum 2, finished

02 Working Method.md read end to end, and 03 New Project Setup.md; new
blocks from them: 8.8's "one-line pointer"; 03's gates in CI and its
missing rebuild gate; the CAPABILITIES template's example header, whose
unquoted ": " YAML misreads (the pattern GitHub rejected here on
2026-10-10). Change 6 reworded after section 5.2: a brief that names the
record and the operator's approval may override a record, as Brief 15
did. Not read in full: 01, `Adaptations\Client Projects.md`, the
architecture chat's templates.

# Round 13, 2026-11-09 (UTC): Brief 16

**Brief 16 done, on main for Waqas's push.** The files people read name
employers as the site's readers; Rahzaan ends in Aug 2026 on the page,
with the master's other changes of 2026-11-06 and the CV PDF to match;
his decisions of 2026-11-06 are in the records. Commits 5c67e97, b26b211
and 08d6101, then these records. Every standing check passes with its
defeat failing, except Lighthouse at medium load, which failed this page
and the live page alike (below).

## Read first

[VERIFIED] main and origin/main at 1ee898d. The master: 195 lines, MD5
44e4939e7697555e0473645e41c8b95f, file time 2026-11-06T19:34:38Z, as the
brief gives; against the last traced copy (round 11's) it differs in
exactly lines 11, 49, 53 and 115. The CV PDF on disk: 58,312 bytes, MD5
d6602deedfeb62eedaaca63a41d6bcc3, as the brief gives.

[VERIFIED] Live, at 2026-11-09T16:40:32Z: 25 of 25 live files equal to
1ee898d by SHA-256, and the live head carries the 141-character
`og:description` and the author tag. Defeat: the same check against
08d6101 reports `index.html` and the PDF.

## The readers (5c67e97)

Waqas's decision of 2026-11-03, with his wording choice of 2026-11-04:
`README.md`, `CLAUDE.md`, `docs/design/DESIGN.md` and `CAPABILITIES.md`
name employers as the site's readers, with no second audience; README's
row for reviewers reads "as an employer or anyone else assessing it".
ADR-0001, ADR-0004 and ADR-0010 keep their reasoning about two
audiences, the second now called academic readers, each with a Changes
row (ADR-0004's first). ADR-0005 and ADR-0008 are superseded; each takes
a dated note below its table and no row. The Decision Record Standard
keeps a Changes table for a record that stays in force, and each table
already holds seven counted rows, so an eighth would be the supersession
trigger on a record already superseded.

[VERIFIED] The search the brief names, run on every tracked file and the
built page before and after: 15 lines in 9 files before, 0 after, the
built page 0 both times. No Changes row repeats the old wording, so the
count is zero there too.

## His decisions of 2026-11-06 (b26b211)

- The site's own origin in `og:url`, `og:image` and `twitter:image`
  only: ADR-0002 and ADR-0007 Changes, and the brief's `CLAUDE.md` block.
- What moved to `docs/reference/` keeps `CLAUDE.md`'s rank: the brief's
  block. `CLAUDE.md` is 204 lines.
- ADR-0001 Changes: ADR-0013 extends it since superseding ADR-0008.
- `README.md` said no absolute self-origin is hardcoded, stale since
  b213b6d; it now names the host in `build.py` and `tools/gates.py`.
- `CAPABILITIES.md`, the architecture chat's lane, from the brief's
  blocks. The decided row of 2026-11-03 leaves out the brief's first
  clause, which repeats the words Part 1 removes; reported to the chat.
  Four rows already there, out of date order, are moved into it; none
  is removed.

## The master of 2026-11-06 (08d6101)

By script (`content16.py`, session scratchpad), verify first: the two
copies of the master differ in the four briefed lines only, the converters reproduce
today's content from the old master, and re-serialising the content
files moves no byte. Then: the summary's "built with"; Rahzaan's `end`,
`2026-08`; its first bullet; its layer 1, a cut of that bullet, which the
build refuses when it is not, so it follows the bullet word for word; and
the Portfolio Site bullet's 13 decision records.

[VERIFIED] Trace 467 of 467; three defeats fail it (exit 1): the page
before against the new master, the new page against the old master, and
a page copy with 13 records back to 12. Built twice, byte-identical;
another month differs. The page: 97,519 to 97,516 bytes, 19,051 to 19,065
gzipped. A fresh clone builds byte-identical to 08d6101. The preview
picture shows no changed text (its first screen ends at the headline);
not remade.

[VERIFIED] The CV PDF: its text differs from the last one in Rahzaan's
date line only. Brief 6's checks, 14 of 15, the fifteenth the known
probe for this machine's user name; the doctored copy passes 2 of 15.

The timeline: Rahzaan's card ends at Aug 2026, so at 1366 px it is
254 px wide and 456 tall, against 111 and 654 before, and the builds
above it keep their columns (`tlshot15.js`).

## The standing checks

Each defeat first, one harness at a time, headless with its own
profiles, 2026-11-09 15:39:50Z to 16:38:45Z; Chrome 157.0.8103.38, Edge
157.0.4341.42. Tree at load in full mode matching the page without layout
skipping in 32 of 32 loads, default mode adding no node in 32 (defeats:
0403c68, 4 of 4 loads differ; a planted paragraph, added nodes). Keyboard
90 of 90 (defeat 58 of 60). axe 0 violations in 12 of 12 cells (defeat:
12 cells with violations). Contrast 0 below AA, 17 and 106 elements over
a gradient unmeasured (defeat fails). Anchors 150 of 150 (defeat 75 of
132). Layout clean at fourteen widths, scripts on and off (defeats 13, 11
and 7 findings). No broken word from 1060 to 1920 px (defeat fails at
980). No joined words in Chrome and Edge at 1366 and 360 px (defeat 58
and 59 in each).

**The reading marker, a fault in the check.** Its first run failed at
1065 px: one year label still visible under the marker. Repeated walks
at 1065 px: 2 of 120 labels visible at the check on this page; the page
before (1ee898d, with the same `site.js`) failed one of three full runs
the same way. Every such label had faded 1.5 s later, and none showed in
60 labels with a 1000 ms settle. So the check read before the page's
scroll update had landed; why that update was late is not tested. The
check now reads a still-visible label again after 1.5 s before counting
it (`docs/reference/standing-checks.md`). Its defeat, fd73058's script,
still shows 10 of 10 labels at every width; the page passes, 3 runs of 3.

**Lighthouse.** Two sets, five runs each, interleaved: this page, the
page before it (1ee898d, live) and the 600 ms defeat. Waqas's own Chrome
open both times (24 to 29 processes, none headless).
- Set 1, medium load (728 MB free, CPU median 35.3% over the minute
  before, read from 16:07:48Z): this page LCP 2,285 ms, CLS 0.0001, TBT
  258 ms; the page before 2,273 ms, 0.0001, 231 ms; both fail by TBT.
  The defeat fails (TBT 2,458 ms).
- Set 2, light load (876 MB free, CPU median 17.5%, from 16:31:44Z): this
  page 2,262 ms, 0.0001, 183 ms; the page before 2,261 ms, 0.0001,
  156 ms; both meet ADR-0009. The defeat fails (TBT 2,350 ms).

Under ADR-0009's row of 2026-10-20 a fail at medium load is a fail, so
set 1 stands as one, for the live page as much as for this one; the two
differ by 3 bytes, so the change does not explain it. On 2026-11-04 the
same page measured TBT 74 ms at light load; the rise to 183 is not
explained, and its cause is not tested.

## Errors this seat made, round 13

- Report 15 said a set failed at medium load was "rerun at light load as
  ADR-0009 requires". ADR-0009 asks no rerun at medium load; the fail
  counts. Corrected in Report 16.
- The marker check could fail a page that works, from 2026-10-22 until
  now: it read the labels 250 ms after each scroll with no second look.
  Fixed above.

## After the push, 2026-11-09

[VERIFIED] Waqas pushed 5c67e97 to c6d82ec. At 16:56:35Z, 25 of 25 live
files equal to c6d82ec by SHA-256; the same check against 1ee898d reports
`index.html` and the PDF.

His view of Lighthouse's medium-load set: the machine was busier than
usual. The readings agree it was busier, not that it crossed the heavy
edge. Before set 1, Disk Cleanup and a background download were running,
CPU was above 40% in 28 of 60 one-second samples (4 of 60 before set 2),
and free memory fell from a median of 728 MB before the set to 508 after
it, 415 at its lowest. But the medians that set the level, 728 MB and
about 35% CPU, are medium, and before the set no sample fell under 440 MB
or rose above 77%, so the set counts. Two medium-load sets have now
failed this page and the page before alike: 447 MB free on 2026-11-04,
728 MB today. Whether the medium band should narrow is for the chat
(Report 16, 6.1).

# Round 14, 2026-11-27 (UTC; 28 Nov local): the job aggregator's counts

**The master's two new counts are on the page, for Waqas's push**
(ed7d763). Asked by him directly, from the resume chat's change of the
same day; no brief.

[VERIFIED] The master: 195 lines, MD5 a3e2ebcb4ab59a9712cff877167a1af0,
file time 2026-11-27T20:51:52Z. Against the copy traced in round 13 it
differs in lines 15 (a note above the Portfolio Intro, not on the page),
17 (the Portfolio Intro: the job aggregator carries 62 decision records,
was 55) and 83 (the aggregator's bullet: "Five independent audits and 62
decision records as of Nov 2026", was six and 55). Carried by script
(`content17.py`, session scratchpad), verify first: today's intro and
bullet are the old lines exactly, and re-serialising moves no byte.

[VERIFIED] Trace 467 of 467; three defeats fail it (exit 1): the page
before against the new master, the new page against the old master, and
a page copy with 62 planted as 63. Built twice, byte-identical; a fresh
clone builds byte-identical to ed7d763. The page: 97,516 to 97,535 bytes,
19,065 to 19,075 gzipped. No tracked file still gives the old counts.

The CV PDF still says "55 decision records". It is the resume chat's to
rebuild; reported, not changed.

## The standing checks

Each defeat first, 2026-11-27 21:52:00Z to 22:24:32Z, Chrome
158.0.8127.88 and Edge 158.0.4370.45. Tree at load in full mode matching
the page without layout skipping in 32 of 32 loads, default mode adding
no node in 32 (defeats: 0403c68, 4 of 4 loads; a planted paragraph).
Keyboard 90 of 90 (defeat 58 of 60). axe 0 violations in 12 of 12 cells
(defeat: 12). Contrast 0 below AA, 17 and 106 unmeasured (defeat fails).
Anchors 150 of 150 (defeat 76 of 132). Layout clean at fourteen widths,
scripts on and off (defeats 13, 11 and 7). No broken word from 1060 to
1920 px (defeat fails at 980). Marker passes (defeat: 10 of 10 labels at
every width). No joined words in Chrome and Edge at 1366 and 360 px
(defeat 58 and 59).

Lighthouse at light load (1,461 MB free, CPU median 1.6% over the minute
before, from 22:18:44Z; Waqas's Chrome open, 20 processes): this page LCP
2,254 ms, CLS 0.0001, TBT 33 ms; the page before (35567ec) 2,255 ms,
0.0001, 25 ms; the 600 ms defeat fails (TBT 2,205 ms). The same page gave
TBT 183 ms at light load on 2026-11-09 with 876 MB free and 17.5% CPU: a
quieter machine, a lower figure, which agrees with Waqas's view that the
medium-load fail came from load. Indicated, not tested.

## After the push, 2026-11-28 (UTC)

[VERIFIED] Waqas pushed ed7d763 and 6a6cee7. At 16:26:31Z, 25 of 25 live
files equal to 6a6cee7 by SHA-256; the check against 35567ec reports
`index.html`.

[VERIFIED] The resume chat's rebuilt CV PDF: 58,561 bytes, MD5
d67c4f4c051624cb51fe7930a4683dc6. Its text differs from the last PDF in
one line only, 55 decision records to 62. It arrived named in lower case
(the trap of 2026-10-19), so the name check failed; renamed on disk to
the tracked name, then Brief 6's checks 14 of 15, the fifteenth the
known user-name probe. The doctored copy passes 2 of 15.

# Round 15, 2026-12-01 (UTC): Portfolio Site and Portfolio Gallery end

**Both projects' end dates from the master are on the page, for Waqas's
push** (554b4d5). Asked by him directly; no brief.

[VERIFIED] f10b740, the CV PDF, is live: 25 of 25 files at 13:10:16Z;
the check against 6a6cee7 reports the PDF.

[VERIFIED] The master: 195 lines, MD5 e033d6ac9486dfd11326123261d29dac,
file time 2026-12-01T11:13:40Z. Against round 14's copy it differs in
line 15 (the note above the Portfolio Intro, not on the page), line 89
(Portfolio Gallery, "Oct to Nov 2026", was "Oct 2026 to Present") and
line 105 (Portfolio Site, "Sep to Oct 2026", was "Sep 2026 to Present").

**Checked before applying, at his request.** The reason given was that
development on both is complete and upkeep does not extend an end date.
This repository's history: 93 commits in October, the site built and
live; 16 in November, four of them touching code, on 4 and 5 November
(4e5f15c, b213b6d, 0f16c48: the timeline's columns for new projects, the
link preview, its description rule), the rest content upkeep and
records. ADR-0013, the thirteenth record the master's bullet counts, is
dated 2026-11-04. I first flagged the October end on that evidence;
Waqas answered that completing a project and maintaining it differ, and
small later upgrades do not move the end date, the usual CV practice.
He chose to keep "13 decision records" as upkeep. portfolio-gallery's
last commit is 2dad415, 2026-11-18, with nothing newer on GitHub.

Carried by script (`content18.py`, session scratchpad), verify first:
each old heading's dates equal today's start and end. Built as of
2026-12, the month's refresh, so the timeline gains December while the
Job Aggregator runs to Present.

[VERIFIED] Trace 467 of 467; the page before against the new master and
the new page against the old master both fail it (exit 1). Built twice,
byte-identical; a fresh clone builds byte-identical to 554b4d5. The page:
97,535 to 97,699 bytes, 19,075 to 19,109 gzipped.

## The standing checks

Each defeat first, 2026-12-01 11:55:03Z to 13:05:20Z, Chrome and Edge 158.
Tree in full mode 32 of 32 loads, default mode adding no node in 32;
keyboard 90 of 90 (defeat 58 of 60); axe 0 in 12 of 12 (defeat 12);
contrast 0 below AA, 17 and 108 unmeasured (defeat fails); layout clean
at fourteen widths, scripts on and off (defeats 13, 11, 7); no broken
word (defeat fails); marker passes (defeat 10 of 10); no joined words in
Chrome and Edge (defeat 58 and 59).

Anchors: the first run gave 148 of 150, two links at 1366 px not landing
(#certifications 726 px off, #skills not scrolled), with free memory
under 440 MB. Rerun: 150 of 150 twice on this page, 150 of 150 on the
page before. Load is indicated as the cause, not tested (defeat 76 of
132).

Lighthouse: set 1 at heavy load (433 MB free) is void. Set 2 at medium
load (641 MB free, CPU median 11.6%, from 12:58:29Z): this page LCP
2,477 ms, TBT 567 ms; the page before (f10b740, live) 2,568 ms, 587 ms;
both fail ADR-0009, and stand as fails. The defeat fails (TBT 2,355 ms).
As on 2026-11-09, the live page fails alike, so the change does not
explain it.
