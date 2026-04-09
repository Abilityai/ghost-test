---
name: write
description: Write a post for any platform in your brand voice. Reads your voice profile and produces platform-specific content.
allowed-tools: Read, Write, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Write

Create a single piece of content for a specific platform, written in your brand voice.

## Process

### Step 1: Load Voice Profile

Read `voice-profile.md` from the agent root directory. This is mandatory — never write content without reading the voice profile first.

### Step 2: Get Parameters

If the user didn't specify, ask with AskUserQuestion:

**Platform** (if not specified):
- **Question:** "Which platform is this for?"
- **Header:** "Platform"
- **Options:**
  1. Twitter/X
  2. LinkedIn
  3. Blog

**Topic** (if not specified):
- **Question:** "What's the topic or idea for this post?"
- **Header:** "Topic"
- **Options:**
  1. AI & Agents
  2. Developer Tools & Workflows
  3. Software Engineering
  4. Custom topic

### Step 3: Write Content

Write the content following these rules:
1. Match the tone characteristics from the voice profile exactly
2. Follow the platform-specific guidelines for the selected platform
3. Respect all anti-patterns (the DON'T list)
4. Tag with the appropriate content pillar
5. Use the hook framework (3S+2F) for the opening

**Output format:**

```
## [Platform] Post

**Pillar:** [content pillar]
**Hook type:** [scary/strange/sexy/free_value/familiar]

---

[The content itself]

---

**Word count:** [count]
**Character count:** [count] [note if near platform limit]
```

### Step 4: Offer Next Steps

After showing the content, ask:
- **Question:** "What would you like to do with this?"
- **Header:** "Next"
- **Options:**
  1. **Looks good** — Save to content library as "draft"
  2. **Revise** — Adjust tone, length, or angle
  3. **Repurpose** — Turn this into posts for other platforms too
  4. **Discard** — Start over

If saving, update `content-library.yaml` with the new entry.

## Outputs

- Platform-specific content in the user's brand voice
- Optional: entry added to `content-library.yaml`
