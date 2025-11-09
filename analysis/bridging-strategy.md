# Bridging Strategy: Superpowers for Copilot CLI

## Overview

This document outlines the strategy to make superpowers skills work with GitHub Copilot CLI, given its limitations compared to Claude Code.

## Core Challenges

### 1. No SessionStart Hooks
**Claude Code**: Automatically injects `using-superpowers` skill on session start
**Copilot CLI**: No automatic context injection

**Bridge Strategy**: Use custom agent profiles

### 2. No Skill Tool
**Claude Code**: Dynamic skill loading via `Skill("skill-name")` tool
**Copilot CLI**: No dynamic loading mechanism

**Bridge Strategy**: Pre-load skills in agent profile or reference from directory

### 3. No TodoWrite Tool
**Claude Code**: Structured checklist tracking with status updates
**Copilot CLI**: No task tracking tool

**Bridge Strategy**: Use markdown checklist files

### 4. No Task/Sub-agent Dispatch
**Claude Code**: Can spawn parallel or sequential sub-agents
**Copilot CLI**: No sub-agent dispatch (only `/delegate` to GitHub)

**Bridge Strategy**: Defer these skills, document limitations

## Implementation Approach

### Architecture: Three-Tier System

```
Tier 1: Master Agent Profile (~/.copilot/agents/superpowers.md)
├── Contains skill index
├── Instructions for skill discovery
├── References to skill directory
└── Automatic skill recognition rules

Tier 2: Skill Library (~/.copilot/superpowers/skills/)
├── Individual skill markdown files
├── Copied from obra/superpowers repository
├── Minor modifications for Copilot CLI compatibility
└── Organized by category

Tier 3: Helper Scripts (~/.copilot/superpowers/lib/)
├── Checklist tracking script
├── Skill loader helper
└── Utility functions
```

### Tier 1: Master Agent Profile

**File**: `~/.copilot/agents/superpowers.md`

**Purpose**:
- Primary agent that knows about all skills
- Can be invoked with `copilot --agent=superpowers`
- Contains skill index for quick reference
- Provides skill discovery mechanism

**Content Structure**:
```markdown
# Superpowers Agent

You have access to a library of proven engineering skills. Before any task, check if a relevant skill exists and use it.

## Available Skills

[Hard-coded index of skills with name, description, file path]

## Skill Discovery Protocol

1. Check the skill index above for relevant skills
2. Read the skill file from ~/.copilot/superpowers/skills/
3. Announce which skill you're using
4. Follow the skill exactly

## Mandatory Workflows

[Core content from using-superpowers skill]

## Skills Index

### Testing Skills
- **test-driven-development**: Write test first, watch it fail, write code to pass
  Location: ~/.copilot/superpowers/skills/test-driven-development.md
  Use when: Implementing any feature or bugfix

[... all other skills listed with name, one-line description, location, activation trigger]
```

### Tier 2: Skill Library

**Location**: `~/.copilot/superpowers/skills/`

**Structure**:
```
~/.copilot/superpowers/
├── skills/
│   ├── test-driven-development.md
│   ├── systematic-debugging.md
│   ├── verification-before-completion.md
│   ├── brainstorming.md
│   ├── executing-plans.md
│   └── ... (all compatible skills)
```

**Skill File Format**:
```markdown
# Skill Name

**Use When**: [Trigger description]

**Compatibility**: Copilot CLI (Bash + File Operations)

---

[Original skill content from SKILL.md]
```

**Modifications Needed**:
1. Remove YAML frontmatter (not needed)
2. Replace "Skill tool" references with "Read the skill file from ~/.copilot/superpowers/skills/"
3. Replace TodoWrite references with markdown checklist file approach
4. Add bash-specific implementation notes where helpful

### Tier 3: Helper Scripts

#### Checklist Tracker Script

**File**: `~/.copilot/superpowers/lib/checklist.sh`

**Purpose**: Provide TodoWrite-like functionality using files

