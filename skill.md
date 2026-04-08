---
name: automation-workflow
description: Guides the user through a structured process to identify, document, evaluate, build, and validate a workplace automation — from initial pain point through a fully working Claude Cowork project with skills, workflows, and Python scripts. Use this skill whenever the user mentions automating a task, building a workflow, wants to streamline a process, says "I keep doing this manually", asks about process improvement, wants to build a Cowork agent, or describes repetitive work they want to eliminate. Also trigger when someone says "help me automate", "this is tedious", "can Claude do this for me", or references any manual, recurring business process. This skill is designed to be shared — anyone can use it to go from vague frustration to a deployed automation.
---

# Automation Workflow Builder

This skill walks you through turning a manual, repetitive process into a fully built Claude automation. Follow the stages in order. **Do not skip ahead** — each stage feeds the next.

---

## Stage 1: Spot the Problem

**Goal:** Help the user identify and articulate what's actually painful.

Ask these questions conversationally — don't dump them all at once. Adapt based on answers.

1. **What's the task?** "Walk me through what you do, step by step — like you're training someone brand new."
2. **How often?** Daily, weekly, monthly, ad hoc? How long does it take each time?
3. **What triggers it?** An email? A calendar date? A request from someone? A system notification?
4. **What tools are involved?** Spreadsheets, email, specific platforms, copy-paste between systems?
5. **What's the output?** A report? An updated record? A message sent? A file created?
6. **Who cares about the output?** Who consumes it, and what do they do with it?

**Capture the answers as a structured summary before moving on:**

```
PROCESS PROFILE
───────────────
Task:        [name it]
Trigger:     [what kicks it off]
Frequency:   [how often]
Duration:    [time per occurrence]
Tools:       [systems touched]
Output:      [deliverable]
Consumer:    [who uses the output]
Pain Level:  [1-5, where 5 = "I dread this"]
```

Save this to `process_profile.md` in the working directory.

---

## Stage 2: Capture the Workflow

**Goal:** Document the exact steps, inputs, decision points, and outputs — enough detail that someone else could execute it blind.

Walk the user through their process and build a **numbered step list** with these annotations per step:

- **Action**: What happens (verb + object)
- **System**: Where it happens
- **Input**: What data/file/info is needed
- **Output**: What's produced
- **Decision?**: Is there a branch or judgment call? If yes, what are the options and criteria?
- **Failure mode**: What goes wrong here? What does the user check for?

Produce this as a structured workflow document:

```markdown
## Workflow: [Task Name]

### Step 1: [Action]
- System: [where]
- Input: [what]
- Output: [what]
- Decision: [if applicable — criteria and branches]
- Failure mode: [what breaks, what to watch for]

### Step 2: ...
```

Save to `workflow_steps.md`.

**Also produce a simple flow diagram** using Mermaid syntax in a `.mermaid` file showing the happy path with any decision branches.

---

## Stage 3: Assess Feasibility

**Goal:** Determine whether this workflow *should* be automated, and if so, how much of it.

⚠️ **This is a gate. Not everything should be automated. Be honest.**

### Run through these checks:

**Complexity check:**
- How many decision points require human judgment that can't be reduced to rules?
- Are there steps that require visual inspection, subjective evaluation, or political sensitivity?
- Does the process change frequently (quarterly or more)?

**Data access check:**
- Can Claude access the systems involved? (Files, APIs, email — or are they locked behind SSO/VPN/permissions?)
- Is the data sensitive? (PII, compensation, legal, medical)
- Are there compliance or audit requirements that mandate human review?

**Value check:**
- Time saved per occurrence × frequency = **annual hours recovered**
- Is the error rate of manual execution actually a problem?
- Would automation create downstream trust issues? ("A bot did my performance review?")

### Score the automation candidate:

| Factor | Score (1-5) | Notes |
|--------|-------------|-------|
| Repetitiveness | | Higher = better candidate |
| Rule-based (vs. judgment) | | Higher = better candidate |
| Data accessibility | | Higher = better candidate |
| Sensitivity / risk | | Lower = better candidate |
| Stability of process | | Higher = better candidate |
| Time savings potential | | Higher = better candidate |

**Total: ___/30**

