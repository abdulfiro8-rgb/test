# Category 06 — Browser Use / Web Agents

Web-navigation demonstrations and trajectories (DOM/AXTree/screenshot observation spaces).
Confidence legend in `01-reasoning.md`.

---

## 1. Explorer ✅ (existence)

1. **Name:** Explorer (web trajectory synthesis)
2. **Link:** arXiv:2502.11357 ("Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents"); HF release under authors' org 🔶
3. **Author / Organization:** OSU / Microsoft-affiliated authors 🔶 (verify)
4. **License:** 🔶 verify (paper-companion release)
5. **Dataset size:** ≈94K multimodal trajectories, 49K unique URLs, 720K screenshots, 33M web elements ✅ (per paper)
6. **Languages:** English
7. **Data type:** Exploration-derived task + step-level trajectories with screenshots and element annotations
8. **Intended purpose:** SFT for multimodal web agents
9. **Quality assessment:** Largest open web-trajectory set by a wide margin; synthetic-task realism is the open question; success-filtering methodology per paper.
10. **Why it is valuable:** Scale + multimodality (screenshots) + breadth of real sites; the current volume anchor for browser-use training.
11. **Possible weaknesses:** Model-generated tasks/labels; live-web snapshot decay (pages change); license/hosting must be verified before ingestion.
12. **Suitable for:** browser use ✓✓, agent trajectories ✓✓, computer use ✓ (partial transfer), tool use ✓.
13. **Overlap:** URL-level overlap with Mind2Web's site list plausible; methodology overlaps AgentTrek.
14. **Usefulness:** 9/10 (pending license check)
15. **Uniqueness:** 8/10

---

## 2. Mind2Web ✅

