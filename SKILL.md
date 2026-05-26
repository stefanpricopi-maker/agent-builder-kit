---
name: agent-builder
description: >
  Reusable skill for designing and building AI agents on client engagements.
  Use when someone is starting, joining, or managing an agent-building project.
  Invoke on phrases like: "building an agent", "agent design", "agent project",
  "client agent work", "agent definition", "agent architecture", "tool design
  for an agent", "system prompt for an agent", "agent test plan", "new agent
  engagement", "agent builder", "agent builder skill", "agent spec", "agent
  sequencing", "how do I structure an agent engagement", "what templates do I
  need for an agent". Contains a universal reference document, a tech stack
  decision framework, a PM-oriented engagement playbook, and seven fillable
  templates covering every core agent document from project setup through test
  plan.
---

# Agent Builder Skill

A reusable skill for designing and building AI agents on client engagements. It contains a universal reference document, a tech stack decision framework, a PM-oriented engagement playbook, and seven fillable templates covering every core agent document from project setup through test plan. Designed for a PM who uses Claude to manage the project while the dev team builds agents on OpenAI (or another provider, with inline `> **Claude note:**` markers marking adaptation points).

Invoke at the start of any agent-building engagement, or when joining one in progress.

---

## How to Invoke

1. Read this file (SKILL.md) to orient.
2. Identify your current phase from the phase map below.
3. Read the specific file(s) listed for that phase — no need to read everything at once.
4. Follow the playbook for sequencing and document discipline.

---

## Phase Map

| Phase | Read | Fill in |
|---|---|---|
| **Phase 0** — Engagement setup | `project-sequencing-playbook.md` (Phase 0 section), `agent-development-standards.md` | `templates/project-instructions-template-v1.md`, `templates/orchestrator-prompt-template-v1.md` |
| **Phase 1** — Discovery | `project-sequencing-playbook.md` (Phase 1), `tech-stack-framework.md` | No template — produces engagement brief, open questions, environment discovery, first-pass tech stack recommendation |
| **Phase 2** — Definition | `project-sequencing-playbook.md` (Phase 2), `agent-development-standards.md` (§1, §2, §9) | `templates/agent-definition-template-v1.md`, `templates/architecture-template-v1.md` |
| **Phase 3** — Design | `project-sequencing-playbook.md` (Phase 3), `agent-development-standards.md` (§2, §3, §4, §5, §6) | `templates/tool-design-template-v1.md` (one per tool), `templates/system-prompt-template-v1.md`, `templates/test-plan-template-v1.md` |
| **Phase 4** — Build | `project-sequencing-playbook.md` (Phase 4) | No template — build against signed-off specs |
| **Phase 5** — Test | `project-sequencing-playbook.md` (Phase 5), completed test plan | No template — execute test plan |
| **Phase 6** — UAT | `project-sequencing-playbook.md` (Phase 6) | No template — client-nominated users test |
| **Phase 7** — Deploy | `project-sequencing-playbook.md` (Phase 7) | No template — handover, runbook, disclosure |
| **Phase 8** — Monitor and iterate | `project-sequencing-playbook.md` (Phase 8) | No template — observability, cost monitoring, change requests |

The dependency chain is fixed: agent definition → architecture → tool designs → system prompt → test plan → build → test → UAT → deploy. Nothing in a later phase begins until the relevant prior phase outputs are signed off.

---

## Engagement Setup Checklist

Complete before the first substantive conversation:

- [ ] Claude.ai Project created for this engagement
- [ ] `agent-development-standards.md` uploaded to Project Knowledge
- [ ] `tech-stack-framework.md` uploaded to Project Knowledge
- [ ] `project-sequencing-playbook.md` uploaded to Project Knowledge
- [ ] `templates/project-instructions-template-v1.md` filled and set as custom instructions
- [ ] Opening message filled from `templates/orchestrator-prompt-template-v1.md` and sent in the ORCHESTRATOR conversation
- [ ] Templates uploaded as needed per phase — not all at once

Every conversation for the engagement runs inside that Project, named `[PHASE#]_[Topic]`. The ORCHESTRATOR is a single long-running thread that receives updates from every other conversation.

---

## File Inventory

```
/mnt/skills/user/agent-builder/
├── SKILL.md                                        — this file
├── README.md                                       — human-readable onboarding guide for the PM
├── agent-development-standards.md                 — universal design principles (read first, always)
├── tech-stack-framework.md                        — tooling decision framework (thunk.ai → n8n → custom code)
├── project-sequencing-playbook.md                 — engagement phases, document discipline, conversation workflow
└── templates/
    ├── project-instructions-template-v1.md        — Phase 0: Claude.ai Project setup
    ├── orchestrator-prompt-template-v1.md          — Phase 0: first orchestrator message
    ├── agent-definition-template-v1.md             — Phase 2: what the agent does
    ├── architecture-template-v1.md                 — Phase 2: how it is built and deployed
    ├── tool-design-template-v1.md                  — Phase 3: one per tool
    ├── system-prompt-template-v1.md                — Phase 3: the agent's system prompt
    └── test-plan-template-v1.md                    — Phase 3: test cases and pass criteria
```

---

## Filling the Templates

**Filling order and dependencies:**

1. Start with project instructions (Phase 0) — this sets the context for every conversation that follows.
2. The dependency chain is fixed: agent definition → architecture → tool designs → system prompt → test plan → build.
3. Each template's header states what must be settled before it can be filled.
4. All templates use `[SQUARE BRACKETS]` for placeholders. When no brackets remain, the document is complete.
5. Templates are OpenAI-native. `> **Claude note:**` markers indicate where to adapt for Claude-as-runtime engagements.

**Document naming for client projects:** All documents are versioned in the filename (`[name]-v1.md`). Version increments on substantive changes. Phase prefix is optional but recommended for larger engagements: `p2-agent-definition-v1.md`. The playbook's Document Discipline section is the full specification.

---

## Working Rules (summary)

- One topic per conversation.
- Handover prompt for every new conversation.
- Decisions are documented — not left in conversation history.
- Impact target check at the end of every conversation that produces a decision or document.
- Document patches use exact FIND/REPLACE strings confirmed against current text.
- No accumulated patches — if identified, patch immediately.
- The PM owns all documents. The dev team owns implementation.

The playbook's Document Discipline section is the full reference.

---

## Provider Convention

Agents built using this skill run on **OpenAI models** (GPT-4o and successors). Claude manages the project. All templates contain `> **Claude note:**` inline markers for adaptation to Claude-as-runtime engagements. The agent development standards document is Claude-specific in its implementation sections but universal in its design principles.
