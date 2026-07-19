# Category 02 — Mathematics

Split into (A) post-training / SFT-RL problem sets and (B) math pretraining corpora.
Ranked highest quality first within each. Confidence legend in `01-reasoning.md`.

---

## A. Post-training (SFT / RL)

### 1. nvidia/OpenMathReasoning ✅

1. **Name:** OpenMathReasoning
2. **Link:** https://huggingface.co/datasets/nvidia/OpenMathReasoning
3. **Author / Organization:** NVIDIA
4. **License:** CC BY 4.0 ✅
5. **Dataset size:** 306K unique problems (AoPS forums); ~3.2M long-CoT solutions, ~1.7M tool-integrated (TIR) solutions, plus GenSelect samples; ~114GB total ✅
6. **Languages:** English
7. **Data type:** Competition math problems + CoT / tool-integrated-reasoning / solution-selection traces
8. **Intended purpose:** SFT for math reasoning (won AIMO-2 Kaggle competition; OpenMath-Nemotron models)
9. **Quality assessment:** Very high — problems from real AoPS discussions, solutions verified where possible, pipeline published.
10. **Why it is valuable:** Largest high-quality open math-reasoning set with *tool-integrated* traces (rare and valuable for teaching code-assisted math); permissive license.
11. **Possible weaknesses:** AoPS-derived problems overlap with many benchmarks' source distributions — strict decontamination against AIME/HMMT/Olympiad evals required; traces from R1/QwQ-class teachers.
12. **Suitable for:** mathematics ✓✓, reasoning ✓, tool use ✓ (TIR slice), synthetic data ✓, instruction tuning ✓.
13. **Overlap:** Problem-source overlap with NuminaMath (both mine AoPS/competitions); with Nemotron post-training sets (same org).
14. **Usefulness:** 10/10
15. **Uniqueness:** 8/10 (TIR + GenSelect slices are the unique part)

### 2. NuminaMath-1.5 ✅

1. **Name:** NuminaMath-1.5 (and original NuminaMath-CoT / NuminaMath-TIR)
2. **Link:** https://huggingface.co/datasets/AI-MO/NuminaMath-1.5
3. **Author / Organization:** Project Numina (AI-MO)
4. **License:** Apache 2.0 ✅
5. **Dataset size:** ≈900K competition-level problems with CoT solutions ✅
6. **Languages:** English (sources include translated Chinese exams)
7. **Data type:** Competition math problems + CoT solutions; TIR variant has code-interpreter traces
8. **Intended purpose:** Math SFT; won 1st AIMO Progress Prize
9. **Quality assessment:** High; well-curated sources (Chinese high-school → IMO), cleaned; some OCR/translation noise in long tail.
10. **Why it is valuable:** The de-facto standard open competition-math problem pool; nearly every 2025 math dataset builds on it — good canonical base.
11. **Possible weaknesses:** Because everyone uses it, it adds little marginal signal to models already trained on derivatives; solution CoTs are shorter/weaker than R1-style traces (pair problems with regenerated traces instead).
12. **Suitable for:** mathematics ✓✓, reasoning ✓, instruction tuning ✓, tool use (TIR variant) ✓.
13. **Overlap:** Massive — OpenR1-Math, OpenThoughts, Big-Math, DeepScaleR all derive prompts from it. It IS the common denominator.
14. **Usefulness:** 9/10
15. **Uniqueness:** 4/10 (today; it was 10/10 at release)

### 3. open-r1/OpenR1-Math-220k ✅

1. **Name:** OpenR1-Math-220k
2. **Link:** https://huggingface.co/datasets/open-r1/OpenR1-Math-220k
3. **Author / Organization:** Hugging Face (Open R1)
4. **License:** Apache 2.0 🟡
5. **Dataset size:** 220K problems, multiple verified R1 traces each 🟡
6. **Languages:** English
7. **Data type:** NuminaMath problems + DeepSeek-R1 traces, verified with Math-Verify (rule-based) + Llama judge
8. **Intended purpose:** Math reasoning SFT
9. **Quality assessment:** High — dual verification of trace correctness is its differentiator.
10. **Why it is valuable:** Clean, verified traces; standard baseline in many 2025 papers; fully reproducible.
11. **Possible weaknesses:** Prompt pool = NuminaMath (no new problems); R1 style.
12. **Suitable for:** mathematics ✓, reasoning ✓, instruction tuning ✓, synthetic data ✓.
13. **Overlap:** Total prompt overlap with NuminaMath; contained in Mixture-of-Thoughts.
14. **Usefulness:** 8/10
15. **Uniqueness:** 4/10

### 4. Big-Math-RL-Verified 🟡

1. **Name:** Big-Math (RL-Verified)
2. **Link:** https://huggingface.co/datasets/SynthLabsAI/Big-Math-RL-Verified
3. **Author / Organization:** SynthLabs
4. **License:** Apache 2.0 🟡
5. **Dataset size:** ≈250K problems with verified, uniquely-checkable answers 🟡
6. **Languages:** English
7. **Data type:** Problems + final answers filtered specifically for RL-with-verifiable-rewards (unambiguous, machine-checkable)
8. **Intended purpose:** RLVR / GRPO-style training (not SFT traces)
9. **Quality assessment:** High for its purpose; strict filtering (removed multi-part, proof-based, ambiguous problems).
10. **Why it is valuable:** Best-known ready-to-use RL math prompt pool; saves substantial verifier-engineering work.
11. **Possible weaknesses:** Filtering removes exactly the hard proof-style math you may want; overlaps standard pools.
12. **Suitable for:** mathematics ✓ (RL), reasoning ✓ (RL).
13. **Overlap:** Derived largely from NuminaMath + standard sources.
14. **Usefulness:** 8/10 (if doing RLVR)
15. **Uniqueness:** 6/10

