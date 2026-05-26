# Tech Stack Framework — Agent Builder Kit

**Version:** 1.2  
**Date:** March 2026  
**Author:** Mihaela Maciuca  
**Co-created with:** Claude Sonnet 4.6 (Anthropic)  
**Companion document:** `agent-development-standards.md` — all recommendations here trace to that document or state reasoning explicitly  
**LLM scope:** This version is adapted for clients using **OpenAI** as their approved LLM provider. All SDK references, LLM node selections, and model examples assume the OpenAI API. Substitute your approved provider's SDK if this changes.  

| Version | Date | Changes |
|---|---|---|
| 1.0 | March 2026 | Initial release. |
| 1.1 | March 2026 | Adapted for client with OpenAI as approved LLM provider. All LLM references updated to OpenAI/GPT-4o. LLM constraint added to front matter. Internal project reference removed from custom code section. |
| 1.2 | March 2026 | Added enterprise constraint gate as Step 1 of the decision tree. Gate checks approved-vendor list, data residency, and deployment constraints before capability evaluation begins. RAI checkpoint question 3 updated to cross-reference the gate as a final verification, not a first check. "How to Use" updated to reflect two-step tree structure. |

---

## How to Use This Framework

Start with the decision tree (Section 6) to get a recommendation. The tree runs in two steps: first an enterprise constraint gate that narrows eligible tiers based on the client's vendor list, data residency requirements, and deployment constraints; then capability evaluation on whatever survives the gate. Read the relevant tier section afterwards for the conditions, limits, and concrete examples that will tell you whether the recommendation holds.

**The standing rule:** low-code first. The default assumption is that thunk.ai or n8n can handle the requirement. Custom code is a last resort, not a first instinct. Options are always evaluated in this order:

> thunk.ai → n8n → other low-code tools → hybrid → custom code

You move right only when the requirement to the left demonstrably cannot meet your need. "I prefer code" is not a reason to move right.

---

## 1. thunk.ai

### What it is

thunk.ai is a no-code, self-service platform for building and running AI-native workflow automations. The core unit of work is a **thunk**: a workflow application defined in natural language, not code. Each thunk has three components: a workflow plan (the AI logic), content folders (documents and data the agent can query), and tool libraries (connections to external systems).

The platform is built around a governance model it calls **CHARM**: Compliance, Human-in-the-loop, Automation, Reliability, Modularity. Every thunk is configurable across these dimensions — you can run a workflow fully automated or require human approval at any step.

thunk.ai is a seed-stage company (~10 employees, ~$1M raised, founded 2023, headquartered in Bellevue WA). It is a live product with paying enterprise customers (including Fred Hutchinson Cancer Center and Wellhub), but it is early-stage. Factor this into infrastructure decisions: see the RAI checkpoint in Section 7 and the limits below.

**LLM compatibility note:** thunk.ai's Google Workspace listing describes use of GPT-4 models, which is consistent with this client's approved stack. Verify directly with thunk.ai during scoping that the platform does not route calls through any non-OpenAI model provider without configuration, and confirm the client's OpenAI approval covers usage via a third-party platform.

### What it handles well

- **Structured, repeatable knowledge-worker processes.** If a human follows the same multi-step process repeatedly on a stream of inputs — reading documents, extracting information, applying a rubric, generating a response — thunk.ai is built for this exact pattern. This maps to Section 1.3's **prompt chaining** and **routing** patterns in the agent standards.

- **Human-in-the-loop workflows.** Any process that requires review, approval, or escalation before a result is acted on. The CHARM model makes this a first-class design option, not an afterthought.

- **Document and data processing at scale.** Extracting from invoices, summarising clinical trials, evaluating applications against criteria, generating structured content from templates. The content folder model handles unstructured input well.

- **Teams without developers.** A knowledge worker can configure and run a thunk without any code. The workflow plan is written in natural language.

- **MCP integrations.** thunk.ai connects to SaaS applications via MCP endpoints. Where native MCP is unavailable, it bridges through Pipedream or Zapier. This keeps integrations manageable without custom code.

- **Versioning and testability.** Thunks can be versioned and tested with automated checks on AI logic — a meaningful operational control for enterprise deployments.

### Use cases (concrete)

