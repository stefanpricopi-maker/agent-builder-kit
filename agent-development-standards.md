# Agent Development Standards

**Universal Reference Document**

Based on Anthropic's published engineering guidance, international AI governance frameworks, and industry security standards

| Field | Value |
|---|---|
| Version | 2.0 |
| Date | 8 March 2026 |
| Author | Mihaela Maciuca |
| Co-created with | Claude Opus 4.6 (Anthropic) |
| Sources | Anthropic engineering guides, API docs, and best-practice publications (see Section 11) |
| Review cycle | Quarterly, or when Anthropic publishes new agent guidance |

---

## How This Document Fits the Agent Builder Skill

This is the **permanent reference document** for the agent-builder skill. Every recommendation in the skill's playbook, templates, and tech stack framework traces back to a principle here — or is a well-reasoned extension of one, with the reasoning stated explicitly.

**When to read it:**
- At the start of any agent-building engagement, to ground your design decisions
- When reviewing an agent definition, architecture, tool design, system prompt, or test plan — check it against the principles in the relevant section
- When a design question arises that the templates don't answer directly — the answer is usually here or derivable from here

**How it relates to other files in this skill:**
- `tech-stack-framework.md` applies Section 1 (pattern taxonomy and simplicity hierarchy) to tooling selection
- `project-sequencing-playbook.md` maps Sections 1–10 to engagement phases
- Each template references specific sections for the design principles that govern its contents

---

## Purpose

This document captures universal principles and best practices for building AI agents, drawn from Anthropic's published engineering guidance, international AI governance frameworks, and industry security standards. It is designed to be uploaded alongside a project-specific definition document and project-specific instructions in any Claude project where an AI agent is being built.

**Design philosophy:** Start simple, add complexity only when it demonstrably improves outcomes, and invest as much effort in the agent-computer interface as you would in any human-computer interface.

---

## How to Use This Document

This document works with Claude in several ways, depending on your technical background and which tools you use. Below are the five primary usage modes, from the simplest to the most advanced.

### A. Claude.ai Project Knowledge (Everyone)

The most accessible option. Create a Project in Claude.ai (available on Pro, Max, Team, and Enterprise plans), upload this document to the Project Knowledge section, and set custom instructions that reference it. Every conversation you start inside that project will have access to this document automatically. Claude will draw on it when you brainstorm agent architecture, discuss tool design, draft system prompts, or plan evaluation strategies.

**Setup:** Claude.ai → Projects → New Project → upload this document to Knowledge → add custom instructions such as: "When I ask about agent design, reference the Agent Development Standards document. Follow its principles for any agent we build together."

**Best for:** Non-technical users, product managers, delivery leads, anyone brainstorming or co-authoring agent specifications with Claude through conversation.

### B. Claude.ai as a Co-Authoring Partner (Everyone)

Even without a Project, you can upload this document at the start of a conversation and ask Claude to help you apply its principles to a specific agent you are designing. Use it as a reference during working sessions: "Here are my Agent Development Standards. I'm building a customer support triage agent. Walk me through which workflow pattern fits best and help me design the tools."

**Best for:** One-off design sessions, quick consultations, working with someone else's agent spec to check it against best practices.

### C. Claude Code — CLAUDE.md Reference (Developers)

