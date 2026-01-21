# Claude Code Best Practices Skill

A Claude Code skill that provides best practices reference for developing Claude Code workflows (skills, commands, hooks, agents, rules).

## Use Cases

- Creating or modifying skills, commands, hooks, agents, or rules
- Questions about Claude Code configuration patterns
- Need examples of `SKILL.md`, `CLAUDE.md`, `hooks.json`, or agent definitions
- Optimizing context window usage or MCP configurations
- Setting up TDD, code review, or security workflows with Claude Code

## Installation

### As a Skill (Recommended)

```bash
# Create skills directory if not exists
mkdir -p ~/.claude/skills

# Clone this repo
git clone --recurse-submodules https://github.com/metterian/claude-code-best-practices.git ~/.claude/skills/cc-best-practices
```

### Manual Clone

```bash
git clone --recurse-submodules https://github.com/metterian/claude-code-best-practices.git
```

## Directory Structure

```
cc-best-practices/
├── SKILL.md                 # Skill definition (frontmatter + instructions)
└── references/
    └── everything-claude-code/  # Submodule with full examples
        ├── agents/          # Subagent definitions
        ├── skills/          # Workflow definitions
        ├── commands/        # Slash command examples
        ├── rules/           # Always-follow guidelines
        ├── hooks/           # Event-based automations
        ├── mcp-configs/     # MCP server configurations
        └── examples/        # CLAUDE.md examples
```

## Quick Reference

### Agent Definition Pattern

```markdown
---
name: agent-name
description: What this agent does
tools: Read, Grep, Glob, Bash
model: opus
---

You are a specialized agent for...
```

### Skill Definition Pattern

```markdown
---
name: skill-name
description: What/when to use this skill
---

# Skill Name

## Workflow
1. Step one
2. Step two
```

### Hook Pattern

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"pattern\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\n..."
  }]
}
```

## Key Principles

- **Context window**: Limit active MCPs (<10 per project, <80 tools)
- **Progressive disclosure**: Keep SKILL.md lean, split details to references
- **Modular rules**: One concern per rule file
- **Delegated tasks**: Use subagents for scoped work (review, planning, testing)

## Credits

Reference materials from [everything-claude-code](https://github.com/affaan-m/everything-claude-code) by [@affaanmustafa](https://x.com/affaanmustafa).

## License

MIT