- Invoice data extraction from multi-vendor, multi-format inputs → validated against master data → entered into payment systems
- Candidate evaluation against a hiring rubric → approval/rejection response generation
- Subscription renewal coordination via email → extract requests, generate responses, update internal systems, coordinate approvals
- QBR preparation: gather customer data from CRM, generate personalised insight reports
- Multilingual content generation from templates across a defined set of languages
- Clinical trial analysis to identify drug repurposing candidates

### Limits

- **Not suited for stateful, multi-session agent loops.** If your agent needs to maintain complex state across sessions, branch unpredictably based on prior context, or run an extended autonomous loop (Section 1.4 of the standards), thunk.ai is the wrong layer. It handles structured workflows, not open-ended agents.

- **Custom tool interfaces are limited.** If the client has a proprietary system with no MCP endpoint and no Pipedream/Zapier connector, integration becomes a workaround rather than a feature. Check the connector list before committing.

- **Performance-sensitive requirements.** thunk.ai is a managed cloud service. You do not control execution infrastructure, latency, or throughput beyond what the platform exposes. If a client has a strict SLA or high-volume real-time requirement, this is a risk.

- **Data residency.** All data transits the thunk.ai cloud. For clients with strict data residency requirements or regulated data (healthcare PII, financial data under specific frameworks), confirm with the client that thunk.ai's data handling (SOC-compliant, GDPR-certified) meets their requirements before building. Section 7 (RAI checkpoint) covers this.

- **Startup risk.** thunk.ai is seed-stage. For production workflows that will be relied upon in 12–18 months, consider whether the client is comfortable with dependency on an early-stage vendor. This is not a reason to avoid it — it is a conversation to have explicitly.

### Cost model

A free tier is available at app.thunk.ai. Enterprise pricing is not publicly listed; it requires a demo conversation. **Confirmed:** free signup exists. **Not confirmed:** specific pricing tiers, usage limits per tier, or per-thunk execution costs. Flag this for manual verification before scoping a project that depends on thunk.ai's cost model.

*Source: thunk.ai website (thunk.ai, March 2026), Crunchbase, Google Workspace Marketplace listing, thunk.ai help centre. Confidence: high on capability and positioning; low on pricing specifics due to lack of public pricing page.*

### When thunk.ai is the right and sufficient answer

Use thunk.ai and stop evaluating other options when **all** of the following are true:

1. The process is a structured, repeatable knowledge-worker workflow (not open-ended autonomous reasoning)
2. The client's data handling requirements are compatible with a managed cloud service
3. The required integrations are available via MCP, Pipedream, or Zapier
4. There is no strict performance SLA that the managed platform cannot meet
5. The client or team will maintain the thunk — a non-developer can own it

---

## 2. n8n

### When to use it over thunk.ai

n8n is a workflow automation platform with a visual node-based editor, a large library of pre-built integrations (~500+), and the ability to run custom code (JavaScript or Python) inside nodes when the visual tools fall short. It occupies the space between thunk.ai's opinionated AI-first simplicity and fully custom code.

Move to n8n when one or more of these conditions applies:

- **The client is already using n8n.** Do not introduce a second workflow platform. Work within what exists.
- **Data residency requires self-hosting.** n8n can run on the client's own infrastructure. Data never leaves their environment.
- **The workflow involves more than a few integrations, and those integrations require precise control** over request/response shape, headers, or retry behaviour that thunk.ai's connector layer does not expose.
- **The logic requires branching conditions, loops, or transformations** that are better expressed as a visual graph than natural language.
- **The output is triggering downstream systems** (webhooks, database writes, email sends, Slack messages) and the trigger logic is non-trivial.
- **The team is comfortable with a visual workflow editor** but not with writing application code.

### What additional capability it adds over thunk.ai

- **Arbitrary API connectivity.** If it has an API, n8n can connect to it. No dependency on MCP or Pipedream availability.
- **Code nodes.** JavaScript and Python can run inside the workflow. This covers transformations, custom logic, and edge cases that visual nodes cannot handle — without requiring a full application.
- **Trigger variety.** Webhooks, schedules, file system watches, database polling, email, Slack — n8n covers a wide trigger surface.
- **Self-hosted deployment.** Full control over infrastructure, data residency, and costs. Particularly relevant for EU clients under GDPR or healthcare clients under data processing agreements.
- **Sub-workflows.** Complex workflows can be broken into modular sub-workflows, which maps to the modularity principle in Section 1 of the standards.
- **LLM integration.** n8n has a native OpenAI node. An n8n workflow can call GPT-4o for a step without any custom API code, then pass the result to a downstream system.

