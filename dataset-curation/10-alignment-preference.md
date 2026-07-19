# Category 10 — Alignment, Preference & Safety

Preference pairs for DPO/RM training, safety/moderation data, red-teaming.
Confidence legend in `01-reasoning.md`.

---

## 1. HelpSteer3 (+ HelpSteer2) 🟡

1. **Name:** HelpSteer3 / HelpSteer2
2. **Link:** https://huggingface.co/datasets/nvidia/HelpSteer3
3. **Author / Organization:** NVIDIA (with Scale AI annotation)
4. **License:** CC BY 4.0 ✅ (family license confirmed for HelpSteer1/2; HS3 verify card 🟡)
5. **Dataset size:** HS3: ≈40K+ preference samples spanning general/STEM/code/multilingual; HS2: 21K attribute-scored samples 🟡
6. **Languages:** English + multilingual slice (HS3)
7. **Data type:** Human preference annotations (HS3) / Likert attribute scores: helpfulness, correctness, coherence, complexity, verbosity (HS2)
8. **Intended purpose:** Reward-model training (Nemotron reward models topped RewardBench with this family)
9. **Quality assessment:** Very high — professional annotation, published inter-annotator stats, permissive license. The cleanest open human-preference source.
10. **Why it is valuable:** Genuinely human (not LLM-judge) preferences with commercial-safe license — rare combination; attribute decomposition (HS2) supports steerable RMs.
11. **Possible weaknesses:** Scale modest vs synthetic preference sets; response distribution from a limited model pool.
12. **Suitable for:** alignment ✓✓, instruction tuning ✓ (via RM/DPO), multilingual ✓ (slice).
13. **Overlap:** Prompts partially sourced from ShareGPT/WildChat-style pools — check against your SFT prompt sets.
14. **Usefulness:** 9/10
15. **Uniqueness:** 8/10

---

## 2. Tülu 3 preference mixtures (allenai) 🟡

1. **Name:** llama-3.1-tulu-3-*-preference-mixture (8B/70B variants, plus olmo-2 successors)
2. **Link:** https://huggingface.co/datasets/allenai/llama-3.1-tulu-3-8b-preference-mixture
3. **Author / Organization:** Ai2
4. **License:** ODC-BY 🟡
5. **Dataset size:** ≈270–380K preference pairs per mixture 🟡
6. **Languages:** English (mostly)
7. **Data type:** On-policy + off-policy pairs; LLM-judge (GPT-4o-class) labels over multi-model completions
8. **Intended purpose:** DPO stage of the Tülu 3 recipe (fully documented)
9. **Quality assessment:** High; the best-*documented* preference recipe (per-source ablations in the paper).
10. **Why it is valuable:** Proven, reproducible, permissive; pairs naturally with tulu-3-sft-mixture (category 11).
11. **Possible weaknesses:** LLM-judge labels inherit judge biases (length, style); tuned for Llama-3.1 policy models.
12. **Suitable for:** alignment ✓✓, instruction tuning ✓.
13. **Overlap:** Contains UltraFeedback-derived material and shared prompt pools ✅ — do not naively co-mix with UltraFeedback.
14. **Usefulness:** 8/10
15. **Uniqueness:** 6/10

---

## 3. UltraFeedback 🟡

1. **Name:** UltraFeedback (+ binarized variants)
2. **Link:** https://huggingface.co/datasets/openbmb/UltraFeedback
3. **Author / Organization:** OpenBMB / Tsinghua
4. **License:** MIT 🟡
5. **Dataset size:** ≈64K prompts × 4 completions → ≈256K rated responses (GPT-4 judge, multi-aspect) 🟡
6. **Languages:** English
7. **Data type:** LLM-judge preference/rating data
8. **Intended purpose:** DPO/RM training (Zephyr, Tulu 2, countless models)
9. **Quality assessment:** Good; historically decisive; known label noise (several "cleaned/binarized-fixed" forks exist — prefer those).
10. **Why it is valuable:** Battle-tested standard; MIT license; still a solid DPO baseline component.
11. **Possible weaknesses:** GPT-4-2023 judge biases; saturated (every open model has seen it); prompt pool (ShareGPT/FLAN/Evol) heavily reused everywhere.
12. **Suitable for:** alignment ✓, instruction tuning ✓.
13. **Overlap:** Inside Tulu-3 prefs, Zephyr recipes, SmolTalk-era DPO ✅; prompts overlap most SFT sets.
14. **Usefulness:** 6/10 (today)
15. **Uniqueness:** 3/10

