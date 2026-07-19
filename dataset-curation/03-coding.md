# Category 03 — Coding

Split into (A) pretraining code corpora, (B) code SFT / reasoning, (C) software-engineering
task instances (agentic SWE data is cross-referenced with category 05).
Confidence legend in `01-reasoning.md`.

---

## A. Pretraining corpora

### 1. bigcode/the-stack-v2 ✅

1. **Name:** The Stack v2
2. **Link:** https://huggingface.co/datasets/bigcode/the-stack-v2
3. **Author / Organization:** BigCode (Hugging Face + ServiceNow) with Software Heritage
4. **License:** No single license — per-file upstream licenses; access under Software Heritage/BigCode terms; HF lists "other" ✅. Permissively-licensed subsets available (`the-stack-v2-train-full-ids` etc.)
5. **Dataset size:** 619 programming languages; full ~67TB-class archive; StarCoder2 training subset ≈900B+ tokens (3.3–4.3T tokens trained with repetition) ✅
6. **Languages:** Code (619 langs) + English docs/comments
7. **Data type:** Source files, PRs, issues, Kaggle/Jupyter notebooks, docs
8. **Intended purpose:** Code pretraining
9. **Quality assessment:** The reference open code corpus; careful license detection, opt-out honored, near-dedup done. Distributed as SWH IDs (you download content yourself) — engineering overhead.
10. **Why it is valuable:** Only web-scale code corpus with serious license provenance + opt-out governance; PR/issue data is valuable for SWE-agent pretraining signal.
11. **Possible weaknesses:** ID-based distribution is heavy lifting; 2024 snapshot (staleness for fast-moving ecosystems); "permissive" detection is heuristic — your own compliance pass still required.
12. **Suitable for:** coding ✓✓ (pretraining), agent trajectories (raw material) ✓, tool use ✗ directly.
13. **Overlap:** Supersedes The Stack v1, overlaps StarCoder data, CodeParrot, GitHub-code datasets; every open code corpus overlaps it.
14. **Usefulness:** 10/10 (pretraining)
15. **Uniqueness:** 9/10

### 2. OpenCoder corpora (opc-fineweb-code / annealing / SFT) 🟡

- **Link:** https://huggingface.co/OpenCoder-LLM (RefineCode pipeline)
- **Org:** INF + M-A-P (OpenCoder project)
- **License:** 🔶 mixed — pipeline/code MIT-style; data cards vary; verify each split
- **Size:** RefineCode ≈960B tokens (607 languages) 🟡; plus annealing corpus and 2-stage SFT sets (opc-sft-stage1/2, ~4.2M+ samples combined 🔶)
- **Purpose/Assessment:** Fully documented alternative pretraining pipeline with 130+ language-specific filtering rules; the paper's transparency makes it a strong reference even if you use Stack-v2 as the base.
- **Suitable for:** coding ✓ (pretrain + SFT). **Overlap:** GitHub-derived → overlaps Stack v1/v2 heavily. **Usefulness:** 7/10. **Uniqueness:** 6/10.

---

## B. Code SFT / code reasoning

### 3. nvidia/OpenCodeReasoning (+ OCR-2) 🟡

1. **Name:** OpenCodeReasoning / OpenCodeReasoning-2
2. **Link:** https://huggingface.co/datasets/nvidia/OpenCodeReasoning
3. **Author / Organization:** NVIDIA
4. **License:** CC BY 4.0 🟡
5. **Dataset size:** ≈735K Python competitive-programming samples with R1 traces (v1); OCR-2 ≈1.4M+ across Python/C++ 🟡
6. **Languages:** English + code (Python, C++ in v2)
7. **Data type:** Competitive programming problems + long reasoning traces + solutions
8. **Intended purpose:** Code-reasoning SFT
9. **Quality assessment:** High; execution-based filtering on much of it; standard component in 2025 SOTA recipes.
10. **Why it is valuable:** Largest permissively-licensed code-reasoning set; competitive-programming rigor.
11. **Possible weaknesses:** Competitive-programming distribution ≠ real-world SWE; Python-heavy; teacher-style lock-in.
12. **Suitable for:** coding ✓✓, reasoning ✓, instruction tuning ✓, synthetic data ✓.
13. **Overlap:** Problem sources (CodeContests, TACO, APPS, CodeForces) shared with OpenThoughts3 code slice, rStar-Coder, KodCode.
14. **Usefulness:** 9/10
15. **Uniqueness:** 6/10

### 4. microsoft/rStar-Coder 🟡

1. **Name:** rStar-Coder
2. **Link:** https://huggingface.co/datasets/microsoft/rStar-Coder
3. **Author / Organization:** Microsoft Research
4. **License:** CC BY 4.0 🔶 (verify card)
5. **Dataset size:** ≈418K verified competitive problems + ≈580K long-reasoning solutions with mutually-verified test cases 🟡
6. **Languages:** English + code
7. **Data type:** Problems, solutions, *large-scale generated+verified test inputs/outputs*
8. **Intended purpose:** Code reasoning SFT + verifiable RL (tests enable reward computation)
9. **Quality assessment:** Very high — the test-case synthesis/verification method is the differentiator; boosted 7B models dramatically in the paper.
10. **Why it is valuable:** Verified test suites make it dual-use for RLVR on code, which most code SFT sets can't do.
11. **Possible weaknesses:** Competitive-programming skew; verify redistribution terms of underlying problem statements.
12. **Suitable for:** coding ✓✓, reasoning ✓, synthetic data ✓, RL ✓.
13. **Overlap:** Seed problems overlap OpenCodeReasoning/TACO/CodeContests.
14. **Usefulness:** 9/10
15. **Uniqueness:** 8/10

