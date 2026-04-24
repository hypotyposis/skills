# Skills

Personal collection of AI agent skills, compatible with Claude Code, Codex CLI, and other tools that support the SKILL.md format.

## Skills

| Skill | Description |
|-------|-------------|
| [bug-drafter](./bug-drafter/) | Turn vague bug reports into structured, agent-ready GitHub issues through persistent questioning |
| [feature-drafter](./feature-drafter/) | Turn vague feature requests into structured, agent-ready GitHub issues with clear acceptance criteria |
| [pr-reviewer](./pr-reviewer/) | Review GitHub PRs with Claude Opus and post structured review feedback directly on GitHub |

## Install

### Claude Code

```bash
# Clone and copy to your skills directory
git clone git@github.com:hypotyposis/skills.git /tmp/skills-install
cp -r /tmp/skills-install/bug-drafter ~/.claude/skills/
cp -r /tmp/skills-install/feature-drafter ~/.claude/skills/
cp -r /tmp/skills-install/pr-reviewer ~/.claude/skills/
rm -rf /tmp/skills-install
```

### Codex CLI

```bash
git clone git@github.com:hypotyposis/skills.git /tmp/skills-install
cp -r /tmp/skills-install/bug-drafter ~/.codex/skills/
cp -r /tmp/skills-install/feature-drafter ~/.codex/skills/
cp -r /tmp/skills-install/pr-reviewer ~/.codex/skills/
rm -rf /tmp/skills-install
```

### Project-level (any tool)

Copy the skill directories into your project's `.claude/skills/` or `.agents/skills/` directory.

## Usage

```
/bug-drafter      # When reporting a bug
/feature-drafter  # When proposing a feature or refactor
/pr-reviewer      # When reviewing a GitHub pull request
```
