---
name: cc-best-practices
description: |
  Best practices reference for Claude Code workflow development. Use when:
  (1) Creating or modifying skills, commands, hooks, agents, or rules
  (2) Questions about Claude Code configuration patterns
  (3) Need examples of SKILL.md, CLAUDE.md, hooks.json, or agent definitions
  (4) Optimizing context window usage or MCP configurations
  (5) Setting up TDD, code review, or security workflows with Claude Code
---

# Claude Code Best Practices Guide

Reference: `references/everything-claude-code/`

## Directory Structure

| Path | Content |
|------|---------|
| `agents/` | Subagent definitions (planner, architect, code-reviewer, security-reviewer, tdd-guide, etc.) |
| `skills/` | Workflow definitions (coding-standards, backend-patterns, frontend-patterns, tdd-workflow, security-review) |
| `commands/` | Slash command examples (/tdd, /plan, /code-review, /build-fix, /e2e, /refactor-clean) |
| `rules/` | Always-follow guidelines (security, coding-style, testing, git-workflow, performance, patterns) |
| `hooks/` | Event-based automations (hooks.json with PreToolUse, PostToolUse, Stop hooks) |
| `mcp-configs/` | MCP server configurations |
| `examples/` | CLAUDE.md and user-CLAUDE.md examples |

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

## Usage

1. **Find examples**: Read files from `references/everything-claude-code/` matching your need
2. **Adapt patterns**: Modify examples for your project context
3. **Follow conventions**: Use frontmatter format, imperative language, concise instructions

## Key Principles

- **Context window**: Limit active MCPs (<10 per project, <80 tools)
- **Progressive disclosure**: Keep SKILL.md lean, split details to references
- **Modular rules**: One concern per rule file
- **Delegated tasks**: Use subagents for scoped work (review, planning, testing)
