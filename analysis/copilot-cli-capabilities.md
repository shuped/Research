# GitHub Copilot CLI Capabilities Analysis

## Overview
GitHub Copilot CLI is a terminal-native AI coding agent that entered public preview in September 2025. It brings the Copilot coding agent directly to the command line.

## Core Capabilities

### 1. Tool System
- **Available Tools**: Bash commands and file manipulation tools only
- **Tool Categories**:
  - `shell(COMMAND)` - Shell command execution
  - `write` - File modification tools
  - `MCP_SERVER_NAME(tool_name)` - MCP server tools

### 2. Tool Permission System
- Three-tier approval: Single use, session-wide, or deny
- Flags:
  - `--allow-all-tools` - Unrestricted execution
  - `--allow-tool 'specification'` - Whitelist specific tools
  - `--deny-tool 'specification'` - Blacklist tools (takes precedence)

### 3. Custom Agents
- **Agent Profiles**: Defined using Markdown files
- **Three-tier scope**:
  - User-level: `~/.copilot/agents` (all projects)
  - Repository-level: `.github/agents` (current project)
  - Organization-level: `/agents` in `.github-private` repository

- **Agent Profile Format**: Markdown files that specify:
  - Prompts (instructions for the agent)
  - Tools (which tools the agent can use)
  - MCP servers (external integrations)

### 4. MCP Integration
- Ships with GitHub MCP server by default
- Supports custom MCP servers for extended capabilities
- Configuration stored in `mcp-config.json`

### 5. Modes
- **Interactive mode**: `copilot` command starts interactive session
- **Programmatic mode**: `copilot -p "prompt"` for single commands
- **Delegation mode**: `/delegate` pushes work to GitHub Copilot coding agent

### 6. Features
- File inclusion: `@filename` to add specific files as context
- Working directory switching: `/cwd /path/to/directory`
- Shell commands: `!command` to run directly
- Session resumption: `--resume` or `--continue` flags

## Key Limitations for Superpowers Integration

### 1. No Sub-Agent Dispatch
- **Impact**: Skills like "dispatching-parallel-agents" cannot work directly
- Copilot CLI does not have a Task tool or equivalent for launching sub-agents
- The `/delegate` feature pushes work to GitHub, not local parallel agents

### 2. Tool Restrictions
- Limited to bash commands and file operations
- No specialized tools like:
  - Grep tool (must use `grep` command)
  - Glob tool (must use `find` or `ls`)
  - Read tool (must use `cat`)
  - Edit tool (must use `sed` or manual file editing)

### 3. No Native Skills System
- Claude Code has a first-party Skills tool that loads skill files
- Copilot CLI has custom agents but they work differently
- No automatic skill discovery or loading mechanism

### 4. No SessionStart Hooks
- Claude Code supports hooks that run on session start
- Copilot CLI doesn't have equivalent hook system
- Agent profiles are loaded manually or invoked via `/agent` command

## Available Capabilities We Can Leverage

### 1. Custom Agent Profiles
- Can create markdown-based agent profiles
- Agent profiles can contain instructions similar to skills
- Can be stored in `~/.copilot/agents` for user-level access
- Can be stored in `.github/agents` for repository-level access

### 2. MCP Servers
- Could potentially create an MCP server that provides skill-like functionality
- MCP servers can expose custom tools
- Would require more complex implementation

### 3. Shell Commands
- Can execute any bash commands
- Can read/write files using standard tools
- Can run tests, git operations, etc.

## Recent Updates (October 2025)
- Enhanced model selection
- Image support
- Streamlined UI
- Custom agents and delegation to Copilot coding agent
- 15% reduction in steps to task completion
- 17% reduction in input tokens
- 25% reduction in average wall clock time per task