### 5. KodCode-V1 ✅ (existence) 

1. **Name:** KodCode-V1
2. **Link:** https://huggingface.co/datasets/KodCode/KodCode-V1
3. **Author / Organization:** KodCode team (UW/Microsoft-affiliated authors) 🔶
4. **License:** CC BY-NC 4.0 🟡 — **non-commercial; check before commercial use**
5. **Dataset size:** ≈447K samples, 12 subsets (basic→interview→competition), each with question + solution + unit tests ✅ (12-subset structure)
6. **Languages:** English + Python
7. **Data type:** Fully synthetic coding tasks with verifiable unit tests
8. **Intended purpose:** Code SFT + verifiable RL
9. **Quality assessment:** High engineering quality (self-verification loop); "fully synthetic with tests" is a clean design.
10. **Why it is valuable:** Test-verified diversity across difficulty tiers; good RL substrate.
11. **Possible weaknesses:** NC license; synthetic-only distribution; Python-only.
12. **Suitable for:** coding ✓, RL ✓, synthetic data ✓ (license permitting).
13. **Overlap:** Conceptual overlap with rStar-Coder (both verified-test synthetic); prompt seeds differ.
14. **Usefulness:** 6/10 (license-capped)
15. **Uniqueness:** 6/10

### 6. Historical SFT tier (briefly noted) 🟡

- **Magicoder OSS-Instruct-75K** (MIT-ish 🔶) — seeded instructions from real OSS snippets; influential recipe, small today.
- **bigcode/self-oss-instruct-sc2-exec-filter-50k** — execution-filtered, permissive; clean but small.
- **CommitPackFT** (~2GB, 277 languages, permissive 🟡) — real commit-message→diff pairs; still uniquely useful for edit/diff-format training.
- **Evol-Instruct-Code / WizardCoder data** — ChatGPT-derived, ToS ambiguity, superseded. Skip for a clean pipeline.

---

## C. Software-engineering task instances (see also 05-agent-trajectories)

### 7. SWE-bench / SWE-smith family ✅

1. **Name:** SWE-smith (+ SWE-smith-trajectories); SWE-bench (+ Verified/Multimodal/Multilingual)
2. **Link:** https://huggingface.co/datasets/SWE-bench/SWE-smith ; https://huggingface.co/datasets/SWE-bench/SWE-smith-trajectories
3. **Author / Organization:** SWE-bench team (Princeton/Stanford; John Yang et al.)
4. **License:** MIT 🟡 (SWE-smith); SWE-bench itself MIT 🟡 (instances reference upstream repos with own licenses)
5. **Dataset size:** SWE-smith: 50,137 task instances from 128 repos ✅; trajectories: 5,017 expert Claude-3.7-generated agent runs ✅
6. **Languages:** English + Python (SWE-bench Multilingual extends: ~9 languages 🔶)
7. **Data type:** Executable bug-fix task instances (repo snapshot + failing tests) and full agent trajectories
8. **Intended purpose:** Training SWE agents (SWE-agent-LM-32B recipe); SWE-bench itself is THE eval — keep held out
9. **Quality assessment:** Very high; execution-validated environments; the infrastructure (task synthesis from any repo) matters as much as the data.
10. **Why it is valuable:** The canonical open pipeline for scaling real-repo agentic training data; MIT license; active ecosystem (many labs publish trajectory sets on top of it — see 05).
11. **Possible weaknesses:** Python-centric; synthetic bug injection distribution differs from organic bugs; Claude-generated trajectories carry that model's style/tool conventions.
12. **Suitable for:** coding ✓✓, agent trajectories ✓✓, tool use ✓, reasoning ✓, RL ✓ (verifiable tests).
13. **Overlap:** SWE-Gym (2,438 real Python instances, MIT 🟡), SWE-rebench (nebius, 21K+ auto-mined tasks 🟡), R2E-Gym 🔶 — all mine GitHub; instance-level overlap is real, dedupe by repo+commit.
14. **Usefulness:** 10/10 (for agentic coding)
15. **Uniqueness:** 8/10

### 8. nebius/SWE-rebench (+ trajectories) ✅ (existence)

- **Link:** https://huggingface.co/datasets/nebius/SWE-rebench ; .../SWE-rebench-openhands-trajectories
- **Org:** Nebius. **License:** CC BY 4.0 🔶 (verify both cards)
- **Size:** 21K+ continuously-refreshed real-repo task instances 🟡; OpenHands trajectory companion set (size 🔶)
- **Assessment/Value:** Continuous refresh reduces contamination decay — useful both as train pool and as decontaminated eval snapshots.
- **Suitable for:** coding ✓, agents ✓, RL ✓. **Overlap:** GitHub-mined → overlaps SWE-smith/Gym instances. **Usefulness:** 8/10. **Uniqueness:** 7/10.

---

## Hold-out evals (never train on)

SWE-bench (Lite/Verified/Full/Multimodal), LiveCodeBench (rolling windows), HumanEval(+), MBPP(+), BigCodeBench, Aider Polyglot, Codeforces ratings post-cutoff, TerminalBench. LiveCodeBench/SWE-bench contamination via problem-source overlap (CodeForces, GitHub) is the top decontamination priority for every set above.
