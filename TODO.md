# TODO

## Setup

- [x] Initialize repository (README, CHANGELOG, TODO)
- [x] License: CC BY-SA 4.0 (no code is published)
- [x] Language: skills and README in Hungarian, CHANGELOG and TODO in English (English translation of the skills maybe later)
- [x] Target: the student's own AI assistant (e.g. claude.ai), so skills are plain Markdown with no scripts
- [x] Distribution: marketplace link, standard folder layout and zips (see `.claude/skills/skill-distribution`)
- [x] Import the earlier skillset and its tests (`skills/opre-kurzusinfo`)
- [ ] Review the earlier skillset: keep, rework or drop each skill
- [x] Tests: published, inside each skill folder (`skills/<name>/tesztek/`), so the self-check ships with every install route
- [ ] Set up the test workflow
- [ ] Choose which AI systems and models we test; run the self-check on them and fill the "Általunk tesztelt modellek" table in both READMEs (redo for every new skill version)

## Distribution

- [ ] Decide: one plugin with all skills, or several
- [ ] `.claude-plugin/marketplace.json` (Claude desktop, Copilot CLI)
- [ ] `gemini-extension.json` (Gemini CLI)
- [ ] `.codex-plugin/plugin.json`, if students use Codex
- [ ] One zip per skill for web upload, at each release
- [ ] README: installation guide for each route (update `README.en.md` along with `README.md`)

## Skills

1. [ ] General questions about the course (tantárgy): `opre-kurzusinfo`, imported, to be reviewed
   - [ ] Align section 5 of its SKILL.md with the README self-check: the tested AI only answers; a different AI grades
2. [ ] Self-study, especially preparing for the final zárthelyi (ZH)
   - [x] `opre-fogalmak`: glossary of course definitions and where they differ from textbooks or industry
   - [ ] `opre-fogalmak`: confirm the sentence that course definitions count in the ZH and Moodle tests (SKILL.md intro)
   - [ ] `opre-fogalmak`: after the course materials are fixed (errata list kept outside the repo, 2026-12-04), recheck the skill, e.g. the PRAM expansion is left out on purpose
   - [ ] `opre-fogalmak`: extend to the chapters with no notes yet (7–10 are based on the slides only) and to "Beágyazott OS", once there is material
   - [x] `opre-zh-teszt`: practice tests for the first part of the ZH
   - [ ] `opre-zh-teszt`: write new ZH questions to replace the published items in the Moodle ZH pool (instructor, later)
   - [ ] `opre-zh-teszt`: the ZH part-1 rules are duplicated in `opre-kurzusinfo` and `opre-zh-teszt`: update both
   - [x] `opre-zh-teszt`: run the self-check and add the result to the tested-models table

## Later

- [ ] Check phone support: does a skill added on the web work in the Claude, Gemini and ChatGPT phone apps, and can phone apps install skills yet
- [ ] English translation of the skills
