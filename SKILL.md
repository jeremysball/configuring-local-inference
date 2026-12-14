---
name: configuring-local-inference
description: Use before selecting, downloading, hosting, benchmarking or judging any local model. Covers generative and decision models, classification, embeddings, diffusion, reasoning, self-play, GGUF, llama.cpp, CUDA, OMP, client settings, repetition, cutoffs and speed.
---

# Configuring local inference

Establish one reproducible direct-server baseline. Then send the same history through the intended client. Change one thing per comparison. Keep experiments isolated until the user approves any persistent default change.

## Before spending compute

- Apply this workflow before choosing a checkpoint and again after changing model, precision, runtime, template, client, mode or harness. Include it in delegated plans and scheduled restarts. Check prior runs by exact model ID, task, split and interface. Resolve aliases to recorded versions. Retrieve original evaluation rows before citing a winner.
- Write a run manifest with intended behavior, measured evidence, acceptance criteria, unresolved checks and resume location. Mark each gate passed, failed, unverified or inapplicable. Hold scale-up and recommendations until the relevant checks pass. A smoke test can establish plumbing while leaving quality untested.
- For local decision models also read calling-decision-models when available. Apply the typed decision checks below even when a general text generator supplies the backbone.

## Decision models and classifiers

- Verify the exact decision head, publisher SDK, preprocessing, input order, label mapping, calibration, decision threshold and output contract. Check for omitted heads in conversions. For answer-slot scoring confirm the positions, option tokens, masking and temperature against the publisher implementation. Never impose generation presets on a classifier.
- Check the effective token limit of the compiled artifact, including instructions, options, state and reserved positions. Measure what the runtime actually retained. Run short and boundary probes with decisive evidence at both ends. Fail or route long inputs explicitly. Count missing answers and truncation.
- Give each runtime its native recommended setup and equal tuning opportunity on a disjoint development set. Also run a matched-input comparison. Use concise mutually exclusive options, include unknown or mixed when appropriate, separate questions that interfere, and condition downstream questions on their prerequisites. Check key and description handling, permutations, repeated runs, prewarming and probability normalization.
- Freeze reference labels, denominators, splits and scoring before evaluation. Use per-class results, coverage, order stability and appropriate calibration metrics. Keep prompt development separate from held-out tests. Preserve abstentions, errors and paired disagreements. Distinguish consistency from correctness. Independently check outcomes using original artifacts, tests and observed state changes. For repeated actions check the content actually visible after filters, truncation and compaction.
- Verify local hosting on loopback with bounded requests, concurrency and idle memory. Record actual offload, thermal and contention conditions, swap, cold load, warm latency and sustained pressure. Prove reload and fail-closed behavior before unattended use. Check the largest viable checkpoint against a smaller baseline. Parameter count alone cannot establish utility.

## 1. Identify the model and its contract

- Record the exact publisher, checkpoint revision, base versus instruct, tokenizer, conversion tool and version, quantization, adapter base and scale, backend build and hardware. Check hashes and loaded tensor warnings. A similar family name is insufficient.
- Start at the publisher’s model card for the task and thinking mode. Inspect generation_config.json, tokenizer_config.json, chat_template.jinja and special token IDs at the same revision. Compare the conversion’s embedded template and metadata. Follow the quantizer’s notes and the installed server’s help. Record conflicts and test both choices explicitly.
- Use community presets as leads. Trace the actual order of model defaults, server flags, per-request fields, client presets and proxies. A GUI slider can be omitted, renamed, clamped or ignored. Save a redacted request and the resolved sampler settings. Never log credentials.

### Verify execution mode separately from model loading

- Check the task-specific publisher evaluation recipe before choosing a default. Record reasoning disabled, automatic or forced, its budget and final answer allowance. Compare the rendered assistant prefix, actual token stream, parser and stop reason. Account separately for reasoning and visible tokens without exposing private reasoning. Preserve prior reasoning only where required by the native template. Keep it out of the partner's user messages.
- Confirm specialized execution from runtime counters and controlled replay. For speculative or diffusion decoding verify draft tensors, accepted and rejected positions, target corrections, stop handling and parity with the appropriate reference. Distinguish accepted-output share from draft acceptance rate. Report baseline and accelerated throughput separately, excluding audit replay. File compatibility, GPU detection and a matching architecture name do not prove acceleration.
- Compare under the same context, tasks, precision, seeds and budgets. Disclose each intentional change. Treat forced-choice tests, unrestricted generation, implementation checks and graded task success as separate outcomes. Avoid capability claims from tiny probes, disabled reasoning or unsupported modes.

## 2. Inspect the prompt before tuning randomness

