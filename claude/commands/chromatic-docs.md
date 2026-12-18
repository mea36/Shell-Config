---
name: chromatic-docs
description: Look up Chromatic product documentation from the local chromatic-docs repo. Use when the user asks about Chromatic features, configuration, CI setup, snapshots, baselines, TurboSnap, modes, or any other Chromatic product question.
argument-hint: <topic or question>
allowed-tools: Read, Bash(find *), Bash(ls *), Bash(grep *)
---

Answer the user's question by reading documentation from `~/chromaui/chromatic-docs/src/content/`.

## Directory map

| Topic | Directory |
|---|---|
| Snapshots, baselines, branching | `snapshot/` |
| CLI flags, config options | `configuration/` |
| CI integrations | `ci/` |
| TurboSnap | `turbosnap/` |
| Modes (viewports, themes) | `modes/` |
| Visual tests | `visualTests/` |
| Interaction tests | `interactionTests/` |
| Accessibility tests | `accessibilityTests/` |
| Playwright integration | `playwright/` |
| Cypress integration | `cypress/` |
| Collaboration / UI Review | `collaborate/` |
| Account / billing | `account/` |
| Troubleshooting / FAQ | `troubleshooting/` |
| Overviews / concepts | `overview/` |
| Guides | `guides/` |

## Steps

1. Use `$ARGUMENTS` (or the user's question if no argument) to identify the relevant topic.
2. Use `find` or `grep` to locate likely files under `~/chromaui/chromatic-docs/src/content/`.
3. Read the most relevant file(s) with the Read tool.
4. Answer using only what you read — quote or paraphrase directly from the docs. Do not invent or extrapolate.
5. If you cannot find the relevant information after checking all plausible locations, tell the user:

> I couldn't find documentation on that topic in the local chromatic-docs repo. Try pulling the latest from main:
> ```
> cd ~/chromaui/chromatic-docs && git pull origin main
> ```
> Then re-run this skill.
