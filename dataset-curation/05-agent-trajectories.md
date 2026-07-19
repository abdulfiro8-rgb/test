# Category 05 — Agent Trajectories (multi-step agentic episodes)

Full episodes of agent interaction: SWE agents in repos, generic tool agents, CodeAct-style
code-as-action. Browser and GUI trajectories live in categories 06/07; MCP tool trajectories
(Toucan) in 04. Confidence legend in `01-reasoning.md`.

---

## 1. SWE-smith-trajectories ✅

1. **Name:** SWE-smith-trajectories
2. **Link:** https://huggingface.co/datasets/SWE-bench/SWE-smith-trajectories
3. **Author / Organization:** SWE-bench team (Princeton/Stanford)
4. **License:** MIT 🟡
5. **Dataset size:** 5,017 trajectories (SWE-agent scaffold, Claude 3.7 Sonnet policy, successful runs on SWE-smith tasks) ✅
6. **Languages:** English + Python
7. **Data type:** Full agent episodes: observation → thought → shell/edit action, executable environments
8. **Intended purpose:** SFT of SWE agents (produced SWE-agent-LM-32B, ~40% SWE-bench Verified at release) ✅
9. **Quality assessment:** Very high — success-filtered against real test suites; canonical scaffold format.
10. **Why it is valuable:** The reference open recipe for "expert trajectories on verified tasks"; environments are re-runnable so you can regenerate/expand with your own policy.
11. **Possible weaknesses:** Small; single scaffold + single teacher policy → format/style monoculture; Python-only.
12. **Suitable for:** agent trajectories ✓✓, coding ✓✓, tool use ✓, reasoning ✓.
13. **Overlap:** Task instances = SWE-smith (category 03); community expansions below regenerate on the same tasks — dedupe by instance ID.
14. **Usefulness:** 9/10
15. **Uniqueness:** 7/10

---

## 2. Community SWE-trajectory expansions (2025–2026) ✅ (existence) 🔶 (details)

Discovered this session; all need card-level license/size verification:

- **nvidia/Open-SWE-Traces** — 200K+ trajectories via SWE-agent + OpenHands scaffolds, synthesized with post-2025 frontier open models ✅ (per card blurb). Potentially the largest open SWE-trajectory set; **manual review priority #1**.
- **TIGER-Lab/SWE-Next-SFT-Trajectories** — companion to SWE-Next (arXiv:2603.20691) ✅; scalable real-world task mining.
- **Kwai-Klear/SWE-smith-mini_swe_agent_plus-trajectories-66k** — 66K trajectories on SWE-smith tasks with mini-swe-agent scaffold ✅ (existence).
- **nebius/SWE-rebench-openhands-trajectories** — OpenHands runs over SWE-rebench tasks ✅ (existence).
- **JetBrains-Research/agent-trajectories-swesmith-random-subset** — subset release for research ✅ (existence).

**Collective value:** scaffold diversity (SWE-agent vs OpenHands vs mini-swe-agent) is exactly what a robust agent needs; ingesting 2–3 scaffold styles measurably reduces format overfitting. **Usefulness (aggregate): 9/10. Uniqueness: 7/10.**

---

## 3. Agent Data Protocol (ADP) ✅

1. **Name:** Agent Data Protocol v1
2. **Link:** arXiv:2510.24702; https://github.com/ (OpenHands/neulab ecosystem 🔶 exact repo)
3. **Author / Organization:** CMU + OpenHands/All Hands AI collaborators 🟡
4. **License:** Apache 2.0 🔶 (protocol/code); underlying datasets keep own licenses
5. **Dataset size:** Unifies ~13 datasets → ≈1.3M standardized trajectories (AgentInstruct, CodeActInstruct, SWE-Gym, Mind2Web, Nebius/SWE-rebench, etc.) ✅ (concept) 🟡 (count)
6. **Languages:** English (mostly)
7. **Data type:** Standardized Trajectory objects: Actions (API / code / message) + Observations (text / web)
8. **Intended purpose:** One schema for cross-domain agent SFT; papers report sizable gains from unified multi-domain training
9. **Quality assessment:** Meta-resource — quality = union of sources; the normalization itself removes a real engineering barrier.
10. **Why it is valuable:** Solves the "every agent dataset has a different schema" problem; the right substrate for a serious agent-training pipeline.
11. **Possible weaknesses:** Inherits every source's license patchwork — per-source compliance still needed; normalization can lose scaffold-specific nuance.
12. **Suitable for:** agent trajectories ✓✓, tool use ✓, coding ✓, browser use ✓ (via Mind2Web-style sources), instruction tuning ✓.
13. **Overlap:** BY CONSTRUCTION overlaps everything it unifies — treat ADP as the ingestion layer, not an additional dataset.
14. **Usefulness:** 9/10 (as infrastructure)
15. **Uniqueness:** 8/10