### 5. DeepScaleR-Preview-Dataset & DAPO-Math-17k 🟡

- **Links:** https://huggingface.co/datasets/agentica-org/DeepScaleR-Preview-Dataset ; https://huggingface.co/datasets/BytedTsinghua-SIA/DAPO-Math-17k
- **Orgs/Licenses:** Agentica (MIT 🟡); ByteDance-Tsinghua (Apache 2.0 🟡)
- **Size:** ~40K and ~17K problems respectively
- **Purpose:** Compact, battle-tested RL problem sets (used in DeepScaleR-1.5B and DAPO reproductions)
- **Assessment:** Small but heavily validated by replications; ideal for RL pipeline bring-up before scaling.
- **Suitable for:** mathematics (RL) ✓. **Overlap:** NuminaMath-derived. **Usefulness:** 7/10. **Uniqueness:** 3/10.

### 6. nvidia/OpenMathInstruct-2 🟡

1. **Name:** OpenMathInstruct-2
2. **Link:** https://huggingface.co/datasets/nvidia/OpenMathInstruct-2
3. **Author / Organization:** NVIDIA
4. **License:** CC BY 4.0 🟡
5. **Dataset size:** ≈14M problem–solution pairs (augmented from GSM8K/MATH seeds with Llama-3.1-405B) 🟡
6. **Languages:** English
7. **Data type:** Synthetic short-CoT math QA
8. **Intended purpose:** Math SFT at scale (pre-reasoning-era style)
9. **Quality assessment:** Good but pre-R1 era: short CoTs, easier distribution.
10. **Why it is valuable:** Volume + permissive license; useful for mid-training/annealing math exposure rather than final reasoning SFT.
11. **Possible weaknesses:** GSM8K/MATH-seeded → benchmark contamination risk is structural (they decontaminated, but distribution proximity remains); superseded by long-CoT sets for frontier reasoning.
12. **Suitable for:** mathematics ✓ (mid-training), synthetic data ✓.
13. **Overlap:** Seeds are the classic benchmarks; overlaps most math SFT sets.
14. **Usefulness:** 6/10
15. **Uniqueness:** 4/10

---

## B. Math pretraining corpora

### 7. LLM360/MegaMath ✅

1. **Name:** MegaMath
2. **Link:** https://huggingface.co/datasets/LLM360/MegaMath
3. **Author / Organization:** LLM360 (MBZUAI et al.)
4. **License:** ODC-BY 🔶 (verify card; components carry web-crawl terms)
5. **Dataset size:** >300B tokens (largest open math pretraining corpus; web + code + synthetic splits) ✅
6. **Languages:** English (predominantly)
7. **Data type:** Math-focused web documents, math-adjacent code, synthetic math text
8. **Intended purpose:** Pretraining / mid-training math capability
9. **Quality assessment:** High; documented extraction + quality-classifier pipeline; surpasses DeepSeekMath's 120B-token closed corpus in scale.
10. **Why it is valuable:** The go-to open corpus for building math capability *before* post-training; complements FineMath.
11. **Possible weaknesses:** Web-derived noise remains; synthetic split inherits generator biases; dedupe vs FineMath/OpenWebMath needed.
12. **Suitable for:** mathematics ✓✓ (pretraining), reasoning ✓ (indirect).
13. **Overlap:** Substantial with OpenWebMath, FineMath, InfiMM-Web-Math (all mine Common Crawl math pages).
14. **Usefulness:** 9/10 (if pretraining/mid-training)
15. **Uniqueness:** 7/10

### 8. HuggingFaceTB/FineMath 🟡

- **Link:** https://huggingface.co/datasets/HuggingFaceTB/finemath
- **Org/License:** Hugging Face; ODC-BY 🟡
- **Size:** FineMath-3+ ≈34B tokens; FineMath-4+ ≈10B tokens (classifier-scored quality tiers) 🟡
- **Type/Purpose:** Quality-filtered Common Crawl math for mid-training/annealing.
- **Assessment:** Very high per-token quality (won on ablations vs OpenWebMath); small relative to MegaMath — use as the "annealing" tier.
- **Suitable for:** mathematics ✓. **Overlap:** OpenWebMath/MegaMath (same CC source). **Usefulness:** 8/10. **Uniqueness:** 6/10.

### 9. OpenWebMath & MathPile (historical tier) 🟡

- **OpenWebMath** (https://huggingface.co/datasets/open-web-math/open-web-math): ~13.6B tokens, ODC-BY 🟡. The original open CC-math extraction; superseded but still a clean component.
- **MathPile** (~9.5B tokens): CC BY-NC-SA 4.0 🟡 — **NC license, exclude from commercial runs**; textbook/arXiv-heavy composition is nice for research.
- **Usefulness:** 5/10 each. **Uniqueness:** 3–5/10.

---

## Hold-out evals (never train on)

MATH-500, AIME 2024/2025/2026, HMMT, Olympiad-Bench, GSM8K test, Omni-MATH, FrontierMath (closed), Putnam-derived sets. Decontaminate every math source above against these (n-gram + embedding + answer-aware matching); AoPS-derived corpora are the highest-risk.
