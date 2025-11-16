# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**buildClaudeUI** is a meta-infrastructure project that establishes frameworks and systems for AI-agent-human collaborative development workflows. This is NOT a traditional frontend application—it's a planning and specification repository for eliminating friction in agent-assisted development, specifically targeting trading application development with tools like Schwab RTD data and options analysis.

**Current Status**: Planning/specification phase. No source code exists yet; the project contains documentation and issue specifications.

## Project Structure

```
buildClaudeUI/
├── CLAUDE.md                           # This file
├── .claude/settings.local.json         # Claude Code permissions
└── issues/
    ├── 001-containerized-dev-environment.md
    ├── 002-github-agent-workflow.md
    ├── 003-ide-viewport-management.md
    ├── 004-ide-mastery-language.md
    └── drafts/                         # Refined issue specifications
        └── 000-meta-framework.md       # Overall architecture document
```

## Core Architecture

The project is organized around **four interconnected friction-elimination initiatives** with a dependency chain:

1. **Container Environment (001)** - Foundation for everything else
   - Docker-based Ubuntu 22.04 with locked dependencies (Python 3.11, Node 20.x)
   - ZMQ pub/sub bridge for Windows Excel/RTD integration

2. **GitHub Workflow (002)** - Establishes collaboration patterns
   - Three-repository architecture: `strades-core` (production), `strades-lab` (experimentation), `strades-specs` (natural language specs)
   - GitHub as "mission control" with zero manual Git commands

3. **VSCode Orchestration (003)** - Implements daily workflow
   - Task-based viewport management (Exploration/Construction/Diagnosis/Operation modes)
   - Keybindings for layout switching (Ctrl+Alt+1-9)

4. **IDE Interaction Language (004)** - Refines based on learned patterns
   - Stance commands: "Trading stance", "Deep debug", "Review mode"
   - Activity-based file grouping, not file-tree navigation

## Key Concepts

**Agent Bridge**: Translation layer between agent conversations and IDE mechanics

**Container Abstraction**: Black-box Docker setup hiding complexity from the user

**Viewport Orchestration**: Mental model mapping—user thinks about tasks, IDE handles window mechanics

**Shared Dialect**: Domain language ("Show me price action") rather than IDE terminology ("EditorGroup.1")

## Target Repository Structure

When implementing, create:

```
buildClaudeUI/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/daily-digest.yml
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── .vscode/
│   ├── tasks.json
│   ├── settings.json
│   └── keybindings.json
└── scripts/
    ├── setup-environment.sh
    └── setup-github.sh
```

## Success Metrics

- Agent code → local execution: **<30 seconds**
- Context switches per feature: **<5**
- Manual Git commands: **0**
- Environment mismatch errors: **0**

## Working with Issues

Each issue file follows a consistent structure:
- Problem Statement with specific friction points
- Proposed Solution with technical details
- Acceptance Criteria with measurable outcomes
- Implementation notes

The `drafts/000-meta-framework.md` provides the overarching philosophy and implementation roadmap.

## Labels

When creating GitHub issues, use these labels:
- `friction-point` - Root cause issues
- `agent-collaboration` - AI-human workflow
- `infrastructure` - Environment setup
- `viewport-management` - Window orchestration
- `cognitive-model` - Mental model mapping
