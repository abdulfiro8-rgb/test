# Category 11 — General Instruction Tuning (SFT mixtures & chat data)

General-purpose SFT mixtures, real-user conversation corpora, and human-written gold data.
Reasoning-specific SFT lives in category 01. Confidence legend in `01-reasoning.md`.

---

## 1. allenai/tulu-3-sft-mixture ✅

1. **Name:** Tülu 3 SFT Mixture
2. **Link:** https://huggingface.co/datasets/allenai/tulu-3-sft-mixture
3. **Author / Organization:** Ai2
4. **License:** ODC-BY 1.0 ✅ (subsets carry sub-licenses — card documents them)
5. **Dataset size:** ≈939K examples ✅
6. **Languages:** 70+ (English-dominant) ✅
7. **Data type:** Curated multi-source SFT: FLAN v2, OpenAssistant, WildChat, NuminaMath, CoCoNot, Aya, persona-driven synthetic (Tulu 3 Persona subsets), safety data ✅
8. **Intended purpose:** The SFT stage of the fully-documented Tülu 3 recipe
9. **Quality assessment:** Very high *as a recipe*: per-source ablations, decontaminated against their eval suite, provenance-tracked.
10. **Why it is valuable:** The most rigorously documented open SFT mixture; the natural starting backbone to swap/extend components in.
11. **Possible weaknesses:** Instruction-following-era focus (pre-long-CoT); persona-synthetic slices have GPT-4o style; decontamination was against *their* evals, not yours.
12. **Suitable for:** instruction tuning ✓✓, reasoning ✓ (partial), mathematics ✓ (Numina slice), multilingual ✓ (Aya slice), alignment ✓ (safety slices), synthetic data ✓.
13. **Overlap:** BY CONSTRUCTION contains FLAN v2, OASST, WildChat, NuminaMath, Aya, CoCoNot ✅ — never co-ingest those raw without dedup. Successor: check **Dolci SFT** (category 01) which supersedes it for reasoning-era training.
14. **Usefulness:** 9/10
15. **Uniqueness:** 6/10 (aggregation)

---

## 2. HuggingFaceTB SmolTalk / smoltalk2 ✅ (existence)

1. **Name:** SmolTalk (v1) / smoltalk2 (SmolLM3 era)
2. **Link:** https://huggingface.co/datasets/HuggingFaceTB/smoltalk ; .../smoltalk2
3. **Author / Organization:** Hugging Face (SmolLM team)
4. **License:** Apache 2.0 🟡
5. **Dataset size:** v1 ≈1.1M examples; smoltalk2 restructured with reasoning/no-reasoning dual-mode tracks 🟡
6. **Languages:** English-dominant (+ multilingual slices in v2 🔶)
7. **Data type:** Curated mix: MagPie-Ultra synthetic conversations, Smol-series constraint/rewrite/summarize sets, plus selected public sets (OpenHermes, math, code)
8. **Intended purpose:** SFT for small-to-mid models (SmolLM2/3); dual-mode (think/no-think) training in v2
9. **Quality assessment:** High; strong ablations vs contemporaries; Apache-clean.
10. **Why it is valuable:** Cleanest permissive general-SFT alternative to Tulu; v2's reasoning-mode-switching structure matches modern hybrid-reasoning training.
11. **Possible weaknesses:** Tuned for small models — mixture ratios may underserve frontier-scale training; MagPie-style synthetic dominance.
12. **Suitable for:** instruction tuning ✓✓, reasoning ✓ (v2), synthetic data ✓.
13. **Overlap:** Contains MagPie, OpenHermes-adjacent, public math/code slices — overlaps categories 01–03 sources.
14. **Usefulness:** 8/10
15. **Uniqueness:** 6/10

---

## 3. allenai/WildChat-1M 🟡

