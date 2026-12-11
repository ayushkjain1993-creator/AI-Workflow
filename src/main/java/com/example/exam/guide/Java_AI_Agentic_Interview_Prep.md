# Java + AI / Agentic AI Interview Preparation

**Prepared for:** Ayush Jain — senior Java backend / lead engineer, approximately 11 years’ experience (you mentioned 11 years 10 months), recent AWS Developer exam, and an Anthropic Claude architecture professional certification.

> Your resume PDF could not be extracted through the available document interface. This guide uses the experience and project context you supplied in chat. Please reconcile the project descriptions and certification wording with your actual work and certificate before using them in an interview.

## 1. Positioning: the story you want cinterviewers to remember

You are an experienced backend engineer extending established strengths in Java, APIs, distributed systems, security, and production ownership into AI-enabled systems. Lead with sound engineering: an LLM is a probabilistic dependency; authorization, validation, data access, retries, observability, and deterministic business rules remain application responsibilities.

### 60-second introduction

“I’m a lead Java backend developer with about 11 years and 10 months of experience designing and delivering backend services. My core strengths are Java, API and service design, distributed systems, production reliability, and leading delivery across teams. Recently I’ve been expanding into applied AI: I sat the AWS Developer exam recently and completed [use the exact title printed on your Anthropic certificate]. I’ve worked on Claude-related capabilities, task-oriented plugins, and caching/observability for AI telemetry. I’m interested in roles where I can combine strong backend architecture with practical RAG and agentic AI—using models where they add value, while keeping permissions, correctness, cost, and operability under control.”

Keep the bracketed certification title exact. “Sat the exam” is not the same as “AWS certified” unless you have passed and received the credential.

### How to describe your AI experience credibly

- Separate **built**, **prototyped**, **integrated**, and **studied**. Say which applies to each feature.
- Give the concrete flow, your contribution, design trade-offs, safeguards, and how you evaluated it.
- If Atlas is an internal or client project, describe the problem and architecture without disclosing confidential information.
- Do not claim production scale, accuracy gains, cost savings, or customer impact without numbers you can substantiate.
- “Claude architecture professional” may not be the official certificate name; quote the credential exactly as issued.

## 2. Project narratives to prepare

Use these as structures, not invented facts. Fill in the bracketed parts from your real implementation.

### A. Atlas / Claude-enabled assistant

**Problem:** “Atlas needed to help [user group] with [workflow] across [approved knowledge sources / task system]. The challenge was to make responses useful while respecting existing data access and keeping the service supportable.”

**Architecture to explain:** Java API/service → authentication and authorization → orchestration layer → Claude model call and/or retrieval → validated response or proposed action → audit and telemetry. If you used retrieval, cover ingestion, chunking, metadata and tenant filters, embedding, retrieval, optional reranking, prompt assembly, citations, and source updates/deletion. If you did not implement a stage, say so directly.

**Trade-offs:** model quality vs latency/cost; larger context vs retrieval; semantic vs keyword/hybrid search; synchronous vs queued workflow; model-led reasoning vs deterministic service logic.

**Safety and reliability:** constrain the task, minimize retrieved data, validate output against a schema, re-check authorization in the tool/API, set timeouts and token limits, handle provider throttling, make mutating actions idempotent, and retain a safe fallback.

**Likely follow-ups:** What exactly did you implement? Why Claude? How did you prevent hallucinated answers? How did you evaluate retrieval? What happens when the model is unavailable? How was user/tenant authorization enforced? What were the measured p95 latency and cost per request?

### B. Task plugins / tools

“I built or contributed to task-oriented plugins that expose a small set of business capabilities to the assistant. Each plugin has a clear input/output contract. The model can propose a tool call, but the Java service authenticates the caller, validates arguments, checks authorization and business invariants, applies idempotency for writes, and returns only the minimum result needed for the next reasoning step.”

Be ready to name one real plugin, its allowed operation, read/write classification, request schema, authorization rule, failure path, and a case requiring user confirmation. Distinguish an Anthropic tool-use integration, a product plugin, and an MCP server; they are related patterns but are not interchangeable names.

### C. Caching AI telemetry / AI observability

Clarify what was cached: **telemetry events**, **aggregated metrics**, **prompt/response data**, or **model results**. These have different privacy and correctness implications.

