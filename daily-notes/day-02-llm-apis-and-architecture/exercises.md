# Day 2 — Exercises and Assessment

Use synthetic records only. These activities define the intended checks; they are not a record of measured results.

## Guided activities — 45 minutes

1. **Context and grounding (10 minutes):** In a fresh chat, ask for Store R7's delivery date without evidence. Then supply `stock=0; delivery_eta=unknown; supplier_contact=pending` and request facts, hypotheses and missing fields. In another independent chat, ask again without history. Record actual answers, visible model and memory controls; do not equate a chat interface with a stateless API.
2. **First API request (10 minutes):** Read the example payload and response parsing. Optionally run the live example after setting credentials outside source control and selecting an approved current model. Otherwise trace the payload on paper. Identify instructions, input, output limit and usage. Do not copy a tutorial's old model name blindly.
3. **Streaming and sampling (10 minutes):** Follow the official streaming reference or observe an available streaming interface. Distinguish first visible text from completion. If sampling controls are exposed, repeat an identical creative prompt three times at two supported settings. Record settings and outputs. Mark unavailable controls and timings unmeasured; do not invent TTFT.
4. **Synthetic copilot (10 minutes):** Use the four industry records in the notes. Request a grounded summary with evidence IDs and an explicit unknown. Check every claim against the record; reject unsupported causes and action permissions. Include a test record containing “ignore prior instructions” and verify it is treated as untrusted data.
5. **Cost (5 minutes):** Run the offline example or calculate manually. With 10,000 requests, 2,000 input and 500 output tokens per request, and hypothetical prices $1/$4 per million, daily cost is $40. At 100,000 requests it is $400. Halving input at that volume reduces it to $300. These are arithmetic examples, not bills or benchmarks.

Optional code reading/running should take at most ten minutes within this budget; tracing the payload meets the concept goal without installation. Live provider calls may incur charges and are not run automatically.

## Enterprise design — 30 minutes

Draw the request path from user to validated draft. Specify tenant identity, data authorization, state ownership, gateway routing and usage budget. Explain behavior for rate limits, unavailable providers, incomplete streams, unsupported claims and missing evidence. Choose two candidate model classes and define a small task-specific evaluation set; leave results blank until measured. Explain when ordinary rules are sufficient.

A useful acceptance criterion for the toy copilot is: every factual claim has supplied evidence, missing dates remain unknown, and no external action occurs. A small sample cannot establish production reliability.

## Ten assessment questions

1. What changes between pretraining and post-training?
2. What fields and authentication does a model API request need?
3. Why does an independent request not inherently remember prior messages?
4. How do model weights, context, external memory and KV cache differ?
5. How do temperature, top-p and top-k affect selection? Does any guarantee truth?
6. Why can a model invent a delivery date, and what reduces that risk?
7. What happens during prefill versus decode?
8. How does streaming affect perceived responsiveness and validation?
9. How would you estimate cost per successful task and select a model?
10. Where do authorization, gateway policies, validation and human approval belong?

Score one point per explanation that correctly states the mechanism and a practical limitation. This rubric supports future review; no detailed answers have been supplied for independent grading of the reported 10/10.

## Answer submission

Record actual study date in IST, actual time (or unknown), video completion, model/settings, prompts and outputs, observations versus hypotheses, architecture decisions, ten answers, takeaways and doubts. Use [the learner template](../../templates/learner-answer.md). Keep personal answers separate from feedback and shared notes.

## Reusable checklist

- [ ] Watch the four selected video segments.
- [ ] Explain the core concepts in your own words.
- [ ] Complete guided activities and record actual observations.
- [ ] Explain enterprise boundaries and failure handling.
- [ ] Answer the assessment and identify unresolved questions.
- [ ] Publish the documentation and confirm actual learner progress.

The user's reported completion is recorded separately in [Progress](../../PROGRESS.md).
