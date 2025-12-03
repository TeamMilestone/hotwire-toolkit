# Hotwire Toolkit Architecture

This document describes the architecture and design decisions of the Hotwire Toolkit plugin.

## Overview

Hotwire Toolkit is a comprehensive Claude Code plugin that provides commands, agents, and skills for Hotwire and Hotwire Native development. The plugin follows Claude Code's plugin architecture with a focus on progressive enhancement and web-first development.

## Design Philosophy

### 1. Integrated Approach

We chose to create a single integrated plugin rather than separating Hotwire web and Hotwire Native:

**Rationale**:
- Hotwire Native is an extension of Hotwire web, not a separate technology
- Natural learning progression: web → mobile
- Shared knowledge base (Turbo, Stimulus concepts)
- Single installation convenience
- Skills progressive loading handles size concerns

### 2. Progressive Disclosure

Information is layered to provide exactly what users need, when they need it:

```
Commands (Quick Actions)
    ↓
Skills (Knowledge - Auto-loaded)
    ↓
Agents (Deep Analysis)
```

### 3. Web-First Philosophy

All features prioritize web functionality with mobile as an enhancement:

1. **Level 1**: Pure Hotwire web (works everywhere)
2. **Level 2**: Path Configuration (mobile navigation)
3. **Level 3**: Bridge Components (native features)
4. **Level 4**: Native Screens (performance-critical)

## Component Architecture

### Commands

Commands provide immediate, executable actions.

**Structure**:
```
commands/
├── init-turbo.md          # Project initialization
├── init-native.md         # Mobile setup
├── add-frame.md           # Add Turbo Frames
└── create-bridge.md       # Generate Bridge Components
```

**Design Pattern**:
```markdown
---
name: command-name
description: What it does
allowed-tools: Tools it can use
---

# Command Title

## Context
- Dynamic info: !`shell command`
- Arguments: $ARGUMENTS[0]

## Your Task
Step-by-step instructions for Claude

## Best Practices
Guidelines to follow
```

**Key Features**:
- Use `$ARGUMENTS` for user input
- Use `!`backtick`` for runtime context
- `allowed-tools` restricts available operations
- Markdown body is Claude's instruction

### Agents

Agents autonomously handle complex, multi-step tasks.

**Structure**:
```
agents/
├── turbo-analyzer.md      # Code analysis & optimization
└── native-converter.md    # Native feature conversion
```

**Design Pattern**:
```markdown
---
name: agent-name
description: When to use with <example> blocks
model: sonnet
color: blue
tools: ["Read", "Glob", "Grep"]
---

# Agent System Prompt

You are a [specialist]...

## Your Process
1. Step one
2. Step two
...

## Output Format
[Detailed format specification]
```

**Key Features**:
- `<example>` blocks in description for triggering
- Specific tools list for focused capability
- Detailed process instructions
- Expected output format

### Skills

Skills provide expert knowledge that auto-loads based on user questions.

**Structure**:
```
skills/
├── hotwire-fundamentals/
│   └── SKILL.md           # Basics (~4,000 words)
├── turbo-stimulus/
│   └── SKILL.md           # Advanced (~5,000 words)
└── hotwire-native/
    └── SKILL.md           # Mobile (~6,500 words)
```

**Design Pattern**:
```markdown
---
name: skill-name
description: Trigger phrases: "keyword1", "keyword2"...
version: 1.0.0
---

# Skill Title

## Overview
[What this skill covers]

## Core Concepts
[Key concepts with examples]

## Patterns
[Common usage patterns]

## Best Practices
[Guidelines]
```

**Trigger Mechanism**:
1. User asks question with trigger phrase
2. Claude Code matches keywords in `description`
3. SKILL.md content loaded to conversation context
4. Claude references skill knowledge in response

**Content Strategy**:
- Self-contained: SKILL.md should be complete
- Target: 1,500-2,000 words (expandable to ~7,000)
- Examples: Always include working code
- Progressive: Basic → Advanced within skill
- Cross-reference: Link to other skills when relevant

## Integration Points

### Commands ↔ Skills

Commands can reference skills for context:

```markdown
## After Setup

For more information about Turbo Frames, ask:
"How do Turbo Frames work?"
(This will trigger the hotwire-fundamentals skill)
```

### Agents ↔ Skills

Agents benefit from skills being loaded:

```
User: "Analyze my app for optimization"
  ↓
turbo-analyzer agent activates
  ↓
If user previously asked about Turbo,
hotwire-fundamentals already in context
  ↓
Agent produces more contextual recommendations
```

### Commands ↔ Agents

Commands for quick tasks, agents for analysis:

```
/hotwire:init-turbo rails        ← Quick setup
"Analyze my Turbo usage"         ← Deep analysis
/hotwire:add-frame [file]        ← Implement suggestion
```

## Information Flow

### Scenario 1: New User Learning

```
1. User: "What is Hotwire?"
   → hotwire-fundamentals skill loads
   → Claude explains basics

2. User: /hotwire:init-turbo rails
   → Command executes
   → Project initialized

3. User: "How do I add frames?"
   → Skill already loaded (or reloads)
   → Claude provides detailed guidance

4. User: /hotwire:add-frame app/views/posts/show.html.erb comments
   → Command executes with context
```

### Scenario 2: Experienced User Optimizing

```
1. User: "Analyze my app for Turbo opportunities"
   → turbo-analyzer agent activates
   → Scans codebase
   → Provides prioritized report

2. User: "How do I implement optimistic UI?"
   → turbo-stimulus skill loads
   → Claude explains pattern

3. User: /hotwire:add-frame [location based on analysis]
   → Command implements optimization
```

