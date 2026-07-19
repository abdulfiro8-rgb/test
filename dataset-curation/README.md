# LLM Training Dataset Curation — Master Survey

**Goal:** the highest-quality open dataset portfolio for training a state-of-the-art
reasoning / coding / tool-use / agentic language model.

**Survey date:** 2026-07-19. Compiled from Hugging Face cards, GitHub repos, arXiv papers,
lab blogs, and benchmark sites; key claims verified against primary sources during the
research session. Optimized for completeness, correctness, reproducibility, licensing
awareness, and long-term usefulness — not speed.

## Confidence legend (used in every file)

| Mark | Meaning |
|---|---|
| ✅ | Verified against a primary source during this session |
| 🟡 | High-confidence prior knowledge — re-verify the exact card before ingesting |
| 🔶 | Uncertain — manual review required before any use |

**Nothing here is invented; every uncertain fact is explicitly marked.** Licenses in
particular MUST be re-checked on the live dataset card before training: cards change,
and several datasets carry teacher-model license pass-through clauses.

## Category index

| File | Category | Top pick |
|---|---|---|
| [01-reasoning.md](01-reasoning.md) | General reasoning / CoT traces | OpenThoughts3-1.2M |
| [02-mathematics.md](02-mathematics.md) | Mathematics (SFT/RL + pretrain) | OpenMathReasoning |
| [03-coding.md](03-coding.md) | Coding (pretrain + SFT + SWE tasks) | The Stack v2 / SWE-smith |
| [04-tool-use.md](04-tool-use.md) | Tool use / function calling | Toucan-1.5M |
| [05-agent-trajectories.md](05-agent-trajectories.md) | Agent trajectories | SWE-smith-trajectories (+ ADP) |
| [06-browser-use.md](06-browser-use.md) | Browser use / web agents | Explorer / Mind2Web |
| [07-computer-use.md](07-computer-use.md) | Computer use / GUI | AgentNet + GroundCUA |
| [08-science.md](08-science.md) | Science | MegaScience / peS2o |
| [09-multilingual.md](09-multilingual.md) | Multilingual | FineWeb2 / Aya |
| [10-alignment-preference.md](10-alignment-preference.md) | Alignment / preference / safety | HelpSteer3 |
| [11-instruction-tuning.md](11-instruction-tuning.md) | General instruction tuning | tulu-3-sft-mixture |
| [12-pretraining-synthetic.md](12-pretraining-synthetic.md) | Pretraining + synthetic | Nemotron-CC |

---

## Top 10 recommendations (portfolio view)

Chosen to maximize joint coverage, license safety, and marginal value — not just per-set quality.

1. **OpenThoughts3-1.2M** (Apache 2.0) — reasoning SFT backbone; best-documented recipe. [01]
2. **Toucan-1.5M** (Apache 2.0 🟡) — tool-agentic backbone; real MCP executions; the single biggest capability gap-filler for agentic training. [04]
3. **SWE-smith + trajectories + community expansions** (MIT) — agentic coding: tasks, environments, and trajectories with regeneration infrastructure. [03/05]
4. **nvidia/OpenMathReasoning** (CC BY 4.0) — math depth incl. tool-integrated reasoning. [02]
5. **Nemotron-CC (HQ)** (CC terms) — pretraining base with the best unique-token economics; pair with FineWeb2 for multilingual. [12/09]
6. **The Stack v2** (per-file licenses) — code pretraining with real provenance governance. [03]
7. **AgentNet + GroundCUA** (🔶 licenses) — the current open computer-use stack: human trajectories + human grounding. [07]
8. **HelpSteer3** (CC BY 4.0) — human preference data with a commercial-safe license; RM/DPO anchor. [10]
9. **tulu-3-sft-mixture → Dolci** (ODC-BY) — general SFT + full post-training recipe scaffolding to build your own mixture from. [11/01]
10. **WildChat-1M** (ODC-BY 🔶) — real-user prompt distribution; regenerate responses with your own models. [11]

