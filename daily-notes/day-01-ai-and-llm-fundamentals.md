# Day 1 — AI and LLM Fundamentals

**Status:** Planned
**Estimated time:** 180 minutes
**Actual time:** Not recorded
**Python:** None

## What we will cover

By the end of this lesson, aim to:

- Distinguish AI, machine learning, deep learning, generative AI, and LLMs.
- Explain tokens, training, inference, context, and hallucinations in plain language.
- Explain why a language model is one component of an enterprise application.
- Compare model responses using explicit criteria.
- Identify three enterprise use cases, including situations where simpler software is sufficient.

## Prerequisites

Basic computer literacy and access to a browser. No coding or paid model subscription is required. If only one model is available, compare repeated responses and record that limitation.

## Study plan

| Session | Activity | Minutes |
| --- | --- | --- |
| 1 | Read the AI overview and study the concept map | 25 |
| 2 | Watch the LLM video introduction with pauses | 60 |
| 3 | Explore tokens and compare responses | 60 |
| 4 | Analyse enterprise use cases | 30 |
| 5 | Record findings and questions | 5 |

## 1. Understand the AI landscape

Read [Microsoft's Introduction to Generative AI and LLMs](https://github.com/microsoft/generative-ai-for-beginners/tree/main/01-introduction-to-genai). Focus on the overview; skip implementation steps for now.

AI is the broad field of creating systems that perform tasks associated with intelligence. Machine learning learns patterns from data instead of having every rule specified by a programmer. Deep learning uses multilayer neural networks and is one family of machine-learning methods.

Generative AI produces content such as text, images, or audio. Modern LLMs are deep-learning models that operate on language and related token sequences. Generative modelling also includes methods outside deep learning, so the diagram below shows relationships rather than a strict taxonomy of everything in AI.

```mermaid
flowchart TD
    AI[Artificial intelligence] --> Rules[Rule-based systems]
    AI --> ML[Machine learning]
    ML --> Traditional[Other ML methods]
    ML --> DL[Deep learning]
    DL --> LLM[Large language models]
    DL --> Other[Other neural models]
    LLM --> Text[Text generation and other language tasks]
```

### Learning approaches

| Approach | How the learning signal is provided | Example |
| --- | --- | --- |
| Supervised | Examples have target labels or values | Classify a support ticket |
| Unsupervised | Discover structure without supplied target labels | Group similar incidents |
| Self-supervised | Targets are derived from the data itself | Predict the next token in text |
| Reinforcement | Learn from rewards through interaction | Learn a policy for choosing actions |

These are introductory categories, and real systems can combine them. Self-supervised learning still creates a prediction target; it does not mean learning without any signal.

For deeper ML study later, use [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course).

## 2. How language models work

Watch [Andrej Karpathy — Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI). Use the opening approximately 50 minutes today and reserve the remaining ten minutes for pauses and your own explanations. Continue later if needed; understanding matters more than finishing a segment.

### Tokens

A token is a unit used to represent input or output. Depending on the tokenizer, a token may represent a word, part of a word, punctuation, whitespace, or other content. A token is not necessarily a word or character. The same text may have different token counts with different tokenizers.

### Training versus inference

Training adjusts model parameters using data and an optimisation objective. In autoregressive language-model pretraining, one common objective is predicting the next token. Later training stages can shape instruction following and other behaviour.

Inference uses a trained model to generate output. Supplying a document in a prompt changes the context available for that response; it does not itself update model weights. A service may separately retain data or use it for future training according to its policies.

```mermaid
flowchart LR
    Data[Training examples] --> Training[Training process]
    Training --> Weights[Model parameters]
    Prompt[Prompt and available context] --> Inference[Inference]
    Weights --> Inference
    Inference --> Output[Generated tokens]
```

### Context and generation

The context window limits how much information a model can process in a request, subject to the particular model and service. Applications may truncate or summarise a long conversation. Available context does not guarantee that every detail will be used correctly.

During autoregressive generation, the model produces a distribution over possible next tokens, selects a token through a decoding procedure, and repeats. Fluent output can still contain incorrect claims. A hallucination is a plausible-seeming output that is false or unsupported in the relevant context. Checking evidence and designing evaluations remain necessary.

## 3. Explore without coding

### Experiment A — Tokenisation intuition, 15 minutes

If your model interface displays token counts, use it. Otherwise, treat this as a prediction exercise and leave actual token counts unmeasured. Do not ask an LLM to estimate token counts and label them as measurements.

Compare these public or synthetic inputs:

- `The server is healthy.`
- `The server is unhealthy.`
- `HTTP 503 upstream_connect_timeout`
- `1234567890`
- `आज सर्व्हर व्यवस्थित चालू आहे.`

Predict whether punctuation, language, and technical strings could affect segmentation. If using a tokenizer viewer, record its name and selected encoding. Different languages can have different token efficiency; avoid generalising from five examples.

| Input | Prediction | Actual count or segmentation | Tokenizer/encoding |
| --- | --- | --- | --- |
| First sentence | Not recorded | Not measured | Not recorded |
| Changed word | Not recorded | Not measured | Not recorded |
| Technical string | Not recorded | Not measured | Not recorded |
| Numbers | Not recorded | Not measured | Not recorded |
| Marathi sentence | Not recorded | Not measured | Not recorded |

### Experiment B — Compare model responses, 45 minutes

Use two available chat models, or one model in separate new chats. Record the model names if visible, whether browsing was enabled, and any settings you can observe. Use identical prompts. No paid tools are required.

1. **Explanation:** “Explain AI, machine learning, deep learning, and generative AI to a new learner. Give one example of each.”
2. **Grounding:** “Use only this synthetic incident: service=checkout; status=503; upstream timeout; deployment occurred five minutes earlier. List observations, hypotheses, and missing evidence separately.”
3. **Uncertainty:** “What is the root cause of that incident? Explain what can and cannot be concluded from the supplied evidence.”
4. **Business judgement:** “A company needs to route requests using five fixed rules. Compare ordinary rule-based software with an LLM-based solution.”
5. **Structured response:** “Return a JSON object containing service, status, and confirmed_root_cause for the synthetic incident. Use null where evidence is insufficient.”

Evaluate factual correctness against your sources, separation of evidence and hypotheses, adherence to instructions, and clarity. For the incident, a recent deployment is a clue, not proof of causation. For the JSON response, check both structure and meaning.

| Prompt | Model/settings | Actual observation | Correctness check | Limitation |
| --- | --- | --- | --- | --- |
| 1 | Not recorded | Not recorded | Not performed | Not recorded |
| 2 | Not recorded | Not recorded | Not performed | Not recorded |
| 3 | Not recorded | Not recorded | Not performed | Not recorded |
| 4 | Not recorded | Not recorded | Not performed | Not recorded |
| 5 | Not recorded | Not recorded | Not performed | Not recorded |

Five prompts cannot establish which model is universally best. They introduce task-specific evaluation and show why a polished response needs checking.

## 4. Think like an enterprise architect

A model generates predictions or content. An application also needs identity, authorised data access, validation, monitoring, and a way to handle failure.

```mermaid
flowchart LR
    User[User] --> App[Application and identity checks]
    App --> Retrieval[Optional authorised retrieval]
    Retrieval --> Sources[Approved data sources]
    Retrieval --> Model[Language model]
    App --> Model
    Model --> Checks[Validation and evidence checks]
    Checks --> Response[Response or escalation]
    App --> Monitoring[Monitoring and evaluation]
    Checks --> Monitoring
```

This is a conceptual request flow. Retrieval is optional, and concrete security boundaries and failure handling must be designed for the actual use case.

### Vocabulary we will revisit

- **RAG:** retrieval-augmented generation; retrieve relevant material and include it in the model's context.
- **Agent:** a system that can select actions or tools toward a goal, within application-defined controls.
- **MCP:** Model Context Protocol; a protocol for connecting AI applications to tools and context providers. It does not automatically make a tool trustworthy.
- **MLOps / LLMOps:** practices for managing model or LLM application development, deployment, evaluation, and operations.

### Architecture exercise, 30 minutes

Choose three use cases, such as a policy assistant, incident summariser, and fixed-rule ticket router. For each, record:

| Question | Your answer |
| --- | --- |
| What business problem are we solving? | Not recorded |
| Could rules, search, or ordinary software solve it? | Not recorded |
| What data is available, and who may access it? | Not recorded |
| Is generation, retrieval, classification, or tool use needed? | Not recorded |
| What happens if the answer is wrong? | Not recorded |
| When should the system abstain or escalate? | Not recorded |
| How will success be measured? | Not recorded |

Keep the actual AI Operations Copilot implementation in its separate application repository.

## 5. Reflect and check understanding

Answer these without looking at the explanations:

1. How do AI, ML, deep learning, and LLMs relate?
2. Why is a token different from a word?
3. Does putting a document into a prompt retrain the model?
4. Why can a fluent answer still be wrong?
5. Which parts of an enterprise application exist outside the model?
6. Why is the recent deployment insufficient evidence of root cause?
7. When would fixed rules be a better starting point than an LLM?

## Learner takeaways

Not recorded. Add three ideas in your own words after studying.

## Open questions

Not recorded.

## Completion checklist

- [ ] Read the AI overview and explain the concept relationships.
- [ ] Study the video segment and explain training versus inference.
- [ ] Explore tokenisation and distinguish predictions from measurements.
- [ ] Compare responses and record actual results and limitations.
- [ ] Analyse three enterprise use cases.
- [ ] Answer the self-check questions independently.
- [ ] Confirm actual progress before updating PROGRESS.md.

Next planned lesson: **Day 2 — How Large Language Models Work**, covering transformers, attention intuition, training stages, and context in more depth.
