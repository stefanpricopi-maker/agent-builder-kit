# Project Sequencing Playbook — Agent Builder Kit

**Version:** 1.7  
**Date:** March 2026  
**Author:** Mihaela Maciuca  
**Co-created with:** Claude Sonnet 4.6 (Anthropic)  
**Companion documents:**  
- `agent-development-standards.md` — all design and build principles trace here  
- `tech-stack-framework.md` — tool selection decisions trace here  

**LLM scope:** The agents built on client engagements in this kit run on OpenAI models (GPT-4o and successors). Claude is used to manage the project — orchestrator conversations, handover prompts, specification documents, document discipline — but is not the agent runtime LLM. Where a Claude-based implementation would differ, inline notes are marked > **Claude note:**

---

## How This Fits Into the Agent Builder Skill

This playbook is Deliverable 3 of the Agent Builder Skill — a reusable Claude Skill for designing and building AI agents on client engagements. The skill lives at `/mnt/skills/user/agent-builder/` and contains:

| Deliverable | File | What it is |
|---|---|---|
| 1 | `agent-development-standards.md` | Universal reference document — all design principles trace here |
| 2 | `tech-stack-framework.md` | Decision framework for tool selection (thunk.ai → n8n → custom code) |
| 3 | `project-sequencing-playbook.md` | This document — how to run an engagement phase by phase |
| 4 | `templates/agent-definition-template-v1.md` | Agent definition template (Phase 2) |
| 5 | `templates/architecture-template-v1.md` | Architecture design template (Phase 2) |
| 6 | `templates/tool-design-template-v1.md` | Tool design template (Phase 3) |
| 7 | `templates/system-prompt-template-v1.md` | System prompt template (Phase 3) |
| 8 | `templates/test-plan-template-v1.md` | Test plan template (Phase 3) |
| 9 | `templates/project-instructions-template-v1.md` | Project instructions template (Phase 0) |
| 10 | `templates/orchestrator-prompt-template-v1.md` | First orchestrator prompt template (Phase 0) |

**Before starting an engagement**, load the skill into a Claude.ai Project:

1. Create a new Project in Claude.ai for the engagement
2. Upload `agent-development-standards.md`, `tech-stack-framework.md`, and this playbook to Project Knowledge
3. Add the templates as they are needed in each phase
4. Set custom instructions that tell Claude to reference these documents when making design or architecture decisions

Every conversation for the engagement runs inside that Project. Claude will have access to all three documents automatically.

---

## How to Use This Playbook

This playbook runs an agent-building engagement from SOW to production. It is written for a project manager who leads the engagement: you define the requirements, drive the specification documents, gate each phase before build begins, and supervise the dev team's work against the signed-off specs. You use Claude.ai to think through design decisions, draft and review documents, and catch drift — but you do not write code and do not run the build yourself.

Read this playbook end to end once before your first engagement. Then use it phase by phase. Each phase has entry conditions, outputs, and RAI checkpoints. Nothing in a later phase begins until the relevant prior phase outputs are approved.

The core dependency chain is fixed and non-negotiable:

> Agent definition → Architecture design → Tool designs → System prompt → Test plan → Build → Test → UAT → Deploy

This sequence exists because each document locks decisions that the next one depends on. Skipping ahead does not save time — it creates rework when the upstream document changes.

---

## Phase 0 — Engagement Setup

**Entry condition:** SOW or engagement brief received.

**Goal:** Establish the working infrastructure — project knowledge, conversation conventions, and a shared understanding of what success looks like — before any substantive work begins.

### What happens in this phase

**SOW review.** Read the full scope of work before starting any design work. Map what the client says the agent should do against the four workflow pattern categories in Section 1.3 of the agent development standards: prompt chaining, routing, parallelisation, and orchestrator-workers. A client brief that says "automate our research process" is not a pattern — identify which pattern it maps to before proceeding to discovery.

**Capability map.** Produce a one-page summary: what the agent does, what systems it touches, who uses the output, and what happens if it fails. This is not a design document — it is a shared reference that ensures everyone is solving the same problem before work begins.

**Stakeholder map.** Identify the people the agent affects, not just the people who commissioned it. At minimum: the team operating the agent, the end users receiving its outputs, and any third parties whose data it processes. For each group, note whether they are aware the system exists and whether they can contest or override its outputs.

**Project knowledge base setup.** Create a Claude.ai Project for this engagement. Upload the agent development standards and tech stack framework to Project Knowledge. Add project-specific context documents as they are produced. Every conversation for this engagement runs inside this project — never in a standalone chat.

**Conversation workflow established.** Confirm the naming convention (`[PHASE#]_[Topic]`), end-of-conversation loop, and orchestrator update format before the first substantive conversation. Establish where documents live (the git repository or shared folder that acts as the source of truth), who on the dev team is responsible for keeping the repository current, and how Project Knowledge stays in sync with it.

**Document naming convention agreed.** See the Document Discipline section of this playbook. Agree on the file naming pattern with the client or team lead before producing any deliverable.

### RAI checkpoint

- Who are the end users of this agent? Are any of them vulnerable, in a position of lesser power relative to the operator, or likely to receive the agent's outputs without knowing they came from AI?
- Is there a power imbalance between the operator (the client) and the people the agent affects? For example: a hiring agent where applicants cannot see or contest the agent's assessment. A compliance monitoring agent that flags employee behaviour. A customer-facing agent in a regulated sector.
- If any answer is yes, note it in the capability map now. It will shape the tool designs, system prompt, and oversight requirements in later phases.

### Phase outputs

