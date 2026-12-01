# Day 2 — LLM APIs, Model Behavior and Application Architecture

**Curriculum date:** 29 November 2026 · **Published:** 1 December 2026
**Lesson availability:** Published · **Suggested study budget:** 180 minutes (not measured study time)

Prerequisite: [Day 1](../day-01-ai-and-llm-fundamentals.md). Start with the videos, then explanations, then activities. No transformer mathematics or separate Python course is required.

## Learning objectives

Explain assistant post-training, API requests, context and state, sampling and hallucinations; trace prefill, decode and streaming; estimate token costs; design a governed enterprise application and choose models against task evidence.

## Video-first plan

| Order | Video and direct start link | Watch from–to | Duration | Focus |
| --- | --- | --- | --- | --- |
| 1 | [Karpathy — Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=3563s) | 59:23–1:41:46 | 42:23 | Post-training, conversations, hallucinations, knowledge and working memory |
| 2 | [3Blue1Brown — Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M&t=1342s) | 22:22–26:03 | 03:41 | Softmax and temperature |
| 3 | [Leon van Zyl — OpenAI Responses API Tutorial](https://www.youtube.com/watch?v=wBuULAoJxok&t=0s) | 00:00–14:13 | 14:13 | Requests, instructions, input and streaming |
| 4 | [IBM Technology — LLM inference](https://www.youtube.com/watch?v=615-yWyS1n0&t=0s) | 00:00–07:46 | 07:46 | Inference lifecycle, prefill, KV cache and decode |
| | **Total selected viewing** | | **68:03** | Excludes pauses |

The requested watch ranges are retained from the revised lesson. See [verification notes and official references](resources.md); not every timestamp could be independently verified. Tutorial model names and setup commands are historical examples, not current installation instructions.

| Activity | Budget |
| --- | --- |
| Four videos | 68:03 |
| Pauses and concept reinforcement | 31:57 |
| Guided activities, including optional code exploration | 45 minutes |
| Enterprise design | 30 minutes |
| Reflection | 5 minutes |

Continue with [notes](notes.md), [exercises and assessment](exercises.md), and the [synthetic example](example.py). The existing [transformer-focused Day 2 lesson](../day-02-how-large-language-models-work.md) remains available as supplemental background. This revised plan expands Day 2 while later roadmap lessons deepen these topics.

Actual completion belongs in [Progress](../../PROGRESS.md), separate from reusable lesson checklists.

## Run the optional teaching example

From this folder, run `python3 example.py` for an offline payload and hypothetical cost calculation. No packages are needed. For a live request, set `OPENAI_API_KEY` through your shell or secret manager and `OPENAI_MODEL` to an explicitly verified, account-available GA model, then run `python3 example.py --live`. Never paste credentials into a tracked file. Live mode has a 60-second deadline and no automatic retries. Review the returned draft against the evidence; this example is not a production gateway or a complete copilot application.
