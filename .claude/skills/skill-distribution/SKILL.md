---
name: skill-distribution
description: How students can install the bme-opre-skills skills - marketplace link, Gemini, Codex, Copilot, web upload, phones. Use when working on the repo layout, on marketplace.json, .codex-plugin or gemini-extension.json, on the README's installation guide, or on the uploadable zips.
metadata:
  internal: "true"
---

# Distributing the skills

Maintainer notes, researched on 2026-12-04. AI tools change fast: check the source before relying on a detail.

## Decision (approved 2026-12-04)

- Every skill lives in one place: `skills/<name>/SKILL.md`. Every install route uses these same files.
- Tests live inside the skill: `skills/<name>/tesztek/<name>-kerdesek.json` and `<name>-megoldokulcs.json`. They ship with every install route so students can run the self-check in their own AI. Name test files after the skill, so files from different skills do not collide when attached to one chat.
- Plugin grouping is set in `marketplace.json` (each plugin lists its skills); the `skills/` folder stays flat.
- The README presents the marketplace link as the main way to install.
- Three small settings files:
  - `.claude-plugin/marketplace.json`: Claude desktop and Copilot CLI.
  - `gemini-extension.json`: Gemini CLI extension.
  - `.codex-plugin/plugin.json`: Codex, only if students use it.
- One zip per skill for web upload, built by hand at each release, since no code is published in the repo.
- Every skill must also work when a student just attaches or pastes it into a chat (phones, free plans) instead of the AI loading it on its own.
- Open: one plugin with all skills, or several (e.g. a separate one for ZH prep). Decide after reviewing the earlier skillset.

## Install routes

| Route | Who | Details |
|---|---|---|
| Marketplace link | Claude desktop (Cowork and Code tab), Copilot CLI | Claude: paid plans only (Pro and up). The link can be `https://github.com/mtbme/bme-opre-skills` or `mtbme/bme-opre-skills`. Copilot: `copilot plugin marketplace add mtbme/bme-opre-skills`. |
| Codex plugin | Codex | Own format: `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json`. Third-party guides say it also reads Claude's file, but OpenAI advises against relying on that. |
| Direct install from the repo | Gemini CLI, Cursor, other coding agents | `gemini skills install <repo-URL> --path skills/<name>`, `npx skills add mtbme/bme-opre-skills`, `gh skill install` (GitHub CLI 2.90+), or copying the folders by hand. Check exact flags with `--help`. |
| Gemini CLI extension | Gemini CLI | `gemini extensions install <repo-URL>`. Needs `gemini-extension.json` at the repo root. Install makes a copy; updating is a separate command. |
| Web upload | claude.ai, gemini.google.com, ChatGPT | claude.ai: upload a zip in settings (exact menu path unverified). Gemini: Settings > Skills > Upload, a SKILL.md or a folder, web only; skills replace Gems from autumn 2026. ChatGPT: Business, Enterprise, Healthcare and Edu plans only. |
| Attach or paste | everyone, including phones and free plans | The student attaches the SKILL.md and asks the AI to follow it. |

## Phones

- No phone app can add a marketplace or install a skill (as of 2026-12-04).
- Gemini: Google says upload and sharing are not yet available in the phone app.
- Claude, ChatGPT: found no evidence of skills or plugins in the phone apps.
- Unverified: whether a skill added on the web works in the same account's phone app. See TODO.md.

## Gotchas

- `npx skills` also scans `.claude/skills/`, so it would offer maintainer skills to students. That is why this file has `metadata.internal: "true"`, which hides it by default. Put it in every new maintainer skill. Other installers (e.g. `gh skill`) were not checked.
- `npx skills` also finds skills listed in `.claude-plugin/marketplace.json`.
- Claude desktop with non-GitHub git hosts: the link needs the `https://` prefix and the `.git` suffix.

## Sources

- [Cowork: plugins](https://claude.com/docs/cowork/guide/plugins)
- [Claude Code: discover and install plugins](https://code.claude.com/docs/en/discover-plugins)
- [Claude Code: plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Use plugins in Cowork (plans)](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork)
- [Copilot CLI: plugin marketplaces](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-marketplace)
- [Copilot: plugin and marketplace reference](https://docs.github.com/en/copilot/reference/plugin-and-marketplace-reference)
- [Codex: build plugins](https://developers.openai.com/codex/plugins/build/)
- [OpenAI: submit your Claude Code plugin](https://developers.openai.com/plugins/guides/submit-claude-plugin)
- [Codex plugin marketplaces (SDK docs)](https://codex-sdk.hexdocs.pm/14-plugin-marketplaces.html)
- [Gemini CLI: Agent Skills](https://geminicli.com/docs/cli/skills/)
- [Gemini CLI: extensions](https://geminicli.com/docs/extensions/)
- [Gemini app: create and manage skills](https://support.google.com/gemini?p=pn_skills)
- [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- [GitHub CLI: manage agent skills](https://github.blog/changelog/2026-04-17-manage-agent-skills-with-github-cli/)
- [skills CLI: creating skills, discovery rules](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md)