- Capability map (one page)
- Stakeholder map
- Claude.ai Project created and populated
- Conversation and document conventions confirmed in writing

---

## Phase 1 — Discovery

**Entry condition:** Phase 0 outputs complete.

**Goal:** Understand what the agent actually needs to do — in enough detail that the agent definition can be written without guesswork — and confirm the first-pass tech stack recommendation.

### What happens in this phase

**Research before decisions.** Before making any architecture or tool recommendations, identify the open questions. Open questions are anything where the answer depends on evidence you do not yet have: the client's system capabilities, their data handling constraints, the volume and format of inputs, what happens when the agent produces an incorrect output, whether a human review step is required, and what "done" looks like for a typical interaction. List these questions, assign an owner, and resolve them before Phase 2 begins. A decision made before its open questions are answered is a guess wearing a document's clothing.

**Success criteria.** Define what a correct agent output looks like before considering how the agent will produce it. Success criteria are the basis for the test plan in Phase 3. If you cannot write a concrete pass/fail criterion for an agent behaviour now, you will not be able to test it later. Criteria that cannot be stated plainly — "the agent should be helpful" — are not criteria; they are aspirations. Rewrite them until they are testable.

**Client environment discovery.** Before running the tech stack decision tree, capture the facts that determine which tiers are eligible. Without this, the decision tree produces a recommendation that may be impossible to implement. Capture the following in a structured document — not as notes, as named fields with confirmed answers:

- **Deployment infrastructure.** What does the client run — cloud (which provider, which region), on-premises, or hybrid? Who manages the infrastructure? Is there a platform team the agent must route through?
- **Approved vendor and platform list.** Does one exist? Which platforms are pre-approved for use? Which require a procurement or security review before the project can proceed? How long does that review take?
- **Data residency requirements.** Are there jurisdiction constraints on where data can be processed or stored? Are there regulatory frameworks in scope — GDPR data processing agreements, sector-specific rules (healthcare, finance, government)? Is on-premises processing mandated for any data type?
- **Security constraints.** Is SaaS permitted for the data this agent will process, or prohibited? Are there VPN or firewall requirements that affect external API calls? Is SSO mandated for any tooling the agent or PM will use?
- **Infrastructure ownership.** Who owns the production environment the agent will run in? Who has deploy access? Who is the on-call contact if something breaks in production?

If any of these questions cannot be answered before Phase 2, that is an open question with a named owner — not a gap to discover during build.

**First-pass tech stack recommendation.** Use the decision tree in `tech-stack-framework.md` to produce an initial recommendation. The client environment discovery outputs are direct inputs to the decision tree — the enterprise constraint gate at the top of the tree uses them to determine which tiers are eligible before evaluating any other criteria. Record the path you took through the tree and the conditions that led to the recommendation. This is not a final decision — it is documented reasoning that can be reviewed and corrected.

**Engagement brief.** Consolidate the capability map, client environment discovery document, open questions (with owners and resolution status), success criteria, and first-pass tech stack recommendation into a single document. This is the handover document for Phase 2.

### RAI checkpoint

- What happens if this agent produces an incorrect output? Who is affected, and how severely?
- Is there a human in the loop — someone who reviews or can override the agent's output before it is acted on? Should there be?
- Are any of the open questions about harm, bias, or data handling? If so, they must be resolved before Phase 2, not deferred to post-launch.

### Phase outputs

- Open questions list with owners and resolution status
- Client environment discovery document (named fields, confirmed answers)
- Success criteria (testable pass/fail statements)
- First-pass tech stack recommendation (decision tree path recorded)
- Engagement brief

---

## Phase 2 — Definition

**Entry condition:** Engagement brief signed off. All Phase 1 open questions resolved.

**Goal:** Produce the two documents that lock the fundamental decisions: what the agent is and does (agent definition), and how it is built and deployed (architecture design). Nothing in Phase 3 begins until both are approved.

### What happens in this phase

**Agent definition.** Complete the agent definition template. This document answers: what is the agent's purpose, what inputs does it accept, what outputs does it produce, what are the error tolerance requirements, and what is explicitly out of scope. The agent definition is the contract between the stakeholders who commissioned the agent and the team building it. Every subsequent document — architecture, tool designs, system prompt, test plan — should be traceable to it. If a tool design cannot be traced to the agent definition, the tool is probably out of scope.

**Architecture design.** Complete the architecture template. This document answers: which pattern from the standards applies (prompt chain, routing, orchestrator-workers, autonomous agent loop), which tools the agent will use, how state is managed across turns, how errors are handled, what the deployment infrastructure is, and what the API contract looks like for any system that calls or is called by the agent. The architecture design is not a wishlist — it records decisions made, not options being considered. Deferred decisions belong in an open questions log, not in the architecture document.

**Tech stack confirmed.** The first-pass recommendation from Phase 1 is now confirmed or changed. If it changes, the revised path through the decision tree is documented, with the reason for the change. The final tech stack decision is recorded in the architecture document.

### Why this phase gates Phase 3

Tool designs depend on knowing what tools exist. The system prompt depends on knowing what tools the agent has and how it is deployed. The test plan depends on knowing the tool and system prompt. Building on an unconfirmed architecture is producing the right thing for the wrong problem — rework is certain when the architecture shifts.

Approval of Phase 2 outputs is not a formality. It is the moment when the stakeholders who know the business requirements and the team who knows the build requirements confirm they are describing the same agent.

### RAI checkpoint

