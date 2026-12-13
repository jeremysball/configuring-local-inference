---
name: configuring-local-inference
description: Configure and verify local LLM inference for chat, self-play or coding. Use for new checkpoints, GGUF, llama.cpp, OMP, SillyTavern, repeated replies, nonsense, cutoffs, context loss, slowdowns or unexplained client differences.
---

# Configuring local inference

Establish one reproducible direct-server baseline. Then send the same history through the intended client. Change one thing per comparison. Keep experiments isolated until the user approves any persistent default change.

## 1. Identify the model and its contract

- Record the exact publisher, checkpoint revision, base versus instruct, tokenizer, conversion tool and version, quantization, adapter base and scale, backend build and hardware. Check hashes and loaded tensor warnings. A similar family name is insufficient.
- Start at the publisher’s model card for the task and thinking mode. Inspect generation_config.json, tokenizer_config.json, chat_template.jinja and special token IDs at the same revision. Compare the conversion’s embedded template and metadata. Follow the quantizer’s notes and the installed server’s help. Record conflicts and test both choices explicitly.
- Use community presets as leads. Trace the actual order of model defaults, server flags, per-request fields, client presets and proxies. A GUI slider can be omitted, renamed, clamped or ignored. Save a redacted request and the resolved sampler settings. Never log credentials.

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

### OMP checks from a real Qwen run

In OMP 19.3, a custom system prompt plus disabled tools, skills, extensions and context files still produced a workstation block, coding instructions and a working-directory reminder. In an open conversation the models proposed building an app and claimed shell access. Check the actual tool list and execution logs before believing a claimed action.

A single visible reply can trigger a separate background handoff. Log a unique request ID, role sequence, purpose, slot, timestamp, token usage and finish reason per request. A turn number alone can overwrite the evidence. Match the returned stream to the saved assistant reply. Check for extra handoff calls, cancellations and retries if a slot looks stuck. A healthy HTTP status alone does not show decoding progress.

For an isolated 24,576-token slot on this version, we switched compaction.asyncEnabled off, left compaction.enabled on, set compaction.thresholdTokens to 18,000, compaction.reserveTokens to 5,500 and compaction.keepRecentTokens to 6,000. Verify these names and effective values with the installed OMP config list. Confirm the actual trigger and retention by inspecting the session. Treat this as a diagnostic setting. Do not apply it globally.

Keep CPU weight scans and GPU generation sequential on a memory-constrained WSL host. Record competing jobs and separate cold starts and retries from warm decode measurements. If a restart is necessary, preserve completed rows and both histories. Verify the last user message has not already been appended before replaying it.

## 5. Verify independently before recommending

Replay identical prefixes at paired seeds, ideally three or more, including a held-out case. Compare direct and client routes. Record exact text, seed, stop, token counts, latency, slot and settings. A seed cannot guarantee identical floating-point execution. Keep a rollback preset. Separate a one-run observation from a general fix.

Delegate a verification pass to an independent subagent when authorized. Give it the sanitized manifest, reproducer, expected behavior and one held-out prefix. Withhold your preferred setting. Ask it to confirm model identity, compare rendered history, verify the effective sampler and slot logs, replay one case independently, challenge the conclusion and return pass, fail or unverified with evidence. For local-only data keep the verifier local. Never start duplicate servers. Resolve discrepancies before promotion. If delegation is unavailable, mark independent verification pending.

## References

- [Publisher files](https://huggingface.co/Qwen/Qwen3.5-4B/tree/main) and [chat template guide](https://huggingface.co/docs/transformers/chat_templating)
- [llama.cpp server parameters, slots and endpoints](https://github.com/ggml-org/llama.cpp/tree/master/tools/server)
- [OMP model configuration](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md)
- [SillyTavern prompt formatting](https://docs.sillytavern.app/usage/core-concepts/advancedformatting/) and [samplers](https://docs.sillytavern.app/usage/common-settings/)