### Self-hosted vs cloud

| | n8n Cloud | n8n Self-hosted |
|---|---|---|
| Setup time | Minutes | 1–4 hours (Docker/Railway) |
| Data residency | n8n's cloud (EU or US region selectable) | Client's infrastructure |
| Maintenance | Managed | Client/agency responsibility |
| Cost | From ~$24/month (Starter), ~$60/month (Pro) | Infrastructure cost only (n8n is fair-code licensed — free for internal use, commercial licence for SaaS products) |
| Best for | Small projects, fast starts, teams without infrastructure | Regulated data, enterprise, clients requiring data sovereignty |

### Use cases (concrete)

- Receive a webhook from a CRM when a new lead is created → enrich with web search → score with GPT-4o → write back to CRM and notify Slack
- Nightly batch: pull support tickets from Zendesk → classify by topic with GPT-4o → route to the right team channel → log to a Google Sheet
- Email monitoring: receive inbound email → extract structured data with GPT-4o → create a task in Asana or Jira → send acknowledgement
- Scheduled report: query a PostgreSQL database → format with GPT-4o → send as a Slack digest
- Document processing pipeline: file dropped in a folder → extract text → summarise with GPT-4o → store in a knowledge base

### When n8n is the right answer

Use n8n when:

1. thunk.ai's managed cloud is incompatible with the client's data requirements, OR
2. The workflow requires integrations that thunk.ai's connector layer does not cover, OR
3. The client is already on n8n, OR
4. The logic is too branchy or transformation-heavy for natural-language workflow definition, AND
5. The requirement does not justify the overhead of a custom code service

---

## 3. Other Low-Code Tools

### Short list

| Tool | Primary strength | When to reach for it |
|---|---|---|
| **Make (Integromat)** | Very large integration library, complex branching | Client is already using Make; workflow is heavy on SaaS-to-SaaS data routing |
| **Zapier** | Simplest setup, enormous integration count | Two-system integrations with no logic; client uses Zapier already; prototyping only |
| **Flowise** | Visual LLM chain and agent builder, open-source | Team wants to build and self-host an LLM application (chatbot, RAG) without writing an application framework from scratch |
| **Voiceflow** | Conversational AI design and deployment | Clients building voice or chat interfaces (IVR, website chat, customer service bot) |
| **Dify** | Low-code LLM app and RAG pipeline builder | Quick prototypes of knowledge-base apps; when a client wants to see a working demo before committing to a full build |
| **LangFlow** | Visual LangChain graph builder | Developer-adjacent teams who want visual control over LangChain graphs without writing Python |
| **Microsoft Copilot Studio** | Microsoft 365 integration, enterprise governance | Client is a Microsoft shop; agent needs SharePoint grounding; IT requires Microsoft-managed security and compliance |
| **Zapier Central / Zapier Agents** | Agentic automations for non-technical users | Lightweight internal agents in organisations already on Zapier; not for production-critical workflows |

### Evaluation criteria for any tool not named above

When a client presents a tool you have not used, evaluate it against these five dimensions before committing:

1. **Integration coverage.** Does it connect to the systems this workflow must touch, without a workaround?
2. **Data handling.** Where does data transit and rest? Who can access it? Is this compatible with the client's data classification requirements?
3. **Debuggability.** When the workflow fails, can you understand why? Is there a useful execution log?
4. **Testability.** Can you write test cases and run the workflow against known inputs before putting it in production?
5. **Vendor viability.** Is this a stable product from a company likely to be operating in two years? Check funding stage, customer base, and support quality.

A tool that scores poorly on debuggability or testability is a maintenance liability regardless of its other merits. An agent that cannot be debugged cannot be improved.

---

## 4. Hybrid Patterns

### When combination adds value

