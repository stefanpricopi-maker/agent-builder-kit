# Agent Builder Kit — Start Here

A reusable kit for designing and building AI agents on client engagements. You use Claude to manage the project; the dev team builds agents on OpenAI (or another provider).

The kit contains three reference documents and seven fillable templates covering every core deliverable from project setup through test plan.

---

## Reference applications (separate Git repositories)

These folders may sit under `projects/` on your machine, but they are **not** tracked in this kit repository. Each app has its own remote, CI, and release cycle.

| Project | Local path | GitHub |
|---|---|---|
| Second Brain Archivist | `projects/second-brain-archivist/` | [second-brain-archivist](https://github.com/stefanpricopi-maker/second-brain-archivist) |
| Audi VCDS Master | `projects/audi-vcds-master/` | [audi-vcds-master](https://github.com/stefanpricopi-maker/audi-vcds-master) |

### Daily workflow

1. **Kit work** (docs, templates, standards): edit and commit at the `agent-builder` repository root.
2. **Application work**: `cd` into the project folder, then commit and `git push` to that project's `origin`.

Do not duplicate application source in this monorepo; both paths are listed in `.gitignore`. CI for each app runs in its own GitHub repository (not from this kit repo).

---

## What's in the folder

| File | What it is | When you need it |
|---|---|---|
| `SKILL.md` | Entry point for Claude — tells Claude what the skill is and how to use it | Loaded automatically when the skill is invoked |
| `agent-development-standards.md` | Design principles for all agent work — the source every recommendation traces to | Read once at the start. Reference when making design decisions. |
| `tech-stack-framework.md` | Decision framework: thunk.ai → n8n → other low-code → hybrid → custom code | Phase 1, when choosing tooling |
| `project-sequencing-playbook.md` | How to run an engagement from SOW to production. 8 phases, document discipline, conversation workflow. | **Read this end to end before your first engagement.** Then use it phase by phase. |

### Templates (in `templates/`)

| File | Phase | What you fill in |
|---|---|---|
| `project-instructions-template-v1.md` | 0 | Sets up the Claude.ai Project for the engagement |
| `orchestrator-prompt-template-v1.md` | 0 | The first message in the orchestrator conversation |
| `agent-definition-template-v1.md` | 2 | What the agent does — inputs, outputs, tools, behaviour, constraints |
| `architecture-template-v1.md` | 2 | How the agent is built — deployment, API contract, schema, workflow |
| `tool-design-template-v1.md` | 3 | One per tool — full specification |
| `system-prompt-template-v1.md` | 3 | The agent's system prompt |
| `test-plan-template-v1.md` | 3 | Test cases and pass criteria — written before build |

---

## 5-minute setup for a new engagement

1. **Create a Claude.ai Project** for the engagement (Pro, Max, Team, or Enterprise plan).

2. **Upload three reference documents** to Project Knowledge:
   - `agent-development-standards.md`
   - `tech-stack-framework.md`
   - `project-sequencing-playbook.md`

3. **Fill in the project instructions template** (`project-instructions-template-v1.md`). Set the completed text as the Project's custom instructions. This is what Claude reads at the start of every conversation.

4. **Fill in the orchestrator prompt template** (`orchestrator-prompt-template-v1.md`). Send it as the first message in the orchestrator conversation. This kicks off the engagement.

5. **Upload templates as needed per phase** — not all at once. Phase 2 needs the agent definition and architecture templates. Phase 3 needs tool design, system prompt, and test plan templates.

Every conversation for the engagement runs inside the Project. Claude has access to the reference documents automatically.

---

## Where to start reading

**The playbook.** Read `project-sequencing-playbook.md` end to end once. It covers the full engagement lifecycle, the document discipline that keeps everything in sync, and the conversation workflow you'll use in every session. Everything else in the kit is referenced from the playbook at the right moment.

## Where not to start

**The standards document.** `agent-development-standards.md` is 550 lines of design principles. Don't read it cover to cover before your first engagement. The playbook and templates point you to specific sections when they're relevant. Use it as a reference, not a textbook.

---

## The dependency chain

This is fixed and non-negotiable:

> Agent definition → Architecture design → Tool designs → System prompt → Test plan → Build → Test → UAT → Deploy

Each document locks decisions the next one depends on. Nothing downstream starts until its upstream dependency is signed off. The test plan is written before build — tests define what "done" means.

---

## Key concepts in 30 seconds

**One topic per conversation.** Each Claude conversation covers one deliverable or decision. Mixed conversations produce entangled decisions that are hard to trace.

**Handover prompts.** Every conversation starts with a structured briefing that tells Claude what it needs to know. Claude has no memory between conversations — the handover prompt is the briefing.

**Impact target check.** Every conversation that produces a decision or document ends by asking: which existing documents are now stale? Patches use exact FIND/REPLACE strings. This is not optional.

**Two output channels.** The PM owns and patches all documents directly. Code and implementation changes are proposed to the dev team as recommendations. The dev team owns implementation decisions.

**Provider split.** Claude manages the project. The agent runtime is a separate LLM (OpenAI by default). All templates have `> **Claude note:**` markers for adapting to Claude-as-runtime engagements.
