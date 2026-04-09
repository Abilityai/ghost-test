---
name: onboarding
description: Track your setup progress — shows what's done, what's next, and walks you through each step
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-04-09
  author: ghostwriter
---

# Onboarding

Track and continue your setup progress. This skill reads `onboarding.json`, shows your current status, and walks you through the next incomplete step.

## Process

### Step 1: Load State

Read `onboarding.json` from the agent root directory. If it doesn't exist, inform the user that onboarding is complete or the file was removed.

### Step 2: Show Progress

Display a checklist grouped by phase:

```
## Ghostwriter — Setup Progress

### Phase 1: Local Setup  ← current
- [ ] Review and refine your voice profile (/set-voice)
- [ ] Write your first post (/write)
- [ ] Install plugins (playbook-builder, trinity-onboard)

### Phase 2: Trinity Deployment
- [ ] Deploy to Trinity
- [ ] Sync credentials to remote
- [ ] Run a skill remotely

### Phase 3: Schedules
- [ ] Set up scheduled tasks
- [ ] Verify first scheduled execution

**Progress: 0/8 complete**
```

### Step 3: Guide Next Step

Identify the first incomplete step in the current phase. Provide specific guidance:

**For `voice_reviewed`:**
- Show a summary of the current voice profile (read `voice-profile.md`)
- Ask: "Does this sound like you? Run `/set-voice` to adjust, or confirm it's good."
- After user confirms or adjusts, mark done.

**For `first_post`:**
- Tell the user: "Let's write your first post! Run `/write` and pick a platform and topic."
- After they complete a post, mark done.

**For `plugins_installed`:**
- Run the install commands:
  ```
  /plugin install playbook-builder@abilityai
  /plugin install trinity-onboard@abilityai
  ```
- Run each via Bash. Note successes and failures.
- After all attempted, mark done.

**For `onboarded` (Trinity phase):**
- Tell user to run `/trinity-onboard` or `trinity deploy .` from terminal.
- After completion, mark done and advance phase.

**For `credentials_synced`:**
- Tell user to run `/credential-sync push`.
- After completion, mark done.

**For `first_remote_run`:**
- Tell user to run `/trinity-remote write`.
- After completion, mark done and advance phase.

**For `schedules_configured`:**
- Tell user to run `/trinity-schedules`.
- Suggest scheduling `/update-dashboard` every 6 hours.
- After completion, mark done.

**For `first_scheduled_run`:**
- Tell user to check `/trinity-schedules` for execution confirmation.
- After verified, mark done.

### Step 4: Update State

After each step is completed, update `onboarding.json`:
- Set the step's `done` to `true`
- If all steps in current phase are done, advance `phase` to the next phase
- If all phases complete, congratulate the user

### Step 5: Phase Transitions

**Local → Trinity:**
```
## Local Setup Complete!

Your ghostwriter agent is fully configured and writing in your voice.

Ready for the next level? Trinity gives you:
- Remote execution (run skills from anywhere)
- Scheduling (automate recurring content generation)
- Multi-agent coordination

Run /onboarding again when you're ready to set up Trinity.
```

**Trinity → Schedules:**
```
## Trinity Deployment Complete!

Your ghostwriter is live on Trinity. Now let's set up automation.

Run /onboarding to configure scheduled tasks.
```

**All Complete:**
```
## Onboarding Complete!

Your ghostwriter agent is fully set up:
- Voice profile configured
- First content written
- Deployed to Trinity
- Schedules running

You're all set. The onboarding.json file can be kept as a record or deleted.
```

## Outputs

- Updated `onboarding.json` with progress
- Step-by-step guidance for the current task
- Phase transition messages at milestones
