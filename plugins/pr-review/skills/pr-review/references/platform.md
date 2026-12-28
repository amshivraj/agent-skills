# Fetching the PR and its work items

Pick the platform from the PR URL or `git remote get-url origin`: `github.com` is GitHub; `dev.azure.com` or `visualstudio.com` is Azure DevOps.

## GitHub

```
gh pr view <n> --json title,body,baseRefName,headRefName,files,commits,closingIssuesReferences
gh pr diff <n>
gh issue view <issue> --json title,body,comments
```

Work items are the issues in `closingIssuesReferences`, plus `#123` references in the PR body and commit messages. Acceptance criteria are in the issue body or its checklist.

## Azure DevOps

Needs the `azure-devops` extension: `az extension add --name azure-devops`.

```
az repos pr show --id <id> --org <org-url>
az repos pr work-item list --id <id> --org <org-url>
az boards work-item show --id <wi> --org <org-url> --expand relations
```

Acceptance criteria: field `Microsoft.VSTS.Common.AcceptanceCriteria`; description: `System.Description`. For a Task with no criteria, follow its `Parent` relation to the User Story or Bug and use that.

`az` has no diff command. Use git with the branch names from `pr show` (strip `refs/heads/`):

```
git fetch origin <target> <source>
git diff origin/<target>...origin/<source>
```

## No checkout or no CLI

Do not guess. Ask the user to paste:

1. the PR description,
2. the diff,
3. each work item with its acceptance criteria.

Then say in the Coverage line that linked code was not read, unless the user also supplies the files.

## Large diffs

Write the diff to a temporary file and read it by line range. A diff printed to the terminal can be cut short.