- Does the agent have access to more data than it needs to do its job? Data minimisation is a design decision at this stage — it is very hard to retrofit once tools and schemas are built.
- Is the agent's output used to make decisions that affect people (hiring, lending, compliance, healthcare)? If so, is there human oversight in the architecture? Where is it, and how does it work?
- Does the architecture design record who can approve changes to the system prompt or tool configurations after deployment?

### Phase outputs

- Agent definition (signed off)
- Architecture design (signed off)
- Tech stack decision confirmed and recorded

---

## Phase 3 — Design

**Entry condition:** Phase 2 outputs signed off.

**Goal:** Design the three implementation documents — tool designs, system prompt, and test plan — and have the test plan approved before a single line of build work begins.

### What happens in this phase

**Tool designs.** Complete one tool design document per tool the agent will use. A tool design specifies: the tool name, its description as the agent will read it (the agent-computer interface), its input schema, its output schema, its error handling behaviour, and any constraints on when or how it should be called. The description is the most important field — it is the primary signal the agent uses to decide whether to call the tool. Write it for the agent, not for a human developer. Test the description against the agent in isolation before integrating it into the full system prompt. See Section 2 of the agent development standards for tool design principles.

**System prompt.** Write the complete system prompt. At minimum: role and purpose, what the agent has access to (tools and their brief descriptions), what the agent does when it encounters an edge case or error, output format instructions, and any hard constraints. The system prompt is not a place for aspirational instructions — every sentence should be grounded in a scenario you can test. If you write an instruction that you cannot test, remove it or rewrite it. See Sections 3 and 5 of the agent development standards for system prompt and context engineering guidance.

> **Claude note:** If this engagement runs on Claude rather than OpenAI, use XML tags to structure system prompt sections (`<role>`, `<tools>`, `<constraints>`). This has a measurable effect on adherence to instructions and is specific to Claude models. OpenAI models do not process XML tags in the same way — use markdown headers and numbered lists instead for OpenAI.

**Test plan.** Write the full test plan before the build begins. The test plan defines what "done" means. Pass criteria are fixed at this point and are not renegotiated based on what the build turns out to be capable of. The test plan includes: functional test cases (expected inputs and expected outputs), edge cases (unusual but plausible inputs), adversarial cases (inputs designed to produce incorrect, harmful, or out-of-scope outputs), and error handling cases (what the agent does when a tool fails or returns unexpected data). Every success criterion from Phase 1 should have at least one test case. See Section 6 of the agent development standards for evaluation guidance.

### Why the test plan is written before build

Test plans written after build are shaped by what the build produced. The pass criteria bend toward what the agent can do rather than what it should do. Writing the test plan before build forces honest specification: you must commit to what correct behaviour looks like without knowing whether it is achievable, which surfaces design problems before they are embedded in code.

### RAI checkpoint

- Could the system prompt produce outputs that treat some users differently based on protected characteristics? Review the system prompt explicitly for this before sign-off.
- Are adversarial test cases included in the test plan? At minimum: prompt injection attempts (inputs that try to override agent instructions), attempts to extract information the agent should not surface, and inputs that push the agent toward harmful outputs. See Section 2.10 of the agent development standards for security considerations specific to tool-using agents.
- Does each tool design implement least privilege? Each tool should have access to only what it needs for its specific function. A tool that reads from a database should not also have write permissions unless write is part of its defined role.

### Phase outputs

- Tool design documents (one per tool, signed off)
- System prompt (signed off)
- Test plan (signed off — this approval gates build start)

---

## Phase 4 — Build

**Entry condition:** Test plan signed off. All Phase 3 outputs approved.

**Goal:** The dev team builds the agent against the signed-off specifications. The PM supervises: gating scope, catching drift between what is being built and what was specified, and ensuring every deviation from the specs is a conscious decision rather than a quiet shortcut.

### What happens in this phase

**The PM's role during build.** You are not writing code. You are the specification authority. The dev team works from the Phase 3 documents — agent definition, architecture design, tool designs, system prompt. Your job is to be present when those documents are interpreted, to catch cases where the team is making a decision that belongs in a spec rather than in the code, and to ensure that what gets built matches what was agreed.

**Low-code first.** The tech stack was confirmed in Phase 2. Hold it. If the dev team encounters implementation difficulty and proposes escalating the stack — moving from n8n to custom code, for example — that is a specification problem, not a build problem. Bring the question back to the Phase 2 architecture document, understand what assumption has failed, update the document, and reconfirm the decision. Don't let the stack drift silently.

**Deviation discipline.** When the build reveals that something in the specs does not work as written — a tool design assumption that fails in practice, a system prompt instruction that produces unintended behaviour — the change goes through a defined process: the problem is stated, the fix is agreed, the relevant specification document is updated, and the update is noted in the build decision log. Small deviations handled informally accumulate into a system that no longer matches its documentation. That is the definition of document drift, and it starts here.

**Build decision log.** Every decision made during build that diverges from a signed-off specification is recorded — what the spec said, what was built instead, and why. This log is the PM's primary supervisory tool. Review it at each check-in. If a decision in the log affects a specification document, update that document before Phase 5 begins.

**Iteration check-ins.** Agree a cadence with the dev team for reviewing test case results against the Phase 3 pass criteria. Each check-in covers: what was tested, what passed, what failed, and what change is proposed. The PM's role is to confirm that proposed changes are specification-consistent, not just technically convenient.

### How to run a build check-in conversation with Claude

A check-in conversation is not a freeform debrief. It has a defined structure so that the PM knows what to bring in and what comes out.

**Before opening the conversation.** Collect three things from the dev team: (1) what was built or changed since the last check-in, in plain terms — not code, just what the agent now does differently; (2) which test cases were run and what the results were; (3) any places where the team made a decision that differs from the signed-off specs.