**Runner-ups that just missed:** Nemotron-Post-Training family (scale + dual-mode, license pass-through caveat), Explorer (browser-use scale, pending license check), MegaScience (science, pending provenance check), FineWeb2 (counted via #5 pairing), rStar-Coder (verified tests → code RL).

---

## Newly discovered resources (2025–2026 era; found via this session's search)

- **Open-SWE-Traces** (NVIDIA) — 200K+ SWE trajectories; potentially largest open agentic-coding trajectory set. 🔶 review
- **SWE-Next + SFT trajectories** (TIGER-Lab; arXiv:2603.20691) 🔶 review
- **Kwai-Klear SWE-smith mini-swe-agent trajectories (66K)** 🔶
- **JetBrains-Research SWE-smith trajectory subset** 🔶
- **GroundCUA / GroundNext** (arXiv:2511.07332) — desktop grounding, human-annotated. 🔶 license
- **Agent Data Protocol (ADP)** (arXiv:2510.24702) — unified schema over ~13 agent datasets (~1.3M trajectories).
- **ToolMind** (arXiv:2511.15718) — reasoning-enhanced tool-use; check for open release. 🔶
- **Dolci** (Ai2, Olmo 3 post-training suite, Nov 2025).
- **MegaScience** — 1.25M science reasoning instances. 🔶 provenance
- **AutoWebWorld** (arXiv:2602.14296) — FSM-synthesized verifiable web environments. 🔶
- **Post-cutoff papers to track for data releases:** GUI-Libra (2602.22190), EvoCUA (2601.15876), DynaWeb (2601.22149), InnerZoom (2606.30084), Code2Doc (2512.18748).

---

## Potential duplicates / overlap clusters (dedupe before mixing)

1. **Common Crawl cluster:** FineWeb(-2) ≈ DCLM ≈ Nemotron-CC ≈ CulturaX ≈ HPLT ≈ MADLAD — same underlying pages; pick one backbone, MinHash-dedupe top-ups.
2. **NuminaMath prompt pool:** NuminaMath → OpenR1-Math-220k → Mixture-of-Thoughts → OpenThoughts3 (partial) → Big-Math → DeepScaleR/DAPO — one problem pool wearing five hats.
3. **R1/QwQ distillation cluster:** OpenThoughts*, OpenR1*, Nemotron-PT, SYNTHETIC-1/2, AM-1.4M, dolphin-r1 — shared prompts AND shared teacher style; near-dedup on prompts, diversify teachers deliberately.
4. **Aggregator-contains-source:** tulu-3-sft-mixture ⊇ {FLAN v2, OASST, WildChat, NuminaMath, Aya, CoCoNot}; Hermes-FC ⊇ Glaive-v2; AGUVIS ⊇ {AITW, Mind2Web, AndroidControl, AgentTrek…}; ADP ⊇ {AgentInstruct, CodeActInstruct, SWE-Gym, Mind2Web…}; Skywork-80K ⊇ {HelpSteer2, OffsetBias…}. **Never co-ingest aggregator + raw source.**
5. **SWE task mining:** SWE-smith / SWE-Gym / SWE-rebench / SWE-bench sources — overlapping GitHub repos; dedupe by repo+commit and decontaminate against SWE-bench eval instances.
6. **UltraFeedback** appears inside Tulu-3 prefs, Zephyr-era mixes, and many DPO sets.
7. **GUI grounding:** OS-Atlas ↔ UGround ↔ MultiUI/AutoGUI share crawl-derived UI sources.

---

## Resources requiring manual review before use

| Resource | What to verify |
|---|---|
| Toucan-1.5M | License on card (reported Apache 2.0); generator-model terms |
| Nemotron-PT v1/v2 | Qwen/DeepSeek license pass-through implications for YOUR model release |
| AgentNet, GroundCUA | License terms; commercial use |
| Explorer | Hosting location, license, screenshot copyright posture |
| MegaScience | Textbook-extraction copyright provenance |
| Open-SWE-Traces, SWE-Next, Kwai-66K, SWE-rebench-traj | License, size, quality filtering, scaffold formats |
| MegaMath, TxT360, Zyda-2, GneissWeb, Essential-Web | Exact license + ablation claims |
| The Stack v2 "permissive" subset | Your own license-compliance pass; opt-out list currency |
| WildChat / LMSYS-Chat-1M | Current license text; OpenAI-output provenance policy for responses |
| KodCode, WebLINX, PKU-SafeRLHF, BeaverTails, No Robots, NaturalReasoning, CAMEL, MathPile | **All NC-licensed** — confirm exclusion from commercial runs |
| Skywork-Reward-80K | License + residual contamination (v0.2 fixed known issues) |
| Arena preference releases | Per-release license variance |
| ToolMind, AutoWebWorld, GUI-Libra, EvoCUA | Whether data is actually released |

---

## Missing areas that still need data (gap analysis)

1. **Science with verifiable rewards** — no OpenMathReasoning-equivalent for physics/chem/bio. Build: SymPy/Pint/RDKit-verified problems seeded from peS2o. *(Biggest quality gap.)*
2. **Non-English reasoning & agentics** — long-CoT beyond English is nearly absent (only Nemotron-v2 slices); non-English tool/agent data essentially nonexistent. Build: translate-verify pipelines + non-English MCP tasks.
3. **Agentic safety** — AgentHarm-style *training* data (tool-use refusals, injection resistance, sandbox-escape refusals) barely exists openly. High product risk; build in-house.
4. **Long-horizon agent episodes** — open trajectories average <30 steps; day-scale tasks with checkpointing/memory are unrepresented.
5. **Multi-agent coordination** — inter-agent protocols, delegation, handoffs: no serious open dataset.
6. **Terminal/DevOps agentics beyond bug-fixing** — deployments, infra debugging, CI wrangling (TerminalBench is eval-only).
7. **Enterprise-app computer use** — open GUI data skews consumer software; SAP/Salesforce/ERP-class workflows missing (WorkArena is eval-scale).
8. **Genuinely hard held-out evals** — rolling/live eval refresh (LiveCodeBench-style) needed in every category; budget for building your own decontaminated eval snapshots.
9. **Human preference data at scale with commercial licenses** — HelpSteer3 is nearly alone; everything else is LLM-judge or NC.
10. **Long-context post-training** — open long-context SFT (100K+ token tasks with verifiable answers) remains thin (Longmino is pretraining-side).

---

## Suggested next steps

1. Resolve every 🔶 in the manual-review table (one person-day; mostly card reads).
2. Stand up ingestion through **ADP** (agents) and a MinHash/embedding dedup layer keyed on the overlap clusters above.
3. Run n-gram + embedding **decontamination** against the full eval list (each category file ends with its hold-out set).
4. Start the two highest-leverage **synthesis builds**: verified science (gap #1) and non-English reasoning (gap #2).