1. **Name:** Mind2Web (train split)
2. **Link:** https://huggingface.co/datasets/osunlp/Mind2Web
3. **Author / Organization:** OSU NLP (Yu Su's lab)
4. **License:** OPEN-RAIL-style / CC BY 4.0 🔶 (verify card — commonly cited as permissive-with-terms)
5. **Dataset size:** 2,350 human-demonstrated tasks over 137 real websites, 31 domains ✅
6. **Languages:** English
7. **Data type:** Human demonstrations: task → step-level element+action sequence with full HTML snapshots (+ screenshots via Multimodal-Mind2Web)
8. **Intended purpose:** Generalist web-agent training/eval; the field's canonical grounding set
9. **Quality assessment:** Very high (human demos, cleaned); small by modern standards.
10. **Why it is valuable:** Human (not synthetic) action distribution on real sites — the calibration standard for everything synthetic; HTML snapshots frozen (no live-web decay).
11. **Possible weaknesses:** Scale; 2023 site snapshots aging; test splits (cross-task/-website/-domain) widely used as evals — if you train on the train split, treat all Mind2Web evals as compromised and use Online-Mind2Web/WebArena for eval instead.
12. **Suitable for:** browser use ✓✓, agent trajectories ✓, computer use ✓ (grounding transfer).
13. **Overlap:** Inside ADP; seed for AgentTrek-style synthesis; Multimodal-Mind2Web is the same data re-rendered.
14. **Usefulness:** 8/10
15. **Uniqueness:** 8/10

---

## 3. NNetNav ✅

1. **Name:** NNetNav-6k / NNetNav-live (nnetnav-wa / nnetnav-live releases 🔶 exact names)
2. **Link:** arXiv:2410.02907; https://huggingface.co/stanfordnlp 🔶 (org page)
3. **Author / Organization:** Stanford NLP (Shikhar Murty, Chris Manning et al.)
4. **License:** MIT 🔶 (verify)
5. **Dataset size:** ≈6K WebArena-env trajectories + ≈10K demos on 15 live + 5 self-hosted sites ✅ (per paper)
6. **Languages:** English
7. **Data type:** Unsupervised exploration trajectories, hindsight-relabeled into instructions
8. **Intended purpose:** Training browser agents without human demos; Llama-tuned NNetNav agents beat zero-shot GPT-4 on WebArena at release
9. **Quality assessment:** Good; clever method; instruction quality depends on relabeler.
10. **Why it is valuable:** The reproducible recipe for *generating* browser data on any site matters more than the static dump — pipeline is open.
11. **Possible weaknesses:** Modest scale; site set small; relabeled instructions can be stilted.
12. **Suitable for:** browser use ✓, agent trajectories ✓, synthetic data ✓ (method).
13. **Overlap:** WebArena-env trajectories → decontaminate if evaluating on WebArena (env overlap ≈ train-on-eval-distribution).
14. **Usefulness:** 7/10
15. **Uniqueness:** 7/10

---

## 4. WebLINX 🟡

1. **Name:** WebLINX
2. **Link:** https://huggingface.co/datasets/McGill-NLP/weblinx
3. **Author / Organization:** McGill / Mila (+ ServiceNow)
4. **License:** CC BY-NC-SA 4.0 🟡 — **non-commercial**
5. **Dataset size:** 2,337 expert conversational demonstrations → ~100K instances, 155 real sites 🟡
6. **Languages:** English
7. **Data type:** *Conversational* web navigation (user–navigator dialog + actions + DOM/screenshots)
8. **Intended purpose:** Dialog-driven web assistance training/eval
9. **Quality assessment:** High (expert demonstrators, multi-modal logging).
10. **Why it is valuable:** The only sizable *conversational* (turn-taking) web-navigation set — matches copilot-style browsing products better than task-completion sets.
11. **Possible weaknesses:** NC license blocks commercial training; conversation style is scripted-expert.
12. **Suitable for:** browser use ✓, agent trajectories ✓ (license permitting).
13. **Overlap:** Minimal with task-completion sets.
14. **Usefulness:** 5/10 (license-capped; 8/10 research)
15. **Uniqueness:** 8/10

---

## 5. AgentTrek 🟡

1. **Name:** AgentTrek
2. **Link:** https://huggingface.co/datasets/xlangai/AgentTrek (ICLR 2025 paper) 🔶 exact repo name
3. **Author / Organization:** XLang Lab (HKU) + collaborators
4. **License:** Apache 2.0 🔶
5. **Dataset size:** ≈10.4K multi-step web trajectories synthesized by replaying web *tutorials* with a VLM agent 🟡
6. **Languages:** English
7. **Data type:** Tutorial-guided trajectories (text guidance → executed browser actions → verified)
8. **Intended purpose:** Web-agent SFT; also fed into AGUVIS stage-2
9. **Quality assessment:** Good — tutorial grounding gives realistic task intent; verification filters failures.
10. **Why it is valuable:** "Tutorials as free task specs" is a scalable, human-intent-aligned synthesis channel.
11. **Possible weaknesses:** Coverage limited to tutorial-documented tasks; moderate scale.
12. **Suitable for:** browser use ✓, agent trajectories ✓, computer use ✓ (partial), synthetic data ✓.
13. **Overlap:** Feeds AGUVIS (07); tutorial sources public.
14. **Usefulness:** 7/10
15. **Uniqueness:** 7/10

---

## 6. WebShop 🟡 (historical)

- **Link:** https://webshop-pnlp.github.io / Princeton NLP; MIT 🟡
- **Size:** 1.18M real products, 12K human instructions; environment + demos 🟡
- **Assessment:** Simplified e-commerce world; historically the RL web env; too toy for modern frontier training but still a clean RL sandbox.
- **Suitable for:** browser use ✓ (RL bring-up). **Usefulness:** 4/10. **Uniqueness:** 4/10.

---

## Environments & evals

- **Environments to generate data in:** WebArena / VisualWebArena (self-hostable, reproducible; Apache/MIT 🟡), BrowserGym+AgentLab (unified API), MiniWoB++ (primitives), AutoWebWorld (FSM-synthesized verifiable envs, arXiv:2602.14296 ✅ existence — post-2025, review).
- **Evals to hold out:** WebArena/VisualWebArena test tasks, WebVoyager (643 tasks ✅), Online-Mind2Web, Mind2Web test splits, GAIA web slice, BrowseComp, WebWalkerQA, Assistant-/Deep-Research-style browsing evals.
- **Contamination note:** any dataset generated *inside* WebArena (NNetNav-wa, WebRL data, etc.) compromises WebArena as an eval — keep your eval env disjoint from training envs.
