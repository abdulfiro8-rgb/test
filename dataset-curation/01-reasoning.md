# Category 01 — General Reasoning (Chain-of-Thought / Reasoning Traces)

Datasets of problems paired with long-form reasoning traces (usually distilled from a strong
reasoning model such as DeepSeek-R1, QwQ-32B, or Qwen3), used for SFT of reasoning models.
Ranked highest quality first.

**Confidence legend** (used throughout this repo):
- ✅ verified against a primary source during this research session
- 🟡 high-confidence from prior knowledge — re-verify the exact card before ingesting
- 🔶 uncertain / requires manual review

---

## 1. OpenThoughts3-1.2M ✅

1. **Name:** OpenThoughts3-1.2M
2. **Link:** https://huggingface.co/datasets/open-thoughts/OpenThoughts3-1.2M
3. **Author / Organization:** OpenThoughts team (Stanford, UW, Bespoke Labs, Toyota Research, et al.)
4. **License:** Apache 2.0 ✅
5. **Dataset size:** 1.2M examples — 850K math, 250K code, 100K science ✅
6. **Languages:** English
7. **Data type:** Question + long reasoning trace (generated with QwQ-32B; earlier versions used DeepSeek-R1)
8. **Intended purpose:** SFT of reasoning models (produced SOTA open-data OpenThinker3-7B)
9. **Quality assessment:** Very high. The recipe was derived from 1,000+ controlled ablation experiments; questions filtered by difficulty and answerability; the paper documents the full pipeline.
10. **Why it is valuable:** Best-documented open reasoning-SFT recipe; fully reproducible pipeline (code on GitHub); permissive license; scale + quality balance is state of the art for open data (as of mid-2025).
11. **Possible weaknesses:** Traces come from QwQ-32B — inherits its style and errors; heavily math-weighted; English only; verify downstream obligations of the teacher model's license for your jurisdiction/policy.
12. **Suitable for:** reasoning ✓, coding ✓ (250K slice), mathematics ✓, science ✓ (100K slice), instruction tuning ✓, synthetic data ✓. Not: tool use, agents, browser/computer use, multilingual, alignment.
13. **Overlap:** Question pools draw on public sources also used by NuminaMath, OpenR1-Math, and code datasets (e.g., CodeForces, StackExchange) — dedupe against those before mixing.
14. **Usefulness:** 10/10
15. **Uniqueness:** 8/10 (many R1-distill sets exist; this one's curation rigor is what stands out)

---

## 2. NVIDIA Nemotron Post-Training Datasets (v1 / v2 / Llama-Nemotron) ✅

1. **Name:** Llama-Nemotron-Post-Training-Dataset; Nemotron-Post-Training-Dataset-v1; -v2
2. **Link:** https://huggingface.co/datasets/nvidia/Nemotron-Post-Training-Dataset-v2 (also .../Llama-Nemotron-Post-Training-Dataset, .../Nemotron-Post-Training-Dataset-v1)
3. **Author / Organization:** NVIDIA
4. **License:** CC BY 4.0 🟡 — with an explicit caveat on the card: synthetic outputs were produced by DeepSeek-R1-0528 and Qwen models, so models trained on it may be subject to Qwen/DeepSeek license terms ✅
5. **Dataset size:** Llama-Nemotron release ≈ 30M examples / ~130GB ✅; v1/v2 are follow-up releases in the tens of millions of samples 🟡
6. **Languages:** Mostly English; v2 adds multilingual reasoning (≈5 languages incl. es/fr/de/it/ja) 🟡
7. **Data type:** SFT samples across math, code, science, chat, safety; both "reasoning on" and "reasoning off" modes
8. **Intended purpose:** Post-training for hybrid reasoning models (Llama-Nemotron / Nemotron Nano families)
9. **Quality assessment:** High; industrial pipeline with verification, but less transparent per-sample provenance than OpenThoughts; sheer scale means uneven per-sample quality.
10. **Why it is valuable:** Largest openly downloadable post-training corpus family; covers reasoning-on/off dual-mode data, which is rare; strong for training controllable-reasoning models.
11. **Possible weaknesses:** Teacher-model license pass-through is a real compliance consideration; heavy Qwen/R1 stylistic bias; needs aggressive dedup against every other R1-distilled set.
12. **Suitable for:** reasoning ✓, coding ✓, mathematics ✓, science ✓, instruction tuning ✓, alignment (safety slice) ✓, synthetic data ✓, multilingual (v2, partial) ✓. Not: tool use trajectories (limited), browser/computer use.
13. **Overlap:** Prompt sources overlap heavily with public math/code sets (Numina-style problem pools, WildChat-style prompts). Overlaps with OpenMathReasoning / OpenCodeReasoning (same org, shared pipelines).
14. **Usefulness:** 9/10
15. **Uniqueness:** 7/10

---

## 3. Dolci (Olmo 3 post-training suite) ✅

1. **Name:** Dolci (SFT / DPO / RLVR mixes for Olmo 3)
2. **Link:** https://allenai.org/blog/olmo3 (dataset cards under https://huggingface.co/allenai)
3. **Author / Organization:** Allen Institute for AI (Ai2)
4. **License:** ODC-BY 🟡 (Ai2's standard for data releases; verify per-mix cards)
5. **Dataset size:** Multiple mixes per stage (SFT / DPO / RLVR); exact counts per mix on the cards 🔶
6. **Languages:** Primarily English
7. **Data type:** Instruction + reasoning SFT, contrastive preference pairs, RL prompt sets with verifiers
8. **Intended purpose:** Full post-training stack for reasoning + tool-use + IF (Olmo 3 Think/Instruct, Nov 2025)
9. **Quality assessment:** High; Ai2 releases are the most transparent in the field (full data, code, intermediate checkpoints, decontamination reports).
10. **Why it is valuable:** The only current fully-open (data+code+logs) recipe covering SFT→DPO→RLVR for a *reasoning* model; ideal reference/backbone for a reproducible pipeline.
11. **Possible weaknesses:** Tuned for Olmo 3's scale (7B/32B) — mix ratios may not transfer directly to other models; newer than Tülu 3 so third-party validation is thinner.
12. **Suitable for:** reasoning ✓, coding ✓, mathematics ✓, tool use ✓ (explicit design goal), instruction tuning ✓, alignment ✓ (DPO), synthetic data ✓. Partial: science. Not: browser/computer use.
13. **Overlap:** Aggregates existing SOTA public sets (per Ai2's description) — expect major overlap with Tülu 3, OpenThoughts-family, math/code pools. Treat Dolci as a curated superset, not additive data.
14. **Usefulness:** 9/10
15. **Uniqueness:** 7/10

---

## 4. open-r1 / Mixture-of-Thoughts ✅ (existence) 🟡 (details)

1. **Name:** Mixture-of-Thoughts
2. **Link:** https://huggingface.co/datasets/open-r1/Mixture-of-Thoughts
3. **Author / Organization:** Hugging Face (Open R1 project)
4. **License:** Apache 2.0 🟡
5. **Dataset size:** ≈350K examples (math + code + science) 🟡
6. **Languages:** English
7. **Data type:** Curated reasoning traces (DeepSeek-R1 distillations) that reproduce DeepSeek-R1-Distill-Qwen performance
8. **Intended purpose:** SFT for reasoning; the "known-good" compact mixture from the Open R1 reproduction effort
9. **Quality assessment:** High — filtered from larger pools with per-domain ablations; smaller and cleaner than most R1-distill dumps.
10. **Why it is valuable:** Compact, high-yield mixture; good when compute budget doesn't allow 1M+ sample SFT; comes with full open-r1 training code.
11. **Possible weaknesses:** R1-trace style lock-in; superseded in raw performance by OpenThoughts3 recipes; English only.
12. **Suitable for:** reasoning ✓, coding ✓, mathematics ✓, science ✓, instruction tuning ✓, synthetic data ✓.
13. **Overlap:** Directly contains OpenR1-Math-220k-derived material and CodeForces-CoT — do not mix with those without dedup.
14. **Usefulness:** 8/10
15. **Uniqueness:** 5/10

---

## 5. PrimeIntellect SYNTHETIC-1 / SYNTHETIC-2 🟡

1. **Name:** SYNTHETIC-1 (and follow-up SYNTHETIC-2)
2. **Link:** https://huggingface.co/PrimeIntellect (collections)
3. **Author / Organization:** Prime Intellect
4. **License:** Apache 2.0 🟡
5. **Dataset size:** ≈2M verified reasoning traces (SYNTHETIC-1); SYNTHETIC-2 adds multi-model, harder tasks 🟡
6. **Languages:** English
7. **Data type:** Crowdsourced-compute-generated R1 traces with programmatic verifiers (math, code, STEM)
8. **Intended purpose:** SFT + RL-ready verified reasoning data
9. **Quality assessment:** Good; verifier-gated correctness is a genuine plus; less curation documentation than OpenThoughts.
10. **Why it is valuable:** Verified-correct traces at scale; the verifier harnesses themselves are reusable for RLVR.
11. **Possible weaknesses:** Distributed generation → heterogeneous quality; domain coverage narrower than it appears (verifiable tasks only).
12. **Suitable for:** reasoning ✓, mathematics ✓, coding ✓, synthetic data ✓, instruction tuning ✓.
13. **Overlap:** Problem pools overlap NuminaMath / competitive-programming sources.
14. **Usefulness:** 7/10
15. **Uniqueness:** 6/10

---

## 6. facebook/natural_reasoning 🟡

1. **Name:** NaturalReasoning
2. **Link:** https://huggingface.co/datasets/facebook/natural_reasoning
3. **Author / Organization:** Meta (FAIR)
4. **License:** CC BY-NC 4.0 🟡 — **non-commercial; excludes it from commercial model training**
5. **Dataset size:** ≈2.8M questions (subset with reference answers) 🟡
6. **Languages:** English
7. **Data type:** Reasoning *questions* extracted/backtranslated from pretraining corpora (not traces); reference answers for a subset
8. **Intended purpose:** Question pool for self-training / RL / distillation, deliberately broader than math-competition style
9. **Quality assessment:** Good diversity, but answers are not fully verified.
10. **Why it is valuable:** One of very few large *general-domain* (not math/code) reasoning question pools; great seed corpus for generating your own traces with your own teacher.
11. **Possible weaknesses:** NC license (major); question quality varies; no traces included.
12. **Suitable for:** reasoning ✓ (as prompt pool), synthetic data ✓ (seed), science ✓ (partial). License blocks commercial use.
13. **Overlap:** Low overlap with math-centric pools — that's its point.
14. **Usefulness:** 6/10 (10/10 for research; capped by license)
15. **Uniqueness:** 8/10

---

## 7. AM-DeepSeek-R1-Distilled-1.4M 🔶

1. **Name:** AM-DeepSeek-R1-Distilled-1.4M
2. **Link:** https://huggingface.co/datasets/a-m-team/AM-DeepSeek-R1-Distilled-1.4M
3. **Author / Organization:** a-m-team (Beike / Ke.com affiliated) 🔶
4. **License:** 🔶 verify on card (reported permissive; confirm)
5. **Dataset size:** ≈1.4M examples 🟡
6. **Languages:** English + Chinese
7. **Data type:** R1-distilled reasoning traces across general tasks, math, code
8. **Intended purpose:** Reasoning SFT
9. **Quality assessment:** Reported strong results at release (early 2025); curation transparency moderate.
10. **Why it is valuable:** One of the larger bilingual (en/zh) reasoning sets — useful if Chinese reasoning coverage is a goal.
11. **Possible weaknesses:** Provenance/dedup documentation weaker than OpenThoughts; R1 style lock-in; verify license and contamination before use.
12. **Suitable for:** reasoning ✓, mathematics ✓, coding ✓, multilingual (zh) ✓, instruction tuning ✓, synthetic data ✓.
13. **Overlap:** High overlap with every other R1-distill set (shared prompt pools).
14. **Usefulness:** 6/10
15. **Uniqueness:** 5/10

---

## 8. glaiveai/reasoning-v1-20m 🔶

1. **Name:** Glaive reasoning-v1-20m
2. **Link:** https://huggingface.co/datasets/glaiveai/reasoning-v1-20m
3. **Author / Organization:** Glaive AI
4. **License:** Apache 2.0 🔶 (verify)
5. **Dataset size:** ≈20M reasoning samples 🔶
6. **Languages:** English
7. **Data type:** Fully synthetic general-domain reasoning (non-math-centric) QA with CoT
8. **Intended purpose:** Large-scale reasoning SFT beyond STEM
9. **Quality assessment:** Uncertain — scale is large but synthetic-question quality and answer verification are not independently validated. Treat as needs-filtering raw material.
10. **Why it is valuable:** Rare attempt at *general-domain* reasoning at 10M+ scale; useful after quality filtering.
11. **Possible weaknesses:** Unverified answers; likely high redundancy; single-generator style.
12. **Suitable for:** reasoning ✓ (after filtering), synthetic data ✓, instruction tuning ✓.
13. **Overlap:** Low structural overlap with math pools; unknown prompt provenance.
14. **Usefulness:** 5/10
15. **Uniqueness:** 6/10

---

## Briefly noted (superseded / smaller / eval-only)

- **OpenThoughts-114k / OpenThoughts2-1M** — earlier iterations; superseded by OT3; keep for ablation history. (Apache 2.0 ✅)
- **Bespoke-Stratos-17k** 🟡 — small early R1-distill; historical.
- **dolphin-r1 (cognitivecomputations)** 🟡 — ~800K R1+Gemini traces, Apache 2.0; decent secondary source.
- **GeneralThought / General Reasoning collections** 🔶 — community aggregations; provenance review required.
- **Evals to hold out (never train on):** GPQA(-Diamond), MMLU(-Pro), BBH, ARC-AGI, HLE (Humanity's Last Exam), AGIEval. Decontaminate all reasoning sets against these.