### Scenario 3: Mobile Development

```
1. User: "How do I add mobile apps?"
   → hotwire-native skill loads
   → Claude explains options

2. User: /hotwire:init-native ios
   → Command sets up iOS project
   → Creates required files

3. User: "What native features should I add?"
   → native-converter agent activates
   → Analyzes web app
   → Suggests bridge components

4. User: /hotwire:create-bridge camera ios
   → Command generates complete code
   → Web + Native implementation
```

## Design Decisions

### Why Integrated Plugin?

**Decision**: Single plugin for Hotwire web + Hotwire Native

**Alternatives Considered**:
1. Separate plugins (hotwire-web, hotwire-native)
2. Minimal core + extensions

**Reasoning**:
- Hotwire Native requires understanding Hotwire web
- Users naturally progress from web to mobile
- Skills can handle large knowledge base efficiently
- Single installation better UX
- Shared concepts (Turbo, Stimulus)

### Why These Commands?

**Selected Commands**:
- `init-turbo`: Most common starting point
- `init-native`: Second most common need
- `add-frame`: Most frequent modification
- `create-bridge`: Most complex, benefits from automation

**Not Included** (Why):
- `add-stream`: Less common, can be explained via skill
- `create-controller`: Simple enough without command
- `deploy`: Too project-specific

### Why These Agents?

**turbo-analyzer**:
- Complex task (scan entire codebase)
- Requires judgment (prioritization)
- Multi-step (exploration → analysis → report)

**native-converter**:
- Complex code generation (3 languages)
- Requires platform knowledge
- Multi-file output

**Not Included**:
- `hotwire-migrator`: Too project-specific
- `test-generator`: Better as future addition

### Skill Content Strategy

**Size Guidelines**:
- Fundamentals: ~4,000 words (comprehensive basics)
- Advanced: ~5,000 words (patterns + examples)
- Native: ~6,500 words (two platforms + setup)

**Why These Sizes?**:
- Small enough for quick loading
- Large enough to be self-contained
- Can expand with references/ folders later

## Technical Constraints

### Claude Code Plugin System

**Constraints**:
1. Commands must be markdown with YAML frontmatter
2. Agents need `<example>` blocks for triggering
3. Skills trigger on keyword matching
4. No server-side execution

**How We Work Within Them**:
- Commands use `!`backtick`` for runtime context
- Agents provide detailed examples in description
- Skills use diverse trigger phrases
- Generate all code Claude-side

### Token Limits

**Challenge**: Large skills could exceed context

**Solution**:
- Keep SKILL.md focused and dense
- Use references/ for extended content
- Progressive disclosure (basic → advanced)
- Cross-reference other skills

## File Organization

```
hotwire-toolkit/
├── .claude-plugin/
│   └── plugin.json           # Metadata, version
├── commands/                 # Quick actions
│   └── *.md                  # Command definitions
├── agents/                   # Deep analysis
│   └── *.md                  # Agent definitions
├── skills/                   # Knowledge base
│   └── skill-name/
│       ├── SKILL.md          # Core content
│       ├── references/       # (Future) Extended docs
│       └── examples/         # (Future) Code samples
├── templates/                # (Future) Code templates
├── docs/                     # Plugin documentation
│   ├── ARCHITECTURE.md       # This file
│   ├── COMMANDS.md           # Command guide
│   ├── AGENTS.md             # Agent guide
│   ├── SKILLS.md             # Skill guide
│   └── DEVELOPMENT.md        # Dev guide
└── README.md                 # User documentation
```

## Extension Points

### Adding New Commands

1. Create `commands/new-command.md`
2. Follow command pattern (YAML + Markdown)
3. Add to README
4. Consider skill integration

### Adding New Agents

1. Create `agents/new-agent.md`
2. Include trigger examples
3. Define tool requirements
4. Document output format

### Adding New Skills

1. Create `skills/new-skill/SKILL.md`
2. Define trigger phrases (diverse!)
3. Write self-contained guide (~2,000 words)
4. Cross-reference related skills

### Adding References

```
skills/skill-name/
├── SKILL.md
├── references/
│   ├── advanced-patterns.md
│   └── api-reference.md
└── examples/
    └── complete-example.js
```

Reference from SKILL.md:
```markdown
For advanced patterns, see `references/advanced-patterns.md`
```

Claude can read these files when users ask deeper questions.

## Future Considerations

### Potential Additions

**Commands**:
- `/hotwire:add-stream` - Add Turbo Streams
- `/hotwire:stimulus` - Generate Stimulus controllers
- `/hotwire:test` - Generate tests

**Agents**:
- `hotwire-migrator` - Migrate legacy apps
- `performance-analyzer` - Analyze performance

**Skills**:
- `hotwire-testing` - Testing strategies
- `hotwire-deployment` - Deployment guides

### MCP Integration

Potential `.mcp.json` integrations:
- GitHub API for issue/PR management
- Documentation search service
- Code formatter service

### Template System

Add `templates/` with:
- Bridge Component templates
- Stimulus controller templates
- Path Configuration templates
- Test templates

## Versioning Strategy

**Current**: v1.0.0

**Semantic Versioning**:
- **Major**: Breaking changes to commands/agents
- **Minor**: New commands/agents/skills
- **Patch**: Bug fixes, doc updates

**Compatibility**:
- Commands should remain backward compatible
- Skills can expand without breaking
- Agents can evolve output format (document changes)

## Conclusion

Hotwire Toolkit is designed as a cohesive system where commands, agents, and skills work together to provide comprehensive support for Hotwire development. The integrated approach with progressive enhancement mirrors Hotwire's own philosophy and provides the best user experience.