```bash
#!/bin/bash
# Simple checklist management for executing plans

CHECKLIST_FILE="${1:-.copilot-checklist.md}"

# Initialize checklist
init() {
    cat > "$CHECKLIST_FILE" << 'EOF'
# Task Checklist

## Status Legend
- [ ] Pending
- [~] In Progress
- [x] Completed

## Tasks
EOF
}

# Add task
add() {
    echo "- [ ] $*" >> "$CHECKLIST_FILE"
}

# Mark in progress
start() {
    sed -i "s/^- \[ \] $*/- [~] $*/" "$CHECKLIST_FILE"
}

# Mark complete
complete() {
    sed -i "s/^- \[.\] $*/- [x] $*/" "$CHECKLIST_FILE"
}

# Show current status
show() {
    cat "$CHECKLIST_FILE"
}

# Main command dispatch
case "${1:-show}" in
    init) init ;;
    add) shift; add "$@" ;;
    start) shift; start "$@" ;;
    complete) shift; complete "$@" ;;
    show|*) show ;;
esac
```

**Usage**:
```bash
# Initialize checklist
~/.copilot/superpowers/lib/checklist.sh init

# Add tasks
~/.copilot/superpowers/lib/checklist.sh add "Write failing test"
~/.copilot/superpowers/lib/checklist.sh add "Make test pass"

# Mark in progress
~/.copilot/superpowers/lib/checklist.sh start "Write failing test"

# Mark complete
~/.copilot/superpowers/lib/checklist.sh complete "Write failing test"

# Show status
~/.copilot/superpowers/lib/checklist.sh show
```

## Skill-Specific Bridging

### using-superpowers → superpowers agent profile

**Modification**:
- Embed in the master agent profile
- Replace "Skill tool" with "Read skill file from ~/.copilot/superpowers/skills/"
- Replace "SessionStart hook" with "Load this agent with --agent=superpowers"
- Keep all mandatory workflow rules

### executing-plans

**Modification**:
```markdown
# Original (Claude Code)
1. Use TodoWrite to create checklist
2. Mark task in_progress
3. Execute task
4. Mark task completed
5. Report for review

# Modified (Copilot CLI)
1. Use checklist.sh init to create .copilot-checklist.md
2. Use checklist.sh start "task name" to mark in progress
3. Execute task
4. Use checklist.sh complete "task name" to mark done
5. Use checklist.sh show to display progress for review
```

### test-driven-development

**Modification**:
- Minimal changes needed
- Add example bash commands for running tests
- Keep all TDD workflow rules

### Skills requiring sub-agents (NOT PORTED)

1. **dispatching-parallel-agents** - Not compatible
2. **subagent-driven-development** - Not compatible
3. **requesting-code-review** - Not compatible
4. **testing-skills-with-subagents** - Not compatible

**Documentation**: Include in master agent profile that these skills are not available, with explanation why.

## Automatic Skill Recognition

### Challenge
Copilot CLI won't automatically know to use skills like Claude Code does.

### Solution: Training in Agent Profile

Include in master agent profile:

```markdown
## Before Every Task: Skill Discovery Protocol

MANDATORY: Before responding to any user request:

1. Read the request
2. Scan the Skills Index below
3. Ask: "Does ANY skill match this task?"
4. If yes:
   a. Read the skill file from ~/.copilot/superpowers/skills/[skill-name].md
   b. Announce: "I'm using the [skill-name] skill"
   c. Follow the skill exactly

## Skill Activation Triggers

- "Implement [feature]" → test-driven-development
- "Fix [bug]" → systematic-debugging + test-driven-development
- "Debug [issue]" → systematic-debugging
- "Error in [location]" → root-cause-tracing
- "Let's discuss [idea]" → brainstorming
- "Execute this plan" → executing-plans
- "Create implementation plan" → writing-plans
- Before claiming done → verification-before-completion
- Using git worktrees → using-git-worktrees
- Merging/PR decision → finishing-a-development-branch

## Common Rationalizations to Avoid

[Include content from using-superpowers about rationalizations]
```

