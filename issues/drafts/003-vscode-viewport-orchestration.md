# Issue: VSCode Viewport Management and Window Orchestration

## Problem Statement
Constant context-switching between trading monitors, agent conversations, code results, and documentation creates cognitive overhead. Need VSCode to become a single pane of glass with intelligent viewport management that eliminates window juggling and maintains context across different work modes.

## User Story
As a developer managing multiple information streams, I need VSCode to automatically arrange relevant viewports based on my current task mode (analysis/trading/debugging/development) without manual window management.

## Success Criteria
- [ ] Task-based viewport layouts (single command to arrange windows)
- [ ] Named terminal persistence across sessions
- [ ] Integrated agent bridge for code extraction from conversations
- [ ] Embedded dashboards for live data (no browser needed)
- [ ] Keyboard shortcuts for common multi-step operations
- [ ] Status bar integration showing system state
- [ ] Window state preservation when switching contexts

## Technical Requirements
### Core Components
1. **Tasks.json Configuration**
   - Viewport arrangement commands
   - Terminal orchestration
   - Dashboard launching
   - Agent session management

2. **Agent Bridge Extension**
   - Extract code from clipboard
   - Send selections to agent context
   - Maintain conversation continuity

3. **Webview Dashboards**
   - Live RTD data display
   - Butterfly scanner results
   - Market status indicators

### Keyboard Shortcuts
- `Ctrl+Alt+1`: Sync all windows
- `Ctrl+Alt+A`: Start agent session
- `Ctrl+Alt+T`: Trading mode
- `Ctrl+Shift+P → STRADES`: Command namespace

### Terminal Management
- Named terminals (RTD Monitor, Scanner, Agent, Testing)
- Persistent across sessions
- Positioned predictably
- Auto-restart capability

## Implementation Notes
- Everything stays within VSCode (no external windows)
- Leverage VSCode's view API for custom panels
- Use workspace settings for project-specific layouts
- Support both VSCode and Cursor configurations

## Priority
🟡 **High** - Reduces cognitive load and context switching

## Labels
`ide`, `viewport-management`, `developer-experience`, `productivity`

## References
- Discussion thread: IDE viewport control
- Pattern: Trading floor layout metaphor
- Integration: VSCode Remote Containers, Terminal multiplexer
