# Development Guide

This guide is for developers who want to contribute to or modify the Hotwire Toolkit plugin.

## Project Structure

```
hotwire-toolkit/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── commands/                    # Executable commands
├── agents/                      # Autonomous agents
├── skills/                      # Auto-loading knowledge
├── templates/                   # Code templates (future)
├── docs/                        # Documentation
│   ├── ARCHITECTURE.md
│   ├── DEVELOPMENT.md          # This file
│   ├── COMMANDS.md
│   ├── AGENTS.md
│   └── SKILLS.md
└── README.md
```

## Development Setup

### Prerequisites

- Claude Code installed
- Git
- Text editor (VS Code, Vim, etc.)
- Basic knowledge of:
  - Hotwire (Turbo, Stimulus)
  - Hotwire Native (iOS/Android)
  - Claude Code plugin system

### Local Development

1. **Clone the repository**:
```bash
git clone https://github.com/teammilestone/hotwire-toolkit.git
cd hotwire-toolkit
```

2. **Install locally** (for testing):
```bash
# Option 1: Install from local directory
/plugin install file:///path/to/hotwire-toolkit

# Option 2: Symlink to Claude Code plugins directory
# (Check Claude Code docs for exact location)
```

3. **Make changes**:
```bash
# Edit commands, agents, or skills
vim commands/new-command.md
```

4. **Test**:
```bash
# Reload plugin in Claude Code
/plugin reload hotwire-toolkit

# Test your changes
/hotwire:your-command
```

## Writing Commands

### Command Template

```markdown
---
name: command-name
description: Brief description (used in /help)
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Command Title

Brief explanation of what this command does.

## Context

Gather runtime information:

- Current directory: !`pwd`
- Argument 1: $ARGUMENTS[0]
- Argument 2: $ARGUMENTS[1]
- File exists check: !`ls target-file 2>/dev/null || echo "Not found"`

## Your Task

Provide clear, step-by-step instructions for Claude:

### Step 1: Title
Detailed instructions...

### Step 2: Title
More instructions...

## Best Practices

List guidelines Claude should follow:
- Guideline 1
- Guideline 2

## After Completion

Tell the user what was done and next steps:
1. What was created/modified
2. How to use it
3. Where to learn more
```

### Command Best Practices

