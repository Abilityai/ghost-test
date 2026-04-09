---
name: repurpose
description: Turn one idea or piece of content into posts for multiple platforms — each adapted to the platform's format and audience
allowed-tools: Read, Write, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Repurpose

Take one idea, article, or piece of content and turn it into platform-specific posts for all your platforms.

## Process

### Step 1: Load Voice Profile

Read `voice-profile.md`. Extract the list of platforms and their guidelines.

### Step 2: Get Source Content

If the user didn't provide content, ask:

Use AskUserQuestion:
- **Question:** "What's the source content to repurpose?"
- **Header:** "Source"
- **Options:**
  1. **An idea** — I'll describe a topic or angle
  2. **Existing content** — I'll paste or point to something I've already written
  3. **From library** — Pick from my content library

If "From library": read `content-library.yaml` and show recent entries for selection.

### Step 3: Select Platforms

Use AskUserQuestion:
- **Question:** "Which platforms should I create content for?"
- **Header:** "Platforms"
- **multiSelect: true**
- **Options:**
  1. Twitter/X
  2. LinkedIn
  3. Blog
- Default: all platforms selected

### Step 4: Generate Content

For each selected platform, generate a platform-specific version:

1. Read the platform guidelines from the voice profile
2. Adapt the core idea to the platform's format, length, and tone
3. Use a different hook type (from the 3S+2F framework) for each platform where possible — variety prevents repetition
4. Tag each with content pillar

**Output format:**

```
## Repurposed Content: [topic summary]

Source: [idea/content description]
Pillar: [content pillar]

---

### Twitter/X
**Hook type:** [type]
[content]
(X characters)

---

### LinkedIn
**Hook type:** [type]
[content]
(X words)

---

### Blog
**Hook type:** [type]
[content]
(X words)
```

### Step 5: Save to Library

Ask if the user wants to save all generated content to the library:
- **Question:** "Save all to content library?"
- **Header:** "Save"
- **Options:**
  1. **Save all as drafts** — Add all posts to content-library.yaml
  2. **Save some** — Let me pick which ones
  3. **Don't save** — Just showing me options

Update `content-library.yaml` for saved entries.

## Outputs

- Platform-specific content for each selected platform
- Optional: entries added to `content-library.yaml`
