---
layout: section
title: Backup - Working with AI
---

# Backup: working with AI, the basics of <span class="dm-accent">context engineering</span>

<!--
Backup, not part of the planned day: use it when there is time left at the end, or when the group asks about Copilot. On day 1 many participants turned Copilot's suggestions off because they could not judge them; this part is about getting answers you can judge.

The material follows Dataminded Academy's own AI courses: Context Engineering, the AI-Assisted Coding Workshop, Agentic SDLC and Agentic AI Foundations (all on the Knowledge Hub). The last slide points to them. The optional exercise is exercises/ai, with a complete example skill for the bench project.
-->

---
layout: default
label: Backup · AI
---

# Three ways to use an AI coding tool

<div class="grid-3 mt-2">
<DmInfoCard icon="i-mdi-keyboard-outline" title="Completion">

Grey text while you type. Fast, but it only sees the lines around the cursor

</DmInfoCard>
<DmInfoCard icon="i-mdi-chat-outline" icon-tone="navy" title="Chat">

You ask, it answers or proposes a change. It sees what you attach

</DmInfoCard>
<DmInfoCard icon="i-mdi-robot-outline" title="Agent">

It reads files, runs commands and edits code in a loop, until it thinks the task is done

</DmInfoCard>
</div>

```mermaid {scale: 0.75}
flowchart LR
    P["your task"] --> M["model"]
    M -- "asks for a tool" --> T["tool: read a file,<br/>run pytest, edit"]
    T -- "result back into the context" --> M
    M --> D["done: a diff for you to review"]
    style M fill:#543edc,color:#fff,stroke:#543edc
```

<!--
Copilot has all three. Completion is the grey text many participants switched off on day 1: it only sees a few lines around the cursor, so it guesses a lot. Chat sees what you attach or have open. Agent mode, and the Copilot CLI from the setup manual, runs a loop: the model asks for a tool, the tool runs on your machine, the result goes back into the context, and the model decides the next step. That loop is why an agent can run uv run pytest, read the failure and fix the code. It is also why the context fills up quickly: every file read and every command output lands in it.
-->

---
layout: default
label: Backup · AI
---

# The assistant only knows its <span class="dm-accent">context</span>

<div class="split">
<div class="ctx">
<div class="cb always"><b>Always</b>system instructions, <code>.github/copilot-instructions.md</code>, the names and descriptions of skills</div>
<div class="cb now"><b>This request</b>your prompt, open or attached files, what the agent reads and runs</div>
<div class="cb hist"><b>This conversation</b>every earlier message and answer, including the wrong turns</div>
<div class="cb miss"><b>Not in it</b>your datasheet, your team's habits, what you meant: it guesses</div>
</div>
<div>

- **Context engineering**: giving the model the right information, at the right time, in the right amount
- What is not in the context, does not exist for the model
- What it needs every time, write down once: instructions and skills

</div>
</div>

<style>
.ctx { display: flex; flex-direction: column; gap: 8px; }
.cb { padding: 10px 14px; border-radius: 8px; background: var(--dm-surface); font-size: 14px; color: var(--dm-premium); border-left: 5px solid var(--dm-connecting); }
.cb b { display: block; font-size: 15.5px; margin-bottom: 2px; }
.cb.miss { border-left-color: var(--dm-premium); background: var(--dm-authentic); }
</style>

<!--
At each step, the model only knows what is in its context window. Some things are always there: the system instructions of the tool, the repository instructions file, and, for skills, only their names and descriptions. Then what this request adds: the prompt, the files you attach or that are open, and everything an agent reads or runs on the way. Then the history of the chat, including the dead ends. Everything else it fills in with guesses that sound confident. The definition in the first bullet is the one from Dataminded's Context Engineering course: the right information, at the right time, in the right amount.
-->

---
layout: default
label: Backup · AI
---

# Most bad answers are a <span class="dm-accent">context problem</span>

<div class="grid-3 mt-2">
<DmInfoCard icon="i-mdi-help-circle-outline" title="Too little">

It does not know the datasheet, the convention, the test command. **It guesses**

