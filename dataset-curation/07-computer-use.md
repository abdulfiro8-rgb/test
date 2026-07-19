# Category 07 — Computer Use (Desktop / GUI / Mobile)

GUI grounding corpora (screenshot → element/coordinate) and desktop/mobile interaction
trajectories. Confidence legend in `01-reasoning.md`.

---

## 1. AgentNet (OpenCUA) ✅

1. **Name:** AgentNet
2. **Link:** https://huggingface.co/xlangai (OpenCUA project; AgentNet dataset card) 🔶 exact card
3. **Author / Organization:** XLang Lab (HKU) + collaborators; NeurIPS 2025 Spotlight ✅
4. **License:** 🔶 verify (research release; check card)
5. **Dataset size:** 22,625 human desktop trajectories, avg 18.6 steps; 140+ apps, 190+ websites; Windows ≈12K / macOS ≈5K / Ubuntu ≈5K ✅
6. **Languages:** English
7. **Data type:** Screen-recorded human computer-use trajectories with reflective long-CoT annotations per step
8. **Intended purpose:** Training native computer-use agents (OpenCUA models)
9. **Quality assessment:** Very high — real human demonstrations across 3 OSes is unmatched; CoT augmentation adds reasoning supervision.
10. **Why it is valuable:** First large *open, human, cross-OS desktop* trajectory set; the collection tool (AgentNetTool) is released, so the pipeline is extensible.
11. **Possible weaknesses:** App/website mix skews to popular consumer software; step-level CoT is model-augmented (not human); license terms need confirmation before commercial use.
12. **Suitable for:** computer use ✓✓, agent trajectories ✓✓, browser use ✓ (in-desktop browsing), tool use ✓.
13. **Overlap:** Websites overlap browser-use sets at the domain level; otherwise novel.
14. **Usefulness:** 9/10
15. **Uniqueness:** 9/10

---

## 2. GroundCUA / GroundNext ✅

1. **Name:** GroundCUA
2. **Link:** https://huggingface.co/papers/2511.07332 ("Grounding Computer Use Agents on Human Demonstrations") + HF dataset release 🔶 exact card
3. **Author / Organization:** paper authors (ServiceNow/academic collab 🔶 — verify)
4. **License:** 🔶 verify
5. **Dataset size:** 56K desktop screenshots, 3.56M annotated UI elements, ~700K instruction pairs ✅
6. **Languages:** English
7. **Data type:** Human-demonstrated desktop *grounding* data (instruction → element/coordinate), not full trajectories
8. **Intended purpose:** Training grounding models (GroundNext 3B/7B, SOTA grounding at release) ✅
9. **Quality assessment:** Very high — human-verified element annotation at density (63 elements/screenshot avg) far above synthetic sets.
10. **Why it is valuable:** Grounding is the bottleneck skill for computer use; this is the best open *desktop* grounding supply (most prior data was web/mobile).
11. **Possible weaknesses:** Grounding-only (pair with trajectories); desktop app distribution finite.
12. **Suitable for:** computer use ✓✓, browser use ✓ (transfer), agent trajectories ✗ (not episodic).
13. **Overlap:** Complements (not duplicates) AgentNet; conceptual overlap with OS-Atlas/UGround corpora.
14. **Usefulness:** 9/10
15. **Uniqueness:** 9/10

---

## 3. OS-Atlas grounding corpus ✅ (existence)

