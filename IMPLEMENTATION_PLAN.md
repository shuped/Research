# Superpowers for Copilot CLI - Implementation Plan

## Executive Summary

This plan bridges the superpowers skills library (originally for Claude Code) to GitHub Copilot CLI. Of the 20 total skills, **12 are fully compatible** (60%), **4 require minor modifications** (20%), and **4 cannot be ported** due to sub-agent requirements (20%).

The recommended approach uses a three-tier system:
1. Master agent profile with skills index
2. Individual skill markdown files
3. Helper scripts for checklist tracking

This provides 80% of superpowers functionality using only Copilot CLI's native capabilities (bash + file operations).

## Key Findings

### Copilot CLI Capabilities
- ✅ Bash command execution
- ✅ File read/write operations
- ✅ Custom agent profiles (markdown-based)
- ✅ MCP server integration
- ❌ No sub-agent dispatch
- ❌ No SessionStart hooks
- ❌ No dynamic skill loading
- ❌ No TodoWrite equivalent

### Skill Compatibility

| Category | Compatible | Modified | Incompatible |
|----------|-----------|----------|--------------|
| Testing (4) | 3 | 0 | 1 |
| Debugging (4) | 4 | 0 | 0 |
| Collaboration (9) | 4 | 2 | 3 |
| Meta (3) | 0 | 3 | 0 |
| **Total (20)** | **12** | **4** | **4** |

### Skills Successfully Ported (16/20 = 80%)

**Fully Compatible (12)**:
1. test-driven-development
2. systematic-debugging
3. root-cause-tracing
4. verification-before-completion
5. defense-in-depth
6. condition-based-waiting
7. testing-anti-patterns
8. brainstorming
9. writing-plans
10. using-git-worktrees
11. finishing-a-development-branch
12. receiving-code-review

**Requires Modification (4)**:
13. executing-plans (checklist → file-based)
14. using-superpowers (Skill tool → file reads)
15. writing-skills (minor adaptations)
16. sharing-skills (repo structure changes)

**Cannot Port (4)**:
17. dispatching-parallel-agents (needs Task tool)
18. subagent-driven-development (needs Task tool)
19. requesting-code-review (needs Task tool)
20. testing-skills-with-subagents (needs Task tool)

## Implementation Architecture

### Three-Tier System

```
~/.copilot/
├── agents/
│   └── superpowers.md          # Tier 1: Master agent profile
└── superpowers/
    ├── skills/                  # Tier 2: Skill library
    │   ├── test-driven-development.md
    │   ├── systematic-debugging.md
    │   ├── verification-before-completion.md
    │   ├── brainstorming.md
    │   ├── writing-plans.md
    │   ├── executing-plans.md
    │   ├── root-cause-tracing.md
    │   ├── defense-in-depth.md
    │   ├── condition-based-waiting.md
    │   ├── testing-anti-patterns.md
    │   ├── using-git-worktrees.md
    │   ├── finishing-a-development-branch.md
    │   ├── receiving-code-review.md
    │   ├── writing-skills.md
    │   ├── sharing-skills.md
    │   └── using-superpowers.md
    └── lib/                     # Tier 3: Helper scripts
        └── checklist.sh         # TodoWrite replacement
```

### Tier 1: Master Agent Profile

**File**: `~/.copilot/agents/superpowers.md`

**Purpose**: Primary entry point that Copilot recognizes. Contains:
- Skills index (name, description, location, when to use)
- Skill discovery protocol
- Mandatory workflows from using-superpowers
- Instructions for automatic skill recognition

**Invocation**:
```bash
copilot --agent=superpowers
# or
copilot --agent=superpowers -p "Implement user login feature"
```

**Key Sections**:
1. **Header**: "You have superpowers" introduction
2. **Skills Index**: Hard-coded list of all 16 available skills
3. **Discovery Protocol**: Instructions for checking and using skills
4. **Activation Triggers**: Map from user requests to skills
5. **Mandatory Workflows**: Core rules from using-superpowers
6. **Limitations**: Document what's not available (sub-agent skills)

