# Skill Recorder Analyzer

**Turn a Skill Recorder session into a reusable agent skill.**

**Languages:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer is an instruction-only `SKILL.md` for agents that can inspect local files and images. It reads a recorded work session, reconstructs the user's intent and ordered workflow, and turns the observed procedure into a reusable, generalized skill.

This project analyzes existing session data; it is **not** a screen recorder or a replay engine. It is not affiliated with Microsoft, GitHub, or Hermes Agent.

## What it does

- Reads the session timeline, optional narration, event stream, and selected screen frames.
- Cross-checks apps, window titles, URLs, clipboard changes, and terminal commands.
- Separates the user's actual goal from incidental UI activity and recording noise.
- Produces a structured analysis with intent, confidence, evidence, and ordered steps.
- Generalizes one recorded example into a reusable `SKILL.md`, replacing fixed values with tokens and favoring native APIs, CLIs, and file tools.

## How it works

1. Read `bundle.json` as the primary timeline.
2. Use `narration.json` to anchor the analysis to the user's stated intent.
3. Inspect `events.jsonl` for exact URLs, commands, app switches, and clipboard details.
4. Review only the screen frames needed to resolve ambiguity.
5. Correlate the evidence, filter off-task activity, and describe the real workflow.
6. Offer a generalized `SKILL.md` with reusable inputs, edge cases, and output rules.

## Expected session layout

| Path | Purpose |
| --- | --- |
| `session.json` | Session metadata such as platform and duration |
| `bundle.json` | Ordered timeline and correlated frames |
| `events.jsonl` | Raw app, browser, clipboard, and terminal events |
| `narration.json` | Optional voice narration transcript |
| `frames/` | Extracted screen keyframes |
| `video.json` | Optional screen-video metadata |
| `analysis.json` | Existing analysis, when available |

## Install

Place `SKILL.md` in the skills directory used by your agent. For example:

```bash
# Codex-style skill directory
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

For another agent, use the same `SKILL.md` file in that agent's documented skills directory.

## Example prompts

```text
Analyze this Skill Recorder session: /path/to/session
```

```text
Turn this recorded workflow into a reusable SKILL.md and generalize item-specific details.
```

## Output

The analysis includes:

- a short title and one-sentence intent;
- intent confidence and evidence-based rationale;
- ordered steps with apps, evidence references, and confidence;
- a reusable skill procedure with input handling and output expectations.

## Privacy and safety

Recorded sessions can contain window titles, URLs, clipboard previews, screenshots, terminal commands, and narration. Review a session before sharing it or asking an agent to process it. Never record or publish passwords, API keys, access tokens, private documents, or other confidential information.

This repository contains only the instruction file; it does not contain any recording sessions or user data. The skill itself does not upload data, but the agent or service used to analyze a session may process the files according to its own settings and policies.

## Limitations

- The session must follow the expected Skill Recorder layout, or the input must be mapped manually.
- Incomplete recordings and missing narration can make intent or hidden business rules ambiguous.
- A screen recording shows what happened, not necessarily why it was correct; review generated skills before relying on them for consequential actions.

## Attribution

The analysis methodology is based on Microsoft's open-source [Skill Recorder](https://github.com/microsoft/skill-recorder) project, with prompts adapted from the Hermes Agent skill. This repository contains the analyzer skill, not the Skill Recorder application.

## License

MIT. See the license declaration in [`SKILL.md`](SKILL.md).