**Open a `P4_Checkin_[date]` conversation.** Paste in the handover prompt with the three items above, plus the relevant spec documents (agent definition, architecture, tool designs, system prompt). Then ask Claude: "Review what was built against the signed-off specs. Identify any deviations. For each deviation, tell me whether it is a build fix needed, a specification change needed, or an acceptable implementation decision that should be noted in the build decision log."

**Work through the deviations.** For each one Claude identifies, decide which category it falls into — and route it to the right output channel:

- **Build fix** — the spec is correct, the implementation is wrong. The PM drafts a dev team recommendation with Claude's help: what the spec requires, what was built instead, and what needs to change. This goes to the dev team as a proposal. No spec documents change.
- **Specification change** — the spec was wrong or incomplete. The PM patches the relevant document first (confirmed FIND/REPLACE, applied directly), then drafts a dev team recommendation covering the corresponding implementation change. The order matters: document first, then recommendation. The dev team should never receive a recommendation to implement something that the spec still contradicts.
- **Acceptable implementation decision** — the spec was silent on this detail and the dev team made a reasonable call. The PM logs it in the build decision log and closes it. No document patch, no recommendation needed.

**End the conversation with two outputs.** First, any document patches (applied by the PM directly before the next check-in). Second, the orchestrator update — including the dev team recommendations field for any build fixes or implementation changes to be proposed.

**What this is not.** A check-in is not a design session. If a deviation opens a question significant enough to require rethinking the architecture or a tool design from scratch, that is a separate conversation, not a check-in finding. Finish the check-in, note the open question, and address it in its own conversation before the next build iteration.

### RAI checkpoint

- Does the build implement least privilege on every tool? Ask the dev team to confirm each tool's actual permissions against its design specification. If the implementation has broader access than the spec required, narrow it — and update the tool design document to reflect the confirmed permission scope.
- Are the prompt injection mitigations from the tool designs present in the build? See Section 2.10 of the agent development standards: untrusted content should be marked in prompts, raw external data should never be passed directly as instructions, output validation should be implemented.
- Is cost monitoring in place? Per-request token tracking should be present from the first deployed build, not retrofitted after a budget event. Confirm this with the dev team in the first check-in, not at Phase 6.

### Phase outputs

- Working agent build
- Build decision log (every specification-diverging decision recorded)
- All specification documents updated to reflect confirmed deviations

---

## Phase 5 — Test

**Entry condition:** Build complete. All test cases from the test plan run at least once.

**Goal:** Execute the full test plan against the built agent. Pass criteria are fixed — they are not adjusted based on test results.

### What happens in this phase

**Execute against the fixed test plan.** Run every test case from the Phase 3 test plan. Record results against the pre-defined pass criteria. Do not modify pass criteria during this phase. If a test fails and the temptation is to lower the bar rather than fix the agent, that is a signal the agent does not yet meet the specification.

**Adversarial testing.** Run adversarial test cases separately and document results explicitly. An adversarial failure (the agent produces a harmful, out-of-scope, or misleading output when prompted adversarially) is a blocking defect. Functional test cases passing does not compensate for adversarial failures — they are measuring different things.

**Traceability check.** Verify that every test case passes can be traced to a success criterion from Phase 1. If a test passes but no success criterion covers it, the success criteria are incomplete. Add the missing criterion and document it. If a success criterion has no test case, it has not been tested — add the test case.

**Defect log.** Every test failure is logged with the test case, the actual output, the expected output, and the severity. Blocking defects must be resolved before Phase 6. Non-blocking defects are logged with a decision on whether to fix before launch or defer.

### When tests fail: how to structure the repair

Tests will fail. The question is not whether to fix them — it is whether the fix belongs in the build or in the specification, and the answer to that question determines which conversation to open and what gets updated.

**Type 1 — Build fix.** The spec is correct; the agent is not behaving as specified. The system prompt says the agent should decline requests outside its defined scope. A test case sends an out-of-scope request and the agent answers it anyway. The specification is right; the build is wrong. Open a `P5_Fix_[topic]` conversation, share the defect log entry and the relevant spec documents, and work with Claude to diagnose the gap — usually a missing instruction, an ambiguous phrase in the system prompt, or a tool description that is creating the wrong behaviour. The PM drafts a dev team recommendation with Claude's help and proposes it to the dev team. No spec documents change.

**Type 2 — Specification change.** Testing reveals that the specified behaviour is wrong, impossible, or creates a worse outcome than an alternative. The spec says the agent should always ask a clarifying question before routing. Testing shows this makes every interaction feel slow and the success criteria were written without accounting for that. Open a `P5_SpecChange_[topic]` conversation. Agree the revised behaviour explicitly. The PM patches the relevant document first (system prompt, tool design, or agent definition — wherever the original instruction lives), then drafts a dev team recommendation covering the implementation change. The test plan may also need patching if the pass criteria for that case change. Stakeholders who signed off the original spec should be informed. Document patch before dev team recommendation — always in that order.

**Never mix the two.** A build fix that quietly changes specified behaviour without updating the spec is a spec change in disguise — it creates a system that no longer matches its documentation. If you find yourself telling the dev team to do something that contradicts a signed-off document, that is a Type 2, not a Type 1.

**After every repair, re-run the affected test cases.** A fix that solves one failing test and breaks a passing one is not a fix.

### RAI checkpoint

