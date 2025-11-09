# Superpowers for Copilot CLI - Research & Analysis

This repository contains comprehensive research and implementation planning for porting the [obra/superpowers](https://github.com/obra/superpowers) skills library from Claude Code to GitHub Copilot CLI.

## Quick Summary

**Bottom Line**: We can successfully port **80% of superpowers** (16 of 20 skills) to Copilot CLI using a three-tier system based on custom agent profiles, skill markdown files, and helper scripts.

## Research Documents

### 1. [Copilot CLI Capabilities](analysis/copilot-cli-capabilities.md)
Comprehensive analysis of GitHub Copilot CLI features, limitations, and integration points.

**Key Findings**:
- Custom agent profiles (markdown-based)
- Bash + file operation tools only
- No sub-agent dispatch capability
- No SessionStart hooks
- MCP server integration available

### 2. [Superpowers Integration with Claude Code](analysis/superpowers-claude-integration.md)
Deep dive into how superpowers works with Claude Code's native skills system.

**Key Mechanisms**:
- SessionStart hook auto-loads `using-superpowers` skill
- Skill tool for dynamic loading
- Task tool for sub-agent dispatch
- TodoWrite for checklist tracking
- Mandatory workflow enforcement

### 3. [Skill Compatibility Analysis](analysis/skill-compatibility-analysis.md)
Detailed breakdown of which skills work with Copilot CLI and why.

**Compatibility Breakdown**:
- ✅ **12 skills** fully compatible (60%)
- ⚠️ **4 skills** require modification (20%)
- ❌ **4 skills** not compatible (20% - all require sub-agent dispatch)

### 4. [Bridging Strategy](analysis/bridging-strategy.md)
Technical approach for adapting superpowers to Copilot CLI's constraints.

**Core Strategy**:
- Three-tier system (agent profile + skills + helpers)
- Hard-coded skills index for discovery
- File-based checklist tracking (replaces TodoWrite)
- Explicit skill loading (replaces Skill tool)

### 5. [Implementation Plan](IMPLEMENTATION_PLAN.md) ⭐
**START HERE** - Complete implementation guide with code samples, installation scripts, and verification tests.

## Architecture Overview

```
~/.copilot/
├── agents/
│   └── superpowers.md          # Master agent with skills index
└── superpowers/
    ├── skills/                  # 16 compatible skills
    │   ├── test-driven-development.md
    │   ├── systematic-debugging.md
    │   ├── verification-before-completion.md
    │   └── ... (13 more)
    └── lib/
        └── checklist.sh         # TodoWrite replacement
```

## Compatible Skills (16 total)

### Testing Skills (3/4)
✅ test-driven-development
✅ condition-based-waiting
✅ testing-anti-patterns
❌ testing-skills-with-subagents (needs sub-agents)

### Debugging Skills (4/4)
✅ systematic-debugging
✅ root-cause-tracing
✅ verification-before-completion
✅ defense-in-depth

### Collaboration Skills (6/9)
✅ brainstorming
✅ writing-plans
✅ executing-plans (modified for file-based checklists)
✅ using-git-worktrees
✅ finishing-a-development-branch
✅ receiving-code-review
❌ dispatching-parallel-agents (needs sub-agents)
❌ subagent-driven-development (needs sub-agents)
❌ requesting-code-review (needs sub-agents)

### Meta Skills (3/3)
⚠️ using-superpowers (modified for agent profile)
⚠️ writing-skills (minor modifications)
⚠️ sharing-skills (repo structure adapted)

## Key Innovations

### 1. Skills Index in Agent Profile
Hard-coded index of all skills with activation triggers, enabling fast lookup without file system scanning.

### 2. Checklist Helper Script
Bash script (`checklist.sh`) provides TodoWrite-like functionality using markdown files.

### 3. Automatic Skill Recognition Training
Agent profile includes instructions for checking skills before every task, mimicking Claude Code's mandatory workflow enforcement.

### 4. File-Based Skill Loading
Skills read directly from `~/.copilot/superpowers/skills/` using `cat`, replacing Claude Code's Skill tool.

## Usage

### Invoke Superpowers Agent
```bash
copilot --agent=superpowers
```

### With Specific Task
```bash
copilot --agent=superpowers -p "Implement user authentication"
```

### With File Context
```bash
copilot --agent=superpowers -p "Debug this error" @src/auth.ts
```

### Make It Default
```bash
alias cop='copilot --agent=superpowers'
```

## Example Workflow

```bash
$ copilot --agent=superpowers -p "Implement fibonacci function"

Agent: I'm using the test-driven-development skill for this implementation.
[Reads ~/.copilot/superpowers/skills/test-driven-development.md]

Agent: Following TDD workflow - RED phase first.

Agent: Writing failing test...
[Creates test file with failing test]

Agent: Running test to verify it fails...
$ npm test
FAIL: fibonacci is not defined

Agent: Test fails correctly. Now GREEN phase - minimal implementation...
[Writes minimal code to pass test]

Agent: Running test to verify it passes...
$ npm test
PASS: All tests pass

Agent: Test passes! Now REFACTOR phase...
[Improves code while keeping tests green]

Agent: TDD cycle complete.
```

## Trade-offs

### What We Gain
- 80% of superpowers functionality
- Proven engineering workflows (TDD, systematic debugging)
- Quality gates (verification before completion)
- No external dependencies
- Easy to maintain and update

### What We Lose
- 4 skills requiring sub-agent dispatch
- Automatic SessionStart hook loading
- Dynamic skill discovery
- Built-in TodoWrite tracking

### What We Bridge
- TodoWrite → checklist.sh script
- Skill tool → cat ~/.copilot/superpowers/skills/
- SessionStart → --agent=superpowers flag
- Automatic activation → trained in agent profile

## Implementation Phases

### Phase 1: Core Setup (1-2 hours)
- Create directory structure
- Generate master agent profile
- Create checklist helper
- Verify basic functionality

### Phase 2: Core Skills (2-3 hours)
- Port TDD skill
- Port systematic debugging
- Port verification skill
- Port brainstorming skill
- Test with real examples

### Phase 3: Additional Skills (3-4 hours)
- Port remaining 12 skills
- Adapt skills requiring modification
- Create comprehensive skills index

### Phase 4: Documentation & Testing (1-2 hours)
- Test each skill
- Create usage guide
- Create skill reference
- Verification scenarios

**Total Estimated Time**: 7-11 hours

## Success Criteria

✅ 16 skills successfully ported
✅ Checklist tracking functional
✅ Skills activate when relevant
✅ TDD workflow enforced
✅ Debugging is systematic
✅ Verification happens before completion
✅ Quality of output matches Claude Code

## Limitations & Future Work

### Current Limitations
1. No automatic activation (need --agent flag)
2. No sub-agent dispatch (4 skills unavailable)
3. Manual checklist tracking
4. Static skills index

### Future Enhancements
**If Copilot CLI adds features**:
- SessionStart hooks → auto-load superpowers
- Sub-agent dispatch → port remaining 4 skills
- Custom tool API → better TodoWrite replacement

**Alternative approach**:
- MCP server for superpowers
- Dynamic skill discovery
- Better integration

## Comparison to Claude Code

| Feature | Claude Code | Copilot CLI + Superpowers |
|---------|-------------|---------------------------|
| Skill count | 20 | 16 (80%) |
| Auto-activation | ✅ Automatic | ⚠️ Via training |
| SessionStart | ✅ Hook-based | ❌ Manual --agent |
| TodoWrite | ✅ Built-in | ⚠️ checklist.sh |
| Sub-agents | ✅ Task tool | ❌ Not available |
| TDD workflow | ✅ Enforced | ✅ Enforced |
| Debugging | ✅ Systematic | ✅ Systematic |
| Verification | ✅ Required | ✅ Required |
| Quality gates | ✅ Mandatory | ✅ Mandatory |

## Repository Structure

```
Research/
├── README.md                           # This file
├── IMPLEMENTATION_PLAN.md              # Complete implementation guide
├── analysis/
│   ├── copilot-cli-capabilities.md     # Copilot CLI analysis
│   ├── superpowers-claude-integration.md  # How superpowers works
│   ├── skill-compatibility-analysis.md # Which skills work
│   └── bridging-strategy.md            # How to bridge gaps
└── superpowers/                        # Cloned repository (for reference)
```

## Next Steps

1. **Review** [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) for complete details
2. **Decide** on implementation approach (file-based vs MCP server)
3. **Implement** Phase 1 (core setup)
4. **Test** with Phase 2 (core 4 skills)
5. **Iterate** based on usage feedback
6. **Complete** Phase 3 (remaining skills)
7. **Share** with community

## Key Insight

**Copilot CLI's custom agent profiles + bash tools provide sufficient capabilities to implement 80% of superpowers functionality without external dependencies.**

The remaining 20% (sub-agent dispatch skills) would require either:
- Copilot CLI adding Task/sub-agent capabilities
- Creative workarounds with background processes (complex, not recommended)
- Accepting the limitation and documenting it

For most users, the 80% coverage provides the highest-value skills:
- ✅ Test-Driven Development
- ✅ Systematic Debugging
- ✅ Verification Before Completion
- ✅ Brainstorming & Planning
- ✅ Git Workflows

These core engineering practices deliver the majority of superpowers value.

## Credits

- **Superpowers**: Created by [Jesse Vincent](https://github.com/obra)
- **Original Repository**: [obra/superpowers](https://github.com/obra/superpowers)
- **Research & Analysis**: This compatibility study and implementation plan

## License

This research and implementation plan is provided under MIT License.
Original superpowers skills are MIT Licensed by Jesse Vincent.

---

**Ready to implement?** Start with [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)