Hybrid architectures — combining two or more layers — are worth the added complexity when each layer is doing what it is genuinely best at. They are not worth it when the combination is just two tools doing the same thing, or when the complexity is driven by preference rather than requirement.

**Pattern 1: n8n orchestrating a Python agent service**

n8n handles the trigger, integration routing, and downstream system writes. A Python/FastAPI agent service handles the step that requires complex stateful logic, custom tool interfaces, or performance requirements n8n cannot meet.

Concrete example: n8n receives a webhook → calls a Python agent service for multi-step research and synthesis → receives structured output → writes results to a database and sends a Slack notification. n8n owns the plumbing; the Python service owns the intelligence.

This maps directly to the **orchestrator-workers** pattern (Section 1.3 of the standards): n8n is the orchestrator, the Python service is the worker for the AI-heavy step.

**Pattern 2: thunk.ai as execution layer, n8n as trigger and router**

n8n handles complex trigger logic and pre/post-processing. thunk.ai runs the AI workflow on each unit of work.

Concrete example: n8n polls an email inbox, filters and preprocesses emails, routes each email type to the appropriate thunk.ai workflow, receives the output, and logs results to a CRM. Useful when the AI logic is well-suited to thunk.ai's model but the trigger and routing logic is complex enough to benefit from n8n's visual graph.

**Pattern 3: Low-code front end, custom service for a specific capability**

thunk.ai or n8n handles the overall workflow. A single custom endpoint provides a capability the low-code platform cannot — a specialised classifier, a vector search index, a custom document parser.

This is the minimum viable custom code footprint: one focused service with a clean API, callable from the low-code layer. Resist the temptation to expand the custom service's scope.

### When combination adds complexity without value

Avoid hybrid architectures when:

- You are combining tools because neither feels right, rather than because each handles a distinct concern well
- The hybrid requires maintaining state synchronisation between two platforms
- The team does not have the capacity to maintain two separate systems
- The same result is achievable with a single tool plus a code node or a simple Python function

The simplicity hierarchy from Section 1.2 of the standards applies here: if you are considering a hybrid, first ask whether a simpler single-tool solution was eliminated too quickly.

---

## 5. Custom Code

### The case for custom code — and why it is a last resort

Custom code (Python/FastAPI for agent services) gives you complete control over logic, performance, and data handling. It also gives you complete responsibility for reliability, maintenance, security, and cost monitoring. The overhead is real. Choose it only when it earns its keep.

### The specific triggers that justify custom code

Move to custom code when **any** of the following applies:

**Performance requirements.** The workflow has a latency SLA (e.g., sub-3s response for a user-facing feature) or a throughput requirement (e.g., 1,000 concurrent executions) that a managed platform cannot guarantee.

**Complex stateful logic.** The agent must maintain rich state across multiple sessions, branch in ways that are not predictable at design time, or run an open-ended autonomous loop (Section 1.4 of the standards). This is the domain where low-code tools genuinely cannot substitute for code.

**Custom tool interfaces.** The agent needs to call a proprietary internal system with a non-standard interface, complex authentication, or streaming responses that low-code connectors do not handle correctly.

**Security and data handling constraints.** The client requires that all data, including intermediate agent state and LLM call content, never leaves a specific environment. Managed platforms cannot guarantee this. A self-hosted n8n instance handles many such cases — if it cannot, custom code in the client's own infrastructure is the answer.

**Production reliability requirements low-code cannot meet.** You need custom retry logic, circuit breakers, dead-letter queues, custom observability, or SLA-backed uptime guarantees that the low-code platform does not provide. Note: n8n self-hosted with proper infrastructure can meet many of these requirements.

**The workflow is the product.** If the agent service is the core of a product being built and sold (not an internal workflow), the flexibility and control of custom code is justified by the business case.

### Recommended stack: Python + FastAPI

For agent services, the default recommendation is Python with FastAPI.

**Why Python:** OpenAI's Python SDK is mature, well-documented, and the default for the OpenAI ecosystem. The broader LLM tooling ecosystem (LangChain, LangGraph, LlamaIndex, vector databases, structured output libraries) is deepest in Python. The agent standards document was written against Python examples.

**Why FastAPI:** Async-native (essential for LLM calls, which are I/O-bound). Automatic OpenAPI schema generation (useful for documenting the agent API contract). Clean dependency injection. Production-deployable with uvicorn/gunicorn.