### Scope Reduction (optional, before routing)

If the score is low, **offer the user a chance to reduce scope before making a final call.** The full workflow may score poorly, but a subset might score well.

Walk the user through it:

1. Review `workflow_steps.md` together and identify which steps are dragging the score down (high-judgment, sensitive data, unstable process, inaccessible systems).
2. Ask: *"If we dropped [these steps] from the automation and kept them manual, would the remaining steps still be worth automating on their own?"*
3. If yes, **re-scope**: remove the problem steps from the automation target, note them as manual in `workflow_steps.md`, and **re-score only the remaining steps**.
4. If the reduced scope scores higher, use the new score for routing below.
5. If the user reduces scope multiple times and the automatable portion becomes trivially small (1–2 simple steps), flag that: *"At this point the automation is so narrow it may not be worth the setup cost. A template or checklist might serve you better."*

Save both the original and reduced-scope scores in `assessment_result.md` so the decision trail is clear.

### EXIT RAMP A — Remove or Escalate

Based on the assessment (using the reduced-scope score if the user narrowed scope above), route the workflow:

**≤12 points → EXIT: Not a good automation candidate.**
Tell the user directly:
> "This one isn't a strong fit for automation right now, even after reducing scope. Here's why: [specific reasons]. Instead, consider: [alternative — template, checklist, delegation, process redesign, or just accepting it]."

Save a brief `assessment_result.md` explaining the decision. **Stop here.** Do not proceed to Stage 4.

**13–18 points → EXIT: Partial automation only.**
Tell the user:
> "Parts of this can be automated, but [specific steps] need to stay manual. I recommend automating steps [X, Y, Z] and keeping [A, B] as human checkpoints."

Rewrite `workflow_steps.md` to mark which steps are automated vs. manual. Proceed to Stage 4 with the reduced scope.

**19–24 points → Proceed with guardrails.**
Flag any sensitive steps that need human-in-the-loop confirmation. Proceed to Stage 4.

**25–30 points → Full automation candidate.** Proceed to Stage 4.

Save the assessment and routing decision to `assessment_result.md`.

---

## Stage 4: Launch the Build

**Goal:** Produce a complete, working Claude Cowork project — skills, agent workflow, and Python scripts.

### 4a. Architecture

Based on the captured workflow and assessment, design the automation:

```
PROJECT ARCHITECTURE
────────────────────
Agent name:     [descriptive name]
Trigger:        [how it starts — manual, scheduled, file drop]
Skills needed:  [list of skills the agent will use]
Scripts needed: [Python scripts for data transforms, API calls, file ops]
Outputs:        [what gets produced]
Human checkpoints: [where the agent pauses for approval, if any]
```

Save to `architecture.md`.

### 4b. Build the Skill

Create the SKILL.md for the automation following standard skill structure:

```
[agent-name]/
├── SKILL.md           ← Agent instructions and workflow
├── scripts/
│   ├── main.py        ← Primary automation script
│   ├── utils.py       ← Shared helpers (file I/O, formatting, logging)
│   └── config.py      ← Configuration (paths, thresholds, toggles)
└── references/
    └── workflow.md    ← The captured workflow from Stage 2
```

**SKILL.md must include:**

1. **Frontmatter** — name, description (with trigger phrases)
2. **Context** — What this automation does in plain language, who it's for, what problem it solves
3. **Prerequisites** — What the user needs set up before first run (file locations, access, dependencies)
4. **Workflow** — Step-by-step instructions the agent follows, referencing scripts where appropriate
5. **Human checkpoints** — Where and how the agent pauses for user confirmation
6. **Error handling** — What to do when steps fail (retry logic, fallback messages, escalation)
7. **Output spec** — Exactly what the agent produces and where it puts it

### 4c. Build the Scripts

Write Python scripts that handle the deterministic parts of the workflow:

**`scripts/main.py`:**
- Orchestrates the automation end-to-end
- Calls utility functions from `utils.py`
- Reads config from `config.py`
- Includes logging at each major step
- Handles errors gracefully with clear messages

**`scripts/utils.py`:**
- File reading/writing helpers
- Data transformation functions
- Formatting and validation
- Any reusable logic

