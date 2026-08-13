---
name: skill-recorder-analyzer
description: "Analyze Microsoft Skill Recorder sessions and turn local timelines, events, narration, and keyframes into reusable agent skills."
version: 1.0.0
author: Hermes Agent + Microsoft (prompts adapted from microsoft/skill-recorder)
license: MIT
metadata:
  hermes:
    tags: [skills, agent-skills, screen-recording, automation, productivity]
    related_skills: [hermes-agent, writing-skills]
---

# Skill Recorder Analyzer

Turn a Skill Recorder screen recording into a reusable agent skill.
Based on Microsoft's open-source [skill-recorder](https://github.com/microsoft/skill-recorder) project.

## When to use this skill

- User says "analyze this recording" / "turn this into a skill" / "recorded a session"
- User points you at a Skill Recorder session directory
- User wants to create a SKILL.md from a screen recording

## Prerequisites

The user must have [Skill Recorder](https://github.com/microsoft/skill-recorder) installed and
have recorded at least one session. The recording data is stored locally.

### Finding recordings

On macOS, sessions are at:
```
~/Library/Application Support/skill-recorder/sessions/
```

Or check the env override:
```bash
echo $SKILL_RECORDER_SESSIONS_DIR
```

Each session is a directory containing:
```
session.json      — metadata (id, startedAt, platform)
bundle.json       — segmented timeline (the PRIMARY data source)
events.jsonl      — raw event stream (app switches, URLs, clipboard, commands)
narration.json    — voice narration transcript (if user narrated)
frames/           — extracted screen keyframes (JPEG images)
video.json        — video metadata (if screen video was recorded)
analysis.json     — analysis result (if already analyzed by Copilot)
```

### Listing available sessions

```bash
ls -lt ~/Library/Application\ Support/skill-recorder/sessions/ | head -20
```

Or read session.json from each directory to see dates and durations.

## Analysis Methodology

This is the core methodology adapted from Microsoft's Skill Recorder describer.
Follow it precisely when analyzing a recording.

### Step 1: Read the timeline

Read `bundle.json` first. It contains:
- `session` — metadata (duration, platform)
- `steps[]` — ordered steps with:
  - `app` — which application was focused
  - `titles` — window titles
  - `hosts` / `urls` — browser pages visited
  - `commands` — terminal commands
  - `clipboardCount` — clipboard changes
  - `summary` — one-line label
  - `frames[]` — correlated frame filenames

### Step 2: Read any narration

If `narration.json` exists, read it. The user's spoken words are the most direct
statement of their intent. Anchor your analysis to their narration.

### Step 3: Form a hypothesis about intent

From the apps + URLs + commands + narration, form a hypothesis about what the
user was trying to accomplish.

### Step 4: Read events for details

Read `events.jsonl` for anything unclear — clipboard text, exact URLs, the
sequence of title changes. Filter by event types:
- `app.focus` — app switches
- `browser.url` — page visits
- `clipboard.change` — copied text
- `terminal.command` — shell commands

### Step 5: Look at frames only where ambiguous

If `frames/` exists and has images, view them ONLY where events leave real
ambiguity. Budget ~5 frames for a ~30-60s session.

### Step 6: Cross-correlate signals

Clipboard ↔ terminal ↔ title ↔ URL — confirm each step by matching signals.

### Step 7: Filter against the intent

Once the intent is clear, drop captured activity that does not serve it:
- The Skill Recorder app itself (start/stop buttons)
- OS permission dialogs
- URL tracking params (utm_*, gclid, etc.)
- Momentary app focus flickers
- Off-task detours (brief unrelated page visits)

### Step 8: Output the analysis

Produce a structured analysis with:

**title**: Short 2-5 word label, Title Case, ~40 chars max.
NOT a truncated intent sentence — write a fresh scannable name.

**intent**: One sentence naming the user's goal.
If the user narrated a goal they WANT (not a task they performed),
name that goal directly. Example: "Notify the team's chat when X happens."

**intentConfidence**: high / medium / low

**intentRationale**: 1-2 sentences citing evidence, past tense, addressed to user.
Example: "Navigated from the guide to the blog, copied a passage, then searched."

**steps[]**: Ordered list, each with:
- `id`: "s1", "s2", ...
- `title`: Short past-tense label addressed to user ("Searched Google for X")
- `detail`: 1-3 sentences, past tense, verb-first ("Opened the technical guide.")
- `apps[]`: Apps involved
- `evidence[]`: Brief refs (event types, URLs, frame files)
- `confidence`: high / medium / low

### Special case: narration states a goal to build

Sometimes the narration says what the user WANTS to build ("I want an automation
that...") while the screen shows research/scoping. In this case:
- Make the **intent** the goal itself (not "Researched how to...")
- Keep **steps** faithful to what was actually done (the scoping actions)
- Ground it in the narration

## Building a SKILL.md from the analysis

After producing the analysis, offer to build a reusable SKILL.md:

### Generalization rules

- The recording is ONE example. Separate essential procedure from incidental specifics.
- If the user acted on a specific set (e.g. 3 rows), the skill handles EVERY item (N).
- Keep what's essential; drop what's incidental.

### Fixed values → tokens

Values that are the same on every run (a URL, file path, repo slug) become `{{id}}`
tokens. Example: `{{backlog_url}}` instead of hardcoding the URL.

### Prefer native tools

Map each recorded action to native capabilities:
- Searching → API calls or CLI commands
- Reading files → file tools
- Editing spreadsheets → built-in spreadsheet skill
- GitHub → `gh` CLI
- Only fall back to browser automation for genuine UI-only steps

### Step types

- **calculation** — reads, derives, filters (no side effect)
- **action** — changes the world (submits, sends, creates, deletes)

### SKILL.md format

```markdown
---
name: <skill-name>
description: <when to use this skill, be specific>
---

# <Skill Title>

## When to use
<specific triggers and situations>

## Procedure
1. <step 1 — imperative voice, explain why>
2. <step 2>
...

## Input handling
<how to handle edge cases: empty input, missing files>

## Output format
<template or example if needed>
```

## Output to the user

After analysis, present:
1. The title and intent
2. The ordered steps (numbered, with apps and evidence)
3. Ask if they want to build a SKILL.md from it
4. If yes, generate and offer to save it

Always write the analysis in the user's language (Chinese if they write Chinese).

## Pitfalls from real usage

### Native apps yield thin data
Skill Recorder captures app focus events, window titles, clipboard, and browser URLs.
For native macOS apps (微信, Finder, Xcode, etc.), it can only see:
- App name (from app.activate event)
- Window title
- Clipboard changes

It CANNOT see: clicks, text input, button presses, or in-app navigation.
This means native-app recordings produce shallow analyses (just "switched to X app").

### Browser recordings are the sweet spot
Browser-based workflows yield the richest data:
- Full URLs (including path, query params)
- Page titles (change as user navigates)
- Clipboard content (copied text links steps together)
- Terminal commands (if CLI is involved)

Recommend browser-based recordings for best results.

### Recording duration matters
- Too short (<10s): Not enough steps to form a meaningful intent
- Sweet spot (30s-5min): Enough context for a good skill
- Too long (>10min): Too many steps, harder to filter noise

### The first and last steps are always noise
Step 0 is always "focused Skill Recorder to press Start" and the last step
is "returned to Skill Recorder to press Stop". These are recording brackets,
not user actions. Always filter them out.

### UserNotificationCenter is noise
macOS permission/notification dialogs that appear during recording are NOT
user actions. Filter them out.

### What a good recording looks like
A good recording for skill extraction:
1. User opens browser
2. Navigates to a specific site
3. Performs a multi-step task (search, fill form, copy data, etc.)
4. Maybe switches to terminal to run a command
5. Returns to browser

This yields: intent + ordered steps + URLs + commands + clipboard = rich skill.