**Deployment:** Railway (simple, cost-effective for early production), Fly.io, or any container-hosting service. Avoid serverless functions for agent services — cold starts and execution time limits are incompatible with LLM call patterns.

**Cost monitoring:** Implement per-request token tracking from day one. The cost levers in Section 9.2 of the standards (verbose system prompts, unconstrained response length, retry loops) compound quickly at scale. A missing cost guardrail at pilot scale becomes a budget crisis at production scale.

---

## 6. Decision Tree

Start at the top. Follow the first branch that matches your requirement. Stop when you reach a recommendation.

```
STEP 1 — ENTERPRISE CONSTRAINT GATE
Answer all three questions before evaluating capability.
This gate narrows the eligible tiers. Capability evaluation (Step 2) runs
only on the options that survive it.

├── Q1: Does the client maintain an approved vendor / platform list?
│   │
│   ├── NO → All tiers are candidates. Proceed to Q2.
│   │
│   └── YES → Check each tier against the list:
│               thunk.ai approved?      → eligible
│               thunk.ai not listed?    → REMOVE from consideration
│               n8n cloud approved?     → eligible
│               n8n cloud not listed?   → REMOVE from consideration
│               n8n self-hosted?        → eligible if self-hosted infra is permitted
│               Custom code (internal)? → eligible if internal build is permitted
│             If only custom code survives: skip to STEP 2 → custom code branch.
│             Note: elimination here is a procurement constraint, not a capability gap.
│
├── Q2: Does the client require data to stay within a specific
│   jurisdiction or on their own infrastructure?
│   │
│   ├── NO → No residency constraint. Proceed to Q3.
│   │
│   └── YES →
│         EU/specific jurisdiction only, SaaS permitted:
│           thunk.ai → eligible if GDPR-certified cloud region meets requirement
│           n8n cloud → eligible if EU region is selected; verify DPA
│           n8n self-hosted → eligible (client controls region)
│           Custom code → eligible (client controls region)
│         On-premises or client-owned infrastructure only:
│           thunk.ai → REMOVE (managed cloud, no on-prem option)
│           n8n cloud → REMOVE (managed cloud)
│           n8n self-hosted → eligible
│           Custom code → eligible
│         If only self-hosted n8n and custom code survive: skip thunk.ai
│         evaluation in Step 2.
│
└── Q3: What is the client's deployment constraint?
      │
      ├── SaaS permitted → No additional eliminations. Proceed to Step 2
      │   with whatever survived Q1 and Q2.
      │
      ├── Self-hosted required →
      │     REMOVE: thunk.ai, n8n cloud
      │     ELIGIBLE: n8n self-hosted, custom code
      │     Proceed to Step 2 with this narrowed set.
      │
      └── Client infrastructure only (no third-party hosting at all) →
            REMOVE: thunk.ai, n8n cloud, n8n self-hosted (unless hosted
            on client infra)
            ELIGIBLE: custom code on client infrastructure
            → USE CUSTOM CODE (Python/FastAPI, client-hosted)
            Note: this outcome is driven by deployment constraints,
            not capability requirements. Document this explicitly.

─────────────────────────────────────────────────────────────────────────

STEP 2 — CAPABILITY EVALUATION
Run only on the tiers that survived the gate above.
If a tier was eliminated in Step 1, do not re-evaluate it here.

WHAT DOES THE AGENT NEED TO DO?
│
├── It needs to automate a structured, repeatable knowledge-worker process
│   (document processing, content generation, data extraction, review/approval workflows)
│   │
│   ├── Is thunk.ai still eligible (survived Step 1)?
│   │   │
│   │   ├── YES: Are the required integrations available via MCP, Pipedream, or Zapier?
│   │   │         │
│   │   │         ├── YES → USE THUNK.AI
│   │   │         │          (Stop here unless a limit from Section 1 applies)
│   │   │         │
│   │   │         └── NO: Does n8n cover the missing integration?
│   │   │                   │
│   │   │                   ├── YES → USE N8N
│   │   │                   └── NO → USE N8N + custom endpoint for the gap (Hybrid Pattern 3)
│   │   │
│   │   └── NO (thunk.ai eliminated in Step 1):
│   │         Is n8n self-hosted still eligible?
│   │         │
│   │         ├── YES → USE N8N SELF-HOSTED
│   │         └── NO → USE CUSTOM CODE (Python/FastAPI, client-hosted)
│
├── It needs to route, triage, or classify inputs and dispatch to different handlers
│   │
│   ├── Is the routing logic expressible as visual nodes or natural language?
│   │   ├── YES → USE whichever of N8N / THUNK.AI survived Step 1
│   │   │         (routing pattern — Section 1.3 of standards)
│   │   └── NO (custom classifier, weighted scoring) → HYBRID or CUSTOM CODE
│
├── It needs to maintain state across sessions, run an open-ended loop,
│   or make dynamic decisions that cannot be pre-defined
│   │
│   └── → USE CUSTOM CODE (Python/FastAPI)
│         This is the autonomous agent pattern (Section 1.4 of standards)
│         Low-code tools cannot substitute here
│
├── It needs to run as a user-facing product (not an internal workflow)
│   │
│   └── → USE CUSTOM CODE (Python/FastAPI)
│         You need control over reliability, latency, and data handling
│         that managed platforms cannot guarantee for a shipped product
│
└── The client is already using a specific platform
    │
    └── → START WITH THAT PLATFORM if it survived Step 1
          If it did not survive Step 1, do not propose it regardless of fit
          Switching costs are real; don't move platforms for marginal gains
```

