# Local notes for this fork

This fork tracks [Niko1221/Strata](https://github.com/Niko1221/Strata) — `README.md` is kept identical to upstream.
The local measurements, patches and recipes live in the sibling repo:

- **[qwen4-7900xt-strata-tuning](https://github.com/abddba1313-art/qwen4-7900xt-strata-tuning)** — Strata 0.1.73 on a single RX 7900 XT (gfx1100, Windows HIP): **4,700+ tok/s at 47K prefill**, 178.9 tok/s decode (MTP spec 4); fused FP16 tensor-core experts for IQ3_XXS / IQ3_S / IQ2_XXS, hipBLASLt tuning table (100500, 94 rows with the Qwen4 shapes), MTP drafter weights, per-kernel golden tests; 20 sections of wins and dead ends.
- **[longctx-proxy](https://github.com/abddba1313-art/longctx-proxy)** — long-context task monitoring (measure what the model actually remembers) + cache-aware compression; works with any OpenAI-compatible endpoint, including Strata on localhost.

## After install: the current production configuration

From the tuning repo (Qwen4-35B-A3B on RX 7900 XT, numbers of 2026-12-11):

| Knob | Value | Effect |
|---|---|---|
| KV cache | `--kv int8` | prefill +5.4%; KLD 0.0203 → 0.00135 vs k8v4 |
| down experts | `STRATA_PF_DOWN_IQ` (default on) | 47K prefill +10.2%, KLD 0.001119 |
| attention switches | `STRATA_QSA_ROWS=1`, `STRATA_HIP_WMMA=1` | 47K prefill 4,051 → 4,856 tok/s (+19.9%) |
| MTP drafter | `--mtp-draft-vocab 106,299` + `--mtp-q4 head` | verifier window 14.33 → 13.17 ms (−8.1%) |
| hipBLASLt table | `gfx1100-hipblaslt-100500.txt`, 94 rows (Qwen4 shapes added; PR #9769) | 47K prefill +30.6%, decode +5.7% |
| compiler | clang 24 (TheRock 10.2.0a20261022) | clang 21 is 27.3% slower |
| VRAM reserve | `--vram-reserve 3000` if you hit the elastic-KV cliff (#9571) | RX 7900 XTX "Balanced decodes at 5 tok/s" root cause |

## Branches in this fork

Upstream-facing work sits on branches here: `hipblaslt-94rows`, `feat/prefill-batch-slot-events`, `bench/prefill-batch-slot-events-7900xt`.

## Memory baseline (longctx-proxy)

Speed is one axis; memory is the other. Monitoring-only baseline on this box (2026-12-06, anchor-weighted echo rate, every recorded turn): **qwen4-35b-a3b-q4km 1.6%** (98 / 6,228 anchors, 269 turns), qwen4-max-preview 6.7%, qwen3.8-flash 7.1%, swift-1.5-iq3_xxs 9.5%. Re-run the same script after every engine-side change — a curve shifted left is a regression. Details: [longctx-proxy README](https://github.com/abddba1313-art/longctx-proxy).