### Tier 2: Skill Library

**Location**: `~/.copilot/superpowers/skills/`

**Format**: One markdown file per skill, copied from superpowers repository with minimal modifications:

1. Remove YAML frontmatter (not needed in Copilot)
2. Add header with "Use When" description
3. Replace Skill tool references with file read instructions
4. Replace TodoWrite with checklist.sh references
5. Keep all core content unchanged

**Example Transformation**:

```markdown
# Original (superpowers/skills/test-driven-development/SKILL.md)
---
name: test-driven-development
description: Use when implementing any feature...
---

# Test-Driven Development
[content...]

# Modified (~/.copilot/superpowers/skills/test-driven-development.md)
# Test-Driven Development

**Use When**: Implementing any feature or bugfix, before writing implementation code

**Compatibility**: Copilot CLI (Bash + File Operations)

---

[original content unchanged...]
```

### Tier 3: Helper Scripts

**File**: `~/.copilot/superpowers/lib/checklist.sh`

**Purpose**: Replaces TodoWrite functionality for skills like executing-plans

**Commands**:
```bash
# Initialize new checklist
~/.copilot/superpowers/lib/checklist.sh init

# Add task
~/.copilot/superpowers/lib/checklist.sh add "Write failing test"

# Mark in progress
~/.copilot/superpowers/lib/checklist.sh start "Write failing test"

# Mark complete
~/.copilot/superpowers/lib/checklist.sh complete "Write failing test"

# Show status
~/.copilot/superpowers/lib/checklist.sh show
```

**Output Format** (.copilot-checklist.md):
```markdown
# Task Checklist

## Status Legend
- [ ] Pending
- [~] In Progress
- [x] Completed

## Tasks
- [x] Write failing test
- [~] Make test pass
- [ ] Refactor code
```

## Implementation Steps

### Phase 1: Core Setup (1-2 hours)

**Step 1.1**: Create directory structure
```bash
mkdir -p ~/.copilot/agents
mkdir -p ~/.copilot/superpowers/skills
mkdir -p ~/.copilot/superpowers/lib
```

**Step 1.2**: Create master agent profile

Generate `~/.copilot/agents/superpowers.md` containing:
- Skills index with all 16 compatible skills
- Discovery protocol instructions
- Activation trigger mappings
- Core using-superpowers content

**Step 1.3**: Create checklist helper script

Copy/create `~/.copilot/superpowers/lib/checklist.sh` with:
- init, add, start, complete, show functions
- Markdown-based task tracking
- Simple sed-based status updates

**Step 1.4**: Test basic setup
```bash
copilot --agent=superpowers -p "List available superpowers skills"
```

### Phase 2: Core Skills (2-3 hours)

Port the 4 highest-value skills first:

**Step 2.1**: test-driven-development
- Copy from `superpowers/skills/test-driven-development/SKILL.md`
- Remove YAML frontmatter
- Add header with "Use When"
- Save to `~/.copilot/superpowers/skills/test-driven-development.md`

**Step 2.2**: systematic-debugging
- Same process as TDD
- No modifications needed to core content

**Step 2.3**: verification-before-completion
- Copy and format
- Ensure bash commands are clear

**Step 2.4**: brainstorming
- Copy and format
- Pure conversational skill, no tool dependencies

**Step 2.5**: Test core skills
```bash
# Test TDD skill
copilot --agent=superpowers -p "Implement a fibonacci function"
# Should announce using test-driven-development skill

# Test debugging skill
copilot --agent=superpowers -p "Debug why tests are failing"
# Should announce using systematic-debugging skill
```

### Phase 3: Additional Skills (3-4 hours)

Port remaining 12 skills:

**Fully Compatible (8)**:
- root-cause-tracing
- defense-in-depth
- condition-based-waiting
- testing-anti-patterns
- using-git-worktrees
- finishing-a-development-branch
- receiving-code-review
- writing-plans

**Requires Modification (4)**:
- executing-plans (add checklist.sh references)
- using-superpowers (adapt for agent profile context)
- writing-skills (minor adaptations)
- sharing-skills (adapt repo structure)

