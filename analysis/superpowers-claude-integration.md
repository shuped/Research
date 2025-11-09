# Superpowers Integration with Claude Code

## Architecture Overview

Superpowers uses Claude Code's first-party skills system to provide proven techniques and workflows.

## Integration Mechanism

### 1. Plugin Installation
- Installed via Claude Code plugin marketplace
- Command: `/plugin install superpowers@superpowers-marketplace`
- Plugin stored in Claude's plugin directory

### 2. SessionStart Hook
- **Location**: `hooks/session-start.sh`
- **Trigger**: Runs automatically on session start, resume, clear, or compact
- **Function**: Injects the `using-superpowers` skill content into the session context

**Hook Flow**:
```bash
Session Starts
↓
hooks/session-start.sh executes
↓
Reads skills/using-superpowers/SKILL.md
↓
Injects content as "additionalContext" via JSON output
↓
Claude receives instructions about skills system
```

### 3. Skills System

**Skill File Format**:
```markdown
---
name: skill-name
description: When to use this skill - activation trigger description
---

# Skill Content
Instructions, checklists, workflows...
```

**Skill Discovery**:
- Skills stored in `skills/` directory
- Each skill in its own subdirectory with `SKILL.md` file
- Claude uses the `Skill` tool to load skills dynamically
- The `using-superpowers` skill teaches Claude to check for and use relevant skills

**Automatic Activation**:
- The `using-superpowers` skill establishes mandatory workflows
- Claude must check for relevant skills before any task
- When a relevant skill exists, using it is mandatory
- Skills activate based on their description matching the task

### 4. Slash Commands
- **Location**: `commands/` directory
- **Format**: Markdown files that activate corresponding skills
- **Examples**:
  - `/superpowers:brainstorm` → Activates `brainstorming` skill
  - `/superpowers:write-plan` → Activates `writing-plans` skill
  - `/superpowers:execute-plan` → Activates `executing-plans` skill

**Command Structure**:
```markdown
Description: Brief description for help text

Skill("skill-name")
```

### 5. Skill Categories

**Testing Skills** (`skills/testing/`):
- test-driven-development
- condition-based-waiting
- testing-anti-patterns

**Debugging Skills** (`skills/debugging/`):
- systematic-debugging
- root-cause-tracing
- verification-before-completion
- defense-in-depth

**Collaboration Skills** (`skills/collaboration/`):
- brainstorming
- writing-plans
- executing-plans
- dispatching-parallel-agents (⚠️ Requires Task tool)
- requesting-code-review
- receiving-code-review
- using-git-worktrees
- finishing-a-development-branch
- subagent-driven-development (⚠️ Requires Task tool)

**Meta Skills** (`skills/meta/`):
- writing-skills
- sharing-skills
- testing-skills-with-subagents (⚠️ Requires Task tool)
- using-superpowers

## Key Mechanisms

### 1. Context Injection
The SessionStart hook injects the `using-superpowers` skill directly into context, establishing:
- Mandatory workflow: Check for skills before any task
- Skill discovery process
- TodoWrite integration for checklists
- Announcement protocol

### 2. Skill Tool
Claude Code provides a first-party `Skill` tool that:
- Loads skill markdown files
- Makes skill content available to Claude
- Enables dynamic skill activation

### 3. Mandatory Workflows
The `using-superpowers` skill establishes strict rules:
- Must check for relevant skills before ANY task
- Must announce skill usage
- Must create TodoWrite items for checklists
- Must follow skill instructions exactly

### 4. Philosophy Enforcement
Skills embed engineering best practices:
- Test-Driven Development (write tests first)
- Systematic over ad-hoc approaches
- Evidence over claims (verify before completion)
- Complexity reduction

## Integration Dependencies

### Critical Claude Code Features:
1. **SessionStart Hooks** - Auto-load using-superpowers skill
2. **Skill Tool** - Dynamic skill loading
3. **Task Tool** - Sub-agent dispatch (some skills)
4. **TodoWrite Tool** - Checklist tracking
5. **Specialized Tools** - Read, Edit, Grep, Glob, etc.

### Skills Requiring Specific Tools:

**Task Tool (Sub-agent Dispatch)**:
- dispatching-parallel-agents
- subagent-driven-development
- testing-skills-with-subagents

**TodoWrite Tool**:
- All skills with checklists
- executing-plans (critical)

**Specialized File Tools**:
- Most skills use Read, Edit tools
- Could be replaced with bash equivalents

**Git Tools**:
- using-git-worktrees
- finishing-a-development-branch
- Can use bash git commands instead

## Workflow Example

1. User starts Claude Code session
2. SessionStart hook injects `using-superpowers` skill
3. User says: "Implement user authentication"
4. Claude checks for relevant skills
5. Finds `test-driven-development` skill is relevant
6. Uses Skill tool to load TDD skill
7. Announces: "I'm using test-driven-development skill"
8. Follows TDD workflow (RED-GREEN-REFACTOR)
9. Creates TodoWrite items for TDD checklist
10. Completes implementation following skill guidelines
