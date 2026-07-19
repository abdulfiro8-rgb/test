# Category 08 — Science (Physics / Chemistry / Biology / Medicine)

Scientific pretraining corpora and science-reasoning post-training sets.
Confidence legend in `01-reasoning.md`.

---

## 1. MegaScience ✅ (existence)

1. **Name:** MegaScience (incl. TextbookReasoning component)
2. **Link:** https://huggingface.co/datasets/MegaScience/MegaScience 🔶 (verify exact card)
3. **Author / Organization:** SJTU / GAIR-adjacent authors 🔶 (verify)
4. **License:** 🔶 verify (textbook-derived content → provenance review is essential)
5. **Dataset size:** 1.25M instances across 7 disciplines; TextbookReasoning slice ≈650K questions from ~12K university textbooks ✅
6. **Languages:** English
7. **Data type:** Science questions + reasoning answers (short-to-medium CoT), textbook-extracted + refined
8. **Intended purpose:** Science-reasoning SFT; paper reports it outperforming official instruct recipes on science evals
9. **Quality assessment:** Promising; university-textbook grounding beats web-scraped science QA; answer verification is weaker than math (no symbolic checker for most).
10. **Why it is valuable:** Science is the thinnest high-quality post-training category — this is the largest serious open attempt.
11. **Possible weaknesses:** **Copyright provenance of textbook extractions needs review before commercial use**; discipline balance uneven; answers not fully verifiable.
12. **Suitable for:** science ✓✓, reasoning ✓, instruction tuning ✓.
13. **Overlap:** Some question-source overlap with exam-derived pools (GPQA-style sources) — decontaminate carefully.
14. **Usefulness:** 8/10 (pending provenance check)
15. **Uniqueness:** 8/10

---

## 2. allenai/peS2o 🟡

1. **Name:** peS2o (v2/v3)
2. **Link:** https://huggingface.co/datasets/allenai/peS2o
3. **Author / Organization:** Allen Institute for AI
4. **License:** ODC-BY 🟡 (derived from S2ORC; open-access papers)
5. **Dataset size:** ≈40–60B tokens of cleaned academic papers (version-dependent) 🟡
6. **Languages:** English
7. **Data type:** Full-text scientific papers, cleaned/normalized for LM pretraining
8. **Intended purpose:** Science pretraining (a Dolma component)
9. **Quality assessment:** High; standard, well-maintained.
10. **Why it is valuable:** The default open scientific-literature corpus; consistent formatting.
11. **Possible weaknesses:** Open-access skew (fields with strong OA culture over-represented); abstracts-vs-fulltext coverage varies.
12. **Suitable for:** science ✓✓ (pretrain), reasoning ✓ (indirect).
13. **Overlap:** Inside Dolma; overlaps The Pile's PubMed/arXiv slices and proprietary crawls of the same OA papers.
14. **Usefulness:** 8/10
15. **Uniqueness:** 6/10

---

## 3. SciRIFF 🟡

1. **Name:** SciRIFF
2. **Link:** https://huggingface.co/datasets/allenai/SciRIFF
3. **Author / Organization:** Ai2
4. **License:** ODC-BY 🔶
5. **Dataset size:** ≈137K instruction instances over 54 tasks grounded in scientific literature 🟡
6. **Languages:** English
7. **Data type:** Literature-grounded instructions: IE, QA, summarization, claim verification over paper text
8. **Intended purpose:** Scientific-literature-use SFT
9. **Quality assessment:** High (expert-designed tasks, derived from peer-reviewed NLP datasets).
10. **Why it is valuable:** Teaches *working with papers* (extraction, synthesis, citation) — a different skill than exam-style science QA; directly relevant to research-assistant products.
11. **Possible weaknesses:** Task formats academic; modest scale.
12. **Suitable for:** science ✓✓, instruction tuning ✓, reasoning ✓ (partial).
13. **Overlap:** Component tasks (Qasper, SciFact, etc.) appear in FLAN-style mixtures — dedupe.
14. **Usefulness:** 7/10
15. **Uniqueness:** 7/10

---

## 4. CAMEL science subsets 🟡

- **Link:** https://huggingface.co/camel-ai (physics/chemistry/biology)
- **Org:** CAMEL-AI. **License:** CC BY-NC 4.0 🟡 — **non-commercial**
- **Size:** 20K problem–solution pairs per discipline (25 topics × 25 subtopics × 32) ✅ (chemistry structure)
- **Assessment:** GPT-4-2023 synthetic; formulaic; NC license. Mostly superseded — use only for research-scale ablations.
- **Usefulness:** 3/10. **Uniqueness:** 3/10.

---

## 5. OpenThoughts3 science slice + Nemotron science splits ✅ (cross-ref)

The 100K science portion of OpenThoughts3-1.2M and the science/STEM splits of NVIDIA's
Nemotron post-training sets (categories 01) are currently among the *highest-quality
verified* science reasoning items available. If you ingest those parent sets, your science
coverage partially comes from there — account for it in mixture math.

---

## 6. Medical/bio QA tier 🟡

- **PubMedQA** (212K yes/no/maybe; MIT 🟡), **MedMCQA** (~194K Indian medical-exam MCQs; license 🔶), **MedQA/USMLE** (~12.7K; MIT 🔶), **BioASQ** (registration-gated 🟡).
- **Assessment:** Standard medical QA; watch eval overlap (MedQA test is a common benchmark). Domain-critical if medical capability is a goal; otherwise moderate priority.
- **Usefulness:** 6/10 (domain-dependent). **Uniqueness:** 5/10.

---

## 7. Chemistry/materials structured data (raw material, not instruction data) 🟡

- **USPTO reaction data** (public domain), **PubChem** (public domain-ish terms 🟡), **Materials Project** (CC BY 4.0 🟡), **protein/DNA corpora (UniProt, CC BY 4.0 🟡)**.
- Value: substrate for building tool-integrated science tasks (e.g., RDKit-verified chemistry problems — see "Training a Scientific Reasoning Model for Chemistry", arXiv:2506.17238 ✅ existence).
- **Usefulness:** 5/10 as-is; 8/10 as synthesis substrate. **Uniqueness:** 7/10.

---

## Evals (hold out)

GPQA(-Diamond), SciCode (338 subproblems ✅), ChemBench (~2,700 QA ✅), LAB-Bench, SciBench, MMLU science splits, OlympiadBench physics, HLE science items, ProtocolQA. GPQA contamination via exam-question pools is the top risk for science QA sets.

## Gap note

Science remains the **weakest category** in open post-training data: no science equivalent of
OpenMathReasoning exists (verified answers at scale). Highest-leverage build: tool-integrated,
programmatically-verified science tasks (units/symbolic checks via Pint/SymPy, RDKit for
chemistry, simulators for physics) seeded from peS2o + textbook-style questions.