**`scripts/config.py`:**
- All configurable values in one place
- File paths, output directories
- Thresholds, toggles, feature flags
- Clear comments explaining each setting

**Every script must:**
- Have a docstring explaining what it does
- Use `if __name__ == "__main__"` blocks for standalone testing
- Include error handling with informative messages
- Use `pathlib.Path` for file operations
- Log progress to stdout so the agent can report status

### 4d. Write the Agent Workflow

Create a `workflow.md` that describes the full agent execution in Cowork terms:

```markdown
## Agent Workflow: [Name]

### Trigger
[How and when this runs]

### Steps
1. [Read/check inputs]
2. [Run script X]
3. [Validate output]
4. [If human checkpoint: pause and present results]
5. [Continue or adjust based on feedback]
6. [Deliver final output]

### Error Recovery
- If step N fails: [what to do]
- If data is missing: [what to do]
- If output looks wrong: [what to do]
```

### 4e. Assemble and Test

1. Create the full project directory structure
2. Write all files
3. Do a dry run — execute `main.py` with sample/mock data to verify it works
4. Fix any issues found in the dry run
5. Present the complete project to the user

---

## Stage 5: Evaluate and Harden

**Goal:** Validate the automation works in practice and make it robust.

### Run these checks:

**Functional test:**
- Execute the full workflow with real (or realistic) data
- Verify every output matches expectations
- Confirm human checkpoints pause correctly

**Edge case test:**
- What happens with empty input?
- What happens with malformed data?
- What happens if a file is missing?
- What happens if a system is unavailable?

**User acceptance:**
Ask the user to run it themselves and report:
- Did it produce the right output?
- Was anything confusing?
- Did it take the right amount of time?
- Would they trust this to run without them watching?

### Document results in `validation_report.md`:

```markdown
## Validation Report

### Test Results
| Test | Status | Notes |
|------|--------|-------|
| Happy path | ✅/❌ | |
| Empty input | ✅/❌ | |
| Malformed data | ✅/❌ | |
| Missing file | ✅/❌ | |

### User Feedback
[Capture verbatim]

### Issues Found
[List and resolution status]

### Final Status
[Ready / Needs revision / Not viable]
```

### If issues are found:
Loop back to Stage 4 and fix. Re-run validation.

### Final Deliverable

Once validation passes, package the complete project:

1. Ensure all files are in the project directory
2. Add a `README.md` with:
   - What the automation does
   - How to set it up (prerequisites, config)
   - How to run it
   - How to modify it for different use cases
   - Known limitations
3. Package using the skill packager if available
4. Present all files to the user

**The user should walk away with a project folder they can drop into Cowork and start using immediately.**

---

## Stage 6: Share and Scale

**Goal:** Make it easy for others to adopt.

After the automation is validated and working:

1. **Generalize the README** — Write it for someone who wasn't in this conversation. No jargon they wouldn't know. No assumptions about their setup.
2. **Parameterize the config** — Make sure `config.py` is the only file someone needs to edit to adapt this to their context.
3. **Add a quickstart section** to the README:
   ```
   ## Quickstart
   1. Copy this folder to your Cowork skills directory
   2. Open config.py and update [these specific settings]
   3. [Any one-time setup steps]
   4. Run: [exact command or trigger]
   ```
4. **Tag transferable vs. custom components** — In the README, note which parts are universal and which were built for the original user's specific context.

Present the final, shareable package to the user.

---

## Behavioral Rules for the Agent Running This Skill

- **Never skip the assessment gate.** If the workflow scores ≤12, stop and say so. Do not build automations that shouldn't exist.
- **Ask, don't assume.** At each stage, confirm with the user before proceeding. "Here's what I've captured — does this look right?"
- **Show your work.** Save artifacts at every stage. The user should be able to see the trail from problem to solution.
- **Build for handoff.** Every deliverable should be understandable by someone who wasn't in this conversation.
- **Default to simple.** If a step can be a 10-line script, don't make it a 200-line framework. Complexity is earned by necessity.
- **Name things clearly.** File names, variable names, function names — all should be self-documenting.
- **If stuck, say so.** "I'm not sure how to automate this step because [reason]. Here are some options..." is always acceptable.