### Phase 4: Verification & Documentation (1-2 hours)

**Step 4.1**: Test each skill manually
```bash
# Create test scenarios for each skill
# Verify skill activates correctly
# Verify instructions are followable
```

**Step 4.2**: Create usage documentation

**File**: `~/.copilot/superpowers/README.md`

Content:
- Installation verification
- How to invoke superpowers agent
- List of available skills
- Example usage patterns
- Limitations (sub-agent skills not available)
- Troubleshooting

**Step 4.3**: Create skill activation cheat sheet

**File**: `~/.copilot/superpowers/SKILLS_REFERENCE.md`

Quick reference table:
| Task | Skill to Use | Command Example |
|------|--------------|-----------------|
| Implement feature | test-driven-development | "Implement user login" |
| Fix bug | systematic-debugging | "Fix authentication error" |
| Before claiming done | verification-before-completion | "Verify all tests pass" |

## Usage Patterns

### Pattern 1: Default Agent

**Command**:
```bash
cd ~/my-project
copilot --agent=superpowers
```

**Conversation**:
```
You: Implement user authentication
Copilot: I'm using the test-driven-development skill for this implementation.
[Reads ~/.copilot/superpowers/skills/test-driven-development.md]
Copilot: Following TDD workflow. RED phase first - writing a failing test...
```

### Pattern 2: Explicit Skill Reference

**Command**:
```bash
copilot --agent=superpowers -p "Use systematic-debugging to fix the login error"
```

**Behavior**:
- Agent reads systematic-debugging skill
- Follows 4-phase debugging framework
- Uses bash commands for investigation

### Pattern 3: With File Context

**Command**:
```bash
copilot --agent=superpowers -p "Debug this authentication issue" @src/auth.ts @tests/auth.test.ts
```

**Behavior**:
- Loads superpowers agent
- Includes specified files as context
- Uses systematic-debugging skill
- Has full context of code and tests

### Pattern 4: Plan Execution

**Command**:
```bash
copilot --agent=superpowers -p "Execute the implementation plan in plan.md" @plan.md
```

**Behavior**:
- Uses executing-plans skill
- Initializes checklist: `~/.copilot/superpowers/lib/checklist.sh init`
- Executes tasks in batches
- Updates .copilot-checklist.md
- Reports progress for review

## Automatic Skill Recognition

### Challenge
Without SessionStart hook, Copilot won't automatically know to check for skills.

### Solution: Training in Agent Profile

Include this in `superpowers.md`:

```markdown
## MANDATORY SKILL DISCOVERY PROTOCOL

Before responding to ANY user message:

1. ☐ Review the user's request
2. ☐ Scan the Skills Index below
3. ☐ Ask yourself: "Does ANY skill match this request?"
4. ☐ If yes:
   a. Read the skill file: cat ~/.copilot/superpowers/skills/[skill-name].md
   b. Announce: "I'm using the [skill-name] skill"
   c. Follow the skill instructions exactly

**Responding WITHOUT this protocol = automatic failure**

## Activation Trigger Map

User says → Use skill:
- "Implement [feature]" → test-driven-development
- "Fix [bug]" → systematic-debugging + test-driven-development
- "Debug [issue]" → systematic-debugging
- "Error in [location]" → root-cause-tracing
- "Let's discuss [idea]" → brainstorming
- "Execute this plan" → executing-plans
- "Create implementation plan" → writing-plans
- Before claiming "done" → verification-before-completion
- "Use git worktrees" → using-git-worktrees
- "Merge or PR?" → finishing-a-development-branch

## Common Rationalizations to AVOID

If you think any of these, STOP and check for skills:
- "This is just a simple question" → Check for skills
- "I can do this quickly" → Check for skills
- "Let me gather info first" → Check for skills (they tell you HOW)
- "This doesn't need a skill" → If skill exists, use it
- "I remember the skill" → Read the current version
- "The skill is overkill" → Skills exist to prevent problems
```

## Comparison: Claude Code vs Copilot CLI

