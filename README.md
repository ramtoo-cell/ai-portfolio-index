# AI Governance & Agentic AI — Open-Source Portfolio

500 repositories of working, tested Python by [Ramkumar Bharathan](https://github.com/ramtoo-cell) — VP Technology / Business Process Audit Innovation, building toward AI governance & safety engineering.

Every repo ships with a real implementation, a passing `unittest` suite, README, and MIT license.

## Track A — AI governance (50 repos)

*Policy engines, hash-chained audit trails, EU AI Act / NIST RMF mapping, bias, hallucination & prompt-injection detection, model risk registers.*

- [ai-governance-audit-trail](https://github.com/ramtoo-cell/ai-governance-audit-trail) — **Hash-Chained Audit Trail Ledger for AI Systems**. Append-only JSONL audit ledger with SHA-256 hash chaining and full chain verification for AI system events.
- [ai-governance-policy-engine](https://github.com/ramtoo-cell/ai-governance-policy-engine) — **JSON Rule Policy Engine for AI Controls**. Declarative JSON policy engine that evaluates allow/deny rules with comparison operators against a request context dict.
- [ai-governance-model-risk-register](https://github.com/ramtoo-cell/ai-governance-model-risk-register) — **Model Risk Register with Inherent Risk Scoring**. Central register of AI models with likelihood x impact inherent-risk scoring, tiering, owners, and review-date tracking.
- [ai-governance-eval-harness](https://github.com/ramtoo-cell/ai-governance-eval-harness) — **Lightweight Eval Harness for LLM/ML Models**. Minimal eval harness: register prompt/expected pairs, run any model callable, and report accuracy, pass rate, and latency.
- [ai-governance-red-team-runner](https://github.com/ramtoo-cell/ai-governance-red-team-runner) — **Adversarial Red-Team Prompt Runner**. Runs categorized adversarial prompt suites against a model callable and flags suspicious outputs with heuristic detectors.
- [ai-governance-bias-scanner](https://github.com/ramtoo-cell/ai-governance-bias-scanner) — **Disparate Impact and Parity Bias Scanner**. Computes disparate impact ratio, statistical parity difference, and equal-opportunity gaps from group outcome counts.
- [ai-governance-eu-ai-act-mapper](https://github.com/ramtoo-cell/ai-governance-eu-ai-act-mapper) — **EU AI Act Risk-Class Mapper**. Maps an AI system description to its EU AI Act risk class (prohibited/high-risk/limited/minimal) with obligations.
- [ai-governance-nist-rmf-mapper](https://github.com/ramtoo-cell/ai-governance-nist-rmf-mapper) — **NIST AI RMF Control Coverage Mapper**. Maps implemented controls to NIST AI RMF functions (Govern/Map/Measure/Manage) and reports coverage and gaps.
- [ai-governance-guardrail-proxy](https://github.com/ramtoo-cell/ai-governance-guardrail-proxy) — **Guardrail Proxy for Model I/O**. Wraps any model callable with pre/post guardrails: blocked phrases, PII heuristics, length caps, and refusal detection.
- [ai-governance-structured-logger](https://github.com/ramtoo-cell/ai-governance-structured-logger) — **Structured JSON Logger for AI Pipelines**. Context-binding JSON-lines logger with trace IDs, levels, and child loggers for auditable AI pipeline telemetry.
- [ai-governance-explainer](https://github.com/ramtoo-cell/ai-governance-explainer) — **Feature-Attribution Explainer**. Turns feature weights and an instance into ranked contribution explanations with what-if analysis for one feature.
- [ai-governance-datasheet-generator](https://github.com/ramtoo-cell/ai-governance-datasheet-generator) — **Dataset Datasheet Generator**. Validates dataset metadata against the Datasheets for Datasets schema and renders a Markdown datasheet document.
- [ai-governance-model-card-generator](https://github.com/ramtoo-cell/ai-governance-model-card-generator) — **Model Card Generator**. Builds validated model cards (intended use, metrics, limitations, ethics) and renders them as Markdown.
- [ai-governance-incident-playbook](https://github.com/ramtoo-cell/ai-governance-incident-playbook) — **AI Incident Response Playbook Engine**. Severity-tiered incident playbooks with step tracking, assignment, escalation timers, and SLA breach detection.
- [ai-governance-endpoint-access-control](https://github.com/ramtoo-cell/ai-governance-endpoint-access-control) — **Endpoint Access Control with API Keys**. RBAC permission checks plus hashed API-key issuance, verification, and revocation for AI service endpoints.
- [ai-governance-consent-ledger](https://github.com/ramtoo-cell/ai-governance-consent-ledger) — **Consent Ledger for Data Subjects**. Per-subject consent grant/withdraw records with purposes, expiry, and point-in-time consent checks.
- [ai-governance-data-lineage](https://github.com/ramtoo-cell/ai-governance-data-lineage) — **Data Lineage Graph Tracker**. Directed lineage graph of datasets and transforms with ancestor/descendant queries and impact analysis.
- [ai-governance-pii-redactor](https://github.com/ramtoo-cell/ai-governance-pii-redactor) — **Regex PII Redactor**. Detects and redacts emails, phones, SSNs, and credit-card numbers with typed findings and per-type counts.
- [ai-governance-prompt-injection-detector](https://github.com/ramtoo-cell/ai-governance-prompt-injection-detector) — **Prompt Injection Heuristic Detector**. Scores prompts for injection risk using weighted pattern families: instruction overrides, role-play, encoding tricks.
- [ai-governance-toxicity-scorer](https://github.com/ramtoo-cell/ai-governance-toxicity-scorer) — **Lexicon Toxicity Scorer**. Lexicon-based toxicity scoring across profanity, insult, threat, and identity-attack categories with negation handling.
- [ai-governance-hallucination-detector](https://github.com/ramtoo-cell/ai-governance-hallucination-detector) — **Claim-Grounded Hallucination Detector**. Splits model output into claims and verifies each against source text via token-overlap grounding scores.
- [ai-governance-model-registry](https://github.com/ramtoo-cell/ai-governance-model-registry) — **Model Registry with Stage Promotion**. Versioned model registry with dev/staging/prod stage promotion gates, deprecation, and lineage notes.
- [ai-governance-change-advisory](https://github.com/ramtoo-cell/ai-governance-change-advisory) — **Change Advisory Board Workflow**. CAB change-request lifecycle: submit, risk-scored review, quorum approval, scheduling, and implementation tracking.
- [ai-governance-vendor-diligence](https://github.com/ramtoo-cell/ai-governance-vendor-diligence) — **Vendor Diligence Questionnaire Scorer**. Scores AI vendor questionnaires across weighted categories (security, data, model risk) into risk ratings with due dates.
- [ai-governance-asset-inventory](https://github.com/ramtoo-cell/ai-governance-asset-inventory) — **AI Asset Inventory**. Inventory of AI assets (models, datasets, prompts, agents) with ownership, status, search, and stale-asset detection.
- [ai-governance-risk-tiering](https://github.com/ramtoo-cell/ai-governance-risk-tiering) — **Quantitative Risk Tiering Engine**. Scores AI use cases from impact, likelihood, and exposure factors into critical/high/medium/low tiers.
- [ai-governance-conformity-checklist](https://github.com/ramtoo-cell/ai-governance-conformity-checklist) — **Conformity Assessment Checklist**. Requirement checklists per EU AI Act risk class with evidence links, readiness scoring, and blocker reporting.
- [ai-governance-human-review-queue](https://github.com/ramtoo-cell/ai-governance-human-review-queue) — **Human Review Queue with SLA Tracking**. Priority-scored queue for human review of flagged AI decisions with claim/decide flow and SLA breach detection.
- [ai-governance-escalation-workflow](https://github.com/ramtoo-cell/ai-governance-escalation-workflow) — **Escalation Workflow Engine**. Timed escalation ladders: cases rise through levels after timeouts, notifying the right owners at each rung.
- [ai-governance-retention-engine](https://github.com/ramtoo-cell/ai-governance-retention-engine) — **Data Retention Engine**. Retention policies per data category with due-for-deletion computation, legal-hold overrides, and purge previews.
- [ai-governance-evidence-collector](https://github.com/ramtoo-cell/ai-governance-evidence-collector) — **Audit Evidence Collector**. Collects hash-sealed evidence artifacts for control tests with integrity verification and manifest export.
- [ai-governance-control-tester](https://github.com/ramtoo-cell/ai-governance-control-tester) — **Control Effectiveness Tester**. Registers control test procedures, executes them against evidence, and summarizes pass/fail by control family.
- [ai-governance-control-mapper](https://github.com/ramtoo-cell/ai-governance-control-mapper) — **Cross-Framework Control Mapper**. Maps internal controls to NIST AI RMF, ISO 42001, and SOC 2 with coverage matrices and per-framework gap lists.
- [ai-governance-drift-monitor](https://github.com/ramtoo-cell/ai-governance-drift-monitor) — **Feature Drift Monitor (PSI)**. Compares feature distributions between baseline and current windows with Population Stability Index and alerts.
- [ai-governance-canary-deployer](https://github.com/ramtoo-cell/ai-governance-canary-deployer) — **Canary Deployment Controller**. Staged canary rollouts with traffic steps, error-rate guardrails, and automatic halt on regression.
- [ai-governance-rollback-runbook](https://github.com/ramtoo-cell/ai-governance-rollback-runbook) — **Rollback Runbook Executor**. Executable rollback runbooks: ordered steps with verification checks, dry-run mode, and rollback reports.
- [ai-governance-kill-switch](https://github.com/ramtoo-cell/ai-governance-kill-switch) — **Emergency Kill Switch**. Armed/tripped emergency kill switch with confirmation codes, trip audit log, and two-person reset.
- [ai-governance-rate-limiter](https://github.com/ramtoo-cell/ai-governance-rate-limiter) — **Token-Bucket Rate Limiter**. Per-key token-bucket rate limiter with retry-after hints and usage stats for AI endpoint protection.
- [ai-governance-cost-governor](https://github.com/ramtoo-cell/ai-governance-cost-governor) — **AI Cost Governor**. Budget envelopes per project/model with spend recording, burn forecasting, threshold alerts, and hard blocks.
- [ai-governance-license-scanner](https://github.com/ramtoo-cell/ai-governance-license-scanner) — **Dependency License Scanner**. Scans dependency license lists against allow/deny policies, flags copyleft risk, and normalizes SPDX identifiers.
- [ai-governance-watermarking](https://github.com/ramtoo-cell/ai-governance-watermarking) — **Zero-Width Text Watermarking**. Embeds invisible zero-width-character watermarks encoding a source ID into AI-generated text, with extraction.
- [ai-governance-provenance-tracker](https://github.com/ramtoo-cell/ai-governance-provenance-tracker) — **Artifact Provenance Tracker**. Records artifact provenance (inputs, tools, actors) with hash-linked chains verifiable end to end.
- [ai-governance-redteam-reporter](https://github.com/ramtoo-cell/ai-governance-redteam-reporter) — **Red-Team Findings Reporter**. Compiles red-team findings with severity scoring, deduplication, and Markdown report generation for leadership.
- [ai-governance-fairness-dashboard](https://github.com/ramtoo-cell/ai-governance-fairness-dashboard) — **Fairness Metrics Dashboard**. Aggregates fairness metrics across models and groups into disparity tables, worst-group flags, and text summaries.
- [ai-governance-counterfactual-tester](https://github.com/ramtoo-cell/ai-governance-counterfactual-tester) — **Counterfactual Influence Tester**. Perturbs each feature of an instance through a model callable to rank influence and find minimal decision flips.
- [ai-governance-decision-log](https://github.com/ramtoo-cell/ai-governance-decision-log) — **Automated Decision Log**. Immutable log of automated decisions with input hashes, outcomes, explanation refs, and subject query support.
- [ai-governance-appeal-workflow](https://github.com/ramtoo-cell/ai-governance-appeal-workflow) — **Decision Appeal Workflow**. Appeals against automated decisions: filing, reviewer assignment, uphold/overturn rulings, and SLA tracking.
- [ai-governance-disclosure-manager](https://github.com/ramtoo-cell/ai-governance-disclosure-manager) — **AI Disclosure Manager**. Registers where AI is used, renders user-facing disclosure notices, versions them, and tracks acknowledgements.
- [ai-governance-shadow-ai-discovery](https://github.com/ramtoo-cell/ai-governance-shadow-ai-discovery) — **Shadow AI Discovery Scanner**. Scans usage logs against an approved AI catalog to flag unapproved tools, scoring risk by data-sensitivity signals.
- [ai-governance-training-data-ledger](https://github.com/ramtoo-cell/ai-governance-training-data-ledger) — **Training Data Ledger**. Ledger of training datasets with licenses, consent basis, hashes, model usage links, and license-conflict checks.

## Track B — Agentic AI (50 repos)

*ReAct loops, memory stores, MCP servers/clients, RAG agents, multi-agent orchestration, agent observability.*

- [agent-core-loop](https://github.com/ramtoo-cell/agent-core-loop) — **Core Agent Loop**. Model-agnostic perceive-decide-act loop with an injected decision policy, tool registry, step budget, and structured run reports.
- [agent-tool-registry](https://github.com/ramtoo-cell/agent-tool-registry) — **Agent Tool Registry**. Named tool registry with JSON-schema-style argument validation, type coercion, dispatch, and error capture for agent tool calls.
- [agent-function-calling](https://github.com/ramtoo-cell/agent-function-calling) — **Function Calling Parser and Dispatcher**. Extracts structured function calls from model text output and dispatches them against a tool registry, with a repair retry on malformed calls.
- [agent-react-loop](https://github.com/ramtoo-cell/agent-react-loop) — **ReAct Reasoning Loop**. Thought/Action/Observation loop that parses model output, executes tools, feeds back observations, and stops on a final answer or iteration cap.
- [agent-plan-execute](https://github.com/ramtoo-cell/agent-plan-execute) — **Plan-and-Execute Agent**. Separates planning from execution: builds an explicit step plan, runs it with per-step status tracking, and replans automatically on failure.
- [agent-memory-store](https://github.com/ramtoo-cell/agent-memory-store) — **Short-Term and Long-Term Memory Store**. Pluggable agent memory with a working-memory buffer, a persistent JSONL-backed long-term store, and recall scored by recency and salience.
- [agent-episodic-memory](https://github.com/ramtoo-cell/agent-episodic-memory) — **Episodic Memory for Agents**. Timestamped episode records with token-overlap retrieval, tag boosting, JSON persistence, and time-based forgetting.
- [agent-summary-memory](https://github.com/ramtoo-cell/agent-summary-memory) — **Rolling Summary Memory**. Conversation memory that compresses older turns into a running summary once the buffer exceeds a turn limit, keeping context bounded.
- [agent-semantic-cache](https://github.com/ramtoo-cell/agent-semantic-cache) — **Semantic Cache for Agent Calls**. Caches agent/LLM responses by query signature with Jaccard similarity matching, TTL expiry, invalidation, and hit-rate stats.
- [agent-orchestrator](https://github.com/ramtoo-cell/agent-orchestrator) — **Supervisor-Worker Agent Orchestrator**. Supervisor fans tasks out to registered worker agents in threads and aggregates results with per-worker error isolation and timeouts.
- [agent-debate](https://github.com/ramtoo-cell/agent-debate) — **Multi-Agent Debate**. Runs structured debate rounds between agent personas over several rounds and selects a winner with a pluggable judge function.
- [agent-swarm](https://github.com/ramtoo-cell/agent-swarm) — **Agent Swarm with Shared Signals**. Swarm of simple agents that propose solutions, vote on them, and converge on a shared signal board over several rounds.
- [agent-blackboard](https://github.com/ramtoo-cell/agent-blackboard) — **Blackboard Collaboration System**. Shared blackboard where knowledge sources post partial solutions iteratively until no source can contribute further.
- [agent-event-bus](https://github.com/ramtoo-cell/agent-event-bus) — **Agent Event Bus**. In-process publish/subscribe event bus with topic history, wildcard listeners, one-shot subscriptions, and unsubscribe support.
- [agent-eval-harness](https://github.com/ramtoo-cell/agent-eval-harness) — **Agent Evaluation Harness**. Runs an agent under test over labeled cases, records pass/fail and latency per case, and summarizes results with a JSON report.
- [agent-judge-scorer](https://github.com/ramtoo-cell/agent-judge-scorer) — **Deterministic Judge Scorer**. Scores agent outputs with transparent heuristics: keyword coverage, length bounds, structural signals, and repetition penalties.
- [agent-rag](https://github.com/ramtoo-cell/agent-rag) — **TF-IDF Retrieval-Augmented Generation**. In-memory document store with word-window chunking and a from-scratch TF-IDF retriever for top-k context retrieval.
- [agent-browser-sim](https://github.com/ramtoo-cell/agent-browser-sim) — **Simulated Browser Environment**. In-memory fake browser with pages, clickable elements, form typing, and navigation history for testing web agents safely.
- [agent-coding-sandbox](https://github.com/ramtoo-cell/agent-coding-sandbox) — **Simulated Coding Sandbox**. Restricted AST-based Python evaluator with whitelisted nodes and builtins, bounded loops, and captured print output — no real execution.
- [agent-mcp-server](https://github.com/ramtoo-cell/agent-mcp-server) — **Minimal MCP-Style Tool Server**. JSON-RPC 2.0 tool server over stdio with tools/list and tools/call, built on stdlib only with structured error codes.
- [agent-mcp-client](https://github.com/ramtoo-cell/agent-mcp-client) — **Minimal MCP-Style Tool Client**. JSON-RPC 2.0 client over stdio with an injectable transport, request ids, typed tool-call helpers, and structured errors.
- [agent-prompt-versioning](https://github.com/ramtoo-cell/agent-prompt-versioning) — **Prompt Template Versioning**. Versioned prompt templates with variable rendering, latest/pinned lookup, and difflib-based diffs between versions.
- [agent-tracer](https://github.com/ramtoo-cell/agent-tracer) — **Nested Span Tracer**. Records nested timing spans as context managers and exports the trace tree to JSON for inspection and debugging.
- [agent-token-budget](https://github.com/ramtoo-cell/agent-token-budget) — **Token Budget Enforcer**. Heuristic token estimation with per-scope budgets, spend tracking, remaining queries, and over-budget exceptions.
- [agent-retry-policy](https://github.com/ramtoo-cell/agent-retry-policy) — **Retry Policy with Backoff**. Configurable retries with exponential backoff, jitter, exception filtering, injectable sleep, and a full attempt log.
- [agent-sandbox-executor](https://github.com/ramtoo-cell/agent-sandbox-executor) — **Restricted Code Executor**. Executes Python snippets with a locked-down builtin set, blocked dangerous imports, and captured stdout.
- [agent-task-decomposer](https://github.com/ramtoo-cell/agent-task-decomposer) — **Task Decomposer**. Rule-based decomposition of a goal into a subtask tree with depth limits, flattening, and leaf extraction.
- [agent-reflection-loop](https://github.com/ramtoo-cell/agent-reflection-loop) — **Reflection and Revision Loop**. Solve-critique-revise loop that iterates on a solution until a quality threshold or round cap is reached.
- [agent-self-critique](https://github.com/ramtoo-cell/agent-self-critique) — **Self-Critique Engine**. Runs a checklist of deterministic checks over agent output and returns scored findings with severities.
- [agent-checkpointing](https://github.com/ramtoo-cell/agent-checkpointing) — **Agent Checkpointing**. Saves and restores agent state snapshots as JSON files with listing, deletion, and latest-checkpoint resume.
- [agent-hitl-approvals](https://github.com/ramtoo-cell/agent-hitl-approvals) — **Human-in-the-Loop Approvals**. Approval queue for agent actions with auto-approve policies, explicit approve/reject decisions, and a full audit log.
- [agent-cost-tracker](https://github.com/ramtoo-cell/agent-cost-tracker) — **LLM Cost Tracker**. Tracks token usage against a per-model price table with spend totals, per-model breakdowns, and budget alerts.
- [agent-latency-budget](https://github.com/ramtoo-cell/agent-latency-budget) — **Latency Budget Manager**. Per-stage latency budgets with overrun detection, remaining-time queries, and slack reporting for agent pipelines.
- [agent-eval-datasets](https://github.com/ramtoo-cell/agent-eval-datasets) — **Evaluation Dataset Utilities**. JSONL dataset loading and saving with deterministic sampling, train/test splits, predicate filtering, and mapping.
- [agent-trajectory-replayer](https://github.com/ramtoo-cell/agent-trajectory-replayer) — **Agent Trajectory Replayer**. Records agent action trajectories, replays them deterministically through a handler, and diffs replays step by step.
- [agent-fewshot-manager](https://github.com/ramtoo-cell/agent-fewshot-manager) — **Few-Shot Example Manager**. Example bank with token-overlap similarity selection and prompt-block rendering for few-shot prompts.
- [agent-context-manager](https://github.com/ramtoo-cell/agent-context-manager) — **Context Window Manager**. Assembles prompt context from prioritized items within a token budget, dropping the lowest priority items first.
- [agent-dry-run](https://github.com/ramtoo-cell/agent-dry-run) — **Dry-Run Tool Simulator**. Simulates tool calls with canned responses so agents can preview plans without side effects, then diffs dry runs against real ones.
- [agent-action-log](https://github.com/ramtoo-cell/agent-action-log) — **Structured Action Log**. Append-only JSONL log of agent actions with timestamped records, filtering, and tail queries.
- [agent-registry](https://github.com/ramtoo-cell/agent-registry) — **Agent Capability Registry**. Registry of named agent definitions with capability tags, factory lookup, and capability-based discovery.
- [agent-streaming-runner](https://github.com/ramtoo-cell/agent-streaming-runner) — **Streaming Output Runner**. Consumes chunk generators with per-chunk callbacks, assembles the final text, and reports chunk statistics.
- [agent-guarded-tools](https://github.com/ramtoo-cell/agent-guarded-tools) — **Guarded Tool Wrappers**. Wraps tools with argument schema checks, per-minute rate limits, and denied-content patterns that raise guard violations.
- [agent-workflow-dsl](https://github.com/ramtoo-cell/agent-workflow-dsl) — **Agent Workflow DSL**. Tiny dict-based workflow language with dependency ordering via topological sort and per-step tool execution.
- [agent-parallel-fanout](https://github.com/ramtoo-cell/agent-parallel-fanout) — **Parallel Fan-Out Executor**. Runs tasks across a thread pool with per-task timeouts, ordered results, and isolated error capture.
- [agent-router](https://github.com/ramtoo-cell/agent-router) — **Intent Router**. Keyword-based intent routing with confidence scores, priority tie-breaking, and a configurable fallback handler.
- [agent-fallback-chain](https://github.com/ramtoo-cell/agent-fallback-chain) — **Fallback Chain**. Tries handlers in order until one succeeds, recording each attempt and its failure reason.
- [agent-session-manager](https://github.com/ramtoo-cell/agent-session-manager) — **Agent Session Manager**. Manages conversational sessions with message history, idle expiry, LRU eviction caps, and dict serialization.
- [agent-plugin-loader](https://github.com/ramtoo-cell/agent-plugin-loader) — **Agent Plugin Loader**. Discovers and loads plugin modules from a directory with interface validation via importlib.
- [agent-config-validator](https://github.com/ramtoo-cell/agent-config-validator) — **Agent Config Validator**. Validates agent configuration dicts against declarative schemas with types, ranges, choices, and nested objects.
- [agent-tool-composer](https://github.com/ramtoo-cell/agent-tool-composer) — **Tool Composer Pipelines**. Chains tools into pipelines where each step's output feeds the next via templated arguments.

## Track C — AI safety & alignment

*Interpretability probes, deception/sycophancy evals, constitutional AI, oversight & debate, reward modeling, unlearning, watermarking.*

_Landing soon — currently being built._

## Track D — Advanced agentic systems

*Planner-executor-critic, agent swarms, sandboxes, skill libraries, episodic memory, agent CI/CD eval gates.*

_Landing soon — currently being built._

## Track E — Governance at scale

*Continuous compliance monitors, model inventory & lineage, audit automation, vendor diligence, incident simulation.*

_Landing soon — currently being built._

## Track F — AGI-direction research engineering

*World models, curiosity-driven exploration, meta-learning, scaling-law estimators, synthetic-data flywheels, self-improvement.*

_Landing soon — currently being built._

---
*Total: 100 repositories. Profile: https://github.com/ramtoo-cell*
