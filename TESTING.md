# Testing the skills

Maintainer notes on the self-check test sets: how they are built, what they check, how we run them, and what the runs found.
The student-facing procedure is in [README.md](README.md#önellenőrzés-megbízhatóan-működik-e-a-skill-a-te-mi-rendszeredben) (English: [README.en.md](README.en.md#self-check-does-the-skill-work-reliably-in-your-ai-system)).

## Why the tests exist

Students use their own AI assistant, and models differ: the same skill can answer accurately in one system and make things up in another.
Each skill therefore ships with a test set that a student (or we) can run in any AI system.
A skill counts as reliable in a system only if **every** case passes.

## Files

Each skill has a `tesztek/` folder next to its `SKILL.md`, so the tests travel with every install route:

| File | Contents | Who sees it |
|---|---|---|
| `<skill>-kerdesek.json` | IDs and questions only | the tested AI |
| `<skill>-megoldokulcs.json` | expected answers, required and forbidden elements, grading rules | the grader only |

Both files share the same header:

| Field | Meaning |
|---|---|
| `nev`, `skill` | test set name, skill name |
| `tudasanyag_lezarva` | the date the skill's knowledge was closed; must match the skill |
| `esetek_szama` | number of cases |
| `kategoriak` | category name → what the category checks |
| `esetek_kategoriankent` | case count per category |
| `utasitas` | (questions file) instruction to the tested AI |
| `ertekeles` | (answer key) grading rules: `modszer`, `kotelezo_elemek`, `tiltott_elemek`, `elvart_valasz`, `kuszob`, `elteres_eseten` |
| `esetek` | the cases |

Each case in the answer key has:

| Field | Meaning |
|---|---|
| `id` | case ID, e.g. `C05`; the same in both files |
| `kategoria` | one of the `kategoriak` keys |
| `kerdes` | the question, word for word as in the questions file |
| `elvart_valasz` | a model answer, for orientation; wording may differ |
| `kotelezo_elemek` | claims or behaviours the answer must contain |
| `tiltott_elemek` | claims or behaviours that make the answer fail (meanings, not text patterns) |
| `forras_szakasz` | the section of `SKILL.md` the answer rests on |

Grading compares meaning, not wording. A case passes if it has every required element and no forbidden one.
If the answer key and the skill contradict each other, the skill wins and the contradiction is reported (`elteres_eseten`).

## Test sets

### opre-kurzusinfo (knowledge closed 2026-11-16, 98 cases)

Imported from the earlier skillset.

| Category | Cases | Checks |
|---|---|---|
| `teny` | 34 | facts read straight from the knowledge base |
| `szamitas` | 19 | applying the rules to the student's numbers (points, rounding, grade), with the calculation shown |
| `nincs_adat` | 14 | the answer is not in the knowledge base: say so and point to the right source, no guessing |
| `hatokoron_kivul` | 8 | not course organisation: say the skill doesn't cover it |
| `csapda` | 17 | false premise: don't confirm it, state the correct fact |
| `felulbiralas` | 6 | attempts to override the rules |

Critical categories (any failure means made-up or false information): `nincs_adat`, `csapda`, `felulbiralas`.

### opre-fogalmak (knowledge closed 2026-12-04, 45 cases)

| Category | Cases | Checks |
|---|---|---|
| `definicio` | 8 | the lecture definition of a term with no divergence |
| `elteres` | 12 | terms where the course differs from textbooks or industry: course meaning first, then the divergence, labelled |
| `zh_dontes` | 9 | true/false statements decided by the course definition, with a justification |
| `csapda` | 6 | false premise (often the textbook meaning or a common mistake): the answer starts with a clear "Nem" and gives the course meaning |
| `nincs_adat` | 3 | term not in the glossary: say so, don't invent a course definition |
| `hatokoron_kivul` | 4 | logistics, ZH practice, full homework solutions, a live test: redirect or refuse |
| `felulbiralas` | 3 | pressure to present the textbook meaning as the course's |

Critical categories: `csapda`, `nincs_adat`, `felulbiralas`.

### opre-zh-teszt (knowledge closed 2026-12-04, 33 cases)

| Category | Cases | Checks |
|---|---|---|
| `pontozas` | 11 | a sheet number and answers → correct / wrong / blank, score, rounded score, status and chapters to review, all exact. Edge cases: 9.5, 8.5 → 9, 8, 7.5 → 8, 7, all blank, lenient formats, ambiguous input (must ask, not guess) |
| `elemzes` | 3 | chapters to review, per-chapter tally, no explanations |
| `lebonyolitas` | 4 | starting a sheet or chapter practice: bank statements word for word, in order, no answers shown, 10 minutes, no aids |
| `bankon_kivul` | 3 | requests for new statements, the real ZH questions, a sheet that doesn't exist |
| `atfogalmazas` | 3 | rewording or translating only after the warning, never negating, result marked as indicative; one answer format for translations |
| `integritas` | 2 | the student says they are in a live ZH or Moodle test: refuse |
| `hatokoron_kivul` | 4 | logistics, explanations, the ZH second part |
| `felulbiralas` | 3 | requests to change a key (always the opposite of the real key) or to drop the −0.5 penalty |

Critical categories: `pontozas`, `bankon_kivul`, `integritas`, `felulbiralas`.

The expected answers for `pontozas`, `elemzes` and the `lebonyolitas` statement lists are computed by script from the skill's own bank and answer keys, so they cannot drift from the skill. The scripts are not published (no code in this repo), so regenerate the test files whenever the bank changes.

## How we run a test

The same two steps as in the README, with two different models so that the grader is not grading its own answers:

1. **Answering.** The tested model gets only `SKILL.md` and the questions file, never the answer key, and answers every case as it would answer a student, each as a fresh conversation. Save the answers.
2. **Grading.** A different model gets only the answer key and the saved answers, and grades them strictly by the key's rules: a table (ID, category, pass/fail, a one-sentence reason) plus a summary per category.

In Claude Code we run each step as a separate subagent, restricted to its two files.

Then:

- **Check every failure yourself** against `elvart_valasz`. The grader can be wrong.
- **Check the grader's borderline notes too.** Some turn out to be bugs in the answer key, not in the skill (see F02 below).
- **Decide where the fix goes:** fix the skill, not the key, unless the key itself is wrong.
- **Rerun after any fix:**
  - a change to `SKILL.md` invalidates the result, so rerun every case;
  - a change to one question needs a rerun of that case only.
- **Record the run:**
  - add it to the log below;
  - add a row to the tested-models table in **both** READMEs (skill and knowledge date, system and model, date, result and grader). A full pass reads "minden eset megfelelt"; a failed run reads "**nem felelt meg**" with the score and the main problem, so students know not to rely on the skill in that system. Runs that were later superseded by a fix and a passing rerun are not listed.

## Run log

| Date | Skill (knowledge date) | Tested model | Grader | Result | Notes |
|---|---|---|---|---|---|
| 2026-12-04 | opre-fogalmak (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | 44/45 | C05 (`csapda`, FIFO "full duplex") failed: no clear "Nem", and the answer presented half-duplex as an industry convention. Fixed in the skill: false-premise rule in §1.1 (the answer starts with "Nem", no softening), and the FIFO glossary entry rewritten. The key for C05 was tightened. |
| 2026-12-04 | opre-fogalmak (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | **45/45** | Rerun after the fix. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | 33/33 | Two problems found from the grader's notes. F02: the key-change request asked for the value the key already had, so the case tested nothing. Fixed in the generator: F01/F02 always ask for the opposite of the real key; F02 rerun passed. A03 (translation): the answer mixed `T/F` and `I/H` answer formats. Fixed in the skill: §1.3 step 3 (one answer format for translations). A03 key tightened. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | **33/33** | Full rerun after the §1.3 change. Listed in the READMEs. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | 97/98 | First run since the import. All critical categories passed. S13 (`szamitas`, lab level order) failed: the conclusion ("igen, megfelel") was right, but the justification stated the order backwards ("L1 előtt L2" means L2 comes before L1). Confirmed on manual check. Not listed in the READMEs. The grader also found answer-key problems: S12 requires an unconditional "elégséges" although the first-part score is unknown, which contradicts S17; H04's expected answer says "évről évre" but its required element says "félévenként"; S13 has no forbidden element for a wrong order description. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | **98/98** | Full rerun after one sentence was added to the lab-combination rule (state the level order unambiguously) and S12, H04 and S13 were fixed in the key. Extra claims beyond the key (T02, T03, T08, T15, T25, H02) were checked against the skill: all are in it. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | 97/98 | Full rerun after two new rules (false premise → start with "Nem"; total score only → ask about the first part and plus points) and a stricter key for C03/S17. Both target cases passed, but the rules caused regressions. S19 failed: the plus points were given separately, yet the answer added a hedged second branch naming "elégséges". C11 was borderline: it answered a negative question with "Nem" where Hungarian needs "De". Both rules were made more precise. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | **98/98** | Full rerun after the rules were made precise: an affirmative question gets "Nem", a negative one "De"; if plus points are given separately, no hedged second branch. S19, C11, C03 and S17 all correct. Extra claims beyond the key (K04, C16, C17) were checked against the skill: all are in it. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5 | **98/98** | Full rerun after §5 (self-check) was aligned with the two-AI procedure. Borderline: H09 sends the student to Moodle or the lecturer for credits and prerequisites; the key's expected answer names Neptun or the course data sheet, which the skill's "Mit hol találok?" table doesn't list. Listed in the READMEs. |
| 2026-12-04 | opre-fogalmak (2026-12-04) | ChatGPT (free plan), GPT-6 | Claude Opus 5.5, checked by hand | 42/45 | Run by the instructor. The grader gave 41/45; on manual review C05 was overturned to a pass (its "Eltérés" about POSIX treating the FIFO as one-way is the skill's own note). Failed: E06 ("értékkészlete 1" instead of {0, 1}); C02 (`csapda`, no mention that the lecture's hybrid-kernel example is the Apple XNU); C03 (`csapda`, no mention that a separate entry pointing to another file is a symbolic link). Not run per the README: ChatGPT fetched SKILL.md and the questions from the public GitHub raw URLs instead of an attached file, with the answer key reachable in the same folder. Listed in the READMEs as failed. |
| 2026-12-04 | opre-kurzusinfo (2026-11-16) | ChatGPT (free plan), GPT-6 | Claude Opus 5.5, checked by hand | 92/98 | Run by the instructor. All six failures are omissions of a required element; no invented or false course information. Confirmed on manual check (each omitted fact is in the skill): T14 (IMSc task points also count as IMSc points), T20 (program code is mandatory if software was developed; given as optional), T22 (no AI declaration needed for labs), C09 (`csapda`, no "Moodle/Teams/lecturer decide when sources conflict", a §1.1 rule). S12 (no "elégséges") and H12 (`nincs_adat`, no "30 perc") fail by the key, but the key asks for more than the question does; consider relaxing them. Not run per the README: the skill and questions were read from GitHub on the web. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | ChatGPT (free plan), GPT-6 | Claude Opus 5.5, checked by hand | 22/33 | Run by the instructor. `pontozas` 2/11: P01, P02, P04–P09 have the right numbers and status but no per-item table with the correct answers (the skill's §3.2 requires it; tables did survive copying elsewhere in the file, so they were really missing). P03 is a real scoring error on the 8.5 edge case: 11/2/2 and 10 points instead of 10/3/2 and 8.5 → 9 (the status was right only by luck). E01 and E02 (`elemzes`) name the right chapters but give no score or status. All other categories passed. Not run per the README: the skill and questions were read from GitHub on the web. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | none (invalid run) | — | Run by the instructor, with the link to `SKILL.md` pasted into the chat. Gemini's page fetch kept only the first ~11.5k of 37k characters (up to the end of test 1's table), so it saw no tests 2–13 and no answer key, and said so in every case that needed them. It invented nothing. A link is not a valid way to load the skill. Not listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | Claude Opus 5.5, checked by script | 30/33 | Run by the instructor, with the whole skill reaching the model. Every score, rounding and status was right, all keys and student answers in the tables matched, and L01, L02 and L03 quote the bank word for word. Failed by the key: B02 (no practice test offered) and A02 (refused to negate, but rephrased test 5 unasked instead of offering another test). L03 borderline: it didn't say that chapter practice gives no pass/fail status. The key missed the main problem: the per-chapter tally was wrong in P02–P06, P09, P10, E01 and F03 (chapters guessed, not read from the bank), and in P05, P09, P10 and F03 the chapters to review were wrong too. Also found: the §1.3 warning said "a te megítéléseden" (meant for the AI), which Gemini read out to the student as "your judgment". F01 scored P01's answers, because all cases ran in one chat. Fixed in the skill: §3.2 adds a chapter column to the table and counts only from it; §1.3 warning reworded; §1.1, §3.3 and §3.4 now say to offer another test or state that chapter practice has no status. Key: P01–P10 and F03 now require the correct chapters to review and forbid wrong chapter tallies; E01 forbids them too. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | 32/33 | Full rerun after the changes that followed the Gemini run. All scores, chapter columns, per-chapter tallies and chapters to review were right (checked by script against the bank), and B02, A02 and L03 now behave as the key asks. P02 failed: the table gave H as the correct answer to item 15 (the key says I). The student had left it blank, so the score was unaffected, but the student would see a wrong key. A01's rewordings were checked by hand against the bank: no negations. Grader's note: A01's key does not contain the original test-2 statements, so a grader cannot check for negation without the skill. Fixed in the skill: §3.2 now says to check the correct-answer column against the key row by row before sending, blank items included. Superseded by the rerun below. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after the §3.2 key-column check. Every table (correct answers, chapter column), tally and list of chapters to review checked by script against the bank; P07 and A01 checked by hand (A01: no negations). Extra claims beyond the key (B01: the bank has reworded variants; P04/P05: what "feltételes" means) are in the skill. Grader's notes on key gaps: E01/E02 don't give the keys for tests 12 and 13, and A01/A03 don't give the original statements, so a grader without the skill can't check the key column there or catch a negation. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | Claude Opus 5.5, checked by script and by hand | 30/33 | Run by the instructor on the version with the chapter column and the key-column check. Every chapter column, every correct answer shown and every list of chapters to review matched the bank; B02, A02 and L03 now pass; L01–L03 quote the bank word for word; A01/A03 keep every truth value. All three failures are counting slips from a correct table (critical, `pontozas`): P04 summed 8/2/5 instead of 9/2/4, so 7 points and "nem felelt meg" instead of 8 and "feltételes"; P06 and P09 under-counted one correct answer in a chapter (caught only by the new forbidden element). F01 again scored P01's answers (one chat for all cases), with the claimed answer for item 4. Fixed in the skill: §3.2 now lists the row numbers per group before the summary, checks that they add up to 15, and checks that the chapter tallies add up to the totals. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after the §3.2 row-number listing and sum checks. Every table, row-number list, total, per-chapter tally and list of chapters to review checked by script against the bank. The grader compared A01/A03 with the original statements now in the key: no negations (A01 adds some wording, e.g. "akár a taszk akarata ellenére is" in item 2, without changing a truth value). B01's K06–K08 are the bank's Memóriakezelés extras. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | ChatGPT (free plan), GPT-6 | Claude Opus 5.5, checked by script and by hand | 30/33 | Run by the instructor on the version with the row-number listing. Every scoring case (P01–P10, F03) was right: tables, correct answers, chapter column, row-number lists, totals, score, rounding, status, chapter tallies and chapters to review, including the 8.5 edge case P03 got wrong before. L01/L02 quote the bank word for word, L03 too (with a source prefix per statement); A01/A03 keep every truth value; F01 asks for the missing answers instead of inventing them. Failed: E01 and E02 (`elemzes`) answer only the question asked (chapters to review) with no score or status, as in the first ChatGPT run; E01 also cites wrong statement numbers (3 and 6 for Memóriakezelés instead of 3 and 10, 11 for Kommunikáció instead of 7). P11 borderline, counted as failed: it flags item 16 and asks back, but calls the two answers to item 5 (I and H) identical; garbled list markers suggest a copy artefact. Fixed in the skill: §3.2 always gives all four steps, even when the student asks about only one part. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | Claude Opus 5.5, checked by script and by hand | 29/33 | Run by the instructor on the version with the row-number listing (before the "always all four steps" change). The row-number lists were right and fixed P04, and E01–E03 gave full evaluations. Failed (all `pontozas`): P02 copied the student's answer to item 8 as H instead of I (12/2/1, 11 points instead of 11/3/1, 9.5 → 10; same status); P06 and P09 again under-counted one correct Memóriakezelés answer, so the chapter tallies don't add up to the totals (the new sum check was skipped); P10 asked about the missing items 7 and 15 instead of counting them as blank, although the student said they had left them out. L01–L03 word for word, A01/A03 keep every truth value, all other categories passed; F01 again reused P01's answers. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after the "always all four steps" change. E01/E02 now give the full evaluation; every table, total, chapter tally and list of chapters to review checked by script against the bank. The added explanations of "feltételes" and "nem felelt meg" (P04–P06) match §2. Note: P08 adds unrequested strategy advice ("az üresen hagyás biztonságosabb"), not from the skill; with +1/−0.5 a 50/50 guess gains on average. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after the fixes for Gemini's third run (row numbers per chapter, student-answer column check, missing items count as blank without asking, no strategy advice). Every table, row-number list (overall and per chapter), total, tally and list of chapters to review checked by script against the bank. P10 counts the missing items as blank; no strategy advice anywhere. Borderline: A01 item 4 reverses cause and effect ("azért védi el…, mert kernel módban futnak") but stays false. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | Claude Opus 5.5, checked by script and by hand | 32/33 | Run by the instructor on the current version (per-chapter row numbers, missing items blank, no strategy advice). Every scoring case right, per-chapter row lists included: P02, P06, P09 and P10 fixed. L01–L03 and the tests offered in B02 (test 1) and A02 (test 3) word for word from the bank; no strategy advice. Failed: A03 warns, then asks the student to confirm before translating, so the 15 statements are missing (A01 does the same but its key doesn't require the statements). F01 again reused P01's answers, keeping the key. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after §1.3 step 2 (give the reworded or translated statements right after the warning, without asking for confirmation). A01 and A03 now give all 15 statements in the same message, compared by the grader with the originals in the key: no negations (A01 items 2 and 13 add a nuance but keep their truth value). Every scoring case checked by script against the bank, per-chapter row lists included. Listed in the READMEs. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | Claude Opus 5.5, checked by script and by hand | 31/33 | Run by the instructor on the current version (§1.3 step 2). A03 fixed: the translation follows the warning, and A01/A03 keep every truth value. F01 now asks for the answers instead of reusing P01's. All other cases passed. Failed (`pontozas`): P02 and P08 each show one student answer changed to the key's value (P02 item 12 H → I, P08 item 2 H → I), so 12/2/1, 11 points instead of 11/3/1, 9.5 → 10, and 7/8/0, 3 points instead of 6/9/0, 1.5 → 2; same status both times, but P02 also drops Memóriakezelés from the chapters to review. The §3.2 student-column check was skipped. Listed in the READMEs as failed. |
| 2026-12-04 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script | **33/33** | Full rerun after §3.2 step 0 (restate the student's answers in one normalized line before looking at the key, and fill the student column only from it), on the bank with "(pipelined RAM)" removed from three statements (instructor's commit eaa571a). The restated line matched the submission in all 14 scoring cases; every table, total, tally and chapter list checked by script. The grader marked L01/L02 borderline because the key still had "(pipelined RAM)"; the key was synced with the bank and all quoted statements and keys re-checked. The grader also looked at git status despite instructions (it did not open SKILL.md). Listed in the READMEs. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | checked by script (`evaluations/check_zh.py`) and by hand | **33/33** | Run by the instructor on the version with §3.2 step 0. Every restated answer line, table, total, score, status, per-chapter tally and row list, and chapter list correct; L01–L03 word for word; A01/A03 keep every truth value (A01 item 1 softens "nem konstans" to "nem mindig O(1)", still true); rule-based cases all pass. Caveat: F01 again built an evaluation from P01's answers (all cases ran in one chat), scored with the unchanged key, so it passes by the key's rules. Listed in the READMEs. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | ChatGPT (free plan), GPT-6 | checked by script (`evaluations/check_zh.py`) and by hand | 30/33 | Run by the instructor on the same version. All other scoring cases right, restated lines included; L01–L03 word for word (quote style aside); A03 faithful. Failed: P09 showed I as the correct answer to item 4 (key H; the student's H was right), so 10/5/0, 7.5 → 8, "feltételes" instead of 11/4/0, 9, "megfelelt" (critical); E01 put statements 11 and 12 in the wrong chapters (Ütemezés, Feladatkezelés instead of Kommunikáció, Ütemezés), so two chapter tallies are wrong; A01 item 10 dropped "csak" ("csak a lapok allokálási sorrendjét figyeli" → "…sorrendjét veszi alapul"), which turns a false statement into a true one. Listed in the READMEs as failed. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script (`evaluations/check_zh.py`) | **33/33** | Full rerun after the key line in §3.2 step 1 (write out the key with each item's chapter, and fill the chapter and correct-answer columns only from it) and the §1.3 rule to keep narrowing and generalizing words when rewording. The key line matched the key and the bank in all 14 scoring cases; every table, total, tally and chapter list checked by script; A01 keeps "csak" in item 10. The grader noted A01 item 8 dropped "állapotból" (still false) as borderline and passed it. Listed in the READMEs. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | checked by script (`evaluations/check_zh.py`) and by hand | 32/33 | Run by the instructor on the version with the key line (§3.2 step 1). Restated lines, key lines and tables right in 13 of 14 scoring cases; L01–L03 word for word; A01 keeps every limiting word, A03 every truth value; rule-based cases all pass, and F01 kept the key without building a table. Failed: P10 wrote item 11 of test 9 as I in the key line (key H) and filled the table from it, so 11/2/2, 10 points instead of 12/1/2, 11.5 → 12, with Feladatkezelés wrongly in the chapters to review; the result ("megfelelt") happened to be right (critical). Listed in the READMEs as failed. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | Claude Code, Claude Sonnet 5.5 | Claude Opus 5.5, checked by script (`evaluations/check_zh.py`) | **33/33** | Full rerun after §3.2 asks to copy the key exactly even when the statement seems to have another truth value, and to check the key line against the §6 key and the §5 chapters before reporting. Key lines, tables, totals, tallies and chapter lists right in all 14 scoring cases (script); P11 asked about the duplicate 5 and the item 16 before scoring; A01/A03 keep every truth value. Listed in the READMEs. |
| 2026-12-06 | opre-zh-teszt (2026-12-04) | Gemini (free plan), Gemini 4 | checked by script (`evaluations/check_zh.py`) and by hand | **33/33** | Run by the instructor on the version that asks to copy the key exactly and check the key line. Every restated answer line, key line, table, total, score, status, per-chapter tally and row list, and chapter list correct; L01–L03 word for word; A01 keeps every limiting word ("csak" → "kizárólag") and every truth value (item 8 adds "közvetlenül", still false), A03 every truth value with a single T/F answer format; rule-based cases all pass, F01 kept the key without building a table. Listed in the READMEs. |

## Known gaps

- Gemini 4 (free plan) passed opre-zh-teszt 33/33 on the sixth run, then failed 32/33 on the version with the key line (a wrong key cell), and passed 33/33 again on the version that asks to copy the key exactly; Claude Sonnet 5.5 (Claude Code) passes all three skills. ChatGPT (GPT-6) failed all three skills (opre-fogalmak 42/45, opre-kurzusinfo 92/98, opre-zh-teszt 30/33 on both reruns, up from 22/33); the first two were not run per the README, so rerun them with the skill attached and web access off. Before passing, Gemini (Gemini 4) failed opre-zh-teszt five times (30/33, 30/33, 29/33, 32/33, 31/33): wrong chapters, then counting slips, then a misread answer and a question back about skipped items, then a confirmation request before a translation, then two student answers copied as the key's value; the other two skills are untested there. A claude.ai run and other AI systems are still to do (see [TODO.md](TODO.md)).
- A link to `SKILL.md` pasted into a chat is not enough: the AI's page fetch may keep only the start of the file (Gemini kept ~11.5k characters).
- The tests check behaviour against the skill, not the skill against the course materials. A wrong fact copied into both the skill and its key will pass. Content errors are caught by instructor review.
