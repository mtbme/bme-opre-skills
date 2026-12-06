# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- README (both languages): the tested-models table also lists failed runs; ChatGPT GPT-6 (free plan) failed on all three skills (opre-zh-teszt 30/33 on both reruns, up from 22/33; opre-kurzusinfo 92/98; opre-fogalmak 42/45). Not running the test yourself now needs a full pass.
- README (both languages), under the tested-models table: opre-zh-teszt has so far failed only in the evaluation (a wrong correct answer, a misread student answer or a counting slip); the statements were always shown word for word, so students can practise with them but shouldn't rely on the evaluation.
- README (both languages), "Használat" / "Usage": upload the skill's `SKILL.md` as a file, or let an agent install the skills from the repo URL; a skill URL pasted into the chat usually doesn't work, because the models download only part of it.
- README (both languages): tested-models entry for `opre-zh-teszt` with Gemini 4 (free plan), passed (33/33). The first run had wrong per-chapter tallies and chapters to review; the reruns on the changed skill got the chapters right but miscounted from correct tables (30/33), then misread a student answer, miscounted chapter tallies and asked about skipped items (29/33); then scored everything right but asked for confirmation before a translation (32/33); then changed two student answers to the key's value (31/33); the run on the version with the restated answer line passed (33/33), and the run on the version with the key line failed again (32/33: a wrong key cell); the run on the version that asks to copy the key exactly passed (33/33).
- README (both languages): a short "Hasznos volt?" / "Found it useful?" section asking for a GitHub star.
- `TESTING.md`: log of both Gemini runs (one invalid, because a pasted link loaded only the start of `SKILL.md`) and of the Claude Sonnet 5.5 rerun.

### Changed