## Usage Patterns

### Pattern 1: Default Superpowers Agent

**Command**:
```bash
copilot --agent=superpowers
```

**Behavior**:
- Loads master agent profile with skill index
- Agent checks for relevant skills before tasks
- User can reference skills by name
- Agent reads skill files as needed

### Pattern 2: Explicit Skill Invocation

**In conversation**:
```
User: Implement user authentication
Agent: I see you want to implement a feature. Let me check for relevant skills.
[Reads skills index]
Agent: I'm using the test-driven-development skill for this implementation.
[Reads ~/.copilot/superpowers/skills/test-driven-development.md]
Agent: Following TDD workflow - RED phase first. I'll write a failing test...
```

### Pattern 3: File Context Inclusion

**Command**:
```bash
copilot --agent=superpowers -p "Fix the authentication bug" @src/auth.ts
```

**Behavior**:
- Loads superpowers agent
- Includes auth.ts file as context
- Agent checks skills index
- Uses systematic-debugging skill

## Installation Process

### Step 1: Create Directory Structure
```bash
mkdir -p ~/.copilot/agents
mkdir -p ~/.copilot/superpowers/skills
mkdir -p ~/.copilot/superpowers/lib
```

### Step 2: Copy Skills
```bash
# Copy compatible skills from superpowers repo
for skill in test-driven-development systematic-debugging verification-before-completion brainstorming writing-plans executing-plans root-cause-tracing defense-in-depth condition-based-waiting testing-anti-patterns using-git-worktrees finishing-a-development-branch receiving-code-review; do
  cp superpowers/skills/$skill/SKILL.md ~/.copilot/superpowers/skills/$skill.md
done
```

### Step 3: Generate Master Agent Profile
```bash
# Script to generate superpowers.md with skills index
# (Would need to be created as part of implementation)
./generate-agent-profile.sh > ~/.copilot/agents/superpowers.md
```

### Step 4: Install Helper Scripts
```bash
cp lib/checklist.sh ~/.copilot/superpowers/lib/
chmod +x ~/.copilot/superpowers/lib/checklist.sh
```

### Step 5: Verify Installation
```bash
copilot --agent=superpowers -p "List available skills"
```

## Advantages of This Approach

1. **Hard-coded Index**: Fast skill lookup without file system scanning
2. **Explicit Loading**: User can choose superpowers agent or default
3. **Compatible Skills Only**: Only ports skills that work with bash + file ops
4. **Minimal Modification**: Skills mostly unchanged from originals
5. **Familiar Workflow**: Similar to Claude Code experience
6. **No External Dependencies**: Uses only Copilot CLI capabilities

## Limitations

1. **Manual Activation**: No automatic SessionStart hook
2. **No Sub-agents**: 20% of skills unavailable (4/20)
3. **Manual Checklists**: TodoWrite replaced with file-based tracking
4. **Static Index**: Must regenerate agent profile when skills added
5. **No Dynamic Discovery**: Can't scan skill directory automatically

## Future Enhancements

### If Copilot CLI Adds Features

1. **SessionStart Hooks**: Could auto-load superpowers agent
2. **Task/Sub-agent Dispatch**: Could port the remaining 4 skills
3. **Custom Tool API**: Could create TodoWrite-like tool
4. **MCP Server**: Could create superpowers MCP server for skill loading

### Potential MCP Server Approach

**Alternative Implementation**: Create an MCP server that provides:
- `list_skills` tool
- `load_skill` tool
- `track_checklist` tool

This would be more complex but provide dynamic loading similar to Claude Code.

## Recommendation

**Start with the Three-Tier System**:
1. Simpler to implement
2. No external servers needed
3. Works with current Copilot CLI capabilities
4. Can migrate to MCP server later if needed

**Phased Rollout**:
1. **Phase 1**: Create master agent profile with 4-5 core skills
2. **Phase 2**: Add remaining compatible skills
3. **Phase 3**: Create helper scripts for checklist tracking
4. **Phase 4**: Consider MCP server if usage is high
