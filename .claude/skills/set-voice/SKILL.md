---
name: set-voice
description: Define or update your brand voice profile — tone, style rules, platform guidelines, and anti-patterns
allowed-tools: Read, Write, Edit, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Set Voice

Define or refine your brand voice profile. This updates `voice-profile.md`, which every writing skill reads before creating content.

## Process

### Step 1: Load Current Profile

Read `voice-profile.md`. If it exists, show a summary:
```
Current voice profile:
- Tone: [summary]
- Platforms: [list]
- Pillars: [list]
- Anti-patterns: [count] rules
```

### Step 2: Determine What to Change

Use AskUserQuestion:
- **Question:** "What would you like to update?"
- **Header:** "Update"
- **Options:**
  1. **Tone** — Adjust how you sound (more casual, more authoritative, etc.)
  2. **Platforms** — Add or remove platforms
  3. **Topics/Pillars** — Change your content focus areas
  4. **Full rewrite** — Start the voice profile from scratch

### Step 3: Gather Changes

Based on selection, ask targeted questions:

**For Tone:** "Describe how you want to sound differently. What's not working about the current tone?"
**For Platforms:** "Which platforms to add or remove?"
**For Pillars:** "What topics should be added, removed, or renamed?"
**For Full rewrite:** Run through all 4 questions again (same as wizard Q1-Q4).

### Step 4: Update Profile

Edit `voice-profile.md` with the changes. Show a before/after diff summary.

### Step 5: Test

Offer to generate a short sample post using the updated voice:
- **Question:** "Want to test the new voice with a quick sample post?"
- **Header:** "Test"
- **Options:**
  1. **Yes** — Generate a short sample
  2. **No** — I'm done

## Outputs

- Updated `voice-profile.md`
- Optional: sample post demonstrating the new voice
