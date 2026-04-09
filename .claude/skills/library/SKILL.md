---
name: library
description: Track your content pipeline — view, add, update, and filter content pieces by status, platform, and pillar
allowed-tools: Read, Write, Edit, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Library

Manage your content pipeline. Track pieces from idea through draft, review, and posted status.

## Process

### Step 1: Load Library

Read `content-library.yaml`. If it doesn't exist, create an empty one:

```yaml
# Content Library
# Managed by /library skill
entries: []
```

### Step 2: Determine Action

Use AskUserQuestion:
- **Question:** "What would you like to do?"
- **Header:** "Action"
- **Options:**
  1. **View pipeline** — See all content by status
  2. **Add entry** — Track a new piece of content
  3. **Update status** — Move a piece to the next stage
  4. **Filter** — Find content by platform, pillar, or status

### Step 3: Execute Action

**View pipeline:**
Display content grouped by status:

```
## Content Pipeline

### Ideas (X)
- [title] — [pillar] — [platform]

### Drafts (X)
- [title] — [pillar] — [platform] — created [date]

### In Review (X)
- [title] — [pillar] — [platform] — created [date]

### Posted (X)
- [title] — [pillar] — [platform] — posted [date]

**Total: X pieces | X drafts ready for review**
```

**Add entry:**
Ask for title, platform, pillar, and optional notes. Add to library with status "idea" and today's date.

**Update status:**
Show entries in current status, let user pick one, advance to next status:
- idea → draft → review → posted

**Filter:**
Ask by what dimension (platform, pillar, status, date range), then show matching entries.

### Step 4: Save

Write updated `content-library.yaml` after any changes.

## Outputs

- Content pipeline view
- Updated `content-library.yaml`