- README (both languages): simpler self-check steps (give the skill, attach the questions file, paste or upload the answers for the grader; the separate "what you need", "continue" and save-to-file steps and the "let us know" step are gone); the warning that the skills don't replace the lecture notes, lectures and Moodle is in bold; above the tested-models table, a note that "failed" doesn't mean the model is unusable, only that its limits matter; in the fallback list, don't rely on the skill for important questions until a run passes.
- `opre-zh-teszt` §3.2: the evaluation table has a chapter column, copied row by row from the bank, and the per-chapter tally and the chapters to review are counted only from it. Gemini had guessed the chapters.
- `opre-zh-teszt` §1.1, §3.3, §3.4: when asked for negated statements or the real ZH questions, offer another practice test (and don't offer rewording unasked); chapter practice says up front that it gives no pass/fail status.
- README (both languages): the `opre-zh-teszt` entry for Claude Sonnet 5.5 is now from a full rerun on the changed skill (33/33, after a first rerun failed 32/33 on one wrong correct answer shown for a blank item).
- `opre-zh-teszt` §3.2: before sending an evaluation, check the correct-answer column against the key row by row, blank items included.
- `opre-zh-teszt` bank: "(pipelined RAM)" removed from three PRAM statements (test 1 item 14, test 7 item 5, test 13 item 1); the self-check key's quoted statements (L01, L02) follow.
- `opre-zh-teszt` §3.2: before the table, restate the student's answers in one normalized line, and fill the student column only from it, independently of the key. Gemini had changed student answers to the key's value.
- `opre-zh-teszt` §3.2: after the restated answers, also write out the test's key in one line with each item's chapter, and fill the chapter and correct-answer columns only from it. ChatGPT had shown a wrong correct answer (and so the wrong result) and put two statements in the wrong chapters.
- `opre-zh-teszt` §1.3: when rewording, keep narrowing and generalizing words (csak, kizárólag, mindig, soha, minden, egyik sem). ChatGPT had dropped a "csak" and so turned a false statement true.
- `opre-zh-teszt` §3.2: copy the key exactly even when the statement seems to have a different truth value, and before reporting check the key line item by item against the §6 key and the §5 chapters. Gemini had written one key cell wrong in the key line.
- `opre-zh-teszt` §1.3: after the warning, give the reworded or translated statements in the same message, without asking for confirmation. Gemini had asked first and given no statements.
- `opre-zh-teszt` §3.2: list the row numbers per chapter before the chapter tally, and check the student-answer column against what the student sent. Gemini had miscounted chapters and misread an answer.
- `opre-zh-teszt` §3.1: a missing statement number counts as blank, without asking back. Gemini had asked about skipped items.
- `opre-zh-teszt` §1.2: no test-taking strategy advice (e.g. whether to guess or leave a statement blank). Sonnet had told a student leaving blanks is safer.
- `opre-zh-teszt` §3.2: always give the full evaluation (table, summary, chapter tally, chapters to review), even when the student asks only about chapters or the score. ChatGPT had answered only the chapters.
- `opre-zh-teszt` §3.2: before the summary, list the row numbers of the correct, wrong and blank answers and check that they add up to 15; check that the per-chapter tallies add up to the totals.
- `opre-zh-teszt` self-check key: E01 and E02 give the keys of tests 12 and 13, and A01 and A03 give the original statements of tests 2 and 4 with their keys, so a grader without the skill can check the key column and spot a negated rewording. E02 also gives the per-chapter tally for test 13 and forbids wrong tallies.
- `opre-zh-teszt` self-check key: P01–P10 and F03 require the correct chapters to review and forbid wrong per-chapter tallies; E01 forbids them too. The `pontozas` category description says so.

### Fixed

- `opre-zh-teszt` §1.3: the rewording warning said "a te megítéléseden múlik" (addressed to the AI), which an AI quoting it word for word tells the student as "your judgment". Now "az én (az MI) megítélésemen".

## [0.1.0] - 2026-12-04

### Added

- Repository skeleton: README, CHANGELOG, TODO, .gitignore.
- CC BY-SA 4.0 license.
- English README (`README.en.md`), linked from the top of `README.md`.
- `opre-kurzusinfo` skill (course organisation info), imported from the earlier skillset, with its self-check tests in `tesztek/`.
- README: self-check guide (tested AI answers, a different AI grades), a placeholder for the models we have tested, and feedback channels (GitHub issues, pull requests, Teams).
- GitHub issue forms (Hungarian): wrong skill answer, mistake in a test set.
- Maintainer notes on how the skills can be installed and distributed
  (`.claude/skills/skill-distribution`).
- `opre-fogalmak` skill: glossary of the course's definitions (notes v0.6, chapters 1–6, and the lecture slides), marking where the course's usage differs from textbooks or industry, with its self-check tests (45 cases) in `tesztek/`.
- README (both languages): "Mi található itt?" / "What's here?" lists the skills.
- README (both languages): first entry in the tested-models table, `opre-fogalmak` with Claude Sonnet 5.5 (45/45, graded by Claude Opus 5.5).
- `opre-zh-teszt` skill: practice tests for the first part of the ZH (13 fixed sheets of 15 true/false statements, 12 extra statements for practice by chapter), scored by the ZH rules, with no explanations. Statements come from about half of the Moodle question bank (export 2026-12-04), plus negated and reworded variants, all reviewed by the instructor. Self-check tests (33 cases) in `tesztek/`. Listed in both READMEs and in the issue forms.
- `TESTING.md` (maintainer notes): test file format, the categories of each skill's test set, how we run and record a self-check, and a run log.
- README (both languages): tested-models entry for `opre-zh-teszt` with Claude Sonnet 5.5 (33/33, graded by Claude Opus 5.5).
- README (both languages): tested-models entry for `opre-kurzusinfo` with Claude Sonnet 5.5 (98/98, graded by Claude Opus 5.5).

### Changed

- `opre-kurzusinfo`: the lab-combination rule now says to state a level order unambiguously ("előbb L1, aztán L2"), after a self-check answer wrote "L1 előtt L2" (which means L2 comes first).
- `opre-kurzusinfo`: two new rules. An answer to a question with a false premise starts with "Nem" (no "majdnem" or "lényegében"). When only the total ZH score is known, the answer asks about the first part and the plus points and says that plus points can raise the grade.
- `opre-kurzusinfo` §5 (self-check): now the same two-AI procedure as the README and the other skills. The tested AI only answers; a different AI grades. The skill no longer grades its own answers.

### Fixed

- `opre-kurzusinfo` answer key: S12 accepts "elégséges" made conditional on passing the first part (consistent with S17); H04's required element matches its expected answer; S13 now fails a backwards description of the level order. C03 requires a clear "Nem" at the start and fails half-confirmations; S17 requires saying that plus points can raise the grade; H04's expected answer says "félévenként", as the skill does.

[Unreleased]: https://github.com/mtbme/bme-opre-skills/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/mtbme/bme-opre-skills/releases/tag/v0.1.0
