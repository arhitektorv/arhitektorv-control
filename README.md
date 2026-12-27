# Arhitektorv Control

A free plugin for Claude and Codex that helps the agent understand an important task before it starts and find mistakes before your client does. It works on texts, estimates, contracts, plans, reports, ads, code and configuration.

**The skills, checklists and answer templates inside the plugin are written in Russian.** It has been tested with Russian requests only. [Описание на русском](README.ru.md)

This is an independent plugin. It is not made or endorsed by Anthropic or OpenAI.

## What you can ask

| Say | Meaning | What you get |
|---|---|---|
| «Оцени этот план от 1 до 100» | Score this plan from 1 to 100 | A score, a table with seven criteria and the fixes to start with |
| «Найди ошибки в смете до отправки клиенту» | Find mistakes in this estimate before I send it | A list: what is wrong, the evidence, how to fix it |
| «Составь сильное задание: нужна страница для курса» | Write a strong brief for a course page | A brief with a goal, limits and a yes/no definition of done |
| «Обработай 800 карточек и не потеряй по дороге» | Process 800 product cards without losing any | A trial batch, an estimate, progress marks and a final count |

Claude can also pick up the skills by itself when the work looks important.

## Install

You need Claude or Codex. No other programs or keys are required.

In Claude Code:

```bash
claude plugin marketplace add arhitektorv/arhitektorv-control
claude plugin install arhitektorv-control@arhitektorv-control
```

In the Claude app: download the [latest archive](https://github.com/arhitektorv/arhitektorv-control/releases/latest/download/arhitektorv-control.zip), then open Customize → Plugins → Add → Upload plugin.

In Codex: unpack the archive into a permanent folder and run these commands in it.

```bash
codex plugin marketplace add "$PWD"
codex plugin add arhitektorv-control@arhitektorv-control
```

Since version 0.176 Codex shows the model only skill names, without descriptions. To let the plugin start by itself, run
`codex features disable omit_skill_descriptions` once and restart Codex. Or name the plugin in your request: "Use Arhitektorv Control: …". Do not tell it "run nothing": Codex reads a skill
with a shell command and would skip the plugin. Say "change nothing" instead.

## What is inside

| Part | Purpose |
|---|---|
| `control-brief` | Sets the goal, method, limits and checks before the work starts |
| `control-check` | Finds where the work will break and backs each finding with evidence |
| `control-score` | Gives a score from 1 to 100 and fixes in order of importance |
| `control-long-tasks` | Keeps long tasks from stalling silently or losing data |
| 3 subagents | Review the goal, the errors and the method without seeing how the work was done |
| Checklists | Yes/no questions for 12 kinds of work, from a client email to a website release |

## Usage limits

The plugin is free, but reviews use your plan's limits. A full score runs three subagents and uses several times more than a quick one. For short work the plugin takes the quick mode.

## Data

The plugin has no connectors, hooks or servers of its own, and sends nothing to its author. Claude or Codex reads your work under the terms of that service. A subagent may open a website mentioned in the work to check a fact.

## Limitations

- Subagents are meant for Claude Code and Cowork. In a regular Claude chat the same Claude that did the work also reviews it, so the review is weaker. The plugin tells you when this happens.
- The score is not a precise measurement. Two runs can differ by a few points, so look at the list of fixes first.
- A contract review does not replace a lawyer, and a calculation check does not replace an accountant.
- The subagent that looks for errors can run shell commands to recalculate numbers and run tests. Its instructions forbid changing files, and your own permission settings decide which commands need your approval.
- Tested in live conversations in Codex on macOS and installed in Claude Code. Windows, the Claude app and Cowork have not been tested.

Changes: [CHANGELOG.md](CHANGELOG.md). Terms: [LICENSE](LICENSE).