**Time check:** If you cannot reach a recommendation in two minutes using this tree, the requirement is not sufficiently specified. Clarify before evaluating tools.

---

## 7. RAI Checkpoint — Tool Selection

Before committing to a platform, answer these four questions. If you cannot answer any of them confidently, pause and resolve them before building.

**1. Data sensitivity vs platform data handling**

What is the sensitivity classification of the data this agent will process? Where will that data transit, rest, and be logged?

- thunk.ai: SOC-compliant, GDPR-certified (EU representative registered), managed cloud. Data transits thunk.ai's infrastructure. Suitable for many enterprise use cases; not suitable for data the client has not cleared for third-party SaaS processing.
- n8n cloud: Data transits n8n's infrastructure. EU region selectable. Check n8n's DPA if the client has specific GDPR processing requirements.
- n8n self-hosted: Data stays in the client's environment. Suitable for most data classifications.
- Custom code, client-hosted: Same as self-hosted. Full client control.

**Flag:** If the agent will process personal data about children, health records, financial account data, or any data under a specific regulatory framework, confirm the client has a legal basis for processing that data through the chosen platform before building.

**2. LLM call logging and auditability**

What data is logged when the agent makes an LLM call? Does the platform expose those logs? Who can access them?

For managed platforms (thunk.ai, n8n cloud), check whether LLM call inputs and outputs are logged by the platform operator, not just the client. This matters for GDPR data minimisation, legal privilege, and regulated-industry requirements.

**3. Third-party platform approval**

The enterprise constraint gate at the top of the decision tree (Section 6, Step 1, Q1) should have established which platforms are on the client's approved-vendor list before capability evaluation began. This checkpoint is a final verification, not the first time the question is asked.

Confirm here that the platform selected in Step 2 matches the eligibility determined in Step 1. If the recommendation requires a platform that was not confirmed as approved, stop and resolve it before proceeding. A platform that was "probably fine" at the gate but never formally verified is an unresolved risk, not an approved choice.

**Flag:** If the client's approved-vendor list was not checked during discovery, go back and check it now. Building on an unapproved platform and discovering this post-build is a process failure, not a vendor problem.

**4. Transparency and explainability**

Can the client explain to their stakeholders (regulators, customers, auditors) how decisions made by this agent are reached, corrected, and logged? Does the chosen platform support that explanation?

thunk.ai's versioning and testing model, and n8n's execution logs, both provide audit trails. Custom code requires these controls to be built explicitly. Do not assume they exist — verify them.

---

*This document traces to agent-development-standards.md Sections 1 (pattern taxonomy and simplicity hierarchy), 2 (tool design principles), and 9 (cost and economics of agentic systems). Recommendations should be consistent with those sections. When they appear to conflict, the standards document takes precedence and the conflict should be flagged for review.*
