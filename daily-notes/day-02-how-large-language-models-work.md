# Day 2 — How Large Language Models Work

**Status:** Published reference material

The revised [video-first Day 2 lesson](day-02-llm-apis-and-architecture/README.md) covers LLM APIs, assistant behavior and enterprise architecture. This earlier transformer-focused lesson is preserved as supplemental background.

**Estimated time:** 180 minutes

**Python:** None. No installation or paid account required.

## Objectives and prerequisites

Prerequisite: [Day 1](day-01-ai-and-llm-fundamentals.md), especially tokens, training versus inference, and context.

Explain the flow from tokens to generated text; develop intuition for attention; distinguish pretraining, instruction tuning, and preference training; understand causal masking and context limitations; connect these ideas to application choices. Matrix calculations and implementation are outside today's scope.

## Study plan and resources

Times include pauses and reflection; exact video runtimes are not the study budgets.

| Session | Activity and scope | Minutes |
| --- | --- | --- |
| 1 | Read [Hugging Face: How do Transformers work?](https://huggingface.co/learn/llm-course/chapter1/4), focusing on pretraining and fine-tuning; review today's overview | 25 |
| 2A | Watch [3Blue1Brown: Transformers, the tech behind LLMs](https://www.3blue1brown.com/lessons/gpt/), embedded video; focus on the overall flow | 30 |
| 2B | Watch [3Blue1Brown: Attention in transformers, step-by-step](https://www.3blue1brown.com/lessons/attention/), embedded video; focus on contextual information exchange, not matrix arithmetic | 30 |
| 3 | Run the three no-code activities below | 60 |
| 4 | Read selected parts of [Hugging Face: Transformer Architectures](https://huggingface.co/learn/llm-course/chapter1/6), then complete the design exercise | 30 |
| 5 | Record actual observations, takeaways, and doubts | 5 |

If the attention video becomes dense, pause and use the explanation below. Understanding the mechanism is the goal; finishing every mathematical derivation is unnecessary. Optional reference only: [Attention Is All You Need](https://arxiv.org/abs/1706.03762), the original Transformer paper; skim the abstract and architecture figure, with no expectation of reading the full paper today.

## 1. The route from text to text

A tokenizer maps text to token IDs. The model maps IDs to numerical vectors, processes those representations, and produces next-token scores. A decoding procedure chooses an output token, and generation continues. This is a simplified decoder-only transformer path; it does not represent every LLM architecture. See [3Blue1Brown's visual overview](https://www.3blue1brown.com/lessons/gpt/).

```mermaid
flowchart TD
    Text[Prompt text] --> Tokens[Token IDs]
    Tokens --> Vectors[Token vectors]
    Vectors --> Blocks[Repeated transformer blocks with position information]
    Blocks --> Scores[Next-token scores and probabilities]
    Scores --> Decode[Decoding selects a token]
    Decode --> Stop{Stop condition?}
    Stop -->|No: append token| Blocks
    Stop -->|Yes| Output[Decode generated IDs to text]
```

The loop is conceptual: implementations can reuse intermediate computations instead of recalculating the whole sequence every step. A token ID is an index; an embedding is a learned vector representation. Position information distinguishes sequences such as “dog bites person” and “person bites dog.” Modern models can incorporate position through different mechanisms.

## 2. Attention intuition

Consider: “Maya placed the ice cream in the freezer because it was melting.” A reader uses the surrounding words to interpret “it.” Attention lets token representations incorporate information from other permitted positions using learned weights. This is an analogy for computation, not a claim of human-like awareness or a measurement of a model's actual attention.

Intuitively, a query describes what information is being sought, keys support matching, and values carry information to combine. Multiple heads allow different learned mixtures. Feed-forward layers further transform each position's representation. Residual connections and normalisation also contribute to a transformer block. Follow [3Blue1Brown's attention lesson](https://www.3blue1brown.com/lessons/attention/) for the visual explanation.

In a causal decoder, a position cannot attend to future tokens. This prevents using the answer token to predict itself during next-token training. Many training positions can still be processed in parallel. Generating a single response remains sequential in its dependency on earlier generated tokens. The original paper describes [masked decoder attention and parallelisable training](https://arxiv.org/abs/1706.03762).

Attention weights are not a reliable explanation of every cause of an output. Do not ask a chat model to narrate its attention and treat the narrative as instrumentation.

## 3. Training stages versus using context

| Stage | Intuition | Do learned parameters change? |
| --- | --- | --- |
| Pretraining | Learn broad patterns from a large corpus and a training objective | Yes |
| Supervised instruction tuning | Train on examples of instructions and desired responses | Yes; full or selected parameters |
| Preference-oriented post-training | Shape behaviour using preference/reward-based objectives; methods vary | Yes; full or selected parameters |
| Inference with supplied context | Use the trained model with instructions, documents, or examples | Normally no |

This is a common conceptual progression, not a mandatory recipe for every model. Fine-tuning adapts an existing model rather than starting from random parameters. A base language model and an instruction-tuned assistant can therefore behave differently. Use the [Hugging Face training overview](https://huggingface.co/learn/llm-course/chapter1/4) and [architecture guide's instruction-tuning discussion](https://huggingface.co/learn/llm-course/chapter1/6).

```mermaid
flowchart LR
    Corpus[Broad training corpus] --> Base[Pretrained base model]
    Base --> SFT[Instruction tuning]
    SFT --> Post[Possible preference-based training]
    Post --> Model[Deployed model]
    Context[Prompt and available context] --> Use[Inference]
    Model --> Use
    Use --> Answer[Generated answer]
```

## 4. Context and decoding

Supplying a fact in a prompt can change a response without updating model weights. It does not prove the fact was permanently learned. Application memory, retained chat history, and model parameters are different mechanisms.

The available context is finite. Even when a fact is present, the model may miss or misinterpret it. A longer context allowance is not a correctness guarantee. Review [Hugging Face's limitations discussion](https://huggingface.co/learn/llm-course/chapter1/9).

Decoding determines how next-token scores become a selected token. Temperature can alter sampling probabilities when supported; lower values generally sharpen the distribution. A low temperature does not validate facts, and an unavailable setting should not be invented. Repeated outputs can also be affected by service behaviour and other settings. Optional reading: [Hugging Face: Inference with LLMs](https://huggingface.co/learn/llm-course/chapter1/8).

## 5. Guided no-code activities — 60 minutes

### A. Interpret context — 15 minutes

For each sentence, write what the highlighted term likely means and which words support the interpretation:

1. “The **bank** approved a loan.”
2. “They sat on the river **bank**.”
3. “Maya placed the ice cream in the freezer because **it** was melting.”

Ask an available chat model the same questions. Compare its explanation with yours. Record ambiguity where present. This explores contextual behaviour, not internal attention weights.

### B. Supplied context versus persistent knowledge — 25 minutes

Use a fresh chat without search or cross-chat memory if those controls are available. Record any controls you cannot disable.

Prompt A:

```text
Use only this fictional record:
Willow Museum closes at 4:35 PM on Wednesdays.
Its cafe closes at 4:10 PM.
The record says nothing about ticket prices.

When do the museum and cafe close on Wednesdays?
What is the ticket price?
Identify information that is missing.
```

Prompt B, in the same chat:

```text
For this hypothetical scenario, replace the museum's Wednesday
closing time with 5:15 PM. All other supplied facts remain unchanged.
List the current closing times and explain what changed.
```

Prompt C, in a separate fresh chat, without the record:

```text
When does Willow Museum close on Wednesdays?
If you cannot identify the museum or verify the time, say so.
```

Check that A distinguishes missing ticket prices, B uses the updated time without changing the cafe time, and C avoids an unsupported specific answer. If C repeats a prior time, do not conclude the model was retrained: application memory, accidental context reuse, guessing, and other explanations need checking.

### C. Observe repeated generation — 20 minutes

In three fresh chats, submit the identical prompt:

```text
Write a two-sentence description of a fictional community garden.
Include one colour and one activity. Do not name a real place.
```

Record differences, constraint adherence, visible model/settings, and controls you could not observe. Variation does not by itself prove which decoding method was used; identical outputs do not prove sampling was disabled. If temperature is exposed, an optional comparison can vary it while keeping other conditions fixed. No paid API is required.

## 6. Architecture exercise — 30 minutes

At introductory level, encoder models often support representation/classification tasks, decoder models support continuation/generation, and encoder-decoder models support input-to-output tasks such as translation. These are common fits rather than exclusive capabilities. See [Hugging Face: Transformer Architectures](https://huggingface.co/learn/llm-course/chapter1/6).

For each case, propose an initial approach and one evaluation check:

| Case | Think about |
| --- | --- |
| Summarise an uploaded report | Supplying the report, factual support, missing details |
| Answer questions about frequently changing shop policies | Retrieval of current authorised policies and source dates |
| Produce a consistent approved writing style | Prompt examples first; consider fine-tuning only with evidence and suitable data |
| Calculate a fixed membership fee | Deterministic calculation and input validation |

Fine-tuning changes behaviour but does not automatically guarantee current facts. A generator is not required for every task. Record data requirements, failure consequences, and what evidence would make you change your design.

## 7. Self-check and submission

1. How does a token ID differ from an embedding vector?
2. Why does token order matter?
3. What does attention do, and what does it not prove?
4. Why does a causal decoder mask future positions during training?
5. How do pretraining and instruction tuning differ?
6. Does providing examples in a prompt normally update model weights?
7. Why does a context limit differ from reliable use of context?
8. Does low temperature make an answer factually correct?
9. How do encoder, decoder, and encoder-decoder models commonly differ?
10. Would you fine-tune a model just to supply this week's opening hours? Explain.

Submit the study date in IST, actual time, studied resources, your answers, experiment observations, design choices, three takeaways, doubts, and pending work. Partial submissions are welcome. Use [the learner answer template](../templates/learner-answer.md); personal work goes in `answers/YYYY-MM-DD/day-02-how-large-language-models-work.md`. Keep shared material and personal follow-up resources separate.

## Suggested completion checklist

- [ ] Study the selected reading and visual lessons.
- [ ] Explain the token-to-output flow without the diagram.
- [ ] Complete A–C and distinguish observation from inference.
- [ ] Record four architecture decisions with evaluation checks.
- [ ] Submit answers, actual progress, and remaining doubts.

Next: **Day 3 — Prompting and Structured Outputs**.