Possible truthful framing: “For the AI feature, we needed operational visibility without adding excessive latency or storing unnecessary sensitive content. I worked on [specific component] to buffer/cache [exact data], then [flush/aggregate/expire] it. We tracked request IDs, model and prompt version, latency, token usage, status, retries, tool calls, and retrieval identifiers. We redacted or excluded [sensitive fields] and set TTL/access controls. We treated user-facing answer caching separately, with keys that account for tenant, permissions, model/prompt version, and retrieved-data freshness.”

Discuss bounded buffers, backpressure, sampling, TTL, cache invalidation, cardinality, dropped-event metrics, PII redaction, access control, and whether cache loss is acceptable. Never say raw prompts/responses were cached unless that is accurate and you can explain consent, retention, encryption, and access control.

## 3. Highest-priority AI / LLM questions

### Fundamentals and system design

1. **What is an LLM?** A neural language model that predicts a distribution over the next token from context. It is useful for language and reasoning-like tasks but can produce plausible unsupported content; it is not a source of truth or an authorization system.
2. **What is a token, context window, temperature?** A token is a model-specific text unit; context is the bounded input/output window; temperature changes sampling randomness. Lower temperature can improve consistency but does not guarantee factuality.
3. **How do you choose between prompting, RAG, fine-tuning, and traditional code?** Use deterministic code for stable rules; prompting for instruction and format; RAG for changing/private knowledge with provenance; fine-tuning for repeatable behavior or style when quality and data justify the cost. They can be combined.
4. **When should you not use an LLM?** When deterministic correctness, hard real-time response, strict explainability, or a simple rule/query solves the problem more safely and cheaply.
5. **Design an enterprise AI assistant.** Clarify users, tasks, data classes, latency, availability, and write actions; authenticate; authorize data before retrieval; retrieve and cite; constrain the model; validate output; require approval for consequential writes; log redacted traces; evaluate and monitor.
6. **How do you control latency and cost?** Bound context and output, use retrieval and smaller models for simpler steps, stream when useful, cache only when safe, parallelize independent calls, set deadlines, cap tool loops, and measure cost/quality by task.
7. **How do you handle provider outage or throttling?** Timeouts, bounded exponential backoff with jitter for retryable/idempotent calls, concurrency limits, circuit breaking, fallback or graceful degradation, queueing if asynchronous, and clear user-visible status. Avoid retry storms.

### RAG and vector databases

8. **Explain RAG end to end.** Ingest and normalize sources; split into chunks; attach ACL/tenant/version metadata; embed and index; at query time authenticate and apply access filters; retrieve candidates; optionally rerank; assemble bounded context with source IDs; generate; return citations; measure retrieval and answer quality.
9. **What is an embedding?** A vector representation intended to put semantically related content near each other under a distance/similarity function. Similarity is not truth, authorization, or a guarantee of relevance.
10. **What are chunking trade-offs?** Small chunks improve precision but lose context and increase index size; large chunks preserve context but may dilute similarity and consume prompt tokens. Use document structure, overlap only when helpful, and evaluate with representative queries.
11. **How choose a vector store?** Compare scale, latency, filtered ANN support, hybrid search, metadata/ACL filtering, durability, update/delete behavior, tenancy, backups, operational burden, cost, and integration constraints. Do not choose only on a benchmark score.
12. **What is ANN?** Approximate nearest-neighbor search trades exactness for speed and scale. Index choices and tuning affect recall, memory, and latency; measure recall against exact or labeled results.
13. **Cosine vs dot product vs Euclidean distance?** They are similarity/distance functions. Their behavior depends on vector normalization and embedding model assumptions. Use the embedding provider’s guidance and validate empirically.
14. **How do you handle hybrid retrieval?** Combine lexical search (good for exact names, IDs, and rare terms) with semantic search, then normalize/fuse scores or rerank. Evaluate against a labeled query set.
15. **What is reranking?** A more expensive model scores the relevance of query–candidate pairs, usually over a smaller retrieved set; it can improve ordering but adds latency/cost and cannot recover a document never retrieved.
16. **How do you enforce document-level permissions in RAG?** Apply trusted server-side ACL/tenant filters before or during retrieval, propagate source permissions, re-check before returning sources, and test cross-tenant leakage. A prompt instruction to “ignore unauthorized documents” is not access control.
17. **How do you handle document updates/deletes?** Version documents and chunks, re-embed changed content, remove stale vectors, preserve source identity and ACL metadata, and make ingestion idempotent. Define how deletion propagates to caches and derived indexes.
18. **How do you reduce hallucinations?** Improve retrieval, ask for evidence-grounded answers, include citations, validate structured output, allow abstention, compare claims with sources, and monitor unsupported-answer rates. No prompt alone eliminates hallucinations.
19. **How do you evaluate RAG?** Retrieval recall@k/precision and relevance; groundedness/citation correctness and answer quality; latency, cost, abstention behavior, and security leakage. Maintain gold queries and regression tests; inspect failures by stage.
20. **How do you prevent stale or poisoned knowledge?** Source allowlists, provenance, ingestion validation, signed or controlled updates, versioning, quarantine, freshness metadata, deletion flows, and adversarial tests for malicious instructions embedded in documents.

