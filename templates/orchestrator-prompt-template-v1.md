# Orchestrator Prompt Template — Agent Builder Kit

> **How to use this template.** This message is sent once, as the opening message in the ORCHESTRATOR conversation, after the Claude.ai Project has been created and the project instructions have been set as custom instructions. It orients Claude to the current state of the engagement, confirms what is in place, and opens the first piece of work. Fill every `[SQUARE BRACKET]` placeholder before sending. Then delete all guidance blocks (lines beginning with `>`).

> **What this is not.** It is not a repeat of the project instructions. Working rules, quality standards, document storage locations, and key decisions all live in the project instructions — Claude reads those automatically. This message says "here is where we are right now and here is what is next." If you find yourself copying sections from the project instructions into this prompt, stop — that content belongs in the instructions, not here.

> **When to use it.** At the start of a new engagement, once Phase 0 is underway. Also useful when resuming an engagement after a break — update the Engagement State and Delivery Roadmap sections and resend.

---

## Version History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | [DATE] | [AUTHOR] | Initial orchestrator prompt from template |

*Increment the version number and add a row when you materially revise this prompt — not for routine status updates. Status updates happen by resending the prompt with updated section content.*

---

## Section 1 — Confirmation

> **What belongs here.** Before any substantive work begins, Claude must confirm it has access to what it needs. This is not a formality — a missing document or an unloaded skill means decisions will be made without the relevant context. If Claude cannot confirm all three items below, stop and fix the setup before proceeding.

> **What does not belong here.** Do not ask Claude to summarise the project instructions back to you — that is overhead without value. The confirmation is: yes I can see these documents, yes the state matches what you have described, here is what I will do next.

Ask Claude to confirm the following before doing anything else:

1. **Project instructions.** Claude has read the project instructions for this engagement and can confirm the key decisions table, document naming convention, provider split, and working rules are visible.

2. **Skill documents.** The following documents are in Project Knowledge and readable:
   - `agent-development-standards.md`
   - `tech-stack-framework.md`
   - `project-sequencing-playbook.md`
   - [ANY ADDITIONAL DOCUMENTS UPLOADED FOR THIS ENGAGEMENT]

3. **Engagement state.** The engagement state in Section 2 of this prompt matches Claude's understanding of where this project stands. If anything in Section 2 contradicts what is in the project instructions, flag the contradiction before proceeding.

> **Example (email triage agent, Phase 0 complete, about to start Phase 1).**
>
> *Please confirm before doing anything else:*
> *1. You have read the project instructions and can see the key decisions table, the deliverables list, and the working rules.*
> *2. The following documents are in Project Knowledge: `agent-development-standards.md`, `tech-stack-framework.md`, `project-sequencing-playbook.md`, `capability-map-v1.md`, `stakeholder-map-v1.md`.*
> *3. The engagement state in Section 2 of this prompt — Phase 0 complete, capability map and stakeholder map produced, Phase 1 not yet started — matches what the project instructions describe.*

---

## Section 2 — Engagement State

> **What belongs here.** A table of every deliverable produced so far, its status, and any notes on decisions or gaps embedded in it. For a brand-new engagement, this may contain only the Phase 0 outputs or nothing at all. For an engagement resuming after a break, this table is the primary way to catch Claude up on what has happened since the project instructions were last updated.

> **What does not belong here.** The key decisions table from the project instructions. Decisions that are already in the project instructions should not be repeated here — reference the instructions ("all key decisions are in the project instructions") and list only decisions made after the instructions were last updated. Copying the decisions table here creates two sources of truth and guarantees they will diverge.

**Key decisions:** All settled decisions are in the project instructions. Decisions made since the instructions were last updated (version [X.X], [DATE]) are listed below.

| Decision | Choice | Notes |
|---|---|---|
| [DECISION MADE SINCE LAST INSTRUCTIONS UPDATE] | [CHOICE] | [NOTES] |

> *If the project instructions are fully current, replace the table above with: "No decisions made since the project instructions were last updated."*

**Deliverables to date:**

| # | Phase | Document | Filename | Status | Notes |
|---|---|---|---|---|---|
| [N] | [PHASE] | [DOCUMENT NAME] | `[filename]` | Done / In progress / Not started | [ANY RELEVANT NOTES — decisions embedded, gaps flagged] |