1. **Name:** WildChat-1M
2. **Link:** https://huggingface.co/datasets/allenai/WildChat-1M
3. **Author / Organization:** Ai2 + Cornell
4. **License:** ODC-BY 🔶 (verify; earlier variants used AI2 ImpACT terms; full set includes toxic subset gated)
5. **Dataset size:** ≈1M real user–ChatGPT conversations (GPT-3.5/4), ~2.5M turns 🟡
6. **Languages:** 60+ (≈spread led by English, Chinese, Russian) 🟡
7. **Data type:** Real in-the-wild user conversations (with PII scrubbing)
8. **Intended purpose:** Realistic prompt distribution for SFT prompts / preference prompt pools / user-simulation
9. **Quality assessment:** Prompts: gold (real users). Responses: dated (GPT-3.5/4-2023) — common practice is to keep prompts, regenerate responses.
10. **Why it is valuable:** The best open approximation of real assistant traffic; essential for matching deployment distribution (multi-turn, ambiguity, code-mixing, adversarial users).
11. **Possible weaknesses:** OpenAI-output provenance (ToS consideration for response text — another reason to regenerate); user-population skew; some unscrubbed sensitive content risk.
12. **Suitable for:** instruction tuning ✓✓ (prompt source), alignment ✓ (prompt source), multilingual ✓, agent/user simulation ✓.
13. **Overlap:** In Tulu 3 (subset) ✅; prompt overlap with LMSYS-Chat-1M user populations.
14. **Usefulness:** 9/10 (as prompt distribution)
15. **Uniqueness:** 8/10

**Sibling:** **lmsys/LMSYS-Chat-1M** 🟡 — 1M conversations, 25 models; custom license with redistribution limits 🔶; complements WildChat with cross-model responses.

---

## 4. BAAI/Infinity-Instruct 🔶

1. **Name:** Infinity-Instruct
2. **Link:** https://huggingface.co/datasets/BAAI/Infinity-Instruct
3. **Author / Organization:** BAAI
4. **License:** CC BY-SA 4.0 🔶 (verify; components vary)
5. **Dataset size:** ≈7M foundational + ≈1.5M chat examples 🟡
6. **Languages:** English + Chinese
7. **Data type:** Large curated + evolved instruction corpus (labeling/selection pipeline over public sets + synthesis)
8. **Intended purpose:** Scale SFT
9. **Quality assessment:** Mixed-to-good; scale is the point; per-sample quality below Tulu/SmolTalk curation bar.
10. **Why it is valuable:** Volume + zh coverage; decent mid-tier filler after your own filtering pass.
11. **Possible weaknesses:** Aggregation provenance complexity; needs dedup vs everything.
12. **Suitable for:** instruction tuning ✓, multilingual (zh) ✓.
13. **Overlap:** Extensive (built atop public sets).
14. **Usefulness:** 6/10
15. **Uniqueness:** 4/10

---

## 5. Human-gold tier: No Robots & OASST 🟡

- **HuggingFaceH4/no_robots** — 10K professional-annotator-written prompt+response pairs; CC BY-NC 4.0 🟡 (**NC**). Small, genuinely human, great for style-anchor evals/ablations; license limits commercial mixing.
- **OpenAssistant/oasst1, oasst2** — ≈161K crowd-written messages, 35 languages; Apache 2.0 🟡. 2023-era quality varies; still one of few fully-human, fully-permissive conversational sources.
- **Usefulness:** 6/10 each. **Uniqueness:** 7/10 (human-authored is scarce).

---

## 6. MagPie family 🟡

- **Link:** https://huggingface.co/Magpie-Align
- **Method:** extract instructions from aligned models by prompting with empty templates; response by same/stronger model. Various sets (Magpie-Pro, -Ultra via Llama-3.1-405B, Qwen variants).
- **License:** dataset cards mostly Llama-license-bound or Apache depending on generator 🔶.
- **Assessment:** Surprisingly strong quality-for-cost; style monoculture risk; widely absorbed already (SmolTalk uses MagPie-Ultra).
- **Usefulness:** 6/10. **Uniqueness:** 4/10 (today).

---

## 7. Historical tier (briefly noted)

- **FLAN v2** (Apache 2.0 🟡) — task-format diversity still worth a small mixture slice; inside Tulu 3.
- **OpenHermes-2.5** (~1M; license "other"/mixed 🔶) — 2024 workhorse; provenance patchwork (contains ChatGPT-derived).
- **Dolly-15k** (CC BY-SA 3.0 ✅) — human, permissive, small, dated.
- **ShareGPT/Vicuna, Alpaca, WizardLM Evol** — provenance/ToS issues; superseded; exclude from a clean pipeline (Alpaca: CC BY-NC + ToS 🟡).

---

## Evals (hold out)

IFEval / IFBench, AlpacaEval-2 (LC), Arena-Hard(-v2), MT-Bench, WildBench, MixEval. IFEval-style constraint prompts appear in several SFT sets (Tulu 3 persona-IF explicitly targets it ✅) — verify your held-out IF eval isn't distributionally spoiled; use IFBench or fresh constraints.
