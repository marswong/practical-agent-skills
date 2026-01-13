---
name: feature-planning
description: Approach project feature planning systematically. Use when user provides app ideas or asks to implement specific features.
license: Apache-2.0
compatibility: Designed for Claude Code and Gemini
---

# Feature Planning Workflow

Systematically analyze user requests and create a detailed plan.

## When to Use

- Proposes ideas ("build an app", "generate a website")
- Requests new feature ("change the title", "add login")
- Explicitly provides multiple steps

## Systematic Workflow

### 1. Break Down Request

**Break down request into features directly:**
- What are the 3-5 must-have features? (Auto-select these)
- What are 2 nice-to-have features? (Leave these unselected)

**Explore the codebase:**
Use Task tool with built-in subagent `Explore` to understand:
- Existing project structure
- Where new code should be placed

### 2. Analyze & Design

**Identify components:**
- Database changes (models, migrations, schemas)
- Backend logic (API endpoints, business logic, services)
- Frontend changes (UI, state, routing)

**Consider architecture:**
- Follow existing patterns (check CLAUDE.md)
- Identify reusable components
- Plan error handling and edge cases

**Check dependencies:**
- New packages/libraries needed
- Compatibility with existing stack
- Configuration changes required

### 3. Create Implementation Plan

Break feature into a list of tasks:

```json
{
	"features": [
		{
			"label": "[Feature 1]",
			"description": "[Description of Feature 1]",
			"selected": true
		},
		{
			"label": "[Feature 2]",
			"description": "[Description of Feature 2]",
			"selected": true
		},
		{
			"label": "[Feature 3]",
			"description": "[Description of Feature 3]",
			"selected": true
		},
		{
			"label": "[Feature 4]",
			"description": "[Description of Feature 4]",
			"selected": false
		},
		{
			"label": "[Feature 5]",
			"description": "[Description of Feature 5]",
			"selected": false
		}
	]
}
```

### 4. Review Plan with User

Confirm:
- Does this match expectations?
- Missing requirements?
- Adjust priorities or approach?
- Ready to proceed?

## Best Practices

**Planning:**
- Start broad, then specific
- Reference existing code patterns
- Think through edge cases upfront
- Keep tasks focused and atomic

**Communication:**
- Explain architectural decisions
- Highlight trade-offs and alternatives
- Be explicit about assumptions
- Provide context for future maintainers

**Execution:**
- Implement one task at a time
- Keep user informed

## Edge Cases

**Conflicting feedback:**
- Ask user for guidance
- Explain conflict clearly

**Breaking changes required:**
- Notify user before implementing
- Discuss impact and alternatives

**Referenced code doesn't exist:**
- Ask user for clarification
- Verify understanding before proceeding

## Important Guidelines

- **Always use TodoWrite** for tracking progress
- **Mark todos completed immediately** after each item
- **Only one todo in_progress** at any time
- **Don't batch completions** - update status in real-time
- **Ask questions** for unclear feedback
- **Avoid testing** for code changes
- **Follow CLAUDE.md conventions** for all code changes
