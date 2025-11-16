# Issue #002: Design GitHub Workflow for Product Designer + Agent Team Collaboration

## Problem Statement
Traditional GitHub workflows (PRs, branches, merging) were designed for human developer teams. Current need is for a streamlined workflow where human acts as product designer/reviewer while AI agents handle implementation. Existing Git knowledge is limited to small team usage without PR workflows.

## Success Criteria
- [ ] GitHub becomes visual "mission control" for entire development process
- [ ] No Git CLI commands required for daily operations
- [ ] Clear separation between stable code and experimental agent work
- [ ] Natural language specifications drive development
- [ ] Visual review and one-click merge workflow

## Proposed Architecture

### Three-Repository Structure
```
strades/
├── strades-core/       # Protected, production trading code
├── strades-lab/        # Agent experimentation space
└── strades-specs/      # Natural language specifications
```

### Workflow Patterns

#### Pattern 1: Natural Language to Code
1. Human creates Issue with plain English requirements
2. Agent claims issue and creates feature branch
3. Agent submits PR with preview deployment
4. Human reviews visually and comments
5. Human merges with single button click

#### Pattern 2: Specification-Driven Development
1. Human writes detailed spec in strades-specs
2. Multiple agents can propose competing solutions
3. Human selects best approach
4. Rejected PRs auto-close

#### Pattern 3: Daily Digest
- GitHub Action creates morning summary
- Shows completed work, pending reviews, recommendations
- Aggregates agent discoveries and alerts

## GitHub UI Customization

### Project Board Columns
- TODO: Feature requests in plain English
- IN PROGRESS: Agent-claimed work
- IN REVIEW: Awaiting human approval  
- DEPLOYED: Live in production

### Issue Templates
```markdown
## What I Want
[Natural language description]

## Why I Need It
[Trading problem this solves]

## Success Criteria
[How to verify it works]

## Data Sources
- [ ] Schwab RTD
- [ ] Historical data
```

### Labels as Control Surface
- 🔴 `critical`: Affects live trading
- 🟡 `enhancement`: Nice to have
- 🟢 `experiment`: Agent playground
- 🔵 `needs-specs`: Awaiting clarification
- ⚫ `rtd`: Schwab data related

## Protection Rules

### Main Branch
- No direct pushes
- PR required
- Tests must pass
- Human approval required
- Agent emergency hotfix with explanation

## Training Requirements
- Week 1: Create 5 feature issues
- Week 2: Review and merge first PR
- Week 3: Use Project board for prioritization
- Week 4: Write first specification document

## Acceptance Tests
1. Human describes feature in Issue → Agent delivers working PR
2. Multiple agents submit competing solutions → Human picks best
3. Zero Git commands used during entire week
4. All code changes traceable to original Issue

## Related Context
- User has deep .NET/web experience but outdated patterns
- Limited exposure to PR workflows
- Needs GitHub as visual control interface
- Agents handle all Git complexity

## Labels
`workflow`, `github`, `collaboration`, `training-required`
