# Issue #001: Implement Containerized Development Environment for Agent-Human Parity

## Problem Statement

Developers face significant challenges ensuring that code tested and validated by AI agents runs identically in their local development environments. Discrepancies in package versions, system dependencies, and runtime environments lead to frequent failures when transitioning code from agent execution to local execution. This issue is exacerbated by the need to maintain a Windows environment for Schwab RTD Excel integration, while the agent operates in a Linux-based container.

## Success Criteria

- [ ] Zero environment mismatch errors between agent and local execution
- [ ] Single command to launch identical development environment
- [ ] Automatic synchronization of package versions across Python, Node, and system dependencies
- [ ] Seamless integration with Windows-hosted Schwab RTD Excel bridge

## Technical Requirements

### Container Architecture
- Ubuntu 22.04 base with locked package versions
- Python 3.11, Node 20.x, specific bash version
- Volume mounts for:
  - `/workspace/src` → local code
  - `/workspace/data` → persistent data
  - `/mnt/user-data/uploads` → shared files with Claude

### RTD Bridge Integration
- ZMQ pub/sub pattern for Windows Excel → Linux container communication
- Port 5555 for real-time price feed
- JSON message format for option chain data

### Developer Experience
- `runin` command wrapper for container execution
- VS Code Remote Container integration
- Automatic container rebuild on dependency changes
- Git hooks to validate environment consistency

## Implementation Phases

### Phase 1: Base Container
- Dockerfile with locked dependencies
- docker-compose.yml for service orchestration
- Basic volume mapping

### Phase 2: RTD Bridge
- Windows-side RTD collector script
- Container-side ZMQ consumer
- Data validation layer

### Phase 3: IDE Integration
- VS Code devcontainer.json
- Custom tasks for common operations
- Automated environment validation

## Acceptance Tests
1. Agent provides Python script with pandas/numpy operations → runs identically locally
2. Complex Node.js async operations → no version-related Promise differences
3. Bash script with GNU-specific features → consistent behavior
4. RTD data flows from Excel to container-based consumers

## Related Context
- User is transitioning from .NET to Python/Node ecosystem
- Critical dependency on real-time market data during trading hours
- Must maintain Windows for Schwab RTD Excel integration
- Container should be "black box" - user shouldn't need Docker expertise

## Labels
`infrastructure`, `developer-experience`, `high-priority`, `rtd-integration`
