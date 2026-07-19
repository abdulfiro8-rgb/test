# Category 12 — Pretraining Corpora & Synthetic Pretraining Data

General web-scale pretraining bases and synthetic pretraining/mid-training corpora.
Domain corpora live in their categories (math 02, code 03, science 08, multilingual 09).
Confidence legend in `01-reasoning.md`.

---

## 1. Nemotron-CC (+ HQ subset) ✅

1. **Name:** Nemotron-CC
2. **Link:** https://data.commoncrawl.org (hosted via Common Crawl) + https://huggingface.co/datasets/nvidia (cards); paper arXiv:2412.02595
3. **Author / Organization:** NVIDIA
4. **License:** Released under Common Crawl terms of use ✅
5. **Dataset size:** 6.3T tokens total — 4.4T unique deduped; includes 1.9T-class synthetic rephrased portion 🟡; HQ subset ≈1.1T 🟡
6. **Languages:** English
7. **Data type:** Refined Common Crawl + model-rephrased synthetic variants of high-quality documents
8. **Intended purpose:** Long-horizon (15T+) pretraining without repetition starvation
9. **Quality assessment:** Ablation-verified: Nemotron-CC-HQ beats DCLM and FineWeb-Edu (+5.6 MMLU vs DCLM at 8B scale) ✅; ~4× more unique tokens than DCLM/FineWeb-Edu ✅
10. **Why it is valuable:** Best unique-token economics of the open corpora — the right base when training beyond ~10T tokens; classifier ensemble + rephrasing pipeline documented.
11. **Possible weaknesses:** English-only; rephrased slice inherits generator (2024-era) model style; CC terms ≠ copyright clearance (standard caveat).
12. **Suitable for:** synthetic data ✓ (rephrase paradigm), all downstream capabilities indirectly.
13. **Overlap:** Same CC snapshots as FineWeb/DCLM — choose ONE primary CC base, top-up with others' unique remainders. **Check for Nemotron-CC-v2** (2025 update with additional synthesis/translations 🔶).
14. **Usefulness:** 10/10 (for large-budget pretraining)
15. **Uniqueness:** 8/10

---

## 2. DCLM-Baseline 🟡

- **Link:** https://huggingface.co/datasets/mlfoundations/dclm-baseline-1.0
- **Org:** DataComp-LM consortium (UW/Apple/TRI et al.). **License:** CC BY 4.0 🟡
- **Size:** ≈3.8T total / ≈1.0T unique tokens ✅ (uniqueness per Nemotron-CC analysis)
- **Assessment:** fastText-classifier-filtered CC; the 2024 quality standard; benchmark-adjacent filtering (classifier trained toward instruction-like text) inflates some evals — known critique 🟡.
- **Value/Weakness:** Excellent quality-per-token; high internal fuzzy-duplication (~80%) ✅; English-only.
- **Suitable for:** pretraining base. **Overlap:** CC. **Usefulness:** 8/10. **Uniqueness:** 5/10.

---

## 3. FineWeb / FineWeb-Edu ✅

- **Links:** https://huggingface.co/datasets/HuggingFaceFW/fineweb ; .../fineweb-edu
- **Org:** Hugging Face. **License:** ODC-BY ✅
- **Size:** FineWeb ≈15T+ tokens (updated snapshots push higher 🟡); FineWeb-Edu ≈1.3T ✅ (0.2T unique ✅)
- **Assessment:** Most transparent pipeline (datatrove + full ablation blog); Edu classifier became the field's template for quality scoring.
- **Value:** Reproducibility + tooling; FineWeb2 extends multilingually (category 09).
- **Weakness:** Edu filter narrows style diversity (textbook-ish skew); uniqueness economics worse than Nemotron-CC for very long runs.
- **Suitable for:** pretraining base; annealing (Edu). **Usefulness:** 8/10. **Uniqueness:** 5/10.

---

## 4. Dolma 3 ✅ (existence)

1. **Name:** Dolma 3 (+ Dolma 3 Mix / Longmino long-context mix)
2. **Link:** https://huggingface.co/datasets/allenai (Dolma 3 cards); https://allenai.org/blog/olmo3
3. **Author / Organization:** Ai2
4. **License:** ODC-BY ✅ (Dolma family)
5. **Dataset size:** Multi-trillion-token pool; Longmino: ~50B training tokens from a 639B-token long-document pool ✅; exact total-mix numbers on cards 🔶
6. **Languages:** English-dominant
7. **Data type:** Web + code + papers + books + curated long-context mix
8. **Intended purpose:** Olmo 3 pretraining (fully open model-flow)
9. **Quality assessment:** High; every pipeline stage released and inspectable — unique auditability.
10. **Why it is valuable:** If reproducibility/auditability is a hard requirement, Dolma 3 + Olmo 3 is the only complete open reference at quality; long-context mix (Longmino) is a rare open resource.
11. **Possible weaknesses:** Raw benchmark-quality-per-token historically slightly behind DCLM/Nemotron-CC-HQ class (verify Dolma 3 ablations 🔶).
12. **Suitable for:** pretraining; long-context training ✓✓.
13. **Overlap:** Contains peS2o, Stack-derived code, CC — overlaps everything by construction.
14. **Usefulness:** 8/10
15. **Uniqueness:** 7/10 (Longmino + auditability)