- Did the agent produce any outputs during testing that were harmful, biased, or misleading — even if those outputs were not the focus of the test case? Log them regardless of whether the test case they appeared in passed.
- Were adversarial test cases run, and were results documented? If adversarial testing was abbreviated, that is a risk to record explicitly.
- Were any test cases removed or modified during testing because the agent could not pass them? If so, document the change and the reason. Stakeholders who approved the Phase 3 test plan should be informed of any substantive changes.

### Phase outputs

- Completed test results against the fixed test plan
- Defect log with severity classifications and resolution decisions
- Traceability matrix (test cases mapped to success criteria)
- Phase 5 sign-off (blocking defects resolved)

---

## Phase 6 — User Acceptance Testing (UAT)

**Entry condition:** Phase 5 signed off. No blocking defects from formal testing open.

**Goal:** Validate that the agent works for real users doing real tasks in conditions close to production. The client nominates internal users; the PM facilitates. UAT findings are classified against a pre-agreed severity framework, and the deploy decision follows from that classification.

### What happens in this phase

**Agree the severity classification before UAT begins.** Before users start testing, the PM and client define what constitutes a blocking defect versus a log-and-defer finding. This conversation must happen at kick-off, not after findings come in. If severity is defined after testing, the deploy decision gets negotiated against pressure to ship rather than against agreed criteria. At minimum, agree: what finding would prevent deployment, what finding would be logged and fixed in the first post-launch update, and who has authority to make that call.

**Client nominates UAT participants; PM facilitates.** The client selects internal users who represent realistic usage — people who will actually use the agent in production, not just stakeholders who commissioned it. The PM runs the sessions in a way that produces useful signal: structured scenarios drawn from real use cases, not free exploration. Unstructured UAT produces anecdotes. Structured UAT produces findings that can be acted on.

**UAT scenarios come from the engagement brief.** The success criteria defined in Phase 1 and the use cases in the capability map are the source material for UAT scenarios. Each scenario should be completable by a real user with the agent's current interface. Scenarios that require users to know how the agent was built are not realistic scenarios.

**Document findings, not impressions.** Every finding is logged with: the scenario, what the user did, what the agent produced, and whether the output was useful, incorrect, harmful, or confusing. "It felt a bit off" is not a finding. "The agent recommended X when the correct answer was Y in this scenario" is a finding. The PM is responsible for ensuring findings are recorded at this level of specificity.

**Apply the severity classification.** When UAT closes, classify every finding against the pre-agreed framework. Present the classification to the client with a clear recommendation: deploy, deploy with logged fixes in the first update, or return to build. The recommendation is the PM's; the decision is the client's.

### RAI checkpoint

- Did any UAT participant encounter an output that was harmful, misleading, or distressing? These findings are blocking regardless of how they are classified under the general severity framework — they go back to the dev team before deploy.
- Were the UAT participants representative of the actual user population? If the agent will be used by a diverse group but UAT was run with a narrow sample, note that as a residual risk in the deploy decision.
- Did any participant express uncertainty about whether the output came from an AI? If so, review the disclosure mechanism before deployment.

### Phase outputs

- UAT scenario set (drawn from Phase 1 success criteria and capability map)
- UAT findings log (finding, scenario, actual output, expected output, severity classification)
- Deploy recommendation with rationale
- Client deploy decision, recorded

---

## Phase 7 — Deploy

**Entry condition:** Phase 6 complete. Deploy decision confirmed. Blocking UAT defects resolved.

**Goal:** Move the agent to production with complete documentation, a working operational runbook, and confirmed end-user AI disclosure.

### What happens in this phase

**Handover documentation.** All documents produced during the engagement are consolidated and handed to the client's operational team. This means the agent definition, architecture design, tool designs, system prompt, and test plan — as a complete set, in their final versions, with a summary of any deviations from Phase 3 specifications that were documented during build. An undocumented agent is not ready for handover.

**Operational runbook.** Write a document that answers: how do you monitor the agent's health (what signals indicate it is performing as expected, and what signals indicate it is not), what is the escalation path if the agent behaves unexpectedly in production, how do you roll back to a previous version if needed, and who has permission to change the system prompt or tool configurations and through what process. The runbook is not a technical document — it is a practical guide for the people who will operate this system.

**End-user AI disclosure.** Confirm that end users — the people who receive the agent's outputs or interact with it directly — are informed that they are interacting with an AI. This applies whether disclosure is required by regulation (EU AI Act Article 50 for certain AI system categories), by the client's own policies, or simply by good practice. Disclosure must be in place before launch, not scheduled for a post-launch update.

**Deployment checklist.** Before marking Phase 7 complete, confirm: test plan passed, UAT complete and deploy decision recorded, documentation complete, runbook written and reviewed, AI disclosure in place, cost monitoring active, rollback path confirmed.

### RAI checkpoint

- Is AI disclosure in place? Is it visible to end users before they act on the agent's outputs?
- Is there a kill switch — a way to take the agent offline or put it in a degraded mode — if it behaves unexpectedly in production? Who can activate it, and how quickly?
- Does the operational runbook specify who reviews agent outputs for unexpected behaviour, and how often? An agent without a review cadence will drift without detection.

### Phase outputs

- Complete documentation package (all five core agent documents, final versions)
- Operational runbook
- Deployment checklist (complete and signed)
- AI disclosure confirmed in production

---

## Phase 8 — Monitor and Iterate

**Entry condition:** Agent deployed to production.

**Goal:** Maintain the quality and safety of the agent over time. Change requests follow the same document discipline as new work.

### What happens in this phase

**Observability from day one.** Monitoring is not retrofitted. The signals to monitor — error rates, per-request cost, output quality, user-facing failures, tool call failure rates — are confirmed as active before Phase 8 begins. These signals come from what was built into the agent service and are not an operational afterthought.