- Use a short known answer, a three-turn recall test with distinct names and one saved failing prefix. Render each with the native tokenizer and the server’s template endpoint when available. Diff role order, token IDs, BOS, EOS, end-of-turn markers, whitespace and assistant generation prefix. Check for double wrapping, leaked thought text, empty reasoning wrappers in history, duplicate system text and accidental assistant prefill. Preserve the original evidence.
- In SillyTavern inspect the final prompt, character card, examples, lore, memory, instruct preset, context template and stop strings. In OMP inspect the resolved provider, exact model ID, system prompt, context files, tools, skills, extensions, resumed session and compaction. Check what crossed the wire. Use an isolated config and confirm the server saw it. Fail closed on cloud fallback.
- Disable tools and outside input for self-play. Keep two separate histories. Give each side its own prior replies as assistant and its partner’s as user. Treat output as untrusted text. Never execute it or load resources from it. Render Markdown with raw HTML and remote media disabled.

## 3. Start with the matching published preset

For [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B#best-practices), use these starting values only for the matching checkpoint. All rows use min-p 0 and repetition penalty 1. Set thinking via the actual template and verify the assistant prefix.

| Mode | Temperature | Top-p | Top-k | Presence |
|---|---:|---:|---:|---:|
| General chat, thinking off | 0.7 | 0.8 | 20 | 1.5 |
| Reasoning, thinking off | 1.0 | 1.0 | 40 | 2.0 |
| General, thinking on | 1.0 | 0.95 | 20 | 1.5 |
| Precise coding, thinking on | 0.6 | 0.95 | 20 | 0 |

Temperature changes concentration. Top-k caps candidate count. Top-p keeps cumulative mass. Min-p filters relative to the most likely token. Presence penalizes previously seen tokens, frequency scales with counts and repetition penalty rescales logits. Verify sampler order and history window including whether prompt tokens count. Excess penalties can break code, spelling or language consistency.

## 4. Diagnose the first failure

- Garbage from token one → compare a known-good higher precision checkpoint, adapter off, tokenizer, template and runtime support. Check the raw stream before blaming weights.
- Exact loop → save the prefix immediately before it. Compare fresh and cached runs. Fix serialization separately. Then test the published sampler, then one penalty or DRY at a time. Measure exact duplicates, repeated six-word spans and whether the idea advances. A paraphrased loop still fails.
- Abrupt stop or empty result → inspect finish reason, stop IDs, client timeout, hidden reasoning budget, context shift and stream parser. Distinguish an intentional EOS from a cap. Preserve every failed row. Never silently shorten the requested output allowance.
- Slowdown → separate startup, time to first token, prompt tokens per second, decode tokens per second and cache reuse. Log RAM, VRAM, swap and offloaded layers at short, medium and long history. Repeat warm. Compare fixed output lengths. Record the first reproducible slowdown and competing workloads.
- Context loss → verify actual per-slot capacity in startup logs and /slots. For a self-pair use one loaded model and two slots. Verify routing and isolation with distinct histories. Reserve output plus template and safety margin. At 24,576 per slot and 4,096 output, consider compacting near 18,000 input tokens. Checkpoint the complete history, summarize older turns via an approved local OMP session, retain recent turns verbatim, recount and test recall. Label the intervention.

### Orchestration and recovery

Inspect the final system and user messages for injected workspace details, coding instructions and role reminders. Verify advertised tools against the execution log. Record request identifiers, purpose, role sequence, slot, timings, token use and finish reason for visible replies, background handoffs, cancellations and retries. Match each returned stream to its stored reply.

Check the installed client's compaction configuration and verify trigger, summary and retention against the actual session. Isolate changes. Serialize competing workers on constrained hosts. Use an exclusive lock, atomic checkpoints and input hashes. After an interruption check for running children and already committed turns before resuming. Preserve partial or failed outputs separately.

## 5. Verify independently before recommending

Replay identical prefixes at paired seeds, ideally three or more, including a held-out case. Compare direct and client routes. Record exact text, seed, stop, token counts, latency, slot and settings. A seed cannot guarantee identical floating-point execution. Keep a rollback preset. Separate a one-run observation from a general fix.

Delegate a verification pass to an independent subagent when authorized. Give it the sanitized manifest, reproducer, expected behavior and one held-out prefix. Withhold your preferred setting. Ask it to confirm model identity, compare rendered history, verify the effective sampler and slot logs, replay one case independently, challenge the conclusion and return pass, fail or unverified with evidence. For local-only data keep the verifier local. Never start duplicate servers. Resolve discrepancies before promotion. If delegation is unavailable, mark independent verification pending.

## References

- [Publisher files](https://huggingface.co/Qwen/Qwen3.5-4B/tree/main) and [chat template guide](https://huggingface.co/docs/transformers/chat_templating)
- [llama.cpp server parameters, slots and endpoints](https://github.com/ggml-org/llama.cpp/tree/master/tools/server)
- [OMP model configuration](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md)
- [SillyTavern prompt formatting](https://docs.sillytavern.app/usage/core-concepts/advancedformatting/) and [samplers](https://docs.sillytavern.app/usage/common-settings/)
