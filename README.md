# clanker

Personal agent skills, versioned in one place. The repo ships both a Claude Code plugin marketplace (`vincentbockaert`, plugin `clanker`) and a native Antigravity CLI plugin (`.antigravity-plugin/plugin.json`), so any machine or tool can load the same skills and agents.

## Use on a machine

### Claude Code

```bash
claude plugin marketplace add vincentbockaert/clanker
claude plugin install clanker@vincentbockaert
```

Pull new versions after pushing changes, then restart Claude Code:

```bash
claude plugin marketplace update vincentbockaert
claude plugin update clanker@vincentbockaert
```

or for local development, clone the repo locally and then:

```bash
alias clanker='claude --plugin-dir ~/repos/private/agent-skills'
# use 'clanker' like you would use 'claude'
```

Skills show up namespaced, e.g. `clanker:align`.

### Antigravity CLI (`agy`)

Install from a local clone (or GitHub URL):

```bash
agy plugin install /path/to/clanker
# or:
agy plugin install https://github.com/vincentbockaert/clanker
```

Verify what's installed:

```bash
agy plugin list
```

Re-run `agy plugin install` after pulling updates.

## Layout

```
.antigravity-plugin/plugin.json   Antigravity CLI plugin manifest
.claude-plugin/marketplace.json   Claude Code marketplace listing (plugin source: repo root)
.claude-plugin/plugin.json        Claude Code plugin manifest (no version: every commit is a new version)
skills/<name>/SKILL.md            one folder per skill, open SKILL.md format
agents/<name>.md                  subagents (frontmatter + system prompt)
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. Validate for both tools:
   - `agy plugin validate .`
   - `claude plugin validate .`
3. Commit and push, then update on each machine as above.

Other agents that read the SKILL.md format can point straight at `skills/`.

## Skills

| Skill | Purpose |
| --- | --- |
| `align` | Align together with the user on an execution, implementation, plan or fuzzy idea. |
| `no-comments` | Spawn Anti-Yapper Inquisitor, purge accepted comment noise, and offer code encodings for real constraints. |

## Agents

Subagents run in their own context and return a summary. They show up namespaced, e.g. `clanker:anti-yapper-inquisitor`.

| Agent | Purpose |
| --- | --- |
| `anti-yapper-inquisitor` | Read-only Ordo Hereticus code-comment auditor that hunts down narrating comments, commented-out dead code, stale docstrings, and unencoded constraints in code diffs or files. |
