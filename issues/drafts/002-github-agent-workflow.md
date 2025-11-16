# Issue: GitHub Workflow Design for Product Designer + AI Agent Collaboration

## Problem Statement
As a product designer working with AI agents as my development team, I need a GitHub workflow that matches my experience level (small team background, minimal PR experience) while providing clear visibility into the agent-driven development process. Current Git patterns are optimized for human developer teams, not human-AI collaboration.

## User Story
As a product designer directing AI agent developers, I need to specify features in natural language, review agent-proposed solutions visually, and approve changes through GitHub's UI without wrestling with Git commands or understanding branch management.

## Success Criteria
- [ ] Three-repository architecture (core/lab/specs) is established
- [ ] Issue templates for natural language feature requests
- [ ] Pull request flow where agents propose, I review visually
- [ ] GitHub Projects board showing entire system at a glance
- [ ] One-click merge approval (no Git commands needed)
- [ ] Automated daily digest of agent activity
- [ ] Protection rules preventing direct pushes to production

## Technical Requirements
### Repository Structure
```
strades/
├── strades-core/    # Protected production code
├── strades-lab/     # Agent experimentation space  
└── strades-specs/   # Natural language specifications
```

### GitHub Automation
- Issue templates with trading-specific fields
- PR templates requiring plain English explanations
- GitHub Actions for:
  - Daily status summaries
  - Automated testing in containers
  - Deploy previews for review

### Workflow Patterns
1. **Spike and Stabilize**: Experiment in lab → Clean PR to core
2. **Specification First**: Spec in specs repo → Multiple agent solutions
3. **Daily Digest**: Automated morning status report

## Implementation Notes
- Everything happens through GitHub web UI
- Issues are the primary communication channel
- PRs include "Deploy Preview" for isolated testing
- Labels provide quick filtering (critical/rtd/ml-model etc.)

## Priority
🔴 **Critical** - GitHub is the window into the entire development process

## Labels
`workflow`, `github`, `developer-experience`, `agent-collaboration`

## References
- Discussion thread: GitHub as control tower
- Inspiration: GitHub's Spec-Kit workflow
- Mental model: Issues = requests, PRs = proposals, Projects = dashboard
