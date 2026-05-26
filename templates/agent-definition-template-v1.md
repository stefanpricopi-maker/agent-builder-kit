# Agent Definition — [AGENT NAME]

> **How to use this template**
> This is a Phase 2 deliverable. Fill it in using Claude with the project's Agent Builder Kit loaded into Project Knowledge. The completed document is a build spec: a developer who was not in any prior conversation should be able to build the described agent without asking clarifying questions.
>
> **Entry conditions (from `project-sequencing-playbook.md` Phase 2):**
> - Engagement brief signed off
> - All Phase 1 open questions resolved
> - Tech stack recommendation from Phase 1 available (refined in Section 10 below)
>
> **Nothing in Phase 3 (tool designs, system prompt, test plan) begins until this document and the architecture design are signed off.**
>
> Fill every [SQUARE BRACKET] placeholder. Remove all guidance notes before sharing with the dev team — they are for the PM, not the builder.

---

## Version History

> **Guidance:** Increment the version on every substantive change and record what changed. Minor wording fixes do not require a version bump. Sign-off by a stakeholder is a version event (e.g., "Signed off by [NAME], [ROLE]"). The first row is pre-filled. Do not delete it.

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | [DATE] | [AUTHOR] | Initial draft from template |

---

## 1. Agent Identity

> **What belongs here:** A precise, unambiguous description of what this agent is and is not. This section prevents scope creep in both build and system prompt. A developer should be able to read this section and know immediately what the agent is responsible for and where it stops.
>
> **Pattern selection guidance:** Before filling in the pattern field, read `agent-development-standards.md` Section 1.2 (simplicity-first hierarchy) and Section 1.3 (five workflow patterns). Deterministic workflows are the default; autonomous loops require explicit justification. Most agents that feel like they need an autonomous loop actually need a well-designed deterministic workflow.

