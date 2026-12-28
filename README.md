# agent-skills

Skills for coding agents. One plugin per skill, so you install only what you need.

## Install (Claude Code)

```
claude plugin marketplace add amshivraj/agent-skills
claude plugin install pr-review@amshivraj-skills
```

Other agents that read `SKILL.md`: copy `plugins/<name>/skills/<name>/` into the agent's skills directory.

## Skills

| Skill | What it does | Run |
|---|---|---|
| [pr-review](plugins/pr-review/skills/pr-review/SKILL.md) | Reviews a PR against its work items, the changed code and the linked code. GitHub and Azure DevOps. Read-only. | `/pr-review:pr-review <PR> [depth=basic\|full] [run=single\|parallel]` |

`pr-review` needs the `gh` CLI (GitHub) or `az` with the `azure-devops` extension (Azure DevOps). Without them it asks you to paste the diff and work items.

## Add a skill

1. Create `plugins/<name>/.claude-plugin/plugin.json` with `name`, `description`, `author`, `license`.
2. Create `plugins/<name>/skills/<name>/SKILL.md` with `name` and `description` frontmatter. Put long checklists in `references/` next to it, so they load only when needed.
3. Add one entry to `.claude-plugin/marketplace.json`. The entry `name` must equal the `plugin.json` `name`.
4. Run `claude plugin validate .` and `claude plugin validate plugins/<name>`.
5. Add a row to the table above.

## License

MIT