### Agents and tool use

21. **What is an agent?** An LLM-driven control loop that can select actions/tools, observe results, and continue toward a goal. The loop, tools, permissions, state, and stopping policy form the system; the model alone is not the agent.
22. **When is an agent better than a workflow?** Use a fixed workflow when steps are known and repeatable; use an agent when the next step depends on ambiguous context or tool results. Constrain agent autonomy and keep deterministic business processes in code.
23. **What is tool/function calling?** The model emits a structured request matching a tool contract. The application validates and executes it, then returns a result. A tool call is an untrusted proposal, not a command to run blindly.
24. **How do you design safe tools?** Narrow purpose, typed schema, allowlisted operations, server-side authorization, least privilege, validated arguments, bounded result size, rate limits, audit IDs, and explicit approval for high-impact writes.
25. **How do you prevent infinite loops or runaway spend?** Set max turns, time and token budgets, per-tool timeouts, call limits, deadlines, cancellation, and a clear stop condition. Track budget exhaustion as a metric.
26. **How should an agent handle retries?** Retry transient failures with bounds and jitter; use idempotency keys for writes; classify permanent errors; avoid repeating an action when the first result is ambiguous. Verify state before retrying a non-idempotent operation.
27. **How do you persist agent state?** Store explicit versioned state and tool outcomes, not hidden model reasoning. Use durable workflow/orchestration for long tasks, correlation IDs, expiry, and resumable checkpoints; minimize retained sensitive data.
28. **How do you evaluate an agent?** Task completion and correctness, tool selection/argument correctness, safety violations, number of steps, latency/cost, recovery from failures, and human escalation. Test multi-step scenarios, adversarial inputs, and regressions.
29. **How do you use human approval?** Pause before irreversible, externally visible, financial, or privileged actions. Show the exact action and affected resource to the reviewer; after approval, revalidate authorization and execute once with idempotency.
30. **How would you compare single-agent and multi-agent designs?** Multi-agent may separate tasks or expertise but adds coordination, latency, token cost, state complexity, and more trust boundaries. Start with one agent/workflow and split only when measured needs justify it.

### Prompting and model quality

31. **What belongs in a good prompt?** Clear task, trusted policy/instructions, delimited untrusted content, relevant context, output schema, examples only when useful, and explicit rules to abstain or request clarification.
32. **What is prompt injection?** Malicious or accidental text in user input or retrieved content that attempts to override intended behavior. Treat all user and retrieved text as untrusted; separate instructions from data and enforce security outside the model.
33. **How do you manage prompt changes?** Version prompts, review diffs, run an evaluation suite, canary where possible, monitor quality and safety, and have rollback. Record model and prompt version in traces.
34. **How do you handle structured output?** Request a schema, parse/validate server-side, reject or repair boundedly, apply domain validation, and never execute based only on syntactic validity.
35. **How do you select a model?** Benchmark representative tasks for quality, latency, context, tool behavior, privacy/compliance, region, reliability, and cost; validate model-specific behavior and pin versions when possible.

## 4. Security questions senior candidates should answer clearly

