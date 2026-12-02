# Xenithium Qwen3.8-27B — long-generation loop: testing options log
(kept alongside the published row qwen38-27b-w4a16-b70-xenithium; feeding env.json/scores notes)

Problem: harness loop guard (identical 300-char block x3, runner.py) aborts some
long generations. Only `breakout` has failed; delta/fractal complete. Failure is
STOCHASTIC (same config can pass — loop_probe reproduced a clean 45k-char content +
81k-char reasoning breakout on the exact MTP config that had aborted at 18,698 chars).

Server: Xenithium beta, TP1 card0, 4 slots x 131072, KV int8, prefix cache 8 GiB,
prefill chunk 2048, W4A16 AutoRound. Sampling per model generation_config
(temp 1.0, top_p 0.95, top_k 20). Harness sends temp only; top_p/top_k from server.

| # | config tested | test | result |
|---|---------------|------|--------|
| 1 | DSpine b16, thinking xhigh (default) | breakout (suite pass 1) | LOOP @ 41,983 chars |
| 2 | DSpine b16, thinking xhigh | breakout (rerun) | LOOP @ 106,740 chars |
| 3 | DSpine b16, thinking xhigh | delta pass1 / pass2 | LOOP @ 53,954 / CLEAN 61,029 tok |
| 4 | DSpine b16, thinking xhigh | fractal | CLEAN 55,753 tok, playtest pass |
| 5 | native MTP depth3 (DSpine disabled) | breakout | LOOP @ 18,698 chars |
| 6 | native MTP depth3 | breakout (loop_probe, same cfg) | CLEAN complete game (45k content chars) |
| 7 | DSpine b16, reasoning_effort=low | breakout | CLEAN first try: 7,778 tok in 36.4s = 213.6 tok/s (content-only), 654-line self-contained game; playtest painted+responds, 0 JS errors (animates=False = serve-gated start, same class as fractal which scored 10) |
| 8 | DSpine b16, reasoning_effort=medium | breakout | CLEAN first try: 7,971 tok in 38.6s = 206.3 tok/s, 699-line game |
| 9 | DSpine b16, repetition_penalty=1.05 (xhigh) | breakout | LOOP @ 119,560 chars — penalty delays but does not prevent the spiral (longest run yet) |
| 10 | DSpine b16, reasoning_effort=low | delta | CLEAN: 10,642 tok in 51.7s = 205.7 tok/s, 986 lines |
| 11 | DSpine b16, reasoning_effort=low | fractal | CLEAN: 7,487 tok in 42.9s = 174.5 tok/s, 431 lines |
| 12 | DSpine b16, reasoning_effort=low | full suite | 12/12 ok; games 3/3 clean (213.6/205.7/174.5 tok/s content-only), hard tier unchanged (3.2/10/10); composite 10.0 -> PUBLISHED as qwen38-27b-w4a16-b70-xen-tlow |

VERDICT: the repetition spiral is length-driven and stochastic (failure zone ~40K-120K
chars streamed). Drafter type irrelevant; repetition_penalty delays but cannot prevent;
effort=low shrinks generations ~8x and never enters the zone -> stable config.
Capability cost of effort=low: none measurable (identical hard tier + objective checks).

Findings so far:
- Drafter type does NOT determine looping: DSpine tree AND strict MTP both loop;
  both also complete clean runs. Same for thinking xhigh.
- AutoRound and GPTQ checkpoints share identical generation_config
  (temp 1.0 / top_p 0.95 / top_k 20) — sampler defaults are not the differentiator.
- vLLM GPTQ-era B70 rows ALSO hit the identical-block x3 loop on breakout in
  November (reproducibility probe 2026-11-18). The published vLLM row just got
  one lucky clean pass; this is a model-family + prompt-class instability, made
  more visible on Xenithium by its faster decode (more attempts/hour).
- Xenithium usage.completion_tokens EXCLUDES reasoning tokens — harness thinking
  column under-reads this engine (row notes corrected).
