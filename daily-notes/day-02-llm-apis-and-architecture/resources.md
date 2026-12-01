# Day 2 — Resources and Verification

Checked for publication on 1 December 2026. Watch links, exact selected ranges and calculated durations are in the [lesson README](README.md).

## Video verification

- [Karpathy original video](https://www.youtube.com/watch?v=7xTGNNLPyMI): URL/title resolved, but the fetched page exposed no chapters or transcript. Preserve 59:23–1:41:46 from the revised lesson; chapter boundaries were not independently reverified here.
- [3Blue1Brown original video](https://www.youtube.com/watch?v=wjZofJX0v4M): indexed creator metadata identifies 22:22 as “Softmax with temperature.” The [creator's written lesson](https://www.3blue1brown.com/lessons/gpt/) corroborates the concept. The requested 26:03 stop is retained; it was not independently frame-checked.
- [Leon van Zyl original tutorial](https://www.youtube.com/watch?v=wBuULAoJxok): direct fetch failed and targeted search did not independently confirm chapters. Retain requested 00:00–14:13 provisionally. Use current official API docs for implementation.
- [IBM original video](https://www.youtube.com/watch?v=615-yWyS1n0): direct fetch failed; precise title/chapter boundaries were not independently verified. Retain requested 00:00–07:46 provisionally; use the official cache reference below for technical reinforcement.

Durations are timestamp arithmetic: 42:23 + 03:41 + 14:13 + 07:46 = **68:03**. This is selected content duration, not measured learner watch time.

## Official technical references

- [OpenAI text generation](https://developers.openai.com/api/docs/guides/text): request structure and text generation.
- [OpenAI conversation state](https://developers.openai.com/api/docs/guides/conversation-state): supplied history and managed state.
- [OpenAI streaming responses](https://developers.openai.com/api/docs/guides/streaming-responses): server-sent events, text deltas and lifecycle handling.
- [OpenAI Responses reference](https://developers.openai.com/api/reference/python/resources/responses): endpoint fields and response lifecycle.
- [Hugging Face cache explanation](https://huggingface.co/docs/transformers/cache_explanation): attention KV reuse and memory implications.
- [3Blue1Brown written visual lesson](https://www.3blue1brown.com/lessons/gpt/): token vectors, scores, softmax and temperature.
- [Python official releases](https://www.python.org/downloads/source/): official listing checked, showing 3.15.2 as latest stable. No runtime upgrade or package installation is required by this lesson; example uses the standard library. Verification on an existing interpreter does not constitute testing on that release.

The expanded preparation guide pins the direct teaching dependencies `openai==3.61.0` and `python-dotenv==1.2.4`, checked against their canonical PyPI JSON metadata on 1 December 2026. These are optional SDK lab instructions; no dependencies were installed during publication. The offline example still requires no packages. No framework, container, or model version is selected here. The live example deliberately requires an explicitly selected account-available model; verify its current capabilities, GA status and pricing in the provider documentation before use. Prices in the offline exercise are hypothetical.
