---
type: reference
description: Where DONE rows from STATE.md move, so the state file holds only what is unsettled. Nothing is ever deleted from here.
status: current
---

# Completed

DONE rows move here from `STATE.md` in the same commit that completes them,
so every session reads only what is still unsettled. Rows are never deleted.

Proof is a commit, a decision record or a log filename. Never a file path.

| Task | Evidence | Date | Proof |
|---|---|---|---|
| Design prototype, moved from STATE.md's Build table | [VERIFIED] | 2026-10-05 | ADR-0011, accepted from it. The export opened and compared section by section by Brief 3's session, logs/2026-10-05-styled-site.md |
| Styled site: the prototype rebuilt in the generator, eight sections, every master item, every word in the first response | [VERIFIED] | 2026-10-05 | 9fbd407; logs/2026-10-05-styled-site.md, checks 1 to 9 |
| Fonts with their OFL texts; LinkedIn and GitHub marks, unmodified | [VERIFIED] | 2026-10-05 | 4fb6a3c; same log, Assets |
| Build refuses shortened text that is not a cut of its source, and a missing proof link outside ADR-0010's three | [VERIFIED] | 2026-10-05 | 9fbd407; same log, 27 generator checks each failing as built |
| Content trace of the built page against the master CV, with its command | [VERIFIED] | 2026-10-05 | 037a50e; same log, check 3, five planted changes each failing |
| Lighthouse, default mobile, medians of five, with and without each heavy element | [VERIFIED] | 2026-10-05 | Same log, check 10. One machine; results comparable only with each other (ADR-0009) |
| Intro paragraph's approval dated in UTC, 2026-10-05, in the content file and its schema note | [VERIFIED] | 2026-10-06 | 06f97c6; logs/2026-10-06-before-push.md |
| content-visibility on the sections measured both ways: Lighthouse, layout time, the accessibility tree at load in both modes, anchors and axe. Removed, failed ADR-0009 here, restored with a comment saying what was measured | [VERIFIED] | 2026-10-06 | e0e876c, 9a2043b; same log. The keep-or-remove decision is a STATE.md row |
| STATE.md's 44 DONE rows moved here, each verbatim | [VERIFIED] | 2026-10-06 | 9d06c61; same log |
| content-visibility on the sections: kept, on ADR-0009's condition that the tree at load in full accessibility mode matches the page without it; the condition met | [VERIFIED] | 2026-10-07 | 8909ec5, ADR-0009 Changes 2026-10-06, keeps it on that condition; e3af5c2 meets it: match in all 32 full-mode loads, 360 and 1366 px, both themes, scripts on and off; logs/2026-10-07-tree-parity.md |
| Push of Brief 3's and Brief 4's commits, replacing the live unstyled page | [VERIFIED] | 2026-10-07 | Pushed from this clone at 2026-10-07T10:25:54Z, to 8909ec5 (origin/main reflog: update by push); no session log records it; the operator confirmed on 2026-10-10 that it was his. Live page fetched 10:31Z, byte-identical to 8909ec5's output. It came before the speech test it was blocked on, so the live page fails ADR-0009's accessibility condition until Brief 5's commits are pushed; logs/2026-10-07-tree-parity.md |
| Timeline: certificate diamonds spaced like the other markers, and dates shown on one-month entries | [VERIFIED] | 2026-10-07 | 7e97c5b; logs/2026-10-07-tree-parity.md, round 6. Every standing check passes. Pushed with c0937d0 and deployed 21:15:01Z; all live files byte-identical to its build |
| Content trace: the master's project links read and checked as links, after the master moved Rahzaan's links onto its project line | [VERIFIED] | 2026-10-10 | logs/2026-10-07-tree-parity.md, round 8. PASS against the current master; three defeat cases each exit 1 |
| Every documented file's frontmatter readable as YAML: four descriptions holding a colon and a space quoted | [VERIFIED] | 2026-10-10 | logs/2026-10-07-tree-parity.md, round 9. PyYAML: 4 of 36 rejected before, 0 after |
| A licence notice: all rights reserved, at the operator's instruction; README.md brought current | [VERIFIED] | 2026-10-10 | Same log, round 9 |
| Portfolio Site ends Oct 2026, Portfolio Gallery Nov 2026, on the page and the timeline | [VERIFIED] | 2026-12-01 | 554b4d5; trace 467 of 467; logs/2026-10-19-role-wording.md, round 15 |
| The CV PDF live | [VERIFIED] | 2026-12-01 | f10b740; 25 of 25 files at 13:10:16Z; defeat: 6a6cee7 reports the PDF |
| The CV PDF with the job aggregator's 62 decision records; was blocked on the resume chat | [VERIFIED] | 2026-11-28 | Its only text change from the last PDF; Brief 6's checks 14 of 15 (the user-name probe); doctored copy 2 of 15; 58,561 bytes, MD5 d67c4f4c051624cb51fe7930a4683dc6 |
| Round 14 pushed and live: every live file equal to the build; was blocked on the push | [VERIFIED] | 2026-11-28 | 6a6cee7; 25 of 25 files by SHA-256 at 16:26:31Z; defeat: 35567ec reports the page |
| The master's counts for the job aggregator on the page: 62 decision records, five audits | [VERIFIED] | 2026-11-27 | ed7d763; trace 467 of 467, three defeats failing; logs/2026-10-19-role-wording.md, round 14 |
| Brief 16 pushed and live: every live file equal to the build; was blocked on the push | [VERIFIED] | 2026-11-09 | c6d82ec; 25 of 25 files by SHA-256 at 16:56:35Z; defeat: 1ee898d reports the page and the PDF |
| Rahzaan ending Aug 2026 on the page, with the master of 2026-11-06 and the CV PDF to match; was blocked on the master | [VERIFIED] | 2026-11-09 | 08d6101; trace 467 of 467, three defeats failing; logs/2026-10-19-role-wording.md, round 13 |
| The files people read name employers as the readers; the records say academic readers | [VERIFIED] | 2026-11-09 | 5c67e97; the search 0 after, 15 lines before |
| His decisions of 2026-11-06 recorded: the three-tag exception, moved procedures' rank, ADR-0013 extending ADR-0001 | [VERIFIED] | 2026-11-09 | b26b211; ADR-0001, ADR-0002, ADR-0007 Changes |
| The push of 0f16c48 and its records, live; his Post Inspector run after it | [VERIFIED] live, [BELIEVED] the Inspector | 2026-11-09 | 1ee898d; 25 of 25 live files at 16:40:32Z. The Inspector's success is the architecture chat's account in Brief 16 |
| Brief 15, live: every live file equal to the build, after the merge | [VERIFIED] | 2026-11-05 | 1ce1f0f, his merge of #1; 25 of 25 files by SHA-256 at 10:52:55Z; defeat: d48ebbe |
| The link preview's notes from LinkedIn's Post Inspector: a 141-character description, an author tag | [VERIFIED] | 2026-11-05 | 0f16c48; logs/2026-10-19-role-wording.md, round 12 |
| Brief 15: three projects, the summary, skills and degree dates, the CV PDF; the timeline's layout; ADR-0013; the link preview | [VERIFIED] | 2026-11-04 | 4e5f15c to the branch's records; logs/2026-10-19-role-wording.md, round 11. Trace 467 of 467; gates 79 of 79; every standing check |
| Brief 14, live: every live file equal to the build | [VERIFIED] | 2026-11-04 | d48ebbe on main; 24 of 24 files by SHA-256 at 12:56:43Z |
| Brief 14, Part 1: gates F and G, scope floor lines 7, 9 and 10 at every commit | [VERIFIED] | 2026-10-23 | a82dd6b; ADR-0007 Changes, 2026-10-23; logs/2026-10-19-role-wording.md, round 10. 73 of 73 in a scratch clone, every gate rerun, each gate neutered letting its defeat through |
| Brief 14, Part 2: AGENTS.md, a pointer to CLAUDE.md for other coding agents | [VERIFIED] | 2026-10-23 | f8fd177; same log |
| Brief 14, Part 3: CLAUDE.md 262 to 198 lines, five procedures moved word for word to docs/reference/ | [VERIFIED] | 2026-10-23 | 20c8dca; same log. A script diff, failing on each of three defeats |
| Brief 13, Part 5, live: every live file equal to the build | [VERIFIED] | 2026-10-23 | ad2c52c, pushed by the operator, and 5746eda; 24 of 24 files by SHA-256 at 13:00:46Z; defeat: fd73058 |
| F4, the prototype's order with the probes card between "592" and its label: kept | [VERIFIED] | 2026-10-23 | His answer to Report 13, "it looks alright as it is"; same log |
| Brief 13, Part 5, from his screenshots: the timeline to scale from 1060 px; In depth on its own line when actions wrap; the reading marker kept off the axis labels; three checks added | [VERIFIED] | 2026-10-23 | f20451f; logs/2026-10-19-role-wording.md, round 9. Every standing check; Lighthouse at light load |
| Brief 13, Parts 0 to 4, live: every live file equal to the build | [VERIFIED] | 2026-10-22 | fd73058, pushed by the operator; 24 of 24 files by SHA-256 at 22:40:16Z; the live PDF's MD5 as given |
| The first audit's findings in this seat's lane: W1, F3, F17 on the page; F5, F9, F10, F13, F20 in the documents; F8's contrast check and the layout check added; F11's numbers; F18 and F19 answered by measurement | [VERIFIED] | 2026-10-21 | 78f13ce, d2003b2; logs/2026-10-19-role-wording.md, round 8. Every standing check; Lighthouse at light load |
| CLAUDE.md's three update blocks of 2026-10-21 (F14, F10, audits) | [VERIFIED] | 2026-10-21 | 35b71fa |
| A Start here in README.md for each kind of reader, an AI agent included | [VERIFIED] | 2026-10-21 | 388f618 |
| The master's role wording of 2026-10-21 on the page and the new CV PDF (audit F1 and F16, resolved in the master) | [VERIFIED] | 2026-10-21 | f2ce13f, 5241916; logs/2026-10-19-role-wording.md, round 7. Trace 378 of 378; every standing check; Lighthouse at light load |
| The first audit's F6, F9, F11's waiting list, F12, F14 and F16 in the chat's lane; F2 left by Waqas; F10's scope answered; F21 deleted by him | [VERIFIED] | 2026-10-21 | c25bf08, 9ad8c45 (the chat's); his answers, round 7 |
| The first cold audit, read-only, of 27013c5 and the live site; its report committed unchanged | [VERIFIED] | 2026-10-21 | logs/audit/2026-10-21-first-audit.md; logs/2026-10-19-role-wording.md, round 6 |
| Load levels for Lighthouse on this machine set from measurement: light, medium, heavy by free memory and CPU, the worse of the two | [VERIFIED] | 2026-10-20 | ADR-0009 Changes, 2026-10-20, from Report 10; logs/2026-10-19-role-wording.md, round 2 |
| portfolio-gallery published; its reviews come through the architecture chat, not this seat | Decided | 2026-10-20 | Brief 11, the architecture chat |
| Listing the site in emmabostian/developer-portfolios | [VERIFIED] by the operator | 2026-10-20 | His account through the architecture chat: pull request 4350, merged |
| Whether this site goes on his master CV as a project (research 0004, decision 1) | Decided: no | 2026-10-20 | The operator, in the architecture chat, before 2026-10-20 |
| Whether this site goes on his master CV as a project: **reversed**, it and portfolio-gallery are in the master and on the site as projects; the row above is history | Decided: yes | 2026-10-31 | The operator's statement of 2026-10-31 (Brief 15); ADR-0013 |
| Lighthouse passes ADR-0009 on the role-wording page with the machine quiet: live LCP 1,670 ms, CLS 0, TBT 63 ms; locally 2,255 ms, 0, 42 ms; the 600 ms defeat fails | [VERIFIED] | 2026-10-19 | logs/2026-10-19-role-wording.md, round 2. Chrome 155; available memory 850 MB |
| Brief 9's commits live, every live file equal to the build | [VERIFIED] | 2026-10-19 | 33bbff9 to bec7623, pushed by the operator; logs/2026-10-19-role-wording.md, round 2. 24 live files by SHA-256, at 19:57:34Z |
| The master CV's role wording of 2026-10-18 on the page; the trace passing against it; no "seat" on the page | [VERIFIED] | 2026-10-19 | 33bbff9; logs/2026-10-19-role-wording.md. 378 blocks traced; three trace defeats, each exit 1 |
| The new CV PDF checked as in Brief 6 and committed, its MD5 as the CV chat built it | [VERIFIED] | 2026-10-19 | d053c17; logs/2026-10-19-role-wording.md. 14 of 15 checks, the fifteenth a required field; the doctored copy fails 13 |
| Brief 8's commits live, every live file equal to the build | [VERIFIED] | 2026-10-19 | 327f2c1 and 995e7df, pushed by the operator; logs/2026-10-19-role-wording.md. 24 live files by SHA-256 |
| The footer carries the master's Portfolio Footer line, its address a link; the trace requires both | [VERIFIED] | 2026-10-15 | ADR-0008 Changes, 2026-10-15; logs/2026-10-15-footer-line.md. Three trace defeats and two build defeats, each exit 1 |
| Brief 7's commits live, every live file equal to the build | [VERIFIED] | 2026-10-15 | ae42aef to c499f1b, pushed by the operator; logs/2026-10-15-footer-line.md |
| The CV PDF live, with its download link in the Intro and the footer; every live file equal to the build | [VERIFIED] | 2026-10-12 | ff73057, pushed by the operator; logs/2026-10-12-fonts-gate-c-survey.md. 15 live files by SHA-256 |
| Gate C refuses a Markdown header GitHub would refuse to read | [VERIFIED] | 2026-10-12 | ae42aef; ADR-0007 Changes, 2026-10-12; same log. Agrees with PyYAML on 37 of 37 covered cases; refuses the four October headers |
| The design-system draft's IBM Plex Mono and Source Serif 4 subsets removed; the draft made consistent | [VERIFIED] | 2026-10-12 | d7dc216; ADR-0012 Changes, 2026-10-12; same log |
| Research 0005: listed portfolios, and what reusable templates offer | [VERIFIED] | 2026-10-12 | Same log. Evidence only; 200 sampled, one load each |
| CAPABILITIES.md, per the Working Method (section 8.9): both lanes written | [VERIFIED] | 2026-10-11 | 502b6a5, 9a3ac31, 6e6b8cd; logs/2026-10-11-review-commands-cv.md. The chat's lane checked against its sources and accepted; the seat's lane re-measured |
| The architecture chat's records after Report 5: ADR-0009 and ADR-0010 Changes rows, ADR-0011's two restyle rules, ADR-0012 | [VERIFIED] | 2026-10-11 | e79f227, 6ea3325; reviewed in logs/2026-10-11-review-commands-cv.md |
| CLAUDE.md sections from Working Method 1.2 and the briefs convention | [VERIFIED] | 2026-10-11 | 6ea3325, the chat's, approved by the operator 2026-10-10 |
| The Commands section moved word for word to docs/reference/commands.md; every pointer updated | [VERIFIED] | 2026-10-11 | 8ce2b2e; logs/2026-10-11-review-commands-cv.md. 109 lines, compared line by line |
| The master's changes of 10 and 11 Oct on the page; the trace's approved route retired, the Portfolio Intro required, ordinals read by markup | [VERIFIED] | 2026-10-11 | 5a13989; same log. Trace PASS; five defeats each exit 1 |
| The CV PDF checked: 15 checks, each shown able to fail; claims read against the master | [VERIFIED] | 2026-10-11 | Same log. Committed with the rebuilt page; live after the push |
| Research 0004: this site as a project, and as a template for others | [VERIFIED] | 2026-10-07 | logs/2026-10-07-tree-parity.md, round 7. Evidence only |
| The standing checks written down, with the accessibility tree at load in both modes | [VERIFIED] | 2026-10-07 | d2fca3f, 67ea21b; same log. The pixel check's method corrected in round 6 |
| Push of Brief 5's commits, so the live page meets ADR-0009's accessibility condition | [VERIFIED] | 2026-10-07 | 6812c4f, pushed by the operator at 11:41:22Z (origin/main reflog). All 14 live files byte-identical to its output; on the live site the full-mode tree matches the page without layout skipping in Chrome 154 and Edge 154; logs/2026-10-07-tree-parity.md, round 2 |
| Words a screen reader reads run together | [VERIFIED] | 2026-10-07 | logs/2026-10-07-tree-parity.md, round 3. Found in the operator's NVDA capture; c97b99e adds visually hidden spaces. A model of NVDA's lines, checked against the capture (94 of 94 lines), finds 58 and 45 joins on 6812c4f and 0 on c97b99e at 1366 and 360 px, Chrome and Edge; the page is pixel-identical (that capture painted only near the viewport; redone with every section painted in round 6, still identical). Live since 15:40Z via eaee932; NVDA heard it read correctly, round 5 |
| Screen reader reaches the collapsed layer 3 | [VERIFIED] | 2026-10-07 | logs/2026-10-05-styled-site.md. On the styled site, in headless Chrome by keyboard: each "In depth" control is a button named for its item, collapsed, its layer 3 absent from the accessibility tree; Enter expands it and layer 3 enters the tree. **Corrected by logs/2026-10-06-before-push.md**: at load, in full accessibility mode, the five collapsed panels were in the tree. **Fixed by Brief 5**, logs/2026-10-07-tree-parity.md: at load, in full mode, no collapsed panel is in the tree, and the keyboard check passes for all five panels at 360 and 1366 px. The same holds on the live site in Edge 154 (round 2 of that log). The speech half passed 2026-10-07, NVDA 2026.2 in Chrome, round 5: docs/deferred/screen-reader-speech-test.md, the operator's, now with steps for this page. The operator ran its checks at load on 6812c4f, then the per-control steps and a Say All read on the fixed page; all passed. Its trigger, before the styled site replaces the unstyled one, passed unmet at the 2026-10-07T10:25Z push |

## Moved from STATE.md, 2026-10-06

Every row STATE.md still held as DONE, moved together with the
operator's approval of 2026-10-06 (Brief 4). Each row's text is as it
stood in STATE.md at 35d54dd; only the Status column, DONE in every
row, is dropped. Grouped by the STATE.md table each came from.

### Documents

| Task | Evidence | Date | Proof |
|---|---|---|---|
| Decision index and topic list created | [VERIFIED] | 2026-09-23 | docs/decisions/README.md, read back after writing |
| ADR-0001 concluded and written | [VERIFIED] | 2026-09-23 | ADR-0001 |
| ADR-0002 concluded and written | [VERIFIED] | 2026-09-23 | ADR-0002 |
| ADR-0003 concluded and written | [VERIFIED] | 2026-09-23 | ADR-0003 |
| ADR-0004, the scope floor, concluded and written | [VERIFIED] | 2026-09-25 | ADR-0004 |
| Research 0003 written, skill display and writing settled | [VERIFIED] | 2026-09-25 | docs/research/0003-skill-display-and-writing.md |
| Master CV: UC Davis certificate and its credential link added | [VERIFIED] | 2026-09-25 | Diff returned by the edit |
| ADR-0001 annotated with the reversed clause | [VERIFIED] | 2026-09-23 | ADR-0001 Changes table |
| Master CV corrected: degree start, four certificate dates | [VERIFIED] | 2026-09-23 | Diff returned by the edit, reviewed line by line |
| Research 0001 written | [VERIFIED] | 2026-09-23 | docs/research/0001-how-hiring-readers-read-candidate-material.md, read back after writing |
| Research 0002 written, tool findings captured before loss | [VERIFIED] | 2026-09-23 | docs/research/0002-tools-and-libraries.md |
| Deferred entry for the timeline written | [VERIFIED] | 2026-09-23 | docs/deferred/projects-timeline.md, read back after writing |
| Log index created, no logs yet | [VERIFIED] | 2026-09-23 | logs/README.md, read back after writing |
| CLAUDE.md scope floor section | [VERIFIED] | 2026-09-26 | Written before Brief 1; this row was stale and was corrected by that session, evidence in logs/2026-09-26-generator-and-content-model.md |
| CLAUDE.md runtime and conventions sections | [VERIFIED] | 2026-09-26 | ADR-0006; written before Brief 1, row corrected by that session, same log |
| CLAUDE.md commands section | [VERIFIED] | 2026-09-26 | logs/2026-09-26-gates-map-and-as-of.md. Environment, gates activation, build with and without --as-of, monthly refresh, map and dependency check, each run |
| CLAUDE.md hook blocks section | [VERIFIED] | 2026-09-26 | Same log. Each of the five gates with what it blocks and the case that defeats it |
| MAP.md and its generator, with a check mode against the staged files | [VERIFIED] | 2026-09-26 | Same log. No file needed frontmatter added |
| ADR-0005 concluded and written | [VERIFIED] | 2026-09-25 | ADR-0005 |
| ADR-0007, the repository gates, concluded and written | [VERIFIED] | 2026-09-26 | ADR-0007 |
| ADR-0008, sections, tiers and depth, concluded and written | [VERIFIED] | 2026-09-26 | ADR-0008 |
| Named Working Method paths in this file's header, briefs/README.md and logs/README.md | [VERIFIED] | 2026-09-26 | logs/2026-09-26-generator-and-content-model.md, round 4. Ruled pointers by the chat and removed by it; a scan of the working tree finds none left. They remain in pushed history. The Brief 2 never-commit gate must catch any path segment naming the Working Method or its templates |

### Repository

| Task | Evidence | Date | Proof |
|---|---|---|---|
| Repository name chosen | [VERIFIED] | 2026-09-23 | ADR-0002; folder renamed to waqas01cp.github.io |
| Public or private decided | [VERIFIED] | 2026-09-23 | ADR-0002; public, with CHAT_STATE.md never committed |
| .gitignore excluding CHAT_STATE.md written | [VERIFIED] | 2026-09-23 | ADR-0002 |
| git init and first commit | [VERIFIED] | 2026-09-25 | Done before Brief 1; this row was stale and was corrected by that session, evidence in logs/2026-09-26-generator-and-content-model.md |
| Project venv at .venv/, requirements.txt pinning Jinja2 as the one top-level dependency and MarkupSafe as its requirement | [VERIFIED] | 2026-09-26 | ADR-0006 Changes; logs/2026-09-26-generator-and-content-model.md |
| .gitattributes forcing LF, so a checkout under autocrlf matches a fresh build | [VERIFIED] | 2026-09-26 | logs/2026-09-26-generator-and-content-model.md, round 2, fresh clones with and without it; logs/2026-09-26-gates-map-and-as-of.md, a fresh clone under the machine's system-level autocrlf checks out every text file as LF |
| Gate A, never-commit paths and private paths in content, pre-commit | [VERIFIED] | 2026-09-26 | logs/2026-09-26-gates-map-and-as-of.md; ADR-0007. Defeated by CHAT_STATE.md staged with -f and by a planted template path; control: prose naming the Working Method passes |
| Gate B, rebuild against the recorded as-of month, pre-commit | [VERIFIED] | 2026-09-26 | Same log. Defeated by a one-character edit to index.html and by items.json changed without rebuilding; control: rebuilt and staged passes |
| Gate C, map current against the staged files, pre-commit | [VERIFIED] | 2026-09-26 | Same log. Defeated by a new Markdown file without a regenerated map |
| Gate D, a missing tool is a hard failure, every hook | [VERIFIED] | 2026-09-26 | Same log. Defeated by renaming the map generator and by moving the venv |
| Gate E, STATE.md moved across the pushed range, pre-push | [VERIFIED] | 2026-09-26 | Same log. Defeated by pushing a src/ change with no STATE.md change; control: a series with STATE.md only in its last commit passes. Its implementation-path list is Brief 2's, not yet a record's |
| First push of the Brief 1 commits | [VERIFIED] | 2026-09-26 | logs/2026-09-26-generator-and-content-model.md, round 3 correction. Pushed from this clone at 20:46:30Z through the end of round 2, per the local reflog and git ls-remote, and not by the seat. It happened before the chat's instruction to hold the first push for Brief 2. Round 3's four commits were then pushed from this clone at 20:59:48Z, also not by the seat. The chat has since withdrawn the hold and authorised pushing |

### Build

| Task | Evidence | Date | Proof |
|---|---|---|---|
| Framework and rendering strategy decided | [VERIFIED] | 2026-09-26 | ADR-0006; row corrected by the Brief 1 session |
| Generator: reads content, computes timeline rows, renders, copies static files, byte-identical on rebuild | [VERIFIED] | 2026-09-26 | logs/2026-09-26-generator-and-content-model.md |
| Content schema, JSON, documented beside the content file | [VERIFIED] | 2026-09-26 | Same log |
| Gate: an item with no source fails the build, naming it | [VERIFIED] | 2026-09-26 | Same log; proven by deleting Rahzaan's source |
| Gate: an item with neither or both of proof and verification fails the build, naming it | [VERIFIED] | 2026-09-26 | Same log; proven both ways |
| Rahzaan rendered end to end, unstyled, every layer readable without scripts | [VERIFIED] | 2026-09-26 | Same log |
| Rahzaan layer 1 and layer 2 wording approved by the operator | [BELIEVED] | 2026-09-26 | Same log, round 2. Approved before Brief 1 was written; the brief's draft marker was left in by mistake. Stated by the architecture chat, not seen first-hand by the seat. Not in the master CV word for word; that is expected of layers 1 and 2. **Superseded 2026-10-05 by Brief 3**: Rahzaan's layer 1 is now the content pack's cut of its first bullet and its layer 2 the master's italic line, both checked against the master; logs/2026-10-05-styled-site.md |
| Tier order: the build fails when the content file's order contradicts tier | [VERIFIED] | 2026-09-26 | logs/2026-09-26-gates-map-and-as-of.md; ADR-0005 Changes, ADR-0008. Defeated by a synthetic tier 3 item above Rahzaan in a scratch copy; control: the same item below builds |
| As-of month: build.py --as-of, recorded in the output as a meta element | [VERIFIED] | 2026-09-26 | Same log; ADR-0006 Changes. With the clock a month ahead, the gate's rebuild is unchanged; --as-of with the next month changes the element and Rahzaan's span |
| What .nojekyll actually does when Pages is enabled | [VERIFIED] | 2026-09-26 | Same log, round 3 correction. Jekyll did not process the site: Markdown files are served raw with their front matter, /README.html is 404, and /.nojekyll itself is served. The live index.html and stylesheet are byte-identical to the committed ones. The cause is .nojekyll, settled by inference in ADR-0006 A3: the Pages source is "Deploy from a branch", which runs Jekyll by default, and Jekyll did not run |