---

## 5. Common Pile v0.1 🟡

1. **Name:** Common Pile
2. **Link:** https://huggingface.co/common-pile
3. **Author / Organization:** EleutherAI + University of Toronto + collaborators (with Ai2 links) 🟡
4. **License:** Openly-licensed / public-domain sources only (per-source open licenses) 🟡
5. **Dataset size:** ≈8TB text (≈1–2T tokens class) 🟡; Comma models trained on it validate quality
6. **Languages:** English-dominant
7. **Data type:** Public-domain + verifiably-open-licensed text (gov docs, PD books, permissive code, OA papers…)
8. **Intended purpose:** Copyright-clean(er) pretraining
9. **Quality assessment:** Good given the constraint; naturally behind CC-derived corpora on raw benchmarks per size.
10. **Why it is valuable:** The serious option for a **license-clean training story** — increasingly relevant legally/commercially; also ideal for public-release synthetic-data seeding.
11. **Possible weaknesses:** Domain skew (old books, gov text); smaller; license *detection* is still heuristic at margins.
12. **Suitable for:** pretraining (compliance-priority), synthetic seeding ✓.
13. **Overlap:** Project Gutenberg/OA overlaps other corpora's clean slices.
14. **Usefulness:** 7/10 (mission-dependent: 9/10 if legal-clean is required)
15. **Uniqueness:** 8/10

---

## 6. Synthetic pretraining: Cosmopedia v2 / rephrasing corpora 🟡

- **Cosmopedia v2** (HuggingFaceTB; Apache 2.0 🟡): ≈39M synthetic textbook/story/article docs ≈28B tokens 🟡; the open reference for Phi-style synthetic pretraining. Generator: Mixtral-era → dated style; regenerate with modern models for frontier use.
- **Nemotron-CC synthetic slice** (above) — rephrase-not-generate paradigm; better factual grounding than free generation.
- **Assessment:** For 2026-frontier synthetic pretraining you will likely *generate your own* with current models; these serve as recipe references and ablation baselines.
- **Usefulness:** 6/10. **Uniqueness:** 5/10.

---

## 7. Volume top-ups & specialty (briefly noted)

- **TxT360** (LLM360; ≈15T tokens; globally deduped CC + 14 curated sources; ODC-BY 🔶) — good dedup story; verify ablations.
- **Zyda-2** (Zyphra; ≈5T tokens; ODC-BY 🔶) — cross-dedup of FineWeb-Edu/DCLM/Zyda/Dolma with model-based filtering.
- **GneissWeb** (IBM; ≈10T tokens 🔶) — verify release completeness.
- **Essential-Web v1** (Essential AI; ≈24T tokens with 12-field taxonomy labels 🔶) — the taxonomy labels enable cheap domain-mix engineering; verify license.
- **RedPajama-v2** (≈30T raw with quality signals; Apache-2.0-tooling, data under CC terms 🟡) — raw material, needs your own filtering.
- **The Pile** (825GB; MIT-labeled but contains contested material — Books3 litigation history ✅) — historical only; do not use for new commercial runs without component-level filtering.
- **Books:** Project Gutenberg (PD ✅); Institutional Books / Harvard Library PD collection 🔶 (≈1M scanned books class) — verify release state.
- **Long-context:** Dolma 3 Longmino ✅; long-doc slices of CC (custom extraction).

---

## Cross-corpus strategy notes

1. **Pick one CC backbone** (Nemotron-CC for long runs; DCLM or FineWeb for shorter/replicable runs), then **top-up unique tokens** from the others after MinHash cross-dedup — naive unioning double-counts the same CC pages.
2. **Annealing tier:** FineWeb-Edu-class + FineMath + code-annealing + synthetic textbooks in the final 5–10% of tokens — consistently validated pattern (SmolLM2/3, Olmo 2/3 🟡).
3. **Contamination:** run benchmark n-gram/embedding decontamination on EVERY corpus including "clean" ones — CC-derived corpora all contain benchmark test sets in the wild ✅ (widely documented).