1. **Use Dynamic Context**:
```markdown
- Current git status: !`git status --short`
- Existing files: !`ls app/javascript/controllers/*.js`
```

2. **Validate Arguments**:
```markdown
## Context
- Platform: $ARGUMENTS[0] (must be: ios, android, or both)

## Your Task
First, validate that $ARGUMENTS[0] is one of: ios, android, both.
If not, explain the correct usage.
```

3. **Provide Examples**:
```markdown
## Example Output

After running this command, you should have:

```javascript
// Generated file
export default class extends Controller {
  // ...
}
```
```

4. **Error Handling**:
```markdown
## Your Task

1. Check if file exists
2. If not, ask user to confirm file path
3. If yes, proceed with modification
```

5. **Cross-Reference Skills**:
```markdown
## Learn More

For more information about Turbo Frames, ask:
"How do Turbo Frames work?"

This will load the hotwire-fundamentals skill.
```

## Writing Agents

### Agent Template

```markdown
---
name: agent-name
description: Use this agent when the user asks to "trigger phrase 1", "trigger phrase 2", or needs [explanation]. Examples:

<example>
Context: [Situation]
user: "[Exact user query]"
assistant: "I'll use the [agent-name] agent."
</example>

<example>
Context: [Another situation]
user: "[Another query]"
assistant: "Let me analyze with [agent-name]."
</example>

model: sonnet
color: blue
tools: ["Read", "Glob", "Grep", "Write"]
---

# Agent Title

You are a [role]. Your goal is to [objective].

## Your Process

### 1. Step One Title

Detailed instructions for first step...

### 2. Step Two Title

Detailed instructions for second step...

## Analysis Guidelines

1. **Guideline 1**: Explanation
2. **Guideline 2**: Explanation

## Output Format

Provide a report in this format:

```markdown
# Report Title

## Summary
[High-level findings]

## Details
[Detailed analysis]

## Recommendations
[Prioritized suggestions]
```

## Important Notes

- Note 1
- Note 2
```

### Agent Best Practices

1. **Rich Examples**:
```markdown
description: Use this agent when... Examples:

<example>
Context: User has slow page loads
user: "My app is slow, can you analyze it?"
assistant: "I'll use the performance-analyzer agent."
</example>

<example>
Context: User wants to optimize
user: "Find optimization opportunities"
assistant: "Let me run performance-analyzer."
</example>
```

2. **Clear Process**:
```markdown
## Your Process

### 1. Exploration (5 minutes)
- Use Glob to find relevant files
- Use Grep to search for patterns
- Use Read to examine key files

### 2. Analysis (10 minutes)
- Identify issues
- Prioritize by impact

### 3. Report Generation (5 minutes)
- Format findings
- Provide code examples
```

3. **Structured Output**:
```markdown
## Output Format

Always structure your output as:

```markdown
# Analysis Report

## Executive Summary
[3-5 bullet points]

## High Priority Issues
### Issue 1: Title
- **Problem**: What's wrong
- **Impact**: Why it matters
- **Solution**: How to fix
- **Code**: Example

## Medium Priority
...
```
```

4. **Tool Usage**:
```markdown
tools: ["Read", "Glob", "Grep"]

# In system prompt:
Use Glob to find files matching patterns.
Use Grep to search file contents.
Use Read to examine specific files.
DO NOT use Write - this is analysis only.
```

## Writing Skills

### Skill Template

```markdown
---
name: skill-name
description: This skill should be used when the user asks about "keyword 1", "phrase 2", "concept 3", "pattern 4", or needs guidance on [topic]. Use diverse phrases and synonyms for better matching.
version: 1.0.0
---

# Skill Title

## Overview

1-2 paragraphs explaining what this skill covers and why it's useful.

## Core Concepts

### Concept 1: Title

Explanation with examples...

```javascript
// Code example
```

### Concept 2: Title

More explanation...

## Common Patterns

### Pattern 1: Title

```html
<!-- Example -->
```

When to use: ...

### Pattern 2: Title

Another pattern...

## Best Practices

1. **Practice 1**: Explanation
2. **Practice 2**: Explanation

## Troubleshooting

### Issue: Title
**Problem**: Description
**Solution**: How to fix

## Quick Reference

| Need | Solution | Syntax |
|------|----------|--------|
| X | Y | `code` |

## Next Steps

- Related skill: skill-name
- Command: /command-name
- Learn more: [Topic]
```

### Skill Best Practices

1. **Diverse Trigger Phrases**:
```markdown
description: This skill should be used when the user asks about "turbo frames", "partial page updates", "frame navigation", "lazy loading frames", "turbo-frame tag", "frame id matching", or mentions frame-related concepts.
```

Include:
- Exact terms ("turbo frames")
- Natural variations ("partial page updates")
- Technical terms ("turbo-frame tag")
- Related concepts ("lazy loading")
- Question forms ("how do frames work")

2. **Self-Contained Content**:

Each skill should be usable on its own:
- Don't assume other skills are loaded
- Provide complete explanations
- Include all necessary examples
- Define terms before using them

3. **Progressive Complexity**:

```markdown
## Basic Usage (Start Simple)
Simple example...

## Intermediate Patterns (Build Up)
More complex example...

## Advanced Techniques (Expert Level)
Complex patterns...
```

4. **Rich Examples**:

```markdown
### Example: Real-Time Comments

**Scenario**: Blog post with live comments

**Code**:
```html
<!-- HTML -->
<div id="comments">
  <!-- Comments here -->
</div>
```

```ruby
# Rails Controller
def create
  @comment = Comment.create!(comment_params)
  # Broadcast to subscribers
end
```

**Result**: New comments appear instantly for all users.
```

5. **Cross-References**:

```markdown
## Related Topics

- For advanced patterns, see **turbo-stimulus** skill
- For mobile integration, see **hotwire-native** skill
- Use `/hotwire:add-frame` command to add frames
```

## Testing

### Manual Testing

1. **Test Commands**:
```bash
# Start Claude Code
claude-code

# Load plugin
/plugin install file:///path/to/hotwire-toolkit

# Test command
/hotwire:init-turbo rails

# Verify output
ls -la
```

2. **Test Agents**:
```bash
# Trigger agent
"Analyze my app for Turbo optimization opportunities"

# Verify agent activates
# Check output quality
```

3. **Test Skills**:
```bash
# Ask question with trigger phrase
"How do Turbo Frames work?"

# Verify skill loads (check Claude's response quality)
# Try different trigger phrases
"What are turbo frames?"
"Explain partial page updates"
```

### Validation Checklist

**Commands**:
- [ ] YAML frontmatter valid
- [ ] `name` field present
- [ ] `description` field present
- [ ] `allowed-tools` specified
- [ ] Markdown body complete
- [ ] Examples included
- [ ] Error handling described

**Agents**:
- [ ] YAML frontmatter valid
- [ ] `<example>` blocks present (minimum 2)
- [ ] `model` specified
- [ ] `color` specified
- [ ] `tools` list present
- [ ] Process clearly defined
- [ ] Output format specified

**Skills**:
- [ ] YAML frontmatter valid
- [ ] Diverse trigger phrases (10+)
- [ ] Content self-contained
- [ ] Examples included
- [ ] 1,500-2,000 words minimum
- [ ] Progressive complexity
- [ ] Cross-references added

## Versioning

### Semantic Versioning

Follow [SemVer](https://semver.org/):

- **Major** (1.0.0 → 2.0.0): Breaking changes
  - Command signature changes
  - Agent output format changes
  - Removing features

- **Minor** (1.0.0 → 1.1.0): New features
  - New commands
  - New agents
  - New skills
  - Expanding existing content

- **Patch** (1.0.0 → 1.0.1): Bug fixes
  - Documentation updates
  - Typo fixes
  - Clarifications
  - Example improvements

### Updating Version

1. **Update `plugin.json`**:
```json
{
  "version": "1.1.0"
}
```

2. **Update skill versions** (if modified):
```markdown
---
version: 1.1.0
---
```

3. **Create Git tag**:
```bash
git tag v1.1.0
git push origin v1.1.0
```

4. **Update CHANGELOG**:
```markdown
## [1.1.0] - 2025-01-15

### Added
- New command: `/hotwire:add-stream`
- New skill: hotwire-testing

### Changed
- Expanded hotwire-native skill with more examples

### Fixed
- Typo in turbo-analyzer output
```

## Contributing

### Contribution Workflow

1. **Fork the repository**
2. **Create a feature branch**:
```bash
git checkout -b feature/new-command
```

3. **Make changes**:
- Follow templates above
- Add documentation
- Test thoroughly

4. **Commit**:
```bash
git add .
git commit -m "Add new command: /hotwire:add-stream

- Adds Turbo Stream functionality
- Includes examples for append/prepend/replace
- Updates README with usage
"
```

5. **Push and create PR**:
```bash
git push origin feature/new-command
# Create Pull Request on GitHub
```

### Pull Request Guidelines

**PR Title Format**:
```
[type]: Brief description

Examples:
feat: Add hotwire:add-stream command
fix: Correct turbo-analyzer priority logic
docs: Improve bridge component examples
```

**PR Description**:
```markdown
## What
Brief description of changes

## Why
Reason for changes

## Testing
How you tested this

## Checklist
- [ ] Documentation updated
- [ ] Examples included
- [ ] Tested locally
- [ ] No breaking changes (or documented)
```

## Common Issues

### Command Not Showing in /help

**Problem**: New command not appearing

**Solution**:
1. Check `plugin.json` version updated
2. Reload plugin: `/plugin reload hotwire-toolkit`
3. Check YAML frontmatter syntax

### Agent Not Triggering

**Problem**: Agent doesn't activate when expected

**Solution**:
1. Add more diverse `<example>` blocks
2. Check trigger phrases in description
3. Test exact phrases from examples

### Skill Not Loading

**Problem**: Skill doesn't seem to affect responses

**Solution**:
1. Add more trigger phrases to description
2. Use exact trigger phrases in question
3. Check SKILL.md is in correct location

## Resources

- [Claude Code Plugin Docs](https://code.claude.com/docs/plugins)
- [Hotwire Documentation](https://hotwired.dev/)
- [Hotwire Native iOS](https://github.com/hotwired/hotwire-native-ios)
- [Hotwire Native Android](https://github.com/hotwired/hotwire-native-android)

## Getting Help

- **GitHub Issues**: Report bugs or request features
- **Discussions**: Ask questions or share ideas
- **Discord**: Join Hotwire community

## License

MIT - See LICENSE file for details
