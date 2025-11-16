# Issue: Container-Based Development Environment for Agent-Developer Synchronization

## Problem Statement
Currently experiencing significant friction when AI agents test code in their environment that behaves differently in my local environment. This manifests as a constant back-and-forth of "works for me" vs "throws error for you" that breaks development flow, especially critical when working with time-sensitive trading applications.

## User Story
As a developer collaborating with AI agents, I need a guaranteed identical execution environment so that when an agent says "this command works," it actually works on my machine without debugging environment differences.

## Success Criteria
- [ ] One-command setup that creates identical environment
- [ ] All agent-generated code includes `runin` wrapper commands
- [ ] Version-locked dependencies (Python packages, Node modules, system tools)
- [ ] Seamless VSCode integration via Remote Containers
- [ ] Zero local environment pollution
- [ ] Bridge pattern for Windows-specific requirements (Schwab RTD/Excel)

## Technical Requirements
### Container Architecture
- Docker Compose configuration with fixed service definitions
- Ubuntu 22.04 base with explicitly versioned packages
- Mounted volumes for:
  - `/workspace/src` - active development
  - `/workspace/data` - persistent data
  - `/mnt/user-data/uploads` - shared files

### Package Management
- Python: `pip-compile` for locked requirements
- Node: `npm shrinkwrap` for deterministic installs
- System: APT packages with exact version pins

### RTD Bridge Pattern
- ZMQ pub/sub between Windows host (RTD) and container (agents)
- JSON message protocol for price feeds

## Implementation Notes
- Black box setup - developer shouldn't need to understand Docker
- Script all common operations through tasks.json
- Include rollback capability via image versioning

## Priority
🔴 **Critical** - This friction blocks productive agent collaboration

## Labels
`infrastructure`, `developer-experience`, `agent-collaboration`

## References
- Discussion thread: Container-first development pattern
- Eliminates "works on my machine" problems
- Enables true agent-developer parity
