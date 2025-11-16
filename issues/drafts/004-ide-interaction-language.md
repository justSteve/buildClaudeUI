# Issue: IDE Interaction Language and Context-Aware Workspace Management

## Problem Statement
There's a fundamental vocabulary mismatch between how I think about my work ("I need to watch price action while coding the scanner") and how VSCode organizes its UI (EditorGroup.1, Panel.Terminal.2). This creates translation friction where every intention must be mapped through multiple conceptual layers before the IDE responds appropriately.

## User Story
As a developer with domain-specific mental models, I need to express my workspace needs in my own vocabulary and have the IDE automatically translate that into appropriate viewport configurations, panel arrangements, and tool activations.

## Success Criteria
- [ ] Defined vocabulary for work modes (exploration/construction/diagnosis/operation)
- [ ] Context-aware workspace switching based on project state
- [ ] Attention-based hierarchy (primary/peripheral/context/interrupt)
- [ ] Temporal organization overlay on spatial layout
- [ ] Activity-based file grouping (not just file-tree based)
- [ ] State persistence across context switches
- [ ] Natural language command mapping

## Technical Requirements
### Cognitive Mode Definitions
```typescript
interface WorkMode {
  exploration: ViewportConfig;  // "Show me what's possible"
  construction: ViewportConfig; // "I'm building X"
  diagnosis: ViewportConfig;    // "Why isn't this working?"
  operation: ViewportConfig;    // "Run and monitor"
}
```

### Attention Architecture
- **Primary Focus**: Active editor, maximized
- **Peripheral Awareness**: Status monitors, small but visible
- **Context Retention**: Recently used, easily recoverable
- **Interrupt Handling**: Notifications, non-modal

### State Persistence System
- Workspace snapshots per activity
- Scroll position memory
- Search term history
- Terminal command history per context
- File arrangement memory

### Natural Language Mapping
```
"Trading stance" → Load trading workspace
"Deep debug" → Maximum code visibility
"Review mode" → Diffs and PRs prominent
"Alert posture" → Minimal UI, maximum notifications
```

## Implementation Notes
This is about developing a shared dialect between developer intent and IDE behavior. Less about specific features, more about creating a translation layer that understands domain context.

### Key Concepts to Explore
- Temporal vs spatial organization
- Project state vs IDE state  
- Information hierarchy vs panel democracy
- Activity-based vs file-based navigation

## Priority
🟢 **Medium** - Foundational for long-term productivity

## Labels
`ide`, `cognitive-model`, `developer-experience`, `exploration`

## References
- Discussion thread: Complete mastery of IDE
- Concept: Developing shared dialect for workspace control
- Focus: Exploration over implementation