---

## 4. SWE-Gym ✅ (existence)

1. **Name:** SWE-Gym
2. **Link:** https://github.com/SWE-Gym/SWE-Gym ; HF: SWE-Gym org
3. **Author / Organization:** UC Berkeley / UIUC authors (Pan et al.)
4. **License:** MIT 🟡
5. **Dataset size:** 2,438 real Python task instances with executable environments + ~491 OpenHands teacher trajectories 🟡
6. **Languages:** English + Python
7. **Data type:** Real (not synthetic-bug) GitHub issue tasks with pre-configured runtimes; trajectories
8. **Intended purpose:** Training environment (SFT + RL) for SWE agents; first open "gym" of real tasks
9. **Quality assessment:** High realism (organic issues); smaller scale than SWE-smith.
10. **Why it is valuable:** Organic-bug distribution complements SWE-smith's injected bugs; RL-ready environments.
11. **Possible weaknesses:** Scale; Python-only; env maintenance burden.
12. **Suitable for:** agent trajectories ✓, coding ✓, RL ✓.
13. **Overlap:** Repo overlap with SWE-bench sources — decontaminate against SWE-bench eval instances (documented procedure exists).
14. **Usefulness:** 8/10
15. **Uniqueness:** 6/10

---

## 5. CodeActInstruct 🟡

1. **Name:** CodeActInstruct
2. **Link:** https://huggingface.co/datasets/xingyaoww/code-act
3. **Author / Organization:** UIUC (Xingyao Wang et al. — OpenHands lineage)
4. **License:** Apache 2.0 🟡
5. **Dataset size:** ≈7K multi-turn interactions 🟡
6. **Languages:** English + Python
7. **Data type:** "Code as action" trajectories — agent emits executable Python instead of JSON tool calls, with interpreter feedback loops
8. **Intended purpose:** SFT for CodeAct-style agents
9. **Quality assessment:** Good; small; the *paradigm* (code-as-action) proved out and underpins OpenHands.
10. **Why it is valuable:** Teaches error-recovery-from-traceback patterns; complements JSON-FC data with a fundamentally different action space.
11. **Possible weaknesses:** Small; GPT-4-era teacher; superseded in scale by everything above.
12. **Suitable for:** agent trajectories ✓, tool use ✓, coding ✓.
13. **Overlap:** Included in ADP; conversation seeds from older instruct sets.
14. **Usefulness:** 6/10
15. **Uniqueness:** 6/10

---

## 6. AgentInstruct (AgentTuning) 🟡

1. **Name:** AgentInstruct (THUDM)
2. **Link:** https://huggingface.co/datasets/THUDM/AgentInstruct
3. **Author / Organization:** Tsinghua KEG (THUDM)
4. **License:** Apache 2.0 🔶
5. **Dataset size:** 1,866 verified trajectories across 6 environments (ALFWorld, WebShop, OS, DB, KG, Mind2Web) 🟡
6. **Languages:** English
7. **Data type:** GPT-4 trajectories with CoT, reward-filtered
8. **Intended purpose:** The original "agent SFT" set (AgentLM, 2023)
9. **Quality assessment:** Historically important; tiny and dated now. NOTE: do not confuse with Microsoft's *AgentInstruct* synthetic-instruction paper (different thing, largely unreleased 🟡).
10. **Why it is valuable:** Env diversity (DB/OS/KG rarely covered elsewhere); good ablation baseline.
11. **Possible weaknesses:** Scale; GPT-4-2023 style; some envs obsolete.
12. **Suitable for:** agent trajectories ✓ (supplementary).
13. **Overlap:** In ADP; WebShop/Mind2Web slices overlap browser-use sources.
14. **Usefulness:** 4/10
15. **Uniqueness:** 5/10

---

## Environments for generating your own trajectories (often better than static data)

- **OpenHands** (MIT) — scaffold + runtime; pairs with SWE-Gym/rebench.
- **SWE-ReX / SWE-agent** (MIT) — parallel sandboxed rollout infra.
- **τ²-bench** (Sierra; MIT 🟡) — dual-control user-simulation domains; generate on-policy conversations, hold out eval split.
- **BrowserGym / AgentLab** (ServiceNow; Apache 2.0 🟡) — unified web-env API for Mind2Web-style rollouts.
- **ALFWorld / ScienceWorld / TextWorld** (MIT-ish 🟡) — embodied/text worlds for generalization breadth.

**Recommendation:** For agentic data, prioritize *environments + regeneration* over static trajectory ingestion; static sets above then serve as seed/format references and cheap volume.

---

## Evals (hold out)

SWE-bench (all variants), TerminalBench, GAIA, AgentBench, OSWorld (see 07), WebArena (see 06), MCP-Universe, τ-bench/τ²-bench eval splits.
