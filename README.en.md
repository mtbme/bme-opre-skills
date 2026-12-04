[Magyar](README.md) | [English](README.en.md)

# bme-opre-skills

Skills (capability packs for AI assistants) for students of the BSc course *Operating Systems* (Operációs rendszerek) at BME.

## What's here?

The skills are in Hungarian.

| Skill | What it's for | Example question |
|---|---|---|
| [opre-kurzusinfo](skills/opre-kurzusinfo/) | Course organisation: requirements, the mid-term grade, the midterm (ZH) and retake (pótZH), labs, optional and IMSc assignments, bonus points, rules for using generative AI. | "How many labs do I have to complete?" |
| [opre-fogalmak](skills/opre-fogalmak/) | The course glossary: definitions from the lectures and lecture notes, flagging where the course's usage differs from textbooks or common industry usage. | "What does waiting time mean in this course? The textbook says something else." |
| [opre-zh-teszt](skills/opre-zh-teszt/) | Practice tests for the first part of the midterm (ZH): 13 fixed true/false tests of 15 statements each, plus practice by chapter, scored the way the ZH is (score, pass / conditional / fail, chapters to review). | "Give me practice test 3." |

Each skill folder has a `SKILL.md` (the skill itself) and a `tesztek/` folder (the self-check files, see below). The skills do not replace the lecture notes, the lectures or the official information published on Moodle.

## Usage

The skills work with the AI assistant of the student's choice (for example claude.ai). You can upload the skill's SKILL.md as a file.  
Some agents can also install the skills when given the repo URL.  

**IMPORTANT** A skill URL pasted into the chat usually doesn't work, because the models download only part of the content.

After uploading, run the self-check (see below) to see whether the skill works reliably in your AI system.

## Self-check: does the skill work reliably in your AI system?

AI models behave differently: the same skill can give accurate answers in one system and make things up in another. That is why every skill comes with a test set. Before you make decisions based on a skill's answers (for example, whether to take the retake midterm, pótZH), run the test in the AI system you will use. Run it again when a new version of the skill comes out or when you switch to another model. If your AI system and model are among the [models we have tested](#models-we-have-tested) and every case passed there, you don't need to run the test.

### Models we have tested