Fix: name the files, the rule and the check

</DmInfoCard>
<DmInfoCard icon="i-mdi-layers-triple-outline" icon-tone="navy" title="Too much">

A long chat, ten files attached, a 2000-line log. **It forgets** instructions halfway

Fix: a new chat per task, attach only what matters

</DmInfoCard>
<DmInfoCard icon="i-mdi-swap-horizontal" title="Wrong">

An old version of a file, a dead end earlier in the chat. **It follows** the wrong lead

Fix: start over with a better prompt, do not argue

</DmInfoCard>
</div>

<p class="note">The context window is finite, and quality drops long before it is full.</p>

<!--
This is the core idea of the Context Engineering course: an agent that works in the demo and gets worse on real work, forgets instructions halfway or picks the wrong tool, almost always has a context problem. There are three kinds. Too little: it cannot know what is only in your head or in a datasheet. Too much: everything competes for attention, and long contexts lose quality well before the window is technically full. Wrong: an outdated file or an earlier wrong turn in the chat keeps pulling it in the wrong direction. The practical habit that fixes the most: one task per chat. When a chat goes wrong, start a new one with a better first message instead of correcting it ten times.
-->

---
layout: default
label: Backup · AI
---

# The context toolbox: <span class="dm-accent">what goes in, and when</span>

| Tool | What it adds | When it is loaded |
|---|---|---|
| Repository instructions | Conventions everyone must follow: `uv run pytest`, code in `src/` | Every request |
| Skill | Step-by-step instructions for a recurring task | Only when a request matches its description |
| MCP server | Tools and data from other systems: Azure DevOps, a database | Its tool list always, results when called |
| Subagent | A separate context for a side task, such as searching the repo | Only its summary comes back |

<p class="note">The more often something is needed, the earlier it is loaded. Everything else waits until it is asked for: <b>progressive disclosure</b>.</p>

<!--
These are the four building blocks the Context Engineering course teaches. Repository instructions are always in the context, so keep them short. A skill only puts its name and description in the context; the full instructions load when a request matches. That is progressive disclosure, and it is why a project can have many skills without filling the context. MCP, the Model Context Protocol, connects the agent to other systems, such as Azure DevOps work items or a database; the agent sees the list of tools and calls them when needed. A subagent works in its own context, for example to search through a large repository, and only hands back a short summary, so the main context stays clean. In VS Code, repository instructions live in .github/copilot-instructions.md and MCP servers in .vscode/mcp.json; which of these features your Copilot version offers changes quickly, so check before you rely on one.
-->

---
layout: default
label: Backup · AI
---

# A <span class="dm-accent">skill</span> writes a process down once

<div class="split">
<div>

```markdown
---
name: add-unit
description: Add a new pressure or temperature
  unit to the bench project, with tests from
  known values. Use when asked to support a
  new unit such as MPa or mbar.
---

# Add a unit to the bench project

## 1. Find the conversion
- Ask for the source of the factor ...
## 2. Tests first
- Add rows to test_convert_known_values ...
## 3. Change the code
## 4. Check
- uv run pytest, ruff check, ruff format --check
```

</div>
<div>

- A folder `.github/skills/add-unit/` with a `SKILL.md`
- Only **name** and **description** sit in the context all the time
- The agent loads the steps when a request matches the description
- For a process, not a calculation: that is a function

</div>
</div>

<style>
.slidev-code { font-size: 12px !important; line-height: 1.4 !important; }
</style>

<!--
A skill is a short instruction document for a process that you would otherwise explain to every new colleague. The frontmatter has a name and a description; the body has the steps. The description is always in the context, so it must say when to use the skill. Use skills for processes with judgement in them: adding a unit the way the team agreed, preparing a test report, reviewing a pull request against a checklist. If the process is a fixed calculation, write a Python function and a test instead. The full example is in exercises/ai/example-skill. Skills follow an open standard (agentskills.io), so the same folder works in several tools. The TechEx episode "From Prompts to Agents" demos skills in Claude Code, including a pull request review skill.
-->

---
layout: default
label: Backup · AI
---

# What makes a <span class="dm-accent">good skill</span>