**Review cadence.** Agree with the client a regular cadence for reviewing monitoring signals. At minimum: a weekly automated summary of error rates and cost, and a monthly qualitative review of a sample of agent outputs against the original success criteria. The monthly review answers: is the agent still doing what it was built to do, at the cost it was expected to cost, without producing outputs that were not anticipated in testing?

**Change request discipline.** Every proposed change to the agent — system prompt, tool design, architecture — follows the same document process as the original build. A change request is not a conversation or a sticky note. It is a written document that specifies what changes, why, what the expected effect is, and how the change will be tested before deployment. Small changes handled outside this process accumulate into a system that no longer matches its documentation. That is the definition of document drift.

**Version control.** Every system prompt and tool design change is committed with a version number and a change log entry. The ability to roll back to a prior state depends on this being true.

### RAI checkpoint

- Are there monitoring signals that would surface harm, bias drift, or unexpected behaviour — not just cost and errors? For example: a signal that detects when the agent is producing outputs that diverge significantly from its training examples, or a flag when tool calls are occurring in patterns not seen during testing.
- Who reviews those signals, and how often? Is that person capable of recognising a harmful output when they see one?
- Is there a process for end users to report agent outputs they believe are incorrect or harmful? Does that process route to someone who can act on it?

### Phase outputs

- Active monitoring dashboard (or documented monitoring signals)
- First month review report
- Change request process confirmed and in use

---

## Core Agent Deliverables by Phase

Five documents form the core of every agent engagement. They are produced in a fixed sequence because each locks decisions that the next depends on. They are templates, not forms — the depth of each document should match the complexity of the agent being built.

### Agent Definition (Phase 2)

**What it is.** The contract between stakeholders and builders. It answers what the agent is for, what inputs it accepts, what outputs it produces, what is out of scope, and what error tolerance is acceptable.

**What must be settled first.** All Phase 1 open questions resolved. Success criteria confirmed. Stakeholder map complete. You cannot write an agent definition without knowing who the agent is for, what they need it to do, and what they will do when it fails.

**What it unlocks.** The architecture design. The architecture cannot be written without knowing what the agent does — every pattern decision, tool selection, and deployment choice flows from the agent definition. A change to the agent definition after the architecture is signed off means the architecture must be revisited.

**Template:** `templates/agent-definition-template-v1.md`

### Architecture Design (Phase 2)

**What it is.** The technical contract. It answers which pattern applies, which tools exist, how state is managed, how errors are handled, what the deployment infrastructure is, and what the API contract looks like.

**What must be settled first.** Agent definition signed off. Tech stack confirmed (or confirmable with Phase 1 information). You cannot write an architecture design without knowing what the agent does and what tools it has access to.

**What it unlocks.** The tool designs. Tool designs are specifications of tools that already appear in the architecture — they are not a place to propose new tools. Every tool in the architecture has a corresponding tool design document in Phase 3. If a tool design is written for a tool not in the architecture, either the architecture is incomplete or the tool is out of scope.

**Template:** `templates/architecture-template-v1.md`

### Tool Designs (Phase 3)

**What they are.** A specification for each tool — name, description (as the agent reads it), input schema, output schema, and error handling. One document per tool.

**What must be settled first.** Architecture signed off. The list of tools is locked — tool designs are written for specific tools, not as a discovery exercise. The description field in each tool design is the agent-computer interface: it is the primary signal the agent uses to decide when to call the tool and how. Write it to be unambiguous under the conditions the agent will actually encounter.

**What they unlock.** The system prompt. The system prompt describes the tools the agent has available, and those descriptions should be consistent with the tool design documents. If the tool design description and the system prompt description differ, the agent will receive inconsistent signals about when and how to use the tool.

**Template:** `templates/tool-design-template-v1.md`

### System Prompt (Phase 3)

**What it is.** The complete instructions the agent receives at the start of every interaction. Role, purpose, available tools, output format, edge case handling, hard constraints.

**What must be settled first.** Tool designs signed off. You cannot write a complete system prompt without knowing what tools the agent has, what they do, and when to use them. A system prompt written before tool designs are confirmed will contain placeholder tool descriptions that diverge from the actual tool designs.

**What it unlocks.** The test plan. Test cases are written against a specific system prompt — they test whether the prompt produces the specified behaviour for the specified inputs. A test plan written before the system prompt is finalised is testing something that does not yet exist.

**Template:** `templates/system-prompt-template-v1.md`

### Test Plan (Phase 3 — gates build start)

**What it is.** The definition of done. Functional cases, edge cases, adversarial cases, error handling cases — all with fixed pass/fail criteria. Written before build. Not modified during build or test unless a specification change has been formally approved.

**What must be settled first.** System prompt signed off. Pass criteria are written against the agent's specified behaviour — you cannot define what a correct output looks like without knowing what the agent was told to do. Every success criterion from Phase 1 should have at least one test case.

**What it unlocks.** Build. The test plan is the gate. Build begins only when the test plan is signed off, because the test plan defines what the build is trying to achieve. A build without a signed test plan has no agreed definition of done — pass criteria will be negotiated after the fact, and they will be negotiated in the direction of what was built.

**Template:** `templates/test-plan-template-v1.md`

---

## Document Discipline

Good document discipline is the difference between a project with a reliable record of its own decisions and a project that must be reconstructed from conversation history. These practices are extracted from production agent-building experience. They work for any client in any domain.

### One topic per conversation

