# Day 2 — Concept Notes

## From predictor to assistant

Pretraining adjusts model weights to learn patterns, commonly through next-token prediction. A base model continues patterns; post-training shapes instruction following and assistant behavior through demonstrations, preferences or reinforcement objectives. Training recipes vary. Normal inference uses those weights without updating them. Giving a document to a model supplies context; it does not retrain the model.

Tokens are model-specific text units. A tokenizer maps text to IDs; embeddings turn IDs into vectors. Transformer attention mixes information from permitted positions, using position information to preserve order. In a causal decoder, future tokens are masked. Next-token scores become a distribution, a decoding procedure selects a token, and the process repeats. Attention is computation, not evidence of human understanding.

## API requests and state

An API is an interface through which software requests a service. A request selects a model and supplies instructions, input and an output limit; authentication stays on the backend. A response may contain text, tool requests, usage and status. Do not assume every output item is text or every request completes successfully.

Independent requests have no inherent conversation memory. The application must send relevant history or use documented provider state mechanisms. Weights are learned knowledge; context is information available for this request; external memory is stored information that must be selected and brought into context. Stored conversation state has retention, access and deletion requirements.

A larger context window increases capacity, not guaranteed comprehension. Reserve room for output and any model-specific reasoning budget. Summarization can discard facts; retrieval must enforce the user's access rights before adding documents. See the [official state and text references](resources.md).

## Sampling and hallucinations

Softmax converts next-token scores into probabilities. Temperature changes how concentrated that distribution is. Top-p retains candidates up to a cumulative probability threshold; top-k retains a fixed number of candidates. Availability and interactions depend on the model. Start with supported defaults and vary one setting at a time. Lower temperature does not guarantee correctness or determinism.

Hallucinations are unsupported or incorrect generated claims. The model can produce plausible language without verifying facts. Reduce risk with trusted evidence, tools for authoritative lookups, validation, explicit missing-information handling and human review. An instruction to avoid guessing helps but is not a factuality guarantee. Retrieved documents may themselves contain misleading instructions; treat them as evidence rather than authority to change application rules.

## Prefill, decode and KV cache

Prefill processes the input context, often parallelizing work across input positions. Decode generates successive tokens with dependencies on prior tokens. A key-value (KV) cache retains attention intermediates for previous positions so decoding can reuse them; it consumes memory that grows with sequence length and workload. It is distinct from a stored conversation and from caching a final answer. Provider prompt caching may reuse eligible prefixes under separate rules.

Time to first token (TTFT) includes network, queue and processing delays. Inter-token latency describes gaps between tokens; total latency ends when the response finishes. Tokens per second is meaningless without saying whether it describes one response or aggregate serving throughput. Requests/minute and tokens/minute are separate capacity limits. Workload and hardware determine bottlenecks; do not infer production capacity from a diagram.

Streaming delivers incremental events, improving perceived responsiveness without guaranteeing faster completion. Partial output can still be incorrect or incomplete. Handle failure/cancellation and final status; validate the full result before a downstream action. The example provides a basic non-streaming HTTP call; streaming is a separate observation exercise using the official guide.

## Cost and model selection

Simplified daily model cost = requests × (input tokens × input price + output tokens × output price) / 1,000,000, when prices are quoted per million tokens. Cached input, reasoning, tools and provider billing rules can alter the bill; infrastructure and taxes are additional. Optimize cost per successful business task, including review and retry costs.

Evaluate candidate models on a representative, synthetic or authorized dataset. Compare correctness, groundedness, latency, format adherence, privacy, deployment constraints, availability and total cost. Efficient classification may use traditional ML; fixed calculations should use deterministic code; complex document analysis may justify an evaluated reasoning model. Leaderboards do not replace task evaluation. Do not route sensitive work to an unapproved fallback.

## Enterprise architecture

```mermaid
flowchart TD
    User[User] --> Edge[API gateway: identity and rate limits]
    Edge --> App[Backend: authorization and context assembly]
    App --> Store[Authorized documents and conversation state]
    Store --> App
    App --> Gateway[AI gateway: approved routing, budgets and provider credentials]
    Gateway --> Model[Approved hosted or self-hosted model]
    Model --> Validate[Evidence and output validation]
    Validate --> Decision{Sufficient support?}
    Decision -->|Yes| Reply[Return grounded draft]
    Decision -->|No| Review[Abstain or request human review]
    App --> Observe[Redacted metrics and audit events]
    Validate --> Observe
```

An API gateway manages application entry. An AI gateway centralizes model access and shared policies; these are logical roles that can share infrastructure. A small prototype may begin with a backend wrapper. A shared gateway helps many applications but adds latency, operational work and a dependency. It never replaces document-level authorization or application validation.

Use managed credentials, per-tenant quotas, output budgets, deadlines, bounded backoff for transient failures, circuit breakers and approved fallback. Do not retry bad credentials indefinitely. Record redacted usage/status metadata rather than full private prompts. A timeout after a side effect requires checking action state before retrying. Human approval belongs before consequential actions, not after execution.

## Synthetic cross-industry operations copilot

The copilot summarizes supplied events, separates facts from hypotheses, identifies missing information and suggests a review step. It does not autonomously change business systems.

| Industry | Synthetic evidence | Missing fact / required boundary |
| --- | --- | --- |
| Retail | Store R7 has zero lamps in stock; delivery ETA unknown | Do not promise a restock date |
| Manufacturing | Machine M4 reports vibration alert; cause unconfirmed | Do not invent repairs or bypass safety procedures |
| Banking operations | Batch B9 settlement delayed; reconciliation pending | Do not infer loss or authorize transfers |
| Healthcare administration | Clinic C3 appointment queue delayed | Do not diagnose or expose patient information |

An LLM drafts a summary; software checks identifiers and evidence references; a human reviews proposed actions. Retrieval and tools can be added later under scoped permissions. These are illustrative scenarios, not operational recommendations. [Exercises](exercises.md) turn this design into observable checks.