<div class="grid-2 mt-2">
<DmInfoCard icon="i-mdi-text-search" title="The description decides">

Say what it does and when to use it, with the words people will type: "new unit", "MPa", "mbar"

</DmInfoCard>
<DmInfoCard icon="i-mdi-format-list-numbered" icon-tone="navy" title="Steps a new colleague could follow">

Numbered, concrete, with file and function names. Short: every line costs context

</DmInfoCard>
<DmInfoCard icon="i-mdi-hand-back-left-outline" icon-tone="navy" title="Say when to stop and ask">

"Do not guess a conversion factor", "Do not change existing tests"

</DmInfoCard>
<DmInfoCard icon="i-mdi-check-decagram" title="End with a check">

The commands that prove it worked: tests, ruff, and a summary for the reviewer

</DmInfoCard>
</div>

<p class="note">Never put passwords, tokens or customer data in a skill: it is a file in the repository, and it goes into the context.</p>

<!--
The description is the trigger: if it is vague, the skill is never used, or used for the wrong task. Test it by asking for the task in two different ways and checking that the skill is picked up both times. The steps are read by a model with a limited context, so be short and concrete, and name files and functions instead of describing them. The stop rules matter most for the things you cannot check afterwards, such as where a number comes from. And always end with the check: the tests and the pipeline from today are what make an agent's work verifiable.
-->

---
layout: default
label: Backup · AI
---

# Write the spec and the tests <span class="dm-accent">before</span> the agent writes code

<DmColumns class="mt-2">
<DmColumn header="Prompt only" tone="plain">

<p class="prompt bad">Add support for MPa.</p>

- Which factor? From where?
- Also in `parse_reading`?
- Done when?
- The agent fills every gap with a guess

</DmColumn>
<DmColumn header="Spec and tests first" tone="violet" divider>

- The spec: 1 MPa = 10 bar, from the datasheet; `parse_reading` accepts `"0.75 MPa"`
- The tests: rows in `test_convert_known_values`, written by you
- The agent's job: make them green, change nothing else
- Done = `uv run pytest` and the pipeline are green

</DmColumn>
</DmColumns>

<style>
.prompt { font-family: monospace; font-size: 15px; background: var(--dm-surface); border-left: 4px solid var(--dm-premium); border-radius: 8px; padding: 12px 14px; margin: 0 0 8px; }
</style>

<!--
This is the main lesson of Dataminded's Agentic SDLC course, where participants build the same feature twice: once straight from a prompt, once from a spec and tests written up front, and compare. With a prompt alone the agent has gaps to fill, and it fills them silently. With a spec and tests there is nothing left to guess, and "done" is defined by something the machine can check. It is exactly what participants did today with pytest: the docstring is the spec, the test says what correct means. The same works for a colleague, for Copilot, and for yourself next month.
-->

---
layout: default
label: Backup · AI
---

# Prompting tips: say it like a <span class="dm-accent">specialist</span>

<DmColumns class="mt-2">
<DmColumn header="Vague" tone="plain">

<p class="prompt bad">Can you add tests for my code?</p>

- Which code, which cases?
- What counts as done?
- It will guess, and often over-build

</DmColumn>
<DmColumn header="Specific" tone="violet" divider>

<p class="prompt">Write parametrized pytest tests for classify in src/bench/readings.py: both boundaries from both sides, per its docstring. Run uv run pytest. If a test fails, tell me if the code or the test contradicts the docstring. Do not change the code yet.</p>

</DmColumn>
</DmColumns>

<div class="tips">
<span><b>Name</b> files, functions and tools</span><span><b>Scope</b> one task, and what must not change</span><span><b>Ask</b> for a plan or questions first</span><span><b>Verify</b> with tests, then read the diff</span>
</div>

<style>
.prompt { font-family: monospace; font-size: 14px; line-height: 1.55; background: var(--dm-surface); border-left: 4px solid var(--dm-connecting); border-radius: 8px; padding: 12px 14px; margin: 0 0 8px; }
.prompt.bad { border-left-color: var(--dm-premium); }
.tips { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-top: 14px; font-size: 14px; color: var(--dm-premium); }
.tips span { padding: 8px 10px; border-radius: 8px; background: var(--dm-authentic); }
.tips b { color: var(--dm-connecting); margin-right: 4px; }
</style>