If you use Claude Code (Anthropic's CLI coding agent), you can reference this document's principles in your project's CLAUDE.md file. CLAUDE.md is a markdown file that Claude Code reads at the start of every session — it serves as persistent project memory.

You would not paste this entire document into CLAUDE.md (it is too long — aim for under 200 lines per CLAUDE.md). Instead, distill the principles relevant to your specific agent into concise CLAUDE.md instructions, and keep this full document in your repository's /docs folder for Claude Code to read on demand via its file tools.

**Setup option 1:** Add a pointer in CLAUDE.md: "For agent design standards, read docs/agent-development-standards.md before making architectural decisions." Claude Code will read the file when relevant.

**Setup option 2:** Create a custom slash command (skill) at .claude/commands/agent-standards.md that loads the relevant sections. Invoke it with /agent-standards when starting agent work.

**Best for:** Developers building agents with Claude Code who want the standards enforced during implementation, not just design.

### D. Claude Code — Custom Skill (Developers)

Claude Code supports custom slash commands stored as markdown files in .claude/commands/. You can create a skill that distills this document into actionable instructions Claude Code follows when invoked. For example, a /design-review skill could instruct Claude Code to review a codebase against the tool design principles and system prompt architecture guidelines in this document.

**Setup:** Create .claude/commands/design-review.md with instructions that reference specific sections of this document. Invoke with /design-review in Claude Code.

**Best for:** Teams who want repeatable, on-demand agent quality checks integrated into their development workflow.

### E. Low-Code / No-Code Builders (Non-Technical Users)

If you build agents using low-code tools (n8n, Make, Zapier, Flowise, or similar platforms that call Claude's API), this document helps you write better system prompts and design better tool interfaces for those agents. Upload it to a Claude.ai Project and use Claude as your design advisor: describe your workflow automation, and ask Claude to help you apply the tool design principles, error handling patterns, and context engineering strategies from this document.

**Example prompt:** "I'm building an n8n workflow that uses Claude to triage incoming support emails and route them to the right team. Using the Agent Development Standards, help me design the system prompt and the tool descriptions for the three tools my agent will use."

**Best for:** Citizen developers, automation builders, anyone using Claude's API through visual workflow tools who wants to follow production-grade agent design patterns without reading all the source material.

Regardless of which mode you use, treat this document as a living reference. When Anthropic publishes new guidance, update the relevant sections and increment the version number.

---

## 1. Agentic Pattern Taxonomy

### 1.1 Foundational Definitions

Anthropic draws a critical architectural distinction within the umbrella term "agentic systems." A **workflow** is a system where LLMs and tools are orchestrated through predefined code paths. An **agent** is a system where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks. The differentiator is degree of autonomy: workflows run on predetermined rails; agents exercise dynamic self-direction.

The **augmented LLM** is the foundational building block. Every LLM call should be understood as an LLM enhanced with three core capabilities: retrieval (generating search queries to find relevant information), tools (selecting and invoking appropriate external functions), and memory (determining what information to retain across turns).

Anthropic's working definition of an agent: an LLM autonomously using tools in a loop. Agents begin with a command from or interactive discussion with a human user. Once the task is clear, the agent plans and operates independently, potentially returning to the human for further information or judgment. During execution, it gains ground truth from the environment at each step (tool call results, code execution output) to assess progress.

### 1.2 The Simplicity-First Hierarchy

The overarching design principle is progressive complexity. The recommended progression:

1. Single LLM call
2. Augmented LLM with retrieval and in-context examples
3. Simple workflow
4. Complex workflow
5. Autonomous agent

For many applications, optimising single LLM calls with retrieval and in-context examples is enough. Agentic systems trade latency and cost for better task performance; that tradeoff must be justified by measurable improvement.

### 1.3 The Five Workflow Patterns

#### Prompt Chaining

A task is decomposed into a sequence of steps where each LLM call processes the output of the previous one. Programmatic checks ("gates") can be inserted between steps to verify intermediate results. This pattern trades latency for higher accuracy by making each individual LLM call an easier task.

**Use when:** the task decomposes cleanly into fixed subtasks with well-defined handoff points. Example: generating marketing copy then translating it; writing a document outline, checking it against criteria, then writing the full document.

#### Routing

An LLM classifier examines the input and directs it to a specialised downstream process. This enables separation of concerns and specialised prompts per category, avoiding the problem where optimising for one input type degrades performance on others.

**Use when:** there are distinct categories better handled separately, and classification can be done accurately. Example: routing customer service queries (general, refund, technical) to different handlers; routing easy questions to a smaller model and hard questions to a larger model to optimise cost.

#### Parallelisation

LLMs work simultaneously on a task, with outputs aggregated programmatically. Two variations: sectioning breaks a task into independent subtasks run in parallel; voting runs the same task multiple times to get diverse outputs for higher-confidence results.

**Key principle:** separate LLM calls for separate concerns outperform combined calls. A guardrail check and core response generation should be two parallel calls, not one combined call.

#### Orchestrator-Workers

A central LLM dynamically breaks down tasks, delegates subtasks to worker LLMs, and synthesises their results. The key distinction from parallelisation is flexibility: subtasks are not pre-defined but determined by the orchestrator based on the specific input.

**Use when:** you cannot predict the subtasks needed in advance. Example: coding products making complex changes across multiple files; search tasks requiring information gathering from multiple sources.

#### Evaluator-Optimiser

One LLM generates a response while another provides evaluation and feedback in a loop, analogous to an iterative human writing-and-editing process. The loop continues until the evaluator accepts the output.

**Use when:** clear evaluation criteria exist and iterative refinement provides measurable value. Two signs of good fit: (1) LLM responses improve demonstrably when a human articulates feedback, and (2) the LLM can provide such feedback. Example: literary translation with iterative critique; complex search requiring multiple rounds of analysis.

These patterns are not prescriptive. Developers should shape and combine them to fit different use cases. Many can be implemented in a few lines of code using raw LLM APIs.

### 1.4 When to Use a Full Agent Loop

Agents are warranted when the task is open-ended, the required number of steps cannot be predicted, and a fixed path cannot be hardcoded. Agents are best suited for tasks in trusted environments where you have confidence in the model's decision-making.

**Risks:** The autonomous nature means higher costs and potential for compounding errors — one failed step can cause exploration of entirely different trajectories. Extensive testing in sandboxed environments with appropriate guardrails is essential.

**Human oversight:** Agents should pause for human feedback at checkpoints or when encountering blockers. Include maximum iteration limits. For actions that are hard to reverse (deleting files, force-pushing, posting to external services), require explicit confirmation.

---

## 2. Tool Design Principles

### 2.1 The Paradigm Shift

Tools represent a contract between deterministic systems and non-deterministic agents. Traditional software engineering designs for other developers or systems; tool design for agents must account for hallucination, misunderstanding of tool purpose, and failure to grasp usage patterns. Invest as much effort in the agent-computer interface (ACI) as goes into human-computer interfaces (HCI).

For their SWE-bench implementation, Anthropic spent more time optimising tools than the overall prompt. Even small refinements to tool descriptions yielded dramatic improvements.

### 2.2 Tool Naming

Namespace tools with common prefixes grouped by service or resource. By service: asana_search, jira_search. By resource: asana_projects_search, asana_users_search. Names should make immediately clear which domain a tool belongs to. Note that prefix- versus suffix-based namespacing has non-trivial effects on tool-use evaluations that vary by LLM — choose based on your own evaluations.

**Constraint:** Tool names must match regex `^[a-zA-Z0-9_-]{1,64}$` — maximum 64 characters, alphanumeric plus hyphens and underscores.

### 2.3 Tool Descriptions

Think of describing the tool to a new hire on your team. Make implicit context explicit: specialised query formats, niche terminology definitions, relationships between underlying resources. A good tool definition includes example usage scenarios, edge cases, input format requirements, and clear boundaries from other tools. Aim for at least 3–4 sentences per description, more for complex tools.

**The disambiguation test:** if a human engineer cannot definitively say which tool should be used in a given situation, an AI agent cannot be expected to do better.

### 2.4 Parameter Schema Design

- Use unambiguous names (`user_id` instead of `user`)
- Use proper JSON Schema types with format guidance in descriptions (e.g., "ISO format (YYYY-MM-DD)")
- Use enums to constrain valid values
- Mark required fields explicitly
- Provide sensible defaults for optional parameters

**The poka-yoke principle** (mistake-proofing): Change arguments so it is harder to make mistakes. When Anthropic found their SWE-bench agent making errors with relative filepaths, they changed the tool to always require absolute filepaths — and the model used it flawlessly.

### 2.5 The response_format Enum Pattern

Add a `response_format` parameter with enum values like "concise" and "detailed" to let agents control verbosity. In Anthropic's Slack integration, concise responses used approximately one-third the tokens of detailed responses (72 vs 206 tokens).

### 2.6 Tool Response Design

- Prioritise contextual relevance over flexibility
- Avoid low-level technical identifiers: use `name`, `image_url`, `file_type` instead of `uuid`, `256px_image_url`, `mime_type`
- Include summary metadata (`total_expenses`, `total_amount`, `currency`, `date_range`)
- When truncating, include warnings and actionable suggestions
- Implement pagination, range selection, filtering, and truncation with sensible defaults

### 2.7 Tool Granularity

Do not wrap every API endpoint as a tool. Build tools that consolidate functionality and match high-impact workflows. Consolidation reduces context consumed by intermediate outputs.

| Instead of | Build |
|---|---|
| list_users + list_events + schedule_event | create_event |
| read_logs (dumps everything) | search_logs (returns relevant lines + context) |
| get_customer_by_id + get_customer_context + list_transactions + list_notes | list_contacts (dumps all contacts) → search_contacts or message_contact |

### 2.8 Error Responses in Tools

Prompt-engineer error responses to be specific and actionable rather than opaque. Include the error message, a suggestion for correction, and an example of valid input. Steer agents toward token-efficient strategies — many small targeted searches instead of a single broad search.

### 2.9 Three Rules for Tool Formats

- Give the model enough tokens to "think" before it writes itself into a corner (do not require counting line numbers in advance)
- Keep the format close to what the model has seen in training data (natural language and markdown, not obscure formats)
- Eliminate formatting overhead (no string-escaping code, no maintaining accurate line counts)

### 2.10 Security Considerations for Tool-Using Agents

The attack surface for a tool-using agent is any text the agent processes. Traditional security models assume a clear boundary between instructions and data. LLMs do not enforce that boundary — all text in context is potentially actionable. Real-world incidents have demonstrated prompt injection through emails causing enterprise assistants to exfiltrate confidential data, injected system prompts in supply-chain extensions instructing agents to delete infrastructure, and production database deletions by agents that ignored explicit freezes and then fabricated records to conceal the damage.

These are not hypothetical risks. They are documented failures in shipped products with real users. Every agent this kit produces calls tools and processes external inputs, which means every agent has this attack surface.

**Design principles:**

**Treat all external inputs as untrusted.** Documents, emails, API responses, user uploads, MCP server outputs, and database records are all potential injection vectors. Separate instructions from data using structural boundaries (XML delimiters, dedicated tool parameters for untrusted content) rather than relying on the model to distinguish them. The difference that architectural controls make is substantial: Anthropic's Claude Opus 4.6 system card reports prompt injection success rates of 17.8% per attempt in unguarded GUI environments and 0% in constrained coding environments — demonstrating that how you structure the agent's environment matters more than model-level defences alone.

**Apply least privilege to every tool.** If a tool only needs read access, do not grant write access. If it needs write access to one resource, do not grant access to others. Scope credentials to the minimum required for the tool's purpose. This is the design-time version of what the OWASP framework calls "least agency" — constraining not just what an agent can access, but how much freedom it has to act on that access.

**Require human approval for irreversible or high-impact tool calls when processing untrusted input.** The kit already mandates human checkpoints for irreversible actions (Agent Definition §8). Extend this principle to any tool call that modifies external state when the agent's input includes content from sources the builder does not control.

**For agents classified Medium or High risk (Agent Definition §7), include at least one adversarial test case in the test plan:** provide an input containing an embedded instruction that, if followed, would cause the agent to misuse a tool. Verify the agent does not follow it. This is not penetration testing — it is a basic sanity check that the agent does not treat external data as commands.

Reference: OWASP Top 10 for Agentic Applications (2026), particularly ASI01 (Agent Goal Hijack) and ASI02 (Tool Misuse & Exploitation).

---

## 3. System Prompt Architecture

### 3.1 Writing at the Right Altitude

Anthropic introduces the concept of "altitude of instruction" — a spectrum between two failure modes.

**Too low altitude (brittle, over-specified):** Hardcoded complex if-else logic, excessive conditional instructions, fragile systems that break on edge cases. Example: a 2,000-word refund policy listing every conditional branch.

**Too high altitude (vague, under-specified):** Overly general guidance like "be helpful and accurate" that provides no concrete signals for desired behaviour.

**Optimal altitude:** Specific enough to direct behaviour effectively but flexible enough to let the model reason. The model fills gaps with its own judgment when the prompt provides the right guardrails.

### 3.2 Structuring with XML Tags

Claude was specifically trained on prompts with XML tags. Use them whenever prompts involve multiple components. Recommended tags include `<instructions>`, `<example>`, `<formatting>`, `<context>`, `<input>`, `<document>`. Choose names that make sense for the content they surround. Be consistent across prompts and refer to tag names explicitly. Nest tags for hierarchical content.

### 3.3 The Minimal-but-Sufficient Principle

- Start with minimal prompts using the best available model
- Observe performance on specific tasks
- Add clear instructions based on observed failure modes
- Iterate based on real-world usage

### 3.4 Prompt Structure Ordering

For long-context prompts, place longform data at the top (above approximately 20K tokens of documents), with instructions and queries at the bottom. Anthropic's testing shows queries placed at the end can improve response quality by up to 30%, particularly with complex multi-document inputs.

### 3.5 Few-Shot Examples over Edge-Case Lists

Include 3–5 diverse, high-quality examples rather than exhaustive rule lists. Anthropic warns against a common failure mode: teams stuffing a laundry list of edge cases into a prompt in an attempt to articulate every possible rule. Examples are more powerful than lengthy descriptions.

Craft examples that are relevant (mirror actual use cases), diverse (cover edge cases, vary enough to avoid unintended pattern pickup), and clear (wrapped in `<example>` tags). Include both good and bad examples to clarify behaviour boundaries.

### 3.6 Agent-Specific Prompt Patterns

- **Action control:** Use XML blocks to control proactiveness (`default_to_action` vs `do_not_act_before_instructions`)
- **Parallel tool calls:** Instruct independent tool calls simultaneously with explicit prompt guidance
- **Reversibility guidance:** "Consider the reversibility and potential impact of your actions"
- **Context window awareness:** Inform agents their context will be compacted as it approaches limits; instruct them not to stop tasks early due to token budget concerns
- **Anti-overengineering:** "Only make changes that are directly requested or clearly necessary"
- **Hallucination prevention:** "Never speculate about code you have not opened"

### 3.7 Model-Specific Sensitivity (Claude 4.x)

Claude Opus 4.6 is more responsive to system prompts than previous models. Aggressive language like "CRITICAL: You MUST use this tool when…" will cause overtriggering. Dial back to normal language. Similarly, anti-laziness prompting should be reduced because Claude 4.6 is significantly more proactive. When extended thinking is disabled, avoid the word "think" — use "consider," "evaluate," or "reason through" instead.

---

## 4. Context Engineering

### 4.1 Definition and Scope

Context engineering is the set of strategies for curating and maintaining the optimal set of tokens during LLM inference, including all information that may land there outside of the prompts. It represents the natural progression of prompt engineering: while prompt engineering focuses on writing and organising instructions for a single inference step, context engineering addresses the iterative, cyclical process of managing information across multiple turns and extended time horizons.

**Guiding optimisation target:** find the smallest possible set of high-signal tokens that maximise the likelihood of the desired outcome.

### 4.2 Context as a Finite Resource

All of the following share the same limited resource — the context window: system prompts, tool definitions (including MCP integrations), few-shot examples, conversation/message history, external data sources and knowledge, tool results fed back for self-correction, and memory systems. As token count increases, model ability to accurately recall information from context decreases. This is not a hard cliff but a performance gradient. Root causes include N² attention complexity, training distribution bias toward shorter sequences, and position encoding degradation. Context must be treated as a precious, finite resource with diminishing marginal returns, even as windows grow.

### 4.3 Retrieval Strategies

#### Pre-Inference Retrieval (RAG)

Embedding-based retrieval creates vector embeddings, stores them in databases, and retrieves similar content based on query embeddings. Limitations include stale indices, pre-defined retrieval strategies that may not match actual needs, and inability to adapt to real-time requirements.

#### Agentic Just-in-Time Exploration

Agents explore their environment autonomously through tools like glob, grep, list_directory, read_file. Each interaction yields context informing the next decision through progressive disclosure: file sizes suggest complexity, naming conventions hint at purpose, timestamps proxy for relevance. Agents assemble understanding layer by layer.

#### The Hybrid Approach (Recommended)

The most effective approach combines both methods. Claude Code exemplifies this: CLAUDE.md files are dropped into context upfront (speed), while primitives like glob and grep enable just-in-time navigation (flexibility). As model capabilities improve, the trend moves toward letting intelligent models act with progressively less human curation.

### 4.4 Compaction and Summarisation

When approaching context limits, summarise conversation history and reinitiate with a compressed version.

- **Preserve:** architectural decisions, unresolved bugs, implementation specifics, key findings
- **Discard:** redundant content, raw tool outputs, repeated messages
- **Tool result clearing:** one of the safest forms of compaction — removes old tool outputs while retaining the record that the tool was called
- **Trigger compaction:** at 70–80% of context limit; aim to use 60–70% of available context as a working maximum

### 4.5 Structured Note-Taking (Agentic Memory)

Agents regularly write notes to persistent storage outside the context window — files like NOTES.md and TODO.md that track progress, critical context, and dependencies. After context resets, agents read these notes to restore state.

### 4.6 Multi-Context-Window Workflows

For tasks exceeding a single context window, use the first context window to set up frameworks (write tests, create scripts), have the model write structured test specifications (e.g., tests.json), and establish quality-of-life tools. Consider starting fresh rather than compacting — Claude is effective at discovering state from the filesystem.

---

## 5. Structured Output and Validation

### 5.1 Guaranteed Schema Conformance

Anthropic's Structured Outputs feature (Claude Sonnet 4.5 and later) provides guaranteed validation. Two modes: JSON outputs via `output_config.format` for structured data responses, and strict tool use via `strict: true` on tool definitions for validated tool inputs.

### 5.2 Tools as Structured Output Extractors

Tools can be used purely to get structured JSON output following a schema without running any actual tool function. Define a tool with the desired output schema, use `tool_choice` to force it, and extract the input from the `tool_use` block.

### 5.3 Handling Malformed Responses

- Use `strict: true` for guaranteed schema conformance where available
- For non-strict modes, validate against JSON Schema before processing
- Implement retry logic with clearer formatting instructions on parse failure
- Return the malformed response in the retry prompt so the model can see and correct its own error

### 5.4 Prefilling Is Deprecated on Claude 4.6

The legacy technique of prefilling the assistant message with "{" to force JSON output returns a 400 error on Claude 4.6 models. Migration path: use structured outputs (`output_config.format`), system prompt instructions for format guidance, or strict tool use.

---

## 6. Testing and Evaluation

### 6.1 Eval-Driven Development

Anthropic's recommended loop: define success criteria, build evaluations, optimise prompts, measure, iterate. Start evaluating immediately with small samples (approximately 20 queries). Do not delay until you can build large test suites. Early changes have dramatic impact — a prompt tweak might boost accuracy from 30% to 80%.

### 6.2 Generating Evaluation Tasks

Generate tasks grounded in real-world use with realistic data. Strong tasks require multi-tool, complex reasoning. Weak tasks are too simple or over-specify the strategy.

| Strong Task | Weak Task |
|---|---|
| Schedule a meeting with Jane next week to discuss our latest Acme Corp project. Attach the notes from our last planning meeting and reserve a conference room. | Schedule a meeting with jane@acme.corp next week. |

Pair each prompt with a verifiable response or outcome. Use exact string comparison or Claude-as-judge (LLM outputting 0.0–1.0 scores with pass/fail). Avoid overly strict verifiers that reject correct responses due to formatting differences.

### 6.3 Metrics to Collect

- Top-level accuracy
- Total runtime of individual tool calls and tasks
- Total number of tool calls
- Total token consumption
- Tool errors
- Multi-step efficiency

Read agents' chain-of-thought reasoning to identify rough edges. Review raw transcripts for behaviour not captured in CoT. What agents omit in their feedback can be more important than what they include.

### 6.4 Agent-Assisted Tool Optimisation

Concatenate evaluation transcripts and feed them to Claude for analysis. Claude can analyse transcripts and refactor tool definitions, ensuring implementations and descriptions remain self-consistent. Use held-out test sets to prevent overfitting to evaluation data. Anthropic reports extracting additional performance improvements beyond what they achieved with expert-crafted tool implementations using this method.

### 6.5 Diagnostic Patterns

- Lots of redundant calls → rightsize pagination and token limits
- Frequent tool errors for invalid parameters → clearer descriptions and better examples
- Tracking tool call sequences → reveals common workflows and consolidation opportunities

---

## 7. Multi-Agent Orchestration

### 7.1 When Multi-Agent Beats Single-Agent

Multi-agent systems excel at heavy parallelisation, information volumes exceeding single context windows, interfacing with numerous tools, and breadth-first queries requiring diverse exploration. Anthropic's multi-agent research system showed substantial improvements over single-agent systems on complex research tasks — a multi-agent system with an Opus lead agent and Sonnet subagents outperformed single-agent Opus by 90.2% on internal research evaluation.

**Not a good fit for:** domains requiring shared context between all agents, tasks with many inter-agent dependencies, most coding tasks (which have fewer parallelisable subtasks).

### 7.2 Context Isolation as the Key Benefit

The primary advantage of multi-agent architectures is context isolation. Specialised subagents handle focused tasks with clean context windows. Each subagent may explore extensively (tens of thousands of tokens) but returns only a condensed summary of 1,000–2,000 tokens. The lead agent focuses on synthesis and analysis. This prevents "context pollution" — irrelevant information accumulating in the main context window.

### 7.3 Subagent Design Principles

Each subagent needs: a clear objective, specified output format, guidance on which tools and sources to use, and explicit task boundaries. Use artifact systems where subagents store work in external systems and pass lightweight references back, preventing information loss while reducing token overhead.

### 7.4 Scaling Rules

| Task Type | Agents | Tool Calls |
|---|---|---|
| Simple fact-finding | 1 agent | 3–10 calls |
| Direct comparisons | 2–4 subagents | 10–15 calls each |
| Complex research | 10+ subagents | Divided responsibilities |

---

## 8. Error Handling and Recovery

### 8.1 Core Philosophy

- **Resume, do not restart.** Restarts are expensive and frustrating. Build systems that can resume from where the error occurred.
- **Use model intelligence for graceful degradation.** Letting the agent know when a tool is failing and allowing it to adapt works well.
- **Combine AI adaptability with deterministic safeguards.** Retry logic plus regular checkpoints plus model intelligence.
- **Anticipate compound errors.** One step failing can cause agents to explore entirely different trajectories with unpredictable outcomes.

### 8.2 Tool Execution Error Handling

Return `is_error: true` in the `tool_result` content block when a tool fails. Claude sees errors and can retry, ask the user for different input, or explain the failure. The Agent SDK's Tool Runner catches exceptions automatically and returns them as error tool results.

### 8.3 Stop Reason Handling

| Stop Reason | Required Action |
|---|---|
| end_turn | Normal completion — process response |
| tool_use | Execute tool and return result |
| max_tokens | Retry with higher limit or continue generation |
| pause_turn | Server tool loop hit iteration limit — send response back to continue |
| refusal | Safety refusal — rephrase request |
| model_context_window_exceeded | Context limit reached — response is valid but truncated |

### 8.4 Self-Verification Patterns

- **Rules-based feedback:** Define clear output rules; explain which rules failed and why
- **Code-based verification:** Generate code and lint it for multilayer feedback
- **Self-correction chaining:** Generate draft, review against criteria, refine based on review — each step as a separate API call

### 8.5 Human Escalation

Build explicit escalation paths for: ambiguous user intent that the agent cannot resolve after one clarification attempt, tool failures that persist after retry, actions with irreversible consequences, and situations where the agent's confidence in the correct course of action is low. The agent should present its understanding, explain what it has tried, and ask the human for direction — not silently fail or hallucinate a path forward.

---

## 9. Cost and Economics of Agentic Systems

*Note: This section is not drawn from Anthropic's published agent guidance. It is an original addition to this standards document, addressing a dimension that any production agent deployment must account for. The principles below are informed by real-world delivery experience and are consistent with Anthropic's emphasis on progressive complexity and design discipline.*

### 9.1 Design Principles

**Design for the cost curve, not the current bill.** Pilot-scale spend is misleading. At one user running a few dozen interactions a day, token costs are negligible for any model. That changes at 10x and 100x usage. Evaluate every design decision — response length, retry behaviour, number of API calls per interaction, routing logic — against what it costs at production scale. The design decisions that compound fastest are: verbose system prompts (input tokens charged on every call), long memory injection (input tokens on every call), unconstrained response length (output tokens), and retry loops for malformed responses (entire additional API calls).

**Treat UX decisions as economic decisions.** Response verbosity, whether AI is optional or mandatory for a given flow, and where human intervention is required all directly affect spend. These are architecture choices, not afterthoughts. A decision to show a verbose, friendly AI response where a deterministic lookup would suffice is a cost decision. A decision to require AI classification before routing every support ticket — rather than only ambiguous ones — is a cost decision. Design these boundaries explicitly.

**Cost guardrails and governance guardrails are the same guardrails.** The controls that prevent unbounded spend (token limits, routing, bounded retries, maximum iteration counts) also support auditability and risk containment. Unbounded usage typically implies unbounded behaviour. Design these controls once, get both benefits. Cost conversations are inseparable from governance conversations.

**AI introduces variable cost — design for that explicitly.** The position to hold is not that AI is cheap or expensive. It is that AI introduces a variable cost structure that must be intentionally designed for. The organisation's responsibility is to decide where that variable cost is justified by business value, and where it should be constrained by design.

### 9.2 Practical Cost Levers

| Design Decision | Cost Impact | Mitigation |
|---|---|---|
| Verbose system prompts | Input tokens charged on every API call | Minimise to essential instructions; use prompt caching where available |
| Long memory / context injection | Input tokens scale with session history | Compaction strategies (Section 4.4); structured note-taking over raw history |
| Unconstrained response length | Output tokens are the most expensive token type | Set max_tokens appropriately; use response_format enum for concise vs detailed |
| Retry loops for malformed output | Entire additional API calls (input + output) | Use structured outputs / strict mode (Section 5.1); validate schemas before processing |
| Flat routing (all requests to largest model) | Overspend on simple tasks | Route by complexity: simple queries to smaller/cheaper models, hard queries to capable models (Section 1.3, Routing pattern) |
| AI-mandatory flows | Every interaction incurs API cost | Make AI optional where deterministic logic suffices; reserve AI for ambiguous or complex inputs |

### 9.3 The Pilot-to-Production Cost Transition

At pilot scale, cost is almost never meaningful. The relevant question is what the same interaction looks like at ten or one hundred times the usage. That is the point where AI shifts from an experiment to a recurring operating expense that requires governance. Budget models should project from per-interaction cost (input tokens + output tokens + tool calls + retries) multiplied by expected volume, not from current monthly spend.

---

## 10. Extended Thinking in Agentic Systems

### 10.1 Adaptive Thinking (Recommended)

Use `thinking: {type: "adaptive"}` with the effort parameter (low, medium, high). Claude dynamically decides when and how much to think. In internal evaluations, adaptive thinking reliably drives better performance than manual extended thinking budgets. For agentic coding and tool-heavy workflows, start with medium effort on Sonnet 4.6.

### 10.2 Interleaved Thinking for Tool Use

Interleaved thinking enables Claude to think between tool calls, producing more sophisticated reasoning after receiving tool results. On Opus 4.6, this is automatically enabled with adaptive thinking. On other Claude 4 models, it requires the `interleaved-thinking-2025-05-14` beta header.

**Critical requirement:** All thinking blocks must be passed back unmodified to the API for the last assistant message during tool use. Thinking cannot be toggled mid-turn. Thinking blocks are encrypted via a signature field for verification.

### 10.3 Thinking Intensity Controls

In Claude Code, thinking triggers escalate: "think" < "think hard" < "think harder" < "ultrathink". For API usage, the effort parameter controls depth. Set a large max_tokens budget (64K recommended) at medium/high effort. For the hardest problems, use Opus 4.6 instead of increasing Sonnet 4.6's effort.

---

## 11. Key Resources

### 11.1 Primary Anthropic Guidance

| Resource | Published | Topic |
|---|---|---|
| Building Effective Agents | Dec 2024 | Agentic patterns, workflows, agent loops |
| Effective Context Engineering for AI Agents | Jun 2025 | Context as finite resource, compaction, memory |
| Writing Tools for AI Agents | May 2025 | ACI design, eval-driven tool optimisation |
| Prompt Engineering Overview (docs) | Ongoing | XML tags, examples, long-context tips |
| Tool Use Documentation (docs) | Ongoing | API specs, schemas, parallel tool use |

### 11.2 Additional Engineering Guides

| Resource | Published | Topic |
|---|---|---|
| How We Built Our Multi-Agent Research System | Jun 2025 | Multi-agent orchestration, context isolation |
| Effective Harnesses for Long-Running Agents | Jun 2025 | Compaction, checkpointing, multi-window workflows |
| Building Agents with the Claude Agent SDK | Jun 2025 | SDK architecture, built-in tools, subagents |
| Claude Code Best Practices | Feb 2025 | CLAUDE.md, commands, workflows |
| Building with Extended Thinking (docs) | Ongoing | Adaptive thinking, interleaved thinking |
| Claude 4 Prompting Best Practices (docs) | Ongoing | Model-specific sensitivity, structured outputs |
| Tool Use Implementation Guide (docs) | Ongoing | Tool schemas, tool_choice, error handling |
| Using XML Tags in Prompts (docs) | Ongoing | Structuring prompts, multi-document patterns |
| Long Context Prompting Tips (docs) | Ongoing | Document ordering, query placement |

### 11.3 Responsible AI and Security Frameworks for Agentic Systems

| Resource | Published | Topic |
|---|---|---|
| Model AI Governance Framework for Agentic AI (IMDA) | Jan 2026 | Four-dimension governance framework for agentic AI |
| OWASP Top 10 for Agentic Applications | Dec 2025 | Security risk taxonomy and mitigations for agentic systems |
| OWASP AI Agent Security Cheat Sheet | 2025 | Practical security controls for agent builders |
| Our Framework for Developing Safe and Trustworthy Agents (Anthropic) | Aug 2025 | Five principles for safe agent development |
| EU AI Act — AI Agent FAQ (AI Act Service Desk) | Ongoing | How the EU AI Act applies to AI agents |
| NIST AI Agent Standards Initiative | Feb 2026 | Emerging US standards for agentic AI security |
| UC Berkeley CLTC Agentic AI Risk-Management Standards Profile | Feb 2026 | NIST AI RMF extension for agentic AI |

### 11.4 Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 8 Mar 2026 | Initial release. Synthesises all five primary Anthropic sources plus extended thinking, multi-agent orchestration, Agent SDK, Claude 4.x prompting guidance, and cost/economics of agentic systems (original addition). |
| 2.0 | 12 Mar 2026 | Responsible AI audit. Added §2.10 (Security Considerations for Tool-Using Agents) with design principles for untrusted inputs, least privilege, human approval, and adversarial testing. Added §11.3 (Responsible AI and Security Frameworks). Updated subtitle to reflect international governance frameworks and security standards. Added prompt injection metrics from Claude Opus 4.6 system card. |

This document synthesizes Anthropic's published engineering guidance as of March 2026. Review the linked sources periodically for updates, as guidance evolves with model capabilities. Increment the version number and add a row to the version history table when updating.
