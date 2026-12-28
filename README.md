# agent-skills

Skills for coding agents. One plugin per skill, so you install only what you need.

## Install

Any tool that supports the [Agent Skills](https://agentskills.io) `SKILL.md` format (Codex, GitHub Copilot, Cursor, Gemini CLI, Claude Code and others). Needs Node.js:

```
npx skills add amshivraj/agent-skills --skill pr-review
```

It asks which agents to install to. Add `-g` to install for all your projects, or `-a codex github-copilot` to pick agents.

With GitHub CLI 2.90.0 or later:

```
gh skill install amshivraj/agent-skills plugins/pr-review/skills/pr-review --agent github-copilot
```

Change `--agent` to `codex`, `cursor`, `gemini-cli` or `claude-code`.

Claude Code plugin:

```
claude plugin marketplace add amshivraj/agent-skills
claude plugin install pr-review@amshivraj-skills
```

Manual: copy `plugins/pr-review/skills/pr-review/` into `.agents/skills/` in your repository (Claude Code: `.claude/skills/`). A tool with no skill support: tell it to read `SKILL.md` in that folder and follow it.

## Skills

| Skill | What it does | Run |
|---|---|---|
| [pr-review](plugins/pr-review/skills/pr-review/SKILL.md) | Reviews a PR against its work items, the changed code and the linked code. GitHub and Azure DevOps. Read-only. | "Review PR 123 with pr-review", plus optional `depth=full` `run=parallel` |

`pr-review` needs the `gh` CLI (GitHub) or `az` with the `azure-devops` extension (Azure DevOps). Without them it asks you to paste the diff and work items.

## Add a skill

1. Create `plugins/<name>/.claude-plugin/plugin.json` with `name`, `description`, `author`, `license`.
2. Create `plugins/<name>/skills/<name>/SKILL.md` with `name` and `description` frontmatter. Put long checklists in `references/` next to it, so they load only when needed.
3. Add one entry to `.claude-plugin/marketplace.json`. The entry `name` must equal the `plugin.json` `name`.
4. Run `claude plugin validate .` and `claude plugin validate plugins/<name>`.
5. Add a row to the table above.

## License

MIT
