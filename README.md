# Automation Workflow Builder

A Claude Code skill that guides you from a vague "ugh, I keep doing this manually" through to a fully built, validated Claude Cowork automation — skill, scripts, and workflow included.

## What it does

This skill runs a structured, six-stage process for turning a repetitive workplace task into a working automation:

1. **Spot the Problem** — Interview you about the task and capture a process profile.
2. **Capture the Workflow** — Document every step, input, decision, and failure mode.
3. **Assess Feasibility** — Score the workflow on a 30-point rubric. Low scores exit early instead of building automations that shouldn't exist.
4. **Launch the Build** — Design the architecture and generate a complete Cowork project (SKILL.md, Python scripts, workflow).
5. **Evaluate and Harden** — Run functional and edge-case tests, capture user feedback, loop back if needed.
6. **Share and Scale** — Generalize the output so anyone can pick it up and use it.

The assessment stage is a real gate. If the task isn't a good fit, the skill tells you so and suggests alternatives (template, checklist, delegation) instead of forcing a build.

## When it triggers

Claude will activate this skill automatically when you say things like:

- "Help me automate this"
- "I keep doing this manually every week"
- "This is tedious, can Claude do it for me?"
- "I want to build a Cowork agent for..."
- "Can we streamline [process]?"

You can also invoke it explicitly by pointing Claude at `SKILL.md`.

## How to use it

1. Drop this folder into your Claude Code skills directory (or reference it from a project).
2. Start a conversation describing a manual process you'd like to eliminate.
3. Answer the questions as they come — don't jump ahead. Each stage feeds the next.
4. Review the artifacts saved at each stage (`process_profile.md`, `workflow_steps.md`, `assessment_result.md`, etc.).
5. At the end, you'll have a complete project folder you can drop into Cowork.

## Artifacts produced

Over the course of a full run, the skill creates:

| File | Stage | Purpose |
|------|-------|---------|
| `process_profile.md` | 1 | Structured summary of the task |
| `workflow_steps.md` | 2 | Numbered step list with inputs/outputs/failure modes |
| `*.mermaid` | 2 | Flow diagram of the happy path |
| `assessment_result.md` | 3 | Feasibility score and routing decision |
| `architecture.md` | 4 | Agent design: trigger, skills, scripts, checkpoints |
| `SKILL.md` | 4 | The generated automation's skill file |
| `scripts/main.py`, `utils.py`, `config.py` | 4 | Python implementation |
| `workflow.md` | 4 | Cowork agent workflow |
| `validation_report.md` | 5 | Test results and user feedback |
| `README.md` | 5 | Generalized docs for the built automation |

## Design principles

- **Never skip the assessment gate.** Not everything should be automated.
- **Show your work.** Every stage saves an artifact so the decision trail is visible.
- **Build for handoff.** Deliverables should make sense to someone who wasn't in the conversation.
- **Default to simple.** A 10-line script beats a 200-line framework.
- **Ask, don't assume.** The skill confirms at each stage before moving on.

## Requirements

- Claude Code (or any Claude interface that supports skills)
- Python 3 for the generated automation scripts
- Whatever access the target workflow needs (files, APIs, credentials) — the skill will flag these during Stage 3

## Limitations

- Workflows requiring heavy human judgment, sensitive data handling, or inaccessible systems will (correctly) exit at Stage 3.
- The skill produces Python-based automations by default. Other runtimes are possible but not templated.
- Validation is only as good as the test data you provide in Stage 5.

## Sharing

This skill is designed to be shared. Once an automation is built and validated, Stage 6 rewrites its README so another person can adopt it by editing `config.py` and running one command.