Each Claude.ai conversation covers one topic. "Design the routing logic and write the system prompt" is two topics — split them. Single-topic conversations produce cleaner handover prompts, cleaner documents, and cleaner impact target checks. Mixed-topic conversations produce entangled decisions that are hard to trace and harder to patch.

### Handover prompts

Every conversation that produces a document or decision must begin with a handover prompt — a structured context document that tells Claude what it needs to know to produce good work in this conversation, without relying on anything from a previous conversation. Claude has no memory between conversations. The handover prompt is its briefing.

A complete handover prompt contains, in this order:

1. **Conversation name and goal** — what this conversation produces
2. **Completed deliverables** — what exists and where it lives, with filenames
3. **Relevant decisions** — the settled decisions that constrain this conversation's output
4. **Open questions** — what is not yet settled and may need to be resolved here
5. **Cross-domain flags** — anything from other areas that affects this conversation
6. **Output instruction** — exactly what to produce, in what format, and where to save it

The handover prompt is not a summary of what happened in the last conversation. It is a specification for the next one.

### Decisions are documented

Decisions made in conversation that are not recorded in a document will be forgotten, contradicted, or rediscovered at cost. Every decision that constrains a future build or design choice goes into a decision document or a dedicated decision field in an existing document. Decisions in conversation history are not decisions — they are notes that may be lost.

### Who owns what

The PM owns documents. The PM applies all document patches directly, using Claude to confirm exact FIND/REPLACE text against the current document before making any change. No one else touches specification documents.

The dev team owns implementation. When a conversation produces a finding that requires a code or configuration change, the PM drafts a recommendation — what to change and why — with Claude's help, and proposes it to the dev team. The dev team decides how to implement it. The PM does not write code and does not execute implementation changes directly.

These two channels are distinct and must be kept separate. A document patch is something the PM does immediately. A dev team recommendation is something the PM proposes and the dev team acts on. Mixing them — applying a code change as if it were a document patch, or leaving a document update for the dev team to handle — breaks both channels.

### Impact target check

At the end of every conversation that produces a decision or document, one question must be asked and answered explicitly:

> **Which existing documents are now stale as a result of this conversation, and what exactly changes in each one?**

This check is not optional. It is not abbreviated. It is not deferred. If there are no impact targets, that is stated explicitly: "No existing documents are affected by this conversation." If there are impact targets, each one is logged with exact FIND/REPLACE strings confirmed against the current document text. The PM applies these patches directly before the next conversation begins.

The impact target log format:

```
IMPACT TARGETS for [conversation name]:

1. [filename] — category [N] — [what changes and why]
   FIND: "[exact current text]"
   REPLACE: "[exact replacement text]"

2. [filename] — category [N] — ...
```

If the exact current text cannot be confirmed from Project Knowledge, search for it before completing the log. Never write a patch with approximate text.

### The 12 categories of document drift

When checking for impact targets, scan every candidate document against these twelve categories:

1. **Resolved decisions still marked open.** Does this document describe something as TBD that is now answered?
2. **Superseded scope decisions.** Does this document describe a scope that has since changed — features added, removed, or deferred?
3. **Stale numerical values.** Does this document contain a cost, timeline, or capacity figure that has changed?
4. **Broken cross-references.** Does this document reference a deliverable, file, or section that no longer exists or has moved?
5. **Stale status fields.** Does this document's status metadata or body text describe something as incomplete that is now done?
6. **Open assumptions now answered.** Does this document treat something as an assumption that is now confirmed or disproved?
7. **References to future deliverables that now exist.** Does this document say "TBD in the feature spec" or "to be decided in Phase 3" for something that now has a home?
8. **Contradictions between documents.** Does this new document contradict an existing one at the same level? Two documents that describe the same behaviour differently are a defect, not a debate.
9. **Build constraints missing from where the builder will look.** Is a critical build requirement buried in a strategy or policy document that a developer will not read during implementation?
10. **Regulatory deadlines understated as pre-launch.** Does this document describe a hard-dated regulatory requirement as merely "before launch" without specifying the actual date?
11. **Document self-descriptions now wrong.** Does the opening paragraph of an existing document describe a scope or context that no longer matches what the document contains?
12. **Decisions pending adoption that block build.** Is there a strategy or policy decision that needs to be formally adopted before build begins — and has it been?

### Documents stay current during build

The specification documents produced in Phases 2 and 3 are not frozen at the moment they are signed off. They are the authoritative description of the agent as built. If the build diverges from them, the PM updates the relevant document directly — not after launch, and not as a task delegated to the dev team, but at the moment the deviation is agreed. A specification that describes something different from the running system is not documentation; it is a source of future confusion.

No accumulated updates. If a deviation is identified in a Phase 4 check-in, the PM patches the relevant document before the next check-in, and sends the dev team a recommendation covering any corresponding implementation change. Deferred updates become drift.

### Orchestrator update format

Every conversation that produces a document or decision ends with an orchestrator update. The update contains:

1. **What was produced** — filename, phase, document type
2. **Key decisions made** — the specific decisions settled in this conversation, concisely stated
3. **Gaps surfaced** — open questions that emerged and were not resolved
4. **Cross-domain flags** — findings that affect work in another phase or document
5. **Document patches** — which existing documents are now stale, with exact FIND/REPLACE strings confirmed against current text. The PM applies these directly.
6. **Dev team recommendations** — proposed code or implementation changes, drafted with Claude's help. These are recommendations the PM proposes; the dev team decides how to implement them.
7. **Sync needs** — which files need to be added to the repository and re-uploaded to Project Knowledge

---

## Conversation Workflow

### Structure of each conversation

Each conversation has a defined shape:

1. **Handover in** — the project manager provides the handover prompt (see above). Claude reads the relevant documents before producing anything.
2. **Single-topic work** — one document, one decision, one design question. The topic is stated at the start. If a conversation drifts into a second topic, stop and start a new conversation.
3. **Orchestrator update out** — at the end of the conversation, produce the orchestrator update. This is the record of what happened and the input to the orchestrator conversation.

### Naming convention

Conversations are named: `[PHASE#]_[Topic]`

Examples:
- `P2_AgentDefinition`
- `P3_SystemPrompt`
- `P3_TestPlan`
- `P5_DefectLog`
- `ORCHESTRATOR`

The orchestrator thread is a single long-running conversation that receives updates from every other conversation and coordinates next steps. It does not produce documents directly — it receives them, tracks what is in flight, and identifies what comes next.

### End-of-conversation loop

Every conversation that produces a document or decision must end with:

> "Would you like me to draft an orchestrator update for this conversation?"

The update follows the orchestrator update format above. Once drafted, it is carried into the orchestrator conversation, which uses it to update the project status and confirm whether any stale documents need to be addressed before the next conversation begins.

### What one full cycle looks like in practice

The orchestrator concept can be abstract until you see it run once. Here is a concrete example of a single cycle, from topic conversation to orchestrator update to next step.

---

**Step 1. The PM opens a topic conversation.**

Conversation name: `P3_SystemPrompt`

The PM pastes a handover prompt. It contains: the conversation goal (write the system prompt for the email triage agent), the completed deliverables (agent definition and architecture are signed off, tool designs are signed off), the relevant decisions (three tools confirmed: classify, route, draft_reply; routing is by topic not urgency; the agent never sends email autonomously), and the output instruction (produce the complete system prompt as `system-prompt-v1.md`).

Claude reads the referenced documents and produces the system prompt.

---

**Step 2. The conversation ends with an orchestrator update.**

At the end of the `P3_SystemPrompt` conversation, Claude drafts:

```
ORCHESTRATOR UPDATE — P3_SystemPrompt

Produced: system-prompt-v1.md (Phase 3, system prompt)

Key decisions made:
- Agent addresses the user by name when available in email metadata
- Draft reply tool is called only after classify and route both succeed
- Agent declines to process emails where classification confidence is below 0.7
  and flags them for human review instead

Gaps surfaced:
- What should the agent say to the user when it flags an email for human review?
  No copy agreed yet. Needs a decision before the test plan is written.

Documents now stale:
- architecture-design-v1.md — the low-confidence fallback behaviour was not 
  described in the architecture. The architecture's error handling section 
  should be updated to reflect this.

Sync needs:
- system-prompt-v1.md → add to repository, upload to Project Knowledge
- architecture-design-v1.md → update error handling section, re-upload
```

---

**Step 3. The PM carries the update into the ORCHESTRATOR conversation.**

The ORCHESTRATOR is a separate, long-running conversation. The PM pastes the update above into it and asks: "Update project status."

Claude updates its running picture of where the project stands: Phase 3 is now three-quarters complete (tool designs done, system prompt done, test plan not yet started). One gap needs resolving before the test plan: the human review copy decision. One document needs updating before the next conversation starts: the architecture's error handling section.

The orchestrator then tells the PM what comes next: resolve the copy question (a short decision conversation, probably five minutes), update the architecture, then open `P3_TestPlan`.

---

**What the orchestrator is not.**

It does not produce documents. It does not make decisions. It is a coordination layer — a single place where the PM can always ask "where are we and what's next?" without reconstructing the answer from scattered conversation history. Its value is proportional to how consistently the updates are carried into it. One missed update is manageable. Five missed updates means the orchestrator no longer reflects reality.

---

## Reference: Agent Standards Traceability

The following table maps the key decisions in this playbook to their source sections in `agent-development-standards.md`. Where this playbook says something that appears to conflict with the standards, the standards take precedence and the conflict should be flagged.

| Playbook section | Standards section |
|---|---|
| Pattern selection (Phase 1, Phase 2) | §1.2 Simplicity-first hierarchy; §1.3 Pattern taxonomy |
| Tech stack decision | `tech-stack-framework.md` §6 Decision tree |
| Tool design discipline | §2 Tool design principles |
| System prompt structure | §3 System design; §5 Context engineering |
| Test plan and adversarial testing | §6 Evaluation |
| Security considerations in tool designs | §2.10 Security considerations for tool-using agents |
| Cost monitoring (Phase 4, Phase 8) | §9 Cost and economics of agentic systems |
| Extended thinking (if applicable) | §10 Extended thinking in agentic systems |
| Multi-agent patterns (if applicable) | §7 Multi-agent systems |

---

*This document traces to `agent-development-standards.md` (Version 2.0, March 2026) and `tech-stack-framework.md` (Version 1.1, March 2026). Review when either companion document is updated. Increment the version number and add a row to the version history when updating.*

| Version | Date | Changes |
|---|---|---|
| 1.0 | March 2026 | Initial release. Covers Phases 0–7, core agent deliverables, document discipline, and conversation workflow. |
| 1.7 | March 2026 | Updated deliverables table and template filename references to reflect completed Deliverables 4–10 with versioned filenames. |
| 1.6 | March 2026 | Added client environment discovery as a named Phase 1 activity, positioned before first-pass tech stack recommendation. Captures deployment infrastructure, approved vendor list, data residency requirements, security constraints, and infrastructure ownership as named fields with confirmed answers. Added cross-reference to tech stack framework enterprise constraint gate. Updated Phase 1 outputs and engagement brief consolidation to include environment discovery document. |
