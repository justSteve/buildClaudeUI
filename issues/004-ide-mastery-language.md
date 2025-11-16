# Issue #004: Develop IDE Mastery Language and Interaction Patterns

## Problem Statement
The deepest friction isn't technical configuration but the translation layer between user intentions and IDE mechanics. Need to develop a shared vocabulary/dialect that maps cognitive needs to VS Code's viewport machinery without requiring deep IDE knowledge.

## Success Criteria
- [ ] Shared vocabulary for describing viewport needs
- [ ] Intention-based commands rather than mechanical instructions
- [ ] Context-aware workspace arrangements
- [ ] Temporal organization matching workflow rhythm
- [ ] Activity-based rather than file-based mental model

## Core Friction Points

### Vocabulary Mismatch
| User Thinks | VS Code Thinks |
|-------------|----------------|
| "Show me price action" | EditorGroup.1, Panel.Terminal.2 |
| "Trading setup" | Workspace layout configuration |
| "Compare these" | Split editor vertical |
| "Keep an eye on" | Pin tab, show in explorer |

### Context Modes (User Mental Model)
- **Morning Prep**: News, overnight positions, market prep
- **Market Open**: Scanners active, alerts enabled
- **Active Trading**: Minimal UI, maximum visibility
- **Post-Market**: Analysis, journaling, strategy review
- **Weekend Development**: Deep coding, testing, documentation

### Attention Architecture
```
PRIMARY FOCUS: What I'm actively working on
PERIPHERAL: What needs monitoring  
CONTEXT: What I might return to
INTERRUPTS: What can break flow
```

VS Code doesn't understand this hierarchy - every panel thinks it's important.

## Proposed Language Patterns

### Stance Commands
- `"Trading stance"` → Arrange for active market
- `"Deep debug"` → Maximum code visibility
- `"Review mode"` → Diffs and PRs prominent  
- `"Alert posture"` → Minimal UI, maximum notifications

### Temporal Commands
- `"Show me where I was when..."` → Restore previous context
- `"Morning setup"` → Time-based configuration
- `"Final hour mode"` → Last 90 minutes config

### Relationship Commands
- `"Watch X while working on Y"` → Split with priority
- `"Compare A to B"` → Diff arrangement
- `"Hide everything except Z"` → Focus mode

### Information Priority Commands
- `"Critical only"` → Hide non-essential panels
- `"Full context"` → Show all related information
- `"Collapse to essentials"` → Minimal viable viewport

## State Persistence Patterns

### Project States
```yaml
Market Open:
  - RTD Monitor: critical
  - Scanners: active
  - Code: hidden
  - Alerts: maximum

Development:
  - Code: primary
  - Tests: visible
  - RTD: disconnected
  - Docs: available
```

### Activity Chains
```
Check Scanner → See Alert → Review Code → Modify → Test → Deploy
```
Should become single command: `"Run butterfly check"`

## Implementation Strategy

### Phase 1: Document Current Patterns
- Observe and record actual workflow patterns
- Map repetitive navigation sequences
- Identify information priority shifts

### Phase 2: Create Translation Layer
- Build command aliases
- Create macro sequences
- Define viewport presets

### Phase 3: Develop Shortcuts
- Map intentions to actions
- Create muscle memory patterns
- Reduce decision fatigue

## Exploration Questions

1. **How do you categorize your work modes?**
   - Not VS Code's modes, but YOUR modes
   - Time-based? Task-based? Market-based?

2. **What information importance shifts with context?**
   - Same panel critical at 3:30 PM, irrelevant at 10 AM

3. **How do you want to describe needs?**
   - Information types: "prices", "logs", "code"
   - Relationships: "compare", "monitor", "edit"
   - Priorities: "must see", "might need", "available"

4. **What movement patterns repeat?**
   - Could these become single commands?

5. **What mental groupings make sense?**
   - "All butterfly-related"
   - "All real-time"
   - "All analysis"

## Acceptance Tests
1. User says "Trading stance" → IDE configures automatically
2. User says "Show me butterfly context" → All related files/terminals appear
3. User says "Where was I yesterday at close?" → Context restored
4. Zero VS Code terminology needed in daily use

## Related Context
- User is retired .NET developer learning modern patterns
- Deep domain knowledge but limited current IDE mastery
- Need for rapid context switching during market hours
- Preference for semantic rather than mechanical commands

## Labels
`ux-design`, `vocabulary`, `cognitive-mapping`, `exploration-needed`
