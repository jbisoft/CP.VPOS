@AGENTS.md

# Claude Code notes

The binding rules are in `AGENTS.md` (imported above); this file holds only what is specific to Claude Code.

- **Settings** (`.claude/settings.json`): plan files under `.claude/plans/`; permissions for `dotnet build`, `dotnet test`
  and read-only git. The global guard and deny rules of `~/.claude/settings.json` apply here too.
- **Skills, agents:** the global `init-repo` (audit) and `backlog-all` skills and the `auditor`, `explorer`, `implementer`
  agents; none of its own.
- **Local settings:** personal permissions go in `.claude/settings.local.json` (gitignored).