<!--
The specific prompt uses only words from today: parametrized, pytest, boundaries, docstring, uv run pytest. That vocabulary is what makes the request precise, and a precise request is also faster and cheaper: fewer rounds, less code to throw away. The four tips: name things instead of describing them; keep the scope to one task and say what must stay untouched; for anything bigger than a few lines, ask for a plan or for questions before any code; and check the result with the tests and the diff, not by reading the explanation.
-->

---
layout: default
label: Backup · AI
---

# Review agent code in <span class="dm-accent">three layers</span>

<DmSteps class="mt-4">
<DmStep n="1" label="Automated first pass">ruff and pre-commit on the laptop. The agent can run them itself, so ask it to.</DmStep>
<DmStep n="2" label="Checks that must pass">The required pipeline on the pull request: ruff and pytest. No green run, no merge.</DmStep>
<DmStep n="3" label="A human for the judgement calls">Is this the right change? Did a test change quietly? Is anything in it that should not be?</DmStep>
</DmSteps>

<p class="note">An agent writes code faster than anyone can read it. Let the machines check what machines can check, and spend your attention on step 3.</p>

<!--
This is the review setup from the Agentic SDLC course, and participants built all three layers today. Agents speed up writing code, so the bottleneck moves to review: too much to read, code nobody fully understands. The answer is not to read faster but to let tools take the mechanical part. Step 1 and 2 are ruff, pre-commit, pytest and the build validation policy. Step 3 is the human review from the pull request slides, with one extra question for agent code: did it change or delete a test to get to green?
-->

---
layout: statement
---

# Exercise: <span class="dm-accent">Skills and specs with Copilot</span>

`exercises/ai`

<p class="words"><b>Words you can now use</b> context · context window · repository instructions · skill · progressive disclosure · MCP · subagent · spec</p>

<style>
.words { font-size: 15px; opacity: 0.9; margin-top: 14px; }
.words b { margin-right: 8px; }
</style>

<!--
Optional, for when the group is ahead or as homework. Task 1 uses the example skill to add MPa. Task 2 builds the same feature twice, "add the standard deviation to summarize": once from a bare prompt and once from a spec and tests written first. The bare prompt hides real choices: sample or population standard deviation, and what to do with one value. Ask participants which of those Copilot decided for them without saying so. Task 3 is writing a skill for their own work. Copilot agent mode is needed; participants without a licence pair up.
-->

---
layout: default
label: Backup · AI
---

# Learn more at <span class="dm-accent">Dataminded Academy</span>

<div class="grid-2 mt-2">
<DmInfoCard icon="i-mdi-puzzle-outline" title="Context Engineering">

A day on context, memory and progressive disclosure: build an MCP server, a skill and a RAG pipeline

</DmInfoCard>
<DmInfoCard icon="i-mdi-laptop" icon-tone="navy" title="AI-Assisted Coding Workshop">

GitHub Copilot and Claude Code on real engineering work, and how to review what they produce

</DmInfoCard>
<DmInfoCard icon="i-mdi-compass-outline" icon-tone="navy" title="Agentic SDLC">

Where agents speed up the lifecycle, specs and tests up front, and a repo set up for agents

</DmInfoCard>
<DmInfoCard icon="i-mdi-robot-outline" title="Agentic AI Foundations">

What an agent really is: build a small one yourself and watch every call to the model

</DmInfoCard>
</div>

<!--
All four are Dataminded Academy courses. Context Engineering is the deep version of this backup section. The AI-Assisted Coding Workshop is the practical next step for people who want to use Copilot daily. Agentic SDLC is for teams that want agents in how they build software, with the gates participants built today. Agentic AI Foundations explains what happens inside, for the curious. For a short start: the TechEx episode "From Prompts to Agents: AI Agent Skills in Claude Code" (25 minutes, on YouTube) shows skills in practice.
-->