---

## 4. Skywork-Reward-Preference-80K 🔶

- **Link:** https://huggingface.co/datasets/Skywork/Skywork-Reward-Preference-80K-v0.2
- **Org:** Skywork (Kunlun). **License:** 🔶 verify (Skywork community license history)
- **Size:** ≈80K pairs curated from public sources (HelpSteer2, OffsetBias, WildGuard-adjacent, magpie-hard etc.) 🟡
- **Assessment:** Powered top RewardBench RMs; it's a *curation* of public data — overlap with sources is total by construction. v0.2 removed contaminated items ✅ (known history).
- **Suitable for:** alignment ✓ (RM). **Usefulness:** 7/10. **Uniqueness:** 3/10.

---

## 5. Safety cluster: WildGuardMix / WildJailbreak / BeaverTails / PKU-SafeRLHF

### WildGuardMix + WildJailbreak (Ai2) 🟡
- **Links:** https://huggingface.co/datasets/allenai/wildguardmix ; .../wildjailbreak
- **License:** ODC-BY 🔶 (verify; WildJailbreak had gated access)
- **Size:** WildGuardMix ≈92K labeled prompt/response items (vanilla + adversarial); WildJailbreak ≈262K synthetic adversarial pairs 🟡
- **Purpose/Value:** Best open moderation-classifier + jailbreak-robustness training data; adversarial coverage (in-the-wild tactics) is unmatched openly.
- **Suitable for:** alignment ✓✓ (safety), synthetic data ✓. **Usefulness:** 8/10. **Uniqueness:** 8/10.

### PKU-SafeRLHF ✅
- **Link:** https://huggingface.co/datasets/PKU-Alignment/PKU-SafeRLHF
- **License:** CC BY-NC 4.0 ✅ — **non-commercial**
- **Size:** 166.8K preference pairs + 265K QA with 19-category harm labels ✅
- **Value:** Fine-grained harm taxonomy + dual (helpfulness/harmlessness) preferences; NC license restricts to research.
- **Usefulness:** 5/10 (license-capped). **Uniqueness:** 7/10.

### BeaverTails 🟡
- Same org; ≈330K QA harm-labeled; CC BY-NC 4.0 🟡. Same caveat. **Usefulness:** 4/10.

### Anthropic HH-RLHF ✅ (existence) 🟡 (license=MIT)
- **Link:** https://huggingface.co/datasets/Anthropic/hh-rlhf
- ≈160K comparisons + red-team transcripts ✅. Historic; 2022-era distribution now mismatched to modern assistants; still useful for red-team transcript diversity. **Usefulness:** 4/10. **Uniqueness:** 5/10.

---

## 6. CoCoNot (noncompliance) 🟡

- **Link:** https://huggingface.co/datasets/allenai/coconot — ≈13K prompts that *should* be refused/partially complied, with contrast set (over-refusal control) 🟡; ODC-BY 🔶.
- **Value:** Directly targets refusal calibration (both directions) — a known failure mode; included in Tulu 3.
- **Usefulness:** 7/10. **Uniqueness:** 7/10.

---

## 7. Human-preference-in-the-wild: LMArena / Chatbot Arena conversations 🔶

- **lmarena-ai (LMSYS) arena conversation + preference releases** (e.g., arena-human-preference-55k / -100k 🔶 names): real user battles + votes.
- **License:** varies per release (some CC BY-NC 🔶) — verify.
- **Value:** The only large *real-user* preference distribution openly available; excellent for RM calibration to real usage; also contains adversarial/messy prompts.
- **Weakness:** votes are noisy single-user judgments; user population skew.
- **Usefulness:** 7/10. **Uniqueness:** 9/10.

---

## Evals (hold out)

RewardBench 1/2, RM-Bench, JudgeBench, HarmBench, WildGuardTest, XSTest (over-refusal), AIR-Bench safety, AgentHarm (agentic safety), StrongREJECT. Note AgentHarm/agentic-safety training data barely exists openly — see gap note in README.
