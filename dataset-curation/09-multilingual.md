# Category 09 — Multilingual

Multilingual pretraining corpora and instruction data.
Confidence legend in `01-reasoning.md`.

---

## 1. FineWeb2 ✅

1. **Name:** FineWeb2
2. **Link:** https://huggingface.co/datasets/HuggingFaceFW/fineweb-2
3. **Author / Organization:** Hugging Face (FineWeb team)
4. **License:** ODC-BY 🟡 (consistent with FineWeb family; verify card)
5. **Dataset size:** ≈8TB compressed / ~3T words, 1,000+ languages (usable quality in ~100+) ✅
6. **Languages:** 1,000+ (per-language quality-filtered with language-adapted pipelines)
7. **Data type:** Filtered Common Crawl web text
8. **Intended purpose:** Multilingual pretraining
9. **Quality assessment:** State of the art for open multilingual web data — per-language filter tuning (not one-size-fits-all) demonstrably beats CC-100/mC4/CulturaX/HPLT on ablations ✅
10. **Why it is valuable:** The best default multilingual pretraining base; transparent pipeline (datatrove); per-language stats published.
11. **Possible weaknesses:** Web-only register; low-resource tails still noisy; CC-derived copyright ambiguity (standard for the class).
12. **Suitable for:** multilingual ✓✓ (pretrain), everything else indirectly.
13. **Overlap:** Common Crawl base → overlaps every CC-derived corpus (CulturaX, mC4, HPLT, MADLAD); treat as replacement, not complement.
14. **Usefulness:** 9/10
15. **Uniqueness:** 7/10

---

## 2. HPLT v2 🟡

- **Link:** https://hplt-project.org / HF: HPLT org
- **Org:** HPLT EU consortium. **License:** CC0 (annotations/collection; underlying text web-sourced) 🟡
- **Size:** ≈8T tokens, ~190+ languages (cleaned splits smaller) 🟡
- **Assessment:** Web-archive + CC sources; strong for European + mid-resource languages; quality below FineWeb2 on ablations ✅ (per FineWeb2 comparisons) but adds *non-CC* crawl provenance (Internet Archive) → genuinely additive tokens.
- **Suitable for:** multilingual ✓ (pretrain). **Overlap:** partial with CC corpora; IA-sourced portion is unique. **Usefulness:** 7/10. **Uniqueness:** 6/10.

---

## 3. CulturaX ✅

1. **Name:** CulturaX
2. **Link:** https://huggingface.co/datasets/uonlp/CulturaX
3. **Author / Organization:** University of Oregon NLP (uonlp)
4. **License:** Follows mC4 (ODC-BY) + OSCAR (CC0) terms ✅
5. **Dataset size:** 6.3T tokens, 167 languages; 16TB parquet / 27TB unpacked ✅
6. **Languages:** 167
7. **Data type:** Cleaned+deduped merge of mC4 and OSCAR
8. **Intended purpose:** Multilingual pretraining (2023–24 era standard)
9. **Quality assessment:** Solid for its time; superseded by FineWeb2 on head-to-head quality ✅
10. **Why it is valuable:** Bigger raw token count than FineWeb2 for some mid-resource languages; useful top-up after dedup against FineWeb2.
11. **Possible weaknesses:** Older filtering; heavy overlap with successors.
12. **Suitable for:** multilingual ✓ (secondary).
13. **Overlap:** By construction = mC4 ∪ OSCAR; big intersection with FineWeb2.
14. **Usefulness:** 6/10
15. **Uniqueness:** 3/10

---

## 4. MADLAD-400 🟡

- **Link:** https://huggingface.co/datasets/allenai/MADLAD-400
- **Org:** Google (hosted by Ai2). **License:** ODL/CC-BY-4.0 🔶 (verify; commonly used permissively)
- **Size:** ≈3T tokens (clean split), 419 languages 🟡
- **Assessment:** Widest language coverage of the audited corpora; manual per-language audit is its differentiator; noisy split available for tails.
- **Suitable for:** multilingual ✓✓ (long-tail languages). **Overlap:** CC-derived. **Usefulness:** 7/10 (essential if 200+ languages targeted). **Uniqueness:** 7/10.

---

## 5. Aya Dataset & Aya Collection ✅ (existence) 🟡 (details)

1. **Name:** Aya Dataset; Aya Collection
2. **Link:** https://huggingface.co/datasets/CohereLabs/aya_dataset ; .../aya_collection
3. **Author / Organization:** Cohere Labs (Cohere For AI) + global volunteer community
4. **License:** Apache 2.0 🟡
5. **Dataset size:** Aya Dataset: ≈204K *human-written* prompt-completions in 65 languages; Aya Collection: ≈513M instances across 114 languages (templated + translated) 🟡
6. **Languages:** 65 human / 114 total
7. **Data type:** Instruction–response pairs (human-original vs machine-templated/translated tiers)
8. **Intended purpose:** Multilingual instruction tuning
9. **Quality assessment:** Aya Dataset tier: unique and high-value (real native-speaker instructions). Collection tier: templated/MT quality — volume with known artifacts.
10. **Why it is valuable:** The largest *human-authored* multilingual IFT resource; permissive; culturally-grounded prompts (not just translations of English).
11. **Possible weaknesses:** Per-language volume uneven; Collection's translated slices carry MT artifacts — tier them separately in mixtures.
12. **Suitable for:** multilingual ✓✓, instruction tuning ✓✓, alignment ✓ (partial).
13. **Overlap:** Collection templates draw from xP3/FLAN-style sources — overlaps those.
14. **Usefulness:** 8/10
15. **Uniqueness:** 8/10 (Dataset tier)

---

## 6. Multilingual reasoning: Nemotron-PT-v2 multilingual slices ✅ (cross-ref)

Nemotron-Post-Training-Dataset-v2 (category 01) includes reasoning traces in ~5 non-English
languages 🟡 — currently one of the few open sources of *long-CoT in non-English*. Underexplored
area; see gap note.

---

## 7. Translation-pair tier 🟡

- **OPUS** (aggregate; mixed open licenses), **NLLB mined pairs** (CC-BY-NC for model, data terms vary 🔶), **FLORES-200** (CC BY-SA 4.0; EVAL ONLY), **WMT** yearly sets.
- **Tower/TowerBlocks (Unbabel)** 🔶 — translation-specialist SFT; check CC-BY-NC status.
- Value: still the backbone for explicit translation capability; mine OPUS selectively (quality varies wildly by sub-corpus).
- **Usefulness:** 6/10. **Uniqueness:** 6/10.

---

## Evals (hold out)

FLORES-200, Belebele, Global-MMLU / MMMLU, MGSM, XQuAD/TyDiQA, INCLUDE, MMLU-ProX, CulturalBench. Templated IFT collections (xP3/Aya Collection) sometimes contain these tasks' training splits — audit before mixing.

## Gap note

Two thin spots: (1) **non-English long-CoT reasoning** (only Nemotron-v2-class sources exist openly);
(2) **non-English agentic/tool data** (essentially nothing open). Both are high-leverage synthesis
targets: translate-then-verify pipelines over verified English reasoning sets, and non-English task
prompts over MCP environments.