> **Example (email triage agent, Phase 0 complete).**
>
> *Key decisions: No decisions made since the project instructions were last updated (v0.1, [DATE]).*
>
> | # | Phase | Document | Filename | Status | Notes |
> |---|---|---|---|---|---|
> | 1 | 0 | Capability map | `capability-map-v1.md` | Done | Confirmed: routing agent (not autonomous). One RAI flag: the paralegal currently doing manual triage is not yet aware of the project — stakeholder map records this. |
> | 2 | 0 | Stakeholder map | `stakeholder-map-v1.md` | Done | Three groups: the firm's admin team (operating the agent), clients (receiving acknowledgements), the paralegal whose role is affected. Paralegal is a named gap — she needs to be informed before Phase 6 UAT. |

---

## Section 3 — Delivery Roadmap

> **What belongs here.** The full sequence of steps from the current state to deployment, with a status for each. This is the engagement-specific version of the Phase 0–8 sequence in the playbook — not the generic playbook list, but a concrete ordered list that reflects what this engagement actually requires. If a phase is not applicable (e.g. UAT is being run by the client's own QA team rather than as a formal phase in this engagement), say so explicitly with the reason. Never silently skip a phase.

> **What does not belong here.** Rationale for the phase sequence — that lives in the playbook. Technical design choices — those live in the architecture document. This is a status board, not a design document.

**Current phase:** [PHASE NAME AND NUMBER]

| # | Step | Phase | Status | Notes |
|---|---|---|---|---|
| 1 | [STEP DESCRIPTION] | [PHASE] | Done / In progress / Not started | [NOTES, DEPENDENCIES, BLOCKING CONDITIONS] |

> *Use "Blocked by [reason]" in the Notes column when a step cannot start. Use "Not applicable — [reason]" for phases that are being skipped. Never leave a phase out without an explicit note.*

> **Example (email triage agent, Phase 0 complete, about to start Phase 1 Discovery).**
>
> *Current phase: Phase 1 — Discovery*
>
> | # | Step | Phase | Status | Notes |
> |---|---|---|---|---|
> | 1 | Capability map | 0 | Done | |
> | 2 | Stakeholder map | 0 | Done | |
> | 3 | Claude.ai Project setup + conventions confirmed | 0 | Done | |
> | 4 | Client environment discovery | 1 | Not started | **Next.** Must answer data residency question before tech stack recommendation can be made. |
> | 5 | Open questions resolved | 1 | Not started | Blocked by: environment discovery |
> | 6 | Success criteria confirmed | 1 | Not started | |
> | 7 | First-pass tech stack recommendation | 1 | Not started | Blocked by: environment discovery |
> | 8 | Engagement brief | 1 | Not started | Blocked by: all Phase 1 steps |
> | 9 | Agent definition | 2 | Not started | Blocked by: engagement brief sign-off |
> | 10 | Architecture design | 2 | Not started | Blocked by: agent definition |
> | 11 | Tool designs | 3 | Not started | Blocked by: architecture |
> | 12 | System prompt | 3 | Not started | Blocked by: tool designs |
> | 13 | Test plan | 3 | Not started | Blocked by: system prompt. Sign-off gates build start. |
> | 14 | Build | 4 | Not started | Blocked by: test plan sign-off |
> | 15 | Testing (internal) | 5 | Not started | |
> | 16 | UAT | 6 | Not started | Note: UAT to include the paralegal (flagged in stakeholder map) before sign-off. |
> | 17 | Deploy | 7 | Not started | |
> | 18 | Monitor and iterate | 8 | Not started | |

---

## Section 4 — Immediate Open Work

> **What belongs here.** The next conversation to open — described in enough detail that it can be copied and used as the opening message in that conversation thread. This is the handover prompt for the next piece of work. It must specify: the conversation name (following the `[PHASE#]_[Topic]` convention), what the conversation should produce, which documents Claude must read before starting, and any constraints or context not already in the project instructions.

> **What does not belong here.** Background context that is already in the project instructions or in the documents Claude will read. The handover prompt is a specification for the next conversation, not a briefing for someone who has never seen the project.

> **Guidance on completeness.** A PM should be able to copy this section, open a new conversation, and paste it as the opening message. If it requires editing before it can be sent, the section is not complete.

---

**Next conversation:** `[PHASE#_TopicName]`

**Goal:** [ONE SENTENCE — what decision will be made or what document will be produced]

**Output:** [SPECIFIC DELIVERABLE — filename and format, or named decision with documentation location]

**Read before starting:**
- `[FILENAME]` — [WHY IT IS RELEVANT]
- `[FILENAME]` — [WHY IT IS RELEVANT]

**Constraints and context:**
- [ANY CONSTRAINT OR CONTEXT THAT IS NOT IN THE PROJECT INSTRUCTIONS OR THE DOCUMENTS LISTED ABOVE]

**Output instruction:**
Produce the complete document as a downloadable `[filename].md` file using the file creation tool. Do not create an artefact or code block.

---

> **Example (email triage agent, opening Phase 1 Discovery with environment discovery).**
>
> ---
>
> **Next conversation:** `P1_EnvironmentDiscovery`
>
> **Goal:** Produce the client environment discovery document — a structured record of Northfield Legal's deployment infrastructure, approved vendor list, data residency requirements, security constraints, and infrastructure ownership. These are the inputs to the tech stack decision tree.
>
> **Output:** `environment-discovery-v1.md` — a structured document with named fields and confirmed answers, following the format specified in Phase 1 of the playbook.
>
> **Read before starting:**
> - `project-sequencing-playbook.md` — specifically the Phase 1 section on client environment discovery: the named fields, the questions to answer, and why each matters for the tech stack decision.
> - `capability-map-v1.md` — the capability map confirms the agent's scope and the systems it will need to touch. The environment discovery must confirm whether those systems are accessible under the client's infrastructure constraints.
> - `tech-stack-framework.md` — the enterprise constraint gate at the top of the decision tree uses the environment discovery outputs directly. Read this before the conversation so the right questions are asked.
>
> **Constraints and context:**
> - Northfield Legal is subject to UK GDPR. Data residency is a likely constraint — the environment discovery must confirm whether any processing must stay within the UK or EU before a cloud provider recommendation can be made.
> - The client contact for infrastructure questions is [CLIENT INFRASTRUCTURE CONTACT]. Questions about approved vendor lists and security constraints should be directed to them, not assumed.
> - If any field in the environment discovery document cannot be confirmed before Phase 2 begins, that field becomes an open question with a named owner. Do not leave fields blank.
>
> **Output instruction:**
> Produce the complete document as a downloadable `environment-discovery-v1.md` file using the file creation tool. Do not create an artefact or code block.
>
> ---

---

## Section 5 — Blocking Dependencies

> **What belongs here.** Anything that must be resolved before the next step can proceed. Client decisions still pending. Access that has not been granted. Stakeholder sign-offs outstanding. Regulatory confirmations that have not come back. Be specific — "waiting on client" is not a blocking dependency; "waiting for [CLIENT CONTACT] to confirm whether Microsoft 365 data processing agreements permit UK-to-US data transfer for the routing tool" is a blocking dependency.

> **If nothing is blocking, say so explicitly.** "Nothing is currently blocking the next step" is a valid and useful answer. Do not leave this section empty without explanation.

**Blocking the next step:**

- [SPECIFIC DEPENDENCY — who owns it, what is needed, and what it unblocks]

> *If nothing is blocking: "Nothing is currently blocking `[NEXT CONVERSATION NAME]`. Proceed when ready."*

> **Example (email triage agent).**
>
> - **Data residency confirmation** — [CLIENT INFRASTRUCTURE CONTACT] has not confirmed whether Microsoft 365 agreements at Northfield permit UK-to-US data transfer. This must be answered before the tech stack recommendation can be made. Owner: [PM NAME]. Expected by: [DATE].
> - **Paralegal stakeholder engagement** — The paralegal whose role is affected by this agent has not been informed the project exists. This does not block Phase 1, but it must be resolved before UAT (Phase 6). Owner: [CLIENT HR/OPERATIONS CONTACT]. Note in stakeholder map.

---

## Section 6 — Impact Target Discipline Reminder

> **What belongs here.** A short, firm restatement of the impact target discipline. This section exists because the orchestrator conversation is where drift is caught — if a PM forgets to run the check at the end of a conversation and carries the update into the orchestrator, the orchestrator must prompt it. This reminder is here so Claude reads it at the start of the engagement, before any documents are produced, and does not need to be told again.

> **Do not abbreviate this section.** It is short. Copy it as written.

The impact target check is not optional. It is not abbreviated. It is not deferred.

Every conversation that produces a document or decision ends with an explicit answer to:

> **"Which existing documents are now stale as a result of this conversation, and what exactly changes in each one?"**

If there are impact targets, each one is logged with exact FIND/REPLACE strings confirmed against the current document text. If there are none, that is stated explicitly: "No existing documents are affected by this conversation."

Patches are applied by the PM before the next conversation begins. A patch identified in one conversation and not applied before the next is document drift. Accumulated drift across conversations is a process failure.

The orchestrator conversation is where drift is caught. If an orchestrator update arrives without an explicit impact target log, ask for it before confirming the update.

---

*This template traces to `project-sequencing-playbook.md` (v1.6), `project-instructions-template-v1.md` (v0.1), and `agent-development-standards.md` (v2.0). Review when any companion document is updated. Increment the version number and add a row to the version history when making structural changes.*