36. **Why is prompt injection difficult to “solve” with a system prompt?** Instructions and data are both natural language processed together; model behavior is not a hard security boundary. Reduce impact with least privilege, isolation, data minimization, tool policy, output validation, and human approval.
37. **How do you protect against indirect injection in RAG?** Treat retrieved text as untrusted; do not let it change system policy; restrict tool access independent of retrieved content; filter/label sources; require confirmation for sensitive actions; test malicious documents.
38. **How do you prevent sensitive data leakage?** Data classification, tenant isolation, ACL-aware retrieval, redaction, secret exclusion, scoped service identities, minimum retention, encryption, egress controls, and tests for prompt/log/cache leaks.
39. **What is excessive agency?** Giving an agent broader tools, permissions, or autonomy than necessary. Reduce it by limiting tool surface and scope, separating read/write roles, bounding steps, requiring approval, and monitoring actions.
40. **How do you secure plugin/tool APIs?** Authenticate caller, authorize each operation and object, validate schema and business rules, prevent SSRF/path injection, rate-limit, audit, use short-lived credentials, and return minimal safe data.
41. **How can model output create web vulnerabilities?** Untrusted generated text can contain XSS/HTML, SQL, shell, or unsafe URLs. Encode output for its context; use parameterized queries; never execute generated code or commands without isolated controls.
42. **What goes into AI telemetry safely?** Correlation IDs, timestamps, model/prompt version, token counts, duration, outcome, tool names, retrieval IDs, and policy decisions. Avoid secrets and raw user data by default; redact, restrict, encrypt, and set retention. Separate operational logs from content access.
43. **What security tests would you add?** Direct and indirect prompt injection, cross-tenant retrieval, unauthorized tool calls, schema/argument abuse, output injection, data exfiltration, secret leakage, denial of service/cost exhaustion, and dependency/model supply-chain checks.

These themes align with OWASP’s LLM application risks, especially prompt injection and excessive agency. For an interview, stress that layered application controls limit impact even when model behavior is imperfect. [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/?lang=us)

## 5. Java, AWS, architecture and design questions