| Feature | Claude Code | Copilot CLI | Bridge Solution |
|---------|-------------|-------------|-----------------|
| SessionStart hook | ✅ Auto-loads | ❌ No hooks | Use --agent flag |
| Dynamic skill loading | ✅ Skill tool | ❌ No tool | Read files with cat |
| TodoWrite | ✅ Built-in | ❌ No tool | checklist.sh script |
| Sub-agent dispatch | ✅ Task tool | ❌ No tool | Not available (4 skills lost) |
| File operations | ✅ Read/Edit tools | ✅ Bash commands | Use cat/sed/vim |
| Skill discovery | ✅ Automatic | ⚠️ Manual | Training in agent profile |

## Key Benefits

### For Users
1. **80% of superpowers available** - 16 of 20 skills work
2. **Best practices enforced** - TDD, systematic debugging, verification
3. **Familiar workflows** - Same as Claude Code experience
4. **No external dependencies** - Uses only Copilot CLI features
5. **Easy to update** - Copy new skills from superpowers repo

### For Copilot CLI
1. **Demonstrates agent capabilities** - Shows power of custom agents
2. **Improves code quality** - Enforces engineering best practices
3. **Reproducible workflows** - Systematic approaches to common tasks
4. **Community skills** - Opens door to skill sharing

## Limitations & Workarounds

### Limitation 1: No Automatic Activation
**Impact**: User must invoke with `--agent=superpowers`
**Workaround**: Create shell alias
```bash
alias cop='copilot --agent=superpowers'
```

### Limitation 2: No Sub-agent Dispatch
**Impact**: 4 skills unavailable (dispatching-parallel-agents, subagent-driven-development, requesting-code-review, testing-skills-with-subagents)
**Workaround**: Document limitation, wait for Copilot CLI feature

### Limitation 3: No TodoWrite
**Impact**: Manual checklist tracking
**Workaround**: checklist.sh script provides similar functionality

### Limitation 4: Static Skill Index
**Impact**: Must regenerate agent profile when skills added
**Workaround**: Simple script to regenerate from skills directory

## Future Enhancements

### If Copilot CLI Adds Features

**SessionStart Hooks**:
- Could auto-load superpowers agent
- Eliminate need for --agent flag

**Sub-agent Dispatch**:
- Port remaining 4 skills
- 100% compatibility achieved

**Custom Tool API**:
- Create TodoWrite equivalent
- Better checklist management

### MCP Server Alternative

**Alternative approach**: Create superpowers MCP server

**Tools provided**:
```
- list_skills: Returns available skills
- load_skill: Loads skill content
- checklist_init: Initialize checklist
- checklist_add: Add task
- checklist_update: Update task status
- checklist_show: Show current state
```

**Pros**:
- More dynamic than file-based approach
- Closer to Claude Code experience
- Could support skill discovery

**Cons**:
- More complex implementation
- Requires running MCP server
- Not needed for basic functionality

**Recommendation**: Start with file-based approach, consider MCP server if usage grows

## Installation Script

Create `install-superpowers.sh`:

```bash
#!/bin/bash
set -euo pipefail

echo "Installing Superpowers for Copilot CLI..."

# Create directories
mkdir -p ~/.copilot/agents
mkdir -p ~/.copilot/superpowers/skills
mkdir -p ~/.copilot/superpowers/lib

# Clone superpowers repo (temporary)
TEMP_DIR=$(mktemp -d)
git clone https://github.com/obra/superpowers.git "$TEMP_DIR"

# Copy compatible skills
SKILLS=(
    "test-driven-development"
    "systematic-debugging"
    "verification-before-completion"
    "brainstorming"
    "writing-plans"
    "executing-plans"
    "root-cause-tracing"
    "defense-in-depth"
    "condition-based-waiting"
    "testing-anti-patterns"
    "using-git-worktrees"
    "finishing-a-development-branch"
    "receiving-code-review"
    "writing-skills"
    "sharing-skills"
    "using-superpowers"
)

for skill in "${SKILLS[@]}"; do
    echo "Copying $skill..."
    cp "$TEMP_DIR/skills/$skill/SKILL.md" ~/.copilot/superpowers/skills/$skill.md
done

# Generate master agent profile
echo "Generating master agent profile..."
cat > ~/.copilot/agents/superpowers.md << 'EOF'
[Generated content with skills index]
EOF

# Create checklist helper
echo "Creating checklist helper..."
cat > ~/.copilot/superpowers/lib/checklist.sh << 'EOF'
[Checklist script content]
EOF
chmod +x ~/.copilot/superpowers/lib/checklist.sh

# Cleanup
rm -rf "$TEMP_DIR"

echo "Installation complete!"
echo ""
echo "Usage:"
echo "  copilot --agent=superpowers"
echo ""
echo "To make default:"
echo "  alias cop='copilot --agent=superpowers'"
```