| Field | Value |
|---|---|
| **Agent name** | [AGENT NAME] |
| **One-sentence purpose** | [What this agent does, in one sentence. Start with a verb. Example: "Triages inbound customer support emails and routes each one to the correct internal team with a suggested reply."] |
| **Workflow pattern** | [Select: Prompt chaining / Routing / Parallelisation / Orchestrator-Workers / Evaluator-Optimiser / Autonomous loop. State which pattern from §1.3 of agent-development-standards.md this agent follows and why.] |
| **Pattern justification** | [One to two sentences. Why this pattern and not a simpler one? Per §1.2 of the standards, each step toward complexity must be justified by measurable improvement. Example: "Routing pattern. The three categories of inbound query are meaningfully different; a single prompt optimised for all three performs worse than specialised handlers for each. Classification accuracy is testable and high enough (>90% in Phase 1 testing) to justify the routing step."] |
| **Primary audience** | [Who receives or acts on the agent's output? Example: "Support team leads, who review routed tickets before first response."] |
| **Who the agent never interacts with directly** | [Example: "End customers. The agent processes emails already received — it never sends a reply directly. A human reviews every suggested reply before it is sent."] |
| **Operator** | [The team or role responsible for running and maintaining this agent post-launch. Example: "Customer Operations team. The support lead owns the configuration; the dev team owns the infrastructure."] |

**Scope boundary — what this agent does not do:**

> List two to five explicit out-of-scope items. These are the things a stakeholder might reasonably assume the agent handles. Being explicit now prevents scope creep during build and prevents the system prompt from accumulating tasks that belong elsewhere.

- [OUT-OF-SCOPE ITEM 1. Example: "Does not send replies — routes and drafts only. Sending is a human action."]
- [OUT-OF-SCOPE ITEM 2. Example: "Does not handle escalations requiring account changes — flags these for human handling."]
- [OUT-OF-SCOPE ITEM 3]

---

## 2. Inputs

> **What belongs here:** Every piece of data the agent receives, fully specified. The goal is for a developer to implement the input schema without asking questions. Include types, constraints, enums, and whether the field is required or optional. If a field has implications for agent behaviour (e.g., a missing field changes the workflow path), note it here.
>
> **Common mistakes:**
> - Listing fields without types or constraints. "subject line" is not a schema entry. "subject_line: string, max 998 chars (RFC 5321 limit), required" is.
> - Conflating input and context. If the agent reads data from an external system during execution (e.g., looks up a customer record), that is a tool call, not an input. Inputs are what the caller passes in.
> - Omitting optional fields. Optional fields are still schema entries — they have types, constraints, and default behaviours when absent.

### 2.1 Primary Input

[Describe what triggers the agent in one sentence. Example: "An inbound email received by the support inbox, passed to the agent as a structured object by the email monitoring workflow."]

### 2.2 Input Schema

> **Format:** One row per field. `required` means the agent cannot run without it; `optional` means the agent has a defined behaviour when the field is absent (specify that behaviour in the Notes column).

| Field name | Type | Required / Optional | Constraints | Notes |
|---|---|---|---|---|
| [field_name] | [string / integer / boolean / enum / object / array] | [required / optional] | [max length, min value, enum values, format, etc.] | [Behaviour when absent (if optional). Example: "If absent, agent uses 'unknown' sender category and routes to the general queue."] |
| [field_name] | | | | |
| [field_name] | | | | |

> **Example row (generic, not for inclusion):**
> | `email_body` | string | required | max 100,000 chars | Raw text of the email body, HTML stripped by the caller before passing in. |
> | `sender_domain` | string | optional | valid domain format | If absent, sender is treated as external/unknown. |
> | `priority_flag` | enum | optional | values: `normal`, `high`, `urgent` | Default: `normal`. Set by the caller based on SLA tier. |
> | `metadata` | object | optional | see sub-schema below | Contains `received_at` (ISO 8601) and `message_id` (string). |

### 2.3 Enum Values (if applicable)

> Define full enum lists for any enum fields above. This prevents the dev team from having to ask.

**[FIELD NAME] enum values:**

| Value | Meaning |
|---|---|
| [value] | [What this value means and how it affects agent behaviour] |

---

## 3. Outputs

> **What belongs here:** The full response shape for every possible status value. A developer should be able to implement the response handler without asking what the agent returns. Every field in every response object must be named and typed.
>
> **Common mistakes:**
> - Listing only the happy path. Error responses are part of the contract. Define every status value.
> - Vague error messages. "An error occurred" is not actionable. "The classification step failed after 2 retries: [tool error message]" is. See §2.8 of agent-development-standards.md on error response design.
> - Inconsistent response shape across statuses. The caller should be able to handle any response with the same parsing logic. Use a consistent envelope.

### 3.1 Response Envelope

> All responses use this top-level shape. Every field appears in every response.

```json
{
  "status": "[see status values below]",
  "request_id": "string — echoed from input for tracing",
  "result": "[object or null — populated on success, null on error]",
  "error": "[object or null — populated on error, null on success]",
  "metadata": {
    "processing_time_ms": "integer",
    "model": "string — model used for the LLM step(s)",
    "tool_calls_made": "integer"
  }
}
```

> **Adapt this envelope to your agent.** Add fields that are always present; remove fields that do not apply. Once set, the envelope is part of the API contract — changing it is a breaking change.

### 3.2 Status Values and Result Shapes

> One table per status value. Define every status the agent can return. Do not leave any status undefined.

---

**Status: `success`**

> Returned when: [describe the condition. Example: "Classification succeeded and a route was determined."]

| Field | Type | Description |
|---|---|---|
| `result.[field]` | [type] | [description] |
| `result.[field]` | [type] | [description] |

> **Example (generic):**
>
> | Field | Type | Description |
> |---|---|---|
> | `result.category` | enum (`billing`, `technical`, `general`) | Classification result |
> | `result.confidence` | float (0.0–1.0) | Classification confidence score |
> | `result.routed_to` | string | Team queue name the ticket is routed to |
> | `result.suggested_reply` | string | Draft reply for human review; may be empty string if category is `escalation` |
> | `result.escalation_required` | boolean | True if the agent determined a human must handle this without a suggested reply |

---

**Status: `low_confidence`**

> Returned when: [Example: "Classification confidence falls below the threshold defined in Section 9 (success criteria). The agent could not determine a category with sufficient confidence to route automatically."]

| Field | Type | Description |
|---|---|---|
| `result.[field]` | [type] | [description — include enough for a human reviewer to act on] |
| `error` | null | Error is null on low_confidence — this is a valid workflow outcome, not a failure |

---

**Status: `tool_error`**

> Returned when: [Example: "A tool call failed and could not be recovered by retry logic (see Section 5)."]

| Field | Type | Description |
|---|---|---|
| `result` | null | Always null on tool_error |
| `error.code` | string | Machine-readable error code. Example: `classify_tool_timeout` |
| `error.message` | string | Human-readable message. Must name the tool that failed and include the underlying error. Example: "classify_email tool timed out after 2 retries (30s each). Underlying error: [upstream message]." |
| `error.retries_attempted` | integer | Number of retries before giving up |
| `error.recoverable` | boolean | Whether a retry at the caller level is likely to succeed |

---

**Status: `input_invalid`**

> Returned when: [Example: "A required input field is missing or fails schema validation. The agent does not attempt to run."]

| Field | Type | Description |
|---|---|---|
| `result` | null | Always null on input_invalid |
| `error.code` | string | `input_validation_error` |
| `error.message` | string | Identifies the failing field and the constraint violated. Example: "Required field 'email_body' is missing." |
| `error.fields` | array of strings | Names of fields that failed validation |

---

> **Add more status values as needed.** Common additions: `content_policy_blocked` (agent declined to process content), `rate_limited`, `context_length_exceeded`. Every status value the agent can return must be here.

---

## 4. Tools

> **What belongs here:** A summary of every tool the agent can call — enough for a developer to understand the agent's capabilities and constraints. This section is a summary, not a full tool design. Full tool designs come in Phase 3 using the tool design template. State that distinction explicitly so the developer does not use this as the implementation spec.
>
> **Important:** This section describes what each tool does and what the agent uses it for. The full parameter schemas, return structures, and error handling patterns are specified in the tool design documents produced in Phase 3.
>
> **Least privilege:** Every tool row must include a least-privilege statement — the minimum access scope needed. This is a design constraint, not an afterthought. See §2.10 of agent-development-standards.md.
>
> **Common mistakes:**
> - One tool per API endpoint. Don't wrap every endpoint as a tool. Build tools that match high-impact workflows. See §2.7 of agent-development-standards.md.
> - Missing error cases. Every tool can fail. Note the error cases that affect agent workflow routing.
> - Forgetting the least-privilege statement. If a tool only needs read access, that must be stated so the dev team does not grant write access by default.

| Tool name | Purpose | Key inputs | Returns | Error cases that affect workflow | Least-privilege statement |
|---|---|---|---|---|---|
| [tool_name] | [What the agent uses this tool to do — one sentence] | [The 2–4 most important input fields. Not the full schema — that's Phase 3.] | [What it returns on success — one sentence] | [Which failures route to which status values in Section 3] | [Minimum required access scope. Example: "Read-only access to the support ticket queue. No write access required."] |

> **Example rows (generic, not for inclusion):**
>
> | `classify_email` | Classify the email into one of three categories using the LLM | `email_body` (string), `sender_domain` (string, optional) | Classification result with confidence score | Timeout or model error → `tool_error` status | No external system access. Calls LLM API only. |
> | `get_team_routing` | Look up the routing rules table to determine which team queue to assign the category to | `category` (enum) | Queue name and escalation flag | Database unreachable → `tool_error` status | Read-only access to the routing_rules table. No access to ticket data. |
> | `draft_reply` | Generate a suggested reply draft for the assigned team | `email_body`, `category`, `routing_result` | Draft reply text | Low LLM confidence → empty string, not an error | No external system access. Calls LLM API only. |

**Total number of tools:** [N]

**Note:** Full tool designs — including complete parameter schemas, return structures, error handling patterns, and system prompt integration guidance — are produced in Phase 3 using the tool design template. This section is the summary that locks the tool list before Phase 3 begins. Do not use this section as an implementation spec.

> **Claude note:** Claude 4.x and OpenAI models share the same tool design principles from §2 of agent-development-standards.md. The parameter schema syntax (JSON Schema) is the same. The key difference: Claude uses `tool_use` content blocks; OpenAI uses `tool_calls`. The tool design template in Phase 3 handles this distinction explicitly.

---

## 5. Expected Behaviour

> **What belongs here:** The agent's workflow as a numbered sequence of steps, with every decision point and branch explicitly stated. A developer should be able to draw a flowchart from this section. If a step has two possible outcomes, both outcomes are described. If a step involves a retry, the retry logic is described.
>
> **Format:** Numbered steps, not prose. Every decision point states what happens on each branch. Indent sub-steps with letters (5a, 5b) for parallel or conditional paths.
>
> **Common mistakes:**
> - Prose descriptions that hide branching. "The agent classifies the email and routes it" is not a workflow. Every decision point must be explicit.
> - Missing failure paths. Every tool call can fail. Every step where the agent makes a decision has at least two branches: success and failure.
> - Vague retry logic. "Retry on failure" is not retry logic. "Retry up to 2 times with a 5-second delay. On the third failure, return `tool_error` status." is retry logic.

### 5.1 Main Workflow

1. **Input validation.** [Describe how inputs are validated before the agent runs. Which fields are checked? What happens if validation fails?]
   - If validation fails: return `input_invalid` immediately. Do not run the LLM.
   - If validation passes: proceed to step 2.

2. **[STEP NAME].** [Describe what happens in this step. Which tool is called? What does the LLM do? What input does it receive?]
   - a. [Branch condition — e.g., "If the tool returns successfully with confidence ≥ 0.X:"] → [what happens next]
   - b. [Branch condition — e.g., "If the tool returns successfully with confidence < 0.X:"] → [what happens next]
   - c. [Branch condition — e.g., "If the tool call fails (after retry):"] → [what happens — typically `tool_error` return]

3. **[STEP NAME].** [Continue the sequence...]

4. **[Continue for each step in the workflow...]**

5. **Response assembly.** [Describe how the agent assembles its final response. Which fields are populated from which step results?]

6. **Return.** [Describe what is returned and under what conditions.]

> **Generic example sequence (email triage agent — for illustration only):**
>
> 1. **Input validation.** Validate `email_body` is present and non-empty. Validate `priority_flag` is a known enum value if present.
>    - If any required field is missing or invalid: return `input_invalid`. Do not proceed.
>    - If all fields valid: proceed to step 2.
>
> 2. **Classification.** Call `classify_email` tool with `email_body` and `sender_domain` (if present).
>    - Retry up to 2 times on timeout or model error, with 5-second delay between retries.
>    - a. If tool returns with `confidence ≥ 0.85`: proceed to step 3.
>    - b. If tool returns with `confidence < 0.85`: skip step 3; proceed to step 4 with `escalation_required = true`.
>    - c. If tool fails after 2 retries: return `tool_error` with `classify_email` named in the error message.
>
> 3. **Routing lookup.** Call `get_team_routing` with the classification result.
>    - Retry once on database error.
>    - a. If routing rule found: proceed to step 4.
>    - b. If no routing rule for category (should not occur — see edge case §5.2): treat as low confidence; set `escalation_required = true`.
>    - c. If database unreachable after retry: return `tool_error`.
>
> 4. **Reply drafting.** Call `draft_reply` with `email_body`, `category`, and `routing_result`.
>    - a. If `escalation_required = true`: skip `draft_reply`. Set `suggested_reply` to empty string.
>    - b. If `draft_reply` returns text: proceed to step 5.
>    - c. If `draft_reply` fails: return partial success — route without draft. Log the failure. Do not return `tool_error` for a draft failure alone.
>
> 5. **Response assembly.** Build the success or low_confidence response object from the outputs of steps 2–4.
>    - If `confidence ≥ 0.85`: status = `success`.
>    - If `confidence < 0.85`: status = `low_confidence`.
>
> 6. **Return.** Return assembled response.

### 5.2 Edge Cases

> List the edge cases that are known in advance and state explicitly how the agent handles each one.

| Edge case | Handling |
|---|---|
| [EDGE CASE 1. Example: "Email body is present but appears to be in a non-English language."] | [What the agent does. Example: "Classify into the 'general' category with a flag on the result. Do not attempt language-specific routing."] |
| [EDGE CASE 2] | [Handling] |
| [EDGE CASE 3] | [Handling] |

---

## 6. Constraints

> **What belongs here:** Hard rules about what the agent must and must not do. Written in clear, direct language without aggressive capitalisation or excessive emphasis. Per §3.7 of agent-development-standards.md, aggressive directives cause overtriggering in Claude 4.x models; this principle applies as good practice for OpenAI models too.
>
> Constraints here inform the system prompt, but they are not the system prompt. Write them as design requirements, not as prompt text.
>
> **Common mistakes:**
> - Writing constraints as system prompt snippets ("NEVER under any circumstances..."). Write them as design requirements that the system prompt will implement.
> - Mixing constraints with expected behaviour. If it is "what the agent does," it belongs in Section 5. If it is "what the agent is not allowed to do regardless of input," it belongs here.

### Must do

- [CONSTRAINT. Example: "Return a `request_id` in every response, whether success or error."]
- [CONSTRAINT. Example: "Log every tool call with its input hash, output hash, and latency before returning a response."]
- [CONSTRAINT. Example: "Apply the confidence threshold check before attempting to draft a reply. A draft must not be generated for low-confidence classifications."]

### Must not do

- [CONSTRAINT. Example: "Send any communication directly to an end customer. The agent produces output for internal team review only."]
- [CONSTRAINT. Example: "Take any action that modifies external system state (CRM records, databases, sent mail) in v1. The agent reads and classifies only."]
- [CONSTRAINT. Example: "Attempt to process emails with attachments in v1. Return `input_invalid` if attachments are detected."]
- [CONSTRAINT. Example: "Retain any email content beyond the scope of a single request. No storage of input data."]

---

## 7. Risk Profile

> **What belongs here:** What can go wrong, who is affected, and what mitigations exist. This is not a generic risk list — it must be specific to this agent's domain and capabilities.
>
> **Reference:** For agents rated Medium or High risk, include at least one adversarial test case in the test plan (Phase 3). See §2.10 of agent-development-standards.md.
>
> **Risk rating definitions:**
> - **Low:** The failure mode causes inconvenience or minor rework. No one is meaningfully harmed. Easy to detect and correct.
> - **Medium:** The failure mode causes significant rework, affects customer experience, or could expose the organisation to reputational or compliance risk. Detectable but may not be caught immediately.
> - **High:** The failure mode causes financial harm, regulatory exposure, data breach, or harm to an end user. May not be immediately detectable.

| Risk | Who is affected | Rating | Mitigation |
|---|---|---|---|
| [RISK 1. Example: "Misclassification routes a billing dispute to the technical team, delaying resolution and increasing customer frustration."] | [Example: "Customer (delayed resolution), support team (incorrect workload assignment)"] | [Low / Medium / High] | [Example: "Confidence threshold set at 0.85; anything below is escalated for human routing. Weekly audit of misclassification rate against labelled holdout set."] |
| [RISK 2. Example: "Suggested reply draft contains factually incorrect information about a refund policy."] | [Example: "Customer (if the draft is sent unchecked), support team (liability)"] | [Medium] | [Example: "Human review required before any suggested reply is sent. Agent cannot send replies autonomously. Draft is labelled 'AI-suggested, requires human review.'"] |
| [RISK 3. Example: "Prompt injection in the email body causes the agent to misuse a tool or return fabricated data."] | [Example: "Operations team (incorrect routing decisions), potentially customers (if incorrect decisions propagate)"] | [Medium] | [Example: "Email body is passed as a parameter to the classify_email tool, not interpolated into the system prompt. See §2.10 of agent-development-standards.md. Adversarial test case included in Phase 3 test plan."] |
| [RISK 4] | | | |

**Overall agent risk rating:** [Low / Medium / High]

> **Note:** If the overall rating is Medium or High, the Phase 3 test plan must include at least one adversarial test case per §2.10 of agent-development-standards.md.

---

## 8. Safety and RAI Requirements

> **What belongs here:** Practical, specific requirements for data handling, privacy, bias, transparency, and sector-specific obligations. Not a compliance checklist — each item must state what specifically must be true about this agent.
>
> **Common mistakes:**
> - Generic statements. "The agent will handle data securely" is not a requirement. "The agent does not store email content beyond the lifetime of a single request" is.
> - Treating RAI as a post-build concern. These requirements inform tool design, system prompt, and test cases. They must be established before Phase 3 begins.

### Data handling

- [REQUIREMENT. Example: "Email body content is not stored or logged in any form beyond the scope of a single agent invocation. The calling workflow logs a message_id for traceability — not the content."]
- [REQUIREMENT. Example: "No personal data from email bodies is included in the agent's logging output. Log tool call metadata (latency, status, category) only."]
- [REQUIREMENT. Example: "Input data is processed in [specify region/environment]. It does not transit any infrastructure outside [CLIENT'S] control."]

### Least privilege

- [REQUIREMENT. Example: "The classification tool has no write access to any external system. Its only external dependency is the LLM API."]
- [REQUIREMENT. Example: "The routing lookup tool has read-only access to the routing_rules table. It cannot modify routing rules."]

### Bias and fairness

- [REQUIREMENT. Example: "The classification model must be audited for differential error rates across email languages and domains as part of Phase 3 testing. If error rates differ significantly across groups, the issue is escalated before launch."]
- [Describe any known biases in the training distribution that could affect this agent's outputs, and what monitoring is in place to detect drift.]

### Transparency

- [REQUIREMENT. Example: "Internal users who receive routed tickets must be able to see that the routing was AI-assisted. The routing record must include a flag and a confidence score."]
- [REQUIREMENT. Example: "The agent must never represent itself as a human to any party."]

### Sector-specific requirements

- [List any legal, regulatory, or contractual requirements that apply. Example: "Under GDPR Article 22, individuals have the right not to be subject to solely automated decisions with significant effects. This agent routes tickets for human review — it does not make final decisions. This must remain true at all times. Any future change that removes human review from the loop requires a DPIA review before deployment."]
- [Example: "The client's data processing agreement with their email provider must cover the use of email content as LLM input. Confirm before build begins."]

---

## 9. Success Criteria

> **What belongs here:** Measurable targets the agent must meet for the Phase 3 test plan to pass and for the agent to be considered ready for production. Every criterion must be measurable — no "high quality" without a definition of what that means.
>
> **Reference:** §6.1 of agent-development-standards.md recommends starting evaluation immediately (approximately 20 queries) and iterating from there. These criteria are the targets those evaluations measure against.
>
> **Common mistakes:**
> - Aspirational criteria. "The agent should classify accurately" is not a criterion. "Classification accuracy ≥ 90% on a 50-item labelled holdout set" is.
> - Missing latency criteria. Latency is a user experience decision. State it explicitly.
> - No cost ceiling. Token cost is variable by design — but unbounded cost is a bug. State the per-invocation cost ceiling. See §9.1 of agent-development-standards.md.
> - No monitoring signal. What metric does the operations team watch to know the agent is healthy? Name it.

### Quality targets

| Criterion | Target | Measurement method |
|---|---|---|
| [CRITERION. Example: "Classification accuracy"] | [Example: "≥ 90% on a 50-item labelled holdout set covering all three categories"] | [Example: "Exact match against human labels. Evaluated in Phase 3 testing before UAT."] |
| [CRITERION. Example: "Suggested reply quality"] | [Example: "≥ 80% of generated replies rated 'usable with minor edits' or better by two support team reviewers in UAT"] | [Example: "5-point rubric: 1 = unusable, 3 = usable with significant edits, 5 = send as-is. Threshold is average score ≥ 3.5 across 20 UAT cases."] |
| [CRITERION] | | |

### Latency targets

> State latency as a percentile (p50, p95), not an average. Averages hide tail latency.

| Workflow path | p50 target | p95 target |
|---|---|---|
| [WORKFLOW PATH. Example: "Full classification + routing + draft (happy path)"] | [Example: "< 8 seconds"] | [Example: "< 20 seconds"] |
| [WORKFLOW PATH. Example: "Low-confidence path (classification only, no draft)"] | [Example: "< 5 seconds"] | [Example: "< 12 seconds"] |

### Cost ceiling

| Metric | Ceiling | Action if exceeded |
|---|---|---|
| Cost per invocation (all LLM calls combined) | [Example: "$0.04"] | [Example: "Flag for immediate review. Do not deploy until cost is understood and the ceiling is revised or the design is adjusted."] |
| Cost at expected monthly volume ([N] invocations/month) | [Example: "$X/month"] | [Example: "Monthly cost review in first 90 days post-launch."] |

> **Note:** Cost ceilings are design constraints, not aspirations. An agent that exceeds its cost ceiling should not go to production until the cause is understood. See §9.1 of agent-development-standards.md.

### Monitoring signals

> What does the operations team watch in production to know the agent is working correctly?

| Signal | Healthy range | Alert threshold |
|---|---|---|
| [SIGNAL. Example: "Classification confidence score distribution"] | [Example: "≥ 85% of invocations return confidence ≥ 0.85"] | [Example: "Alert if < 70% of invocations return confidence ≥ 0.85 over any 24-hour window."] |
| [SIGNAL. Example: "tool_error rate"] | [Example: "< 2% of invocations"] | [Example: "Alert if > 5% of invocations return tool_error over any 1-hour window."] |
| [SIGNAL. Example: "p95 latency"] | [Example: "< 20 seconds"] | [Example: "Alert if p95 latency exceeds 30 seconds over any 1-hour window."] |

---

## 10. Tech Stack Recommendation

> **What belongs here:** The output of running the `tech-stack-framework.md` decision tree on this specific agent. One recommendation with the decision tree path recorded. Do not list multiple options without selecting one.
>
> **Reference:** `tech-stack-framework.md` Section 6 (decision tree). The decision tree produces one recommendation. Record the conditions you evaluated at each branch so this decision can be reviewed if requirements change.
>
> **Note:** This section refines the first-pass recommendation from Phase 1. If Phase 1 produced a recommendation that no longer holds given what was learned during definition, update it here and record the reason.

### Decision tree path

> Walk through the decision tree in `tech-stack-framework.md` Section 6 step by step. State each condition and the branch taken.

| Decision point | Condition | Branch taken |
|---|---|---|
| [Example: "Agent type"] | [Example: "Needs to maintain state across sessions and run a stateful loop"] | [Example: "Custom code path — not a structured knowledge-worker workflow"] |
| [Example: "Data residency"] | [Example: "Client requires data stays within EU infrastructure"] | [Example: "Managed cloud excluded"] |
| [Continue for each relevant branch...] | | |

### Recommendation

**Stack:** [RECOMMENDED STACK — e.g., "Custom code: Python + FastAPI, deployed on [PLATFORM]" or "n8n self-hosted" or "thunk.ai"]

**Rationale:** [Two to three sentences. Why this stack, given the specific requirements of this agent. Reference the decision tree branches above.]

**Conditions that would change this recommendation:** [What would need to be true for the recommendation to change? Example: "If data residency requirements were relaxed, n8n cloud would be sufficient and would reduce build complexity."]

> **Claude note:** The tech stack framework is written for OpenAI as the LLM provider. If this engagement moves to Claude as the runtime LLM, the framework's stack recommendations remain valid (FastAPI, Railway, etc.), but the SDK references change (Anthropic Python SDK instead of OpenAI SDK) and structured output handling differs — see §5.4 of agent-development-standards.md for Claude 4.6-specific notes.

---

## 11. Open Items

> **What belongs here:** Anything that is unresolved at the time this document is signed off — with an owner, a resolution path, and a deadline. Open items in this section must be resolved before Phase 3 begins. If an item cannot be resolved before Phase 3, it is a blocker and the phase gate does not pass.
>
> The goal is not to have an empty list at sign-off — some things are genuinely unresolved. The goal is to make them visible so they do not become hidden dependencies that surface during build.

| Item | Owner | Resolution path | Deadline |
|---|---|---|---|
| [OPEN ITEM. Example: "Data processing agreement with email provider does not currently cover LLM-based processing of email content. Legal review required."] | [Example: "Legal team / [NAME]"] | [Example: "Submit DPA amendment request. Proceed to Phase 3 only after confirmed."] | [Example: "Before Phase 3 kickoff"] |
| [OPEN ITEM] | | | |

---

## Sign-off

> This section records formal approval of the agent definition. Phase 3 does not begin until both the agent definition and architecture design are signed off. Record sign-off here as a version event in the version history table at the top of this document.

| Role | Name | Date | Status |
|---|---|---|---|
| Product owner / PM | [NAME] | [DATE] | [Approved / Pending / Rejected with notes] |
| Technical lead | [NAME] | [DATE] | [Approved / Pending / Rejected with notes] |
| [Additional stakeholder, if required] | [NAME] | [DATE] | [Approved / Pending / Rejected with notes] |

---

*This template traces to `agent-development-standards.md` (Version 2.0, March 2026) and `tech-stack-framework.md` (Version 1.1, March 2026), and is a Phase 2 deliverable per `project-sequencing-playbook.md` (Version 1.5, March 2026). Review when any companion document is updated. Increment the version number and add a row to the version history table when updating this template itself.*