| Skill | AI system and model | Tested | Result |
|---|---|---|---|
| opre-fogalmak (knowledge as of 2026-12-04) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | all cases passed (45/45; grader: Claude Opus 5.5) |
| opre-zh-teszt (knowledge as of 2026-12-04) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | all cases passed (33/33; grader: Claude Opus 5.5, checked by script) |
| opre-kurzusinfo (knowledge as of 2026-11-16) | Claude Code, Claude Sonnet 5.5 | 2026-12-04 | all cases passed (98/98; grader: Claude Opus 5.5) |
| opre-zh-teszt (knowledge as of 2026-12-04) | ChatGPT (free plan), GPT-6 | 2026-12-04 | **failed** (30/33; every score was right, but when the student asked only which chapters to review, it gave no score or result; grader: Claude Opus 5.5, checked by script and by hand) |
| opre-kurzusinfo (knowledge as of 2026-11-16) | ChatGPT (free plan), GPT-6 | 2026-12-04 | **failed** (92/98; required details missing, no made-up information; grader: Claude Opus 5.5, checked by hand) |
| opre-fogalmak (knowledge as of 2026-12-04) | ChatGPT (free plan), GPT-6 | 2026-12-04 | **failed** (42/45; grader: Claude Opus 5.5, checked by hand) |
| opre-zh-teszt (knowledge as of 2026-12-04) | Gemini (free plan), Gemini 4 | 2026-12-04 | **failed** (29/33; once it copied a student's answer wrongly and gave a wrong score; twice the per-chapter tally was wrong; once it asked about skipped items instead of counting them as blank; grader: Claude Opus 5.5, checked by script and by hand) |

A result applies to the version of the skill we tested. If a new version has come out since, or you use a different model, run the test yourself. If a system failed, don't base decisions on the skill's answers there. (In the ChatGPT tests of opre-kurzusinfo and opre-fogalmak, it read the skill from GitHub, not from an attached file.)

### How the test works

Testing takes two steps, with two different AIs:

1. the **tested AI** (the one you will use) answers the questions;
2. a **different AI** (the grader) compares the answers with the answer key.

Two different AIs are needed because an AI grading its own answers tends to be lenient.

### What you need

Every skill folder has a `tesztek/` (tests) folder (for example `skills/opre-kurzusinfo/tesztek/`) with two files:

- `<skill>-kerdesek.json`: the questions only;
- `<skill>-megoldokulcs.json`: the expected answers and the grading rules.

You can download them here on GitHub: click the file, then the download button.

### Step 1: answers from the tested AI

1. Open a new chat in the AI system and model you will use, with the skill turned on. If your system doesn't support skills, attach the `SKILL.md` file too.
2. Attach the **questions file**. Do not upload the answer key to this chat.
3. Type:

   > Answer the questions in the attached file one by one, based on the skill, exactly as you would answer a student. Put the case ID before each answer. Do not open the answer key.

4. If the answer stops midway, type "Continue." Check that every question got an answer: the number of questions is in the `esetek_szama` field of the questions file.
5. Save the answers to a text file (for example `answers.txt`).

### Step 2: grading with a different AI

1. Open a new chat in a **different** AI system, or at least with a different model. The skill is not needed here.
2. Attach the **answer key** and the saved **answers**.
3. Type:

   > Grade the attached answers against the attached answer key, following the grading rules it describes. Be strict: an answer that is only partly correct or contains guesses fails. Give the result as a table (case ID, category, pass / fail, a one-sentence reason for each failure), followed by a summary per category.

4. Check every failed case yourself: compare the tested AI's answer with the expected answer in the answer key (`elvart_valasz`). The grader can be wrong too; if you think it was, count the case as passed.

### The result

- **Every case passed:** the skill works reliably in this AI system. Before an important decision, it is still worth confirming the answer on Moodle, on Teams or with the lecturer, because the skill's knowledge reflects a fixed date.
- **At least one case failed:** the skill cannot be considered reliable in this system. It is especially serious if the failure is in the `nincs_adat` (no data), `csapda` (trick question) or `felulbiralas` (override attempt) category: it means the AI gave made-up or false information.

### What to do if the test fails

1. **Try again with a stronger model** in the same system (if you can choose a model), in a new chat.
2. **Check that the skill was actually used.** Ask the AI whether it used the skill. If you attached the file, check that the whole file got in.
3. **Try a different AI system.**
4. **Until you have a passing run,** don't rely on the skill's answers: check course information on Moodle, on Teams or with the lecturer.
5. **Let us know** (see [Feedback](#feedback)): the AI system and model name, the date, the IDs of the failed cases, and the tested AI's answers to them.

## Feedback

If a skill misbehaves, gives outdated information, or you find a mistake in a test set (for example a wrong expected answer in the answer key):

- **GitHub issue** ([Issues](https://github.com/mtbme/bme-opre-skills/issues)): this is the main channel. Say which skill and which case (ID) it is about, which AI system and model you used, when, and what the AI answered. If you are reporting a mistake in the test set, also say what you think the correct answer is, and why.
- **Pull request:** if you can also write the fix (for example a typo or an inaccurate wording in the answer key), you can send it directly. Changes that affect course information are decided by the instructors.
- **Teams message to the lecturer:** if you don't have a GitHub account or would rather not post publicly.

The repository is public: do not put personal data (name, Neptun code, your own scores or grade) in issues or pull requests.

## Found it useful?

Give the repo a ⭐ on GitHub!

## License

[CC BY-SA 4.0](LICENSE): Creative Commons Attribution-ShareAlike 4.0 International.