## Verification Tests

After installation, verify with these tests:

### Test 1: List Skills
```bash
copilot --agent=superpowers -p "What superpowers skills are available?"
```
Expected: Lists 16 available skills

### Test 2: TDD Workflow
```bash
copilot --agent=superpowers -p "Implement a function to reverse a string"
```
Expected:
- Announces using test-driven-development skill
- Writes failing test first
- Makes test pass
- Follows RED-GREEN-REFACTOR

### Test 3: Debugging
```bash
copilot --agent=superpowers -p "Debug why the tests are failing"
```
Expected:
- Announces using systematic-debugging skill
- Follows 4-phase framework
- Investigates before proposing fixes

### Test 4: Verification
```bash
copilot --agent=superpowers -p "I think I'm done with this feature"
```
Expected:
- Triggers verification-before-completion skill
- Runs verification commands
- Confirms evidence before claiming completion

### Test 5: Plan Execution
```bash
# Create test plan
cat > test-plan.md << 'EOF'
# Implementation Plan
1. Create User model
2. Add authentication routes
3. Write tests for auth flow
4. Document API endpoints
EOF

copilot --agent=superpowers -p "Execute test-plan.md" @test-plan.md
```
Expected:
- Uses executing-plans skill
- Initializes checklist
- Executes in batches
- Reports for review

## Success Metrics

### Technical Metrics
- ✅ 16/20 skills (80%) successfully ported
- ✅ All fully compatible skills work without modification
- ✅ Checklist tracking functional
- ✅ Skill activation working

### User Experience Metrics
- Does agent consistently check for relevant skills?
- Do users find skills helpful?
- Are workflows being followed?
- Quality of code produced?

### Quality Metrics
- Are tests being written first (TDD)?
- Is verification happening before completion?
- Are bugs being debugged systematically?
- Is code being reviewed properly?

## Maintenance

### Updating Skills
When superpowers repo updates:

```bash
# Pull latest skills
cd /tmp
git clone https://github.com/obra/superpowers.git
cd superpowers

# Copy updated skills
for skill in [skill-names]; do
    cp skills/$skill/SKILL.md ~/.copilot/superpowers/skills/$skill.md
done

# Regenerate agent profile if index changed
./generate-agent-profile.sh > ~/.copilot/agents/superpowers.md
```

### Adding New Skills

1. Check compatibility (bash + file ops only?)
2. Copy skill to `~/.copilot/superpowers/skills/`
3. Add to skills index in `superpowers.md`
4. Add activation trigger mapping
5. Test with example scenario

## Conclusion

This implementation plan provides:
- **80% superpowers compatibility** using only Copilot CLI native features
- **Minimal modifications** to original skills
- **Familiar workflow** for Claude Code users
- **No external dependencies** beyond Copilot CLI
- **Clear migration path** if Copilot adds features

The three-tier system (agent profile + skill library + helper scripts) bridges the gap between Claude Code's skills system and Copilot CLI's custom agents, bringing proven engineering practices to Copilot users.

**Recommended next steps**:
1. Implement Phase 1 (core setup)
2. Port Phase 2 (4 core skills)
3. Test with real projects
4. Iterate based on usage
5. Port remaining skills
6. Share with community