1. **Name:** OS-Atlas data (13M elements)
2. **Link:** https://huggingface.co/OS-Copilot ; arXiv:2410.23218 (ICLR 2025) ✅
3. **Author / Organization:** OS-Copilot team (Shanghai AI Lab + HKU et al.)
4. **License:** Apache 2.0 🔶 (verify per-split; sources vary)
5. **Dataset size:** ≈13M UI elements over ≈2.3M screenshots, spanning web + desktop (Win/mac/Linux) + mobile 🟡
6. **Languages:** English (+ some multilingual UI text)
7. **Data type:** Cross-platform GUI grounding (screenshot → element bbox/description); synthesized + harvested
8. **Intended purpose:** Foundation "action model" pretraining for GUI grounding
9. **Quality assessment:** High scale, mixed precision (auto-harvested annotations noisier than GroundCUA's human ones).
10. **Why it is valuable:** The volume anchor for grounding pretraining before fine-tuning on human sets.
11. **Possible weaknesses:** Annotation noise; aggregated upstream sources have heterogeneous licenses.
12. **Suitable for:** computer use ✓✓ (grounding pretrain), browser use ✓.
13. **Overlap:** Aggregates/overlaps SeeClick data, AITW-derived, web-crawled UI corpora; overlaps UGround's Web-Hybrid.
14. **Usefulness:** 8/10
15. **Uniqueness:** 6/10

---

## 4. AGUVIS collection 🟡

1. **Name:** AGUVIS (stage 1 grounding + stage 2 planning/reasoning)
2. **Link:** https://huggingface.co/collections/xlangai (aguvis) 🔶
3. **Author / Organization:** XLang Lab + Salesforce
4. **License:** Apache 2.0 🔶
5. **Dataset size:** ≈1M grounding samples (stage 1) + ~35K reasoning-annotated trajectories (stage 2) 🟡
6. **Languages:** English
7. **Data type:** Unified pure-vision GUI data (pyautogui-style action space), inner-monologue augmented
8. **Intended purpose:** Train screenshot-only (no AXTree) GUI agents
9. **Quality assessment:** Good; the unification into one action space is the contribution; underlying data is aggregated from public sets.
10. **Why it is valuable:** Ready-made "one action space" normalization — like ADP but for GUI; saves substantial engineering.
11. **Possible weaknesses:** Aggregation → inherits upstream licenses/noise; superseded partially by OpenCUA stack.
12. **Suitable for:** computer use ✓✓, browser use ✓, agent trajectories ✓.
13. **Overlap:** HIGH — contains normalized AITW, Mind2Web, AMEX, AndroidControl, GUIAct, AgentTrek, etc. Never co-ingest raw + AGUVIS without dedup.
14. **Usefulness:** 8/10
15. **Uniqueness:** 5/10 (aggregation)

---

## 5. UGround / Web-Hybrid 🟡

- **Link:** https://huggingface.co/osunlp (UGround) ; arXiv 2410.05243 🟡
- **Org:** OSU NLP. **License:** Apache 2.0 🔶
- **Size:** ≈10M elements / 1.3M screenshots, web-synthesized 🟡
- **Assessment:** Strong web-based grounding pretrain corpus behind the UGround model; overlaps OS-Atlas conceptually.
- **Suitable for:** computer use ✓ (grounding). **Usefulness:** 7/10. **Uniqueness:** 5/10.

---

## 6. Mobile: AITW / AndroidControl / AMEX / GUI-Odyssey 🟡

- **AITW (Android in the Wild)** — Google; ≈715K episodes / 5.7M screens; Apache 2.0 🟡. Huge but noisy labels, 2023 UI era.
- **AndroidControl** — Google; ≈15K human demos with high/low-level instructions; Apache 2.0 🔶. Best-quality mobile demos.
- **AMEX** — ≈104K screenshots, dense element annotation 🟡.
- **GUI-Odyssey** — cross-app mobile navigation ≈7.7K episodes 🟡.
- **Assessment:** Mobile transfers partially to desktop grounding; include if mobile is a product target. **Usefulness:** 6/10 aggregate. **Uniqueness:** 5/10.

---

## 7. MultiUI & AutoGUI ✅ (existence) 🔶 (details)

- **MultiUI:** 7.3M multimodal GUI instruction samples from 1M websites ✅ (count via survey); web-UI understanding focus.
- **AutoGUI:** ≈702K auto-labeled functionality-grounding pairs ✅ (count via survey).
- Both need license verification; useful as grounding-pretrain volume. **Usefulness:** 6/10. **Uniqueness:** 5/10.

---

## Environments & evals

- **Environments:** OSWorld (369-task Ubuntu/Win env — also generates training data via OSWorld-style task synthesis), WindowsAgentArena, AndroidWorld, Docker-based desktop stacks (e.g., anthropics/computer-use reference env 🟡).
- **Evals to hold out:** OSWorld(-Verified), ScreenSpot v2/Pro, WindowsAgentArena, AndroidWorld, OSUniverse, WebArena-desktop hybrids. ScreenSpot family is grounding-eval — decontaminate grounding corpora against its screenshots.
- **Post-cutoff items surfaced in search (review):** GUI-Libra (arXiv:2602.22190), EvoCUA (arXiv:2601.15876), InnerZoom (arXiv:2606.30084) — check for accompanying data releases. 🔶