44. **How would you structure an AI integration in a Java service?** Keep provider SDK behind an interface; separate orchestration, retrieval, policy, and domain services; use typed request/response objects; centralize timeouts, retries, metrics, and tracing; isolate provider-specific types at the adapter boundary.
45. **How do you keep a blocking model call from exhausting Java request threads?** Set connection/read deadlines and concurrency limits; use an async client/reactive path or queue for long jobs where appropriate; bound queues and propagate cancellation; monitor thread pools and in-flight calls. Avoid making everything reactive without a need.
46. **What Java concurrency issues arise in a cache/telemetry buffer?** Contention, unbounded growth, unsafe shared mutation, duplicate flushes, ordering, and shutdown loss. Use bounded structures, clear ownership, atomic/transactional flush semantics, backpressure, and concurrency tests.
47. **How would you make an LLM workflow resilient?** Deadline across all steps, bounded retries only on transient/idempotent calls, circuit breaker, bulkhead/concurrency cap, fallback path, and observable failure reasons. Do not multiply nested retries across client and SDK.
48. **How do you design idempotent APIs?** Accept a stable idempotency key, scope it to the caller/operation, store request/result state durably, reject key reuse with different payloads, and atomically coordinate the business write and record. Define retention and replay behavior.
49. **How would you design asynchronous AI jobs?** API accepts a request and returns job ID; queue/workflow handles inference and tools; persist state and progress; use DLQ and idempotent handlers; expose polling/events; enforce per-tenant quotas and cancellation; expire sensitive job data.
50. **How do you secure AWS credentials and service access?** IAM roles and short-lived credentials, least privilege, resource policies, secrets manager for actual secrets, encryption, private networking where justified, and audit via CloudTrail. Do not embed keys in code/config images.
51. **How do you approach AWS Lambda reliability?** Assume duplicate delivery, make handlers idempotent, reuse safe clients outside the handler, set timeouts based on downstream budgets, control concurrency, handle partial batch failures, and monitor throttles/errors/duration. [AWS Lambda best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
52. **How do you think about retries and backoff in AWS?** Classify retryable errors, use bounded exponential backoff with jitter, avoid retries for validation/auth failures, and ensure idempotency. Bound total time and account for upstream/downstream retry layers. [AWS Lambda web function best practices](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-best-practices.html)
53. **How do you design multi-tenant AI data?** Tenant-aware identities and keys, tenant filters at the database/retrieval boundary, separate encryption/retention where required, resource quotas, and automated cross-tenant isolation tests. Never depend only on a tenant ID the model supplied.
54. **How do you decide cache key and TTL for AI output?** Key on normalized input plus relevant tenant/ACL, model, prompt, retrieval/data version, and parameters; set TTL from freshness and risk; invalidate on permission/data changes. Do not share answers across users without proving equivalent authorization and context.
55. **What is your system design method?** Clarify requirements and scale; define APIs and data ownership; draw request and async flows; identify failure/security boundaries; estimate throughput and storage; choose consistency/caching; then discuss observability, deployment, and trade-offs.
56. **How do you handle evolving schemas and prompts?** Version APIs/events and prompt contracts; support compatible readers; migrate gradually; retain provenance; and measure old/new behavior before deprecating.
57. **How do you lead architecture decisions?** State constraints, present options and trade-offs, record decision/assumptions, identify owners and risks, validate with a small experiment, and revisit using production evidence.

AWS recommends idempotent Lambda processing because events can be delivered more than once; that lesson is especially relevant when an agent can trigger writes. [AWS Lambda idempotency guidance](https://docs.aws.amazon.com/lambda/latest/dg/durable-execution-idempotency.html)

## 6. System design exercise: task assistant with RAG and safe actions

**Prompt:** Design an internal assistant that answers questions from company documents and can create a task in a project system.

**Discuss in this order:**

1. Clarify users, data sensitivity, tenants, document freshness, task write permissions, latency/availability targets, and what requires approval.
2. Flow: authenticated Java API → policy and intent boundary → ACL-filtered retrieval → reranking (if quality warrants) → model with bounded context → cited response or validated tool proposal → authorization check → approval if needed → idempotent task API call.
3. Ingestion: allowlisted sources → parse/normalize → chunk with source and ACL metadata → embed/index → track version, freshness, failures, and deletions.
4. Failure paths: retrieval empty/stale, provider timeout/throttle, invalid tool arguments, duplicate task, downstream outage, cancellation, and exceeded token/time budget.
5. Security: tenant filters server side, least-privilege tool credentials, no secrets in prompts, indirect injection tests, output encoding, audit trail, PII-safe telemetry.
6. Metrics: task success, answer groundedness/citation validity, retrieval recall, abstention rate, p50/p95 latency by stage, token/cost, tool errors, injection/test outcomes, and cache hit rate.

## 7. Rapid-fire questions to rehearse aloud

- What problem did your AI feature solve that a normal search screen did not?
- Which parts were deterministic code and which parts did the LLM decide?
- How did you measure whether Atlas was useful?
- What does “plugin” mean in your specific implementation?
- What exactly was cached in AI telemetry, and what was deliberately excluded?
- How did you enforce tenant and document permissions in retrieval?
- What happens if Claude returns malformed JSON or calls a tool with invalid arguments?
- How do you avoid duplicate task creation after a timeout?
- What is the hardest production failure you handled, and what changed afterward?
- What would you change if you rebuilt the system today?
- How do you prove an answer is grounded in retrieved sources?
- What is one task where you would choose a normal Java workflow over an agent?

## 8. Study order for the next two weeks

1. **Days 1–3:** practice the introduction and the Atlas, plugin, and telemetry stories; write down exact ownership, technologies, and metrics you can defend.
2. **Days 4–6:** RAG, embeddings, chunking, hybrid retrieval, reranking, ACL filtering, evaluation, freshness, and vector-store trade-offs.
3. **Days 7–9:** tool use, agent loops, state, budgets, idempotency, human approval, and failure handling.
4. **Days 10–11:** prompt injection, excessive agency, data leakage, output validation, API/IAM security, and threat modeling.
5. **Days 12–14:** Java/AWS system design and mock interviews. Answer each question in 1–2 minutes, then go deeper only when asked.

### Interview answer pattern

Use **Context → Decision → Implementation → Trade-off → Result/Learning**. For architecture questions, add **failure modes and security**. If you do not know a vendor feature, say what you would verify and explain the general design rather than guessing.

## Primary references

- [Anthropic tool use documentation](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) — confirm current request/response behavior and tool implementation details for the model/API you used.
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) — retrieval, vector store, and reranking concepts in AWS.
- [Amazon Bedrock reranking](https://docs.aws.amazon.com/bedrock/latest/userguide/rerank.html) — retrieval reranking concepts.
- [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/?lang=us) — least privilege and limiting agent/tool authority.
- [AWS Lambda best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) — idempotency, resource reuse, and observability.
