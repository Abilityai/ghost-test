---
name: hooks
description: Generate scroll-stopping hooks for a topic using the 3S+2F framework — scary, strange, sexy, free value, familiar
allowed-tools: Read, Write, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Hooks

Generate scroll-stopping opening lines for a topic using the 3S+2F hook framework.

## Process

### Step 1: Load Voice Profile

Read `voice-profile.md`. Extract tone characteristics and content pillars.

### Step 2: Get Topic

If the user didn't specify, ask:

Use AskUserQuestion:
- **Question:** "What topic do you need hooks for?"
- **Header:** "Topic"
- **Options:**
  1. AI & Agents
  2. Developer Tools & Workflows
  3. Software Engineering
  4. Custom topic

### Step 3: Select Platform

Use AskUserQuestion:
- **Question:** "Which platform are these hooks for? (affects length and style)"
- **Header:** "Platform"
- **Options:**
  1. Twitter/X
  2. LinkedIn
  3. Blog
  4. General / all platforms

### Step 4: Generate Hooks

Generate 2 hooks for each of the 5 hook types (10 total), tailored to the topic and platform:

```
## Hooks: [topic]

Platform: [platform]
Voice: [tone summary]

### Scary (loss aversion, urgency)
1. [hook]
2. [hook]

### Strange (counterintuitive, unexpected)
1. [hook]
2. [hook]

### Sexy (aspirational, desirable outcomes)
1. [hook]
2. [hook]

### Free Value (actionable insight given freely)
1. [hook]
2. [hook]

### Familiar (shared experience, relatability)
1. [hook]
2. [hook]
```

### Step 5: Develop a Hook

Ask if the user wants to develop any hook into a full post:
- **Question:** "Want to turn any of these into a full post?"
- **Header:** "Develop"
- **Options:**
  1. **Yes, pick one** — I'll select a hook to develop
  2. **No, just the hooks** — I'm done

If yes, ask which hook number, then invoke the `/write` skill flow with that hook as the opening.

## Outputs

- 10 hooks (2 per hook type) tailored to topic and platform
- Optional: full post developed from a selected hook
