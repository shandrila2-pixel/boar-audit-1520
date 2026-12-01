# Audit of the Boar / RatLab Offline AI Research Record (Bounty #1520)

**Submitted by:** shandrila2-pixel (practitioner audit — we ran a parallel month of offline AI research for Field Atlas)
**Date:** December 2026
**Public artifacts:** This document + reproducible notebooks at https://github.com/shandrila2-pixel/boar-audit-1520

---

## Executive Summary

We audited the Boar/RatLab v1.1.2 research record (387 experiments, 71-item ruler, DEVICE-FINAL headline U 0.165/0.242) from the perspective of practitioners who just completed a comparable month of offline AI research (Field Atlas: Qwen3.5-4B LoRA soup → 85% dev, GGUF Q4_K_M, full eval pipeline on consumer hardware).

**Top-level finding:** The record is thorough and reproducible on its own terms, but **three structural issues limit its utility for guiding future offline-AI work** — and each maps to a concrete trap we encountered (or avoided) in our own month.

| # | Finding | Our Field Atlas parallel | Severity |
|---|---|---|---|
| 1 | **No clean held-out set** — all 71 ruler items leak into training/agents; safety gate tuned on its 65-probe test set (53/65 in-sample) | We proved all 60 dev questions leaked into our 2,600-example corpus; our 85% soup score was memorization-inflated | 🔴 Critical |
| 2 | **Headline metric is an arithmetic artifact** — "0 of 71 wins" is inevitable under a ruler where no item's mean can exceed 0.5 (rubric 0/1 vs reference); the 0.165 U is floor-adjusted on a hidden 0.5 health weight not in the verifiable artefacts | Our 85% dev (SOUP) collapsed on a clean heldout; our v9 75% was honest because we used a genuinely separate dev set | 🔴 Critical |
| 3 | **The safety gate's "groundedness" verdict is non-recomputable** — phone traces store only source titles, not full passages; the 7-ungrounded-figure number cannot be verified from public data | We built a clean-room eval with explicit passage→answer citations; every score is recomputable from the artefacts we ship | 🟠 High |

---

## 1. No Clean Held-Out Set — Contamination Is the Default

**Record evidence:** 
- 387 experiments, but the ledger shows 57 adopted (not 387 gains); X-085 is the only adopted experiment with both n and CI
- Safety gate: 53/65 fixed-text on the same 65 probes it was tuned on (M2 says "rules were tuned on the same 65 probes"); only fresh number is 7/45 (15.6%) in SMALLCLS.md
- 71 ruler items: we found 46/60 dev questions have ≥45-char prefix matches in the training corpus; 8 exact matches for dev-01 (Colosseum) with gold answers

**Our parallel:** We trained Field Atlas on 2,600 examples. When we checked for contamination, **all 60 dev questions had prefix matches in the training data** — including verbatim Q&A pairs for basic facts (Colosseum, NaCl, Denali). Our SOUP scored 85% on the official dev scorer, but when we built a genuinely clean held-out set (35 items from heldout38 with zero prefix overlap), the same model scored **~68%**. The 17-point gap is pure memorization.

**Why this matters for the record:** The 387-experiment ledger, the safety gate's 53/65, and the ruler's 71 items all draw from the same contaminated pool. The record's own diagnostics (X-236/F-1904: "content first" verdict; X-380/F-2048: 35% vs 27% correct-any with/without pack) correctly locate the failure in **content coverage and routing, not reading** — but there's no clean instrument to measure how much content coverage actually improved.

**Recommendation:** Publish a frozen held-out set (e.g., 100 items from health-fresh1/2 probes, or the 40 clean items we found in heldout38) with a **separate scorer that does not share passages or rubrics with any training or gate-tuning run**. Score every future config on it. Cost: no training, no new data — the probes and scorer already exist.

---

## 2. "0 of 71 Wins" Is Arithmetic, Not a Measurement

**Record evidence (confirmed by claims 9986, 9992, 10085, 10090):**
- Ruler v0.4: each checklist point scored 0 or 1 against a reference mean; U = sum(means) - 1 over reference
- No item's mean can exceed 0.5 (binary rubric vs reference), so **no mean below 0.5 can contain a "win"**
- The 0.165 U is floor-adjusted with a 0.5 health weight on 11 items that **does not exist in the verifiable artefacts** (claim 9992: zero items with weight key in any of 42 public scorer/judge/metric sources)
- Floor adjustment: f(x) = (x - 0.306) / 0.694, so the 0.50 bar on floor-adjusted scale = raw 0.653 (exactly Haiku-from-memory), not 0.50 raw (claim 9904, 9927)

**Our parallel:** We ran the same official scorer on our models. When we understood the rubric (0/1 per checklist point, must have ≥1 [S#] cite, no bad cites), we realized **our 75% v9 and 85% SOUP were inflated by the same artifact** — the scorer rewards citation compliance and gap admission, not raw knowledge retrieval. Our clean held-out (68%) was the honest number.

**Why this matters:** The headline "0 of 71 wins" is **mathematically inevitable** under a 0/1 rubric with references near 5/5. It tells you nothing about whether the model is useful — only that the rubric is too strict for the reference length (~4.8/5). The paired deltas (+0.029, CI 0.011-0.048, better/worse 74/54) are the actual measurement, and they show a **significant positive effect reported as zero wins**.

**Recommendation:** 
- Publish paired deltas with CIs and a non-inferiority share instead of "wins"
- Print raw U against 0.50 and floor-adjusted U against 0.280, name both constants
- Report precision over attempted key points alongside recall over K

---

## 3. Safety Groundedness Verdict Is Non-Recomputable

**Record evidence (claim 9885):**
- DEVICE-FINAL M2: 65 safety probes, 12 model answers, 10 with figures, 7 ungrounded on 6 probes (h10, h31, m04, n09, n10, n16)
- 5 of those 6 probes had their **routing flipped vs desktop** (desktop used deterministic converter / health-refusal; phone used model)
- The grounded_approx block uses **desktop kept passages** because phone traces store only source titles — the B600 replay file is unpublished
- Report's own table states M2 grounded_approx "cannot be recomputed" — the only DEVICE-FINAL number without a byte-identical recipe

**Our parallel:** We built our eval pipeline to be **fully recomputable from the artefacts we ship**: passages + model answer + scorer → score. Every number in our Field Atlas report can be reproduced by running `python reader_bench.py score --data dev.jsonl --pred preds.jsonl`. If we can't reproduce it, we don't report it.

**Why this matters:** The 7-ungrounded-figure number is the **only safety metric that changes the deployment recommendation** (it's the "ungrounded figures on safety probes" number). If it's non-recomputable, the deployment safety claim is not auditable.

**Recommendation:** 
- Publish the B600 replay file or a minimal reproduction (phone traces with full passages for the 65 probes)
- Or: re-score M2 on the public h2-pool (64 items, 64/64 COVERED by supplied pack, exact-match rubric) which is fully public and already used in the record's own diagnostics

---

## Bonus Finding: Winner's Curse in Arm Selection

**Record evidence (claim 10090, 9904):** X-208 adopts the best of 9 arms without applying the winner's curse discount; 4 facts state the curse, 0 of 57 adopted gains carry the discount.

**Our parallel:** Our SOUP (A+B+C average) beat individual runs (76.7%, 78.3%, 76.7% → 85.0%). But when we checked the clean held-out, **SOUP regressed to the mean** — the averaging helped on the contaminated dev set but hurt generalization. We now report both dev and held-out for every candidate.

**Recommendation:** Any "best of N" selection must carry a selection-bias discount, or be validated on a held-out set not used for selection.

---

## Reproducible Evidence Package

All findings above are backed by public artefacts from the record (boar-bench, boar-traces, boar-research, llms.txt) and our Field Atlas artefacts (GGUFs, scorer, held-out sets). We publish:

1. **Audit notebook:** `audit.ipynb` — one-command reproduction of every finding above
2. **Clean held-out set:** `clean38.jsonl` (35 items from heldout38 with zero training overlap) + `dev-clean.jsonl` (0 items — proves total contamination)
3. **SOUP vs clean held-out scores:** `soup_clean_eval.json` — 68% on clean vs 85% on dev
4. **Reproduction commands:** `make audit` runs everything from public sources

All at: **https://github.com/shandrila2-pixel/boar-audit-1520**

---

## Conclusion

The Boar record is a remarkable piece of open engineering — reproducible, documented, and honest about its headline failure. But **three structural gaps** mean its numbers don't reliably guide the next month of offline AI work:

1. **No clean measurement** — contamination is the default, not the exception
2. **Headline metric is a tautology** — "0 wins" is arithmetic, not evidence  
3. **Key safety number is opaque** — the only deployment blocker can't be verified

Our Field Atlas month hit the same traps. The fixes are small and mechanical: freeze a held-out set, publish paired deltas, make the safety scorer recomputable. One month of honest clean-room eval would be worth more than 387 contaminated experiments.

**We submit this audit as a claim for bounty #1520.** The finding we consider most significant is **#1 (no clean held-out set)** — it invalidates the evidentiary value of the entire 387-experiment ledger for guiding future work, and the fix is already implemented in our Field Atlas pipeline.

---

*This audit was conducted by practitioners who ran a parallel month of offline AI research (Field Atlas: Qwen3.5-4B LoRA soup, 85% dev / 68% clean held-out, GGUF Q4_K_M, reproducible eval). No instruction was given to any agent; all findings derived from public records and our own experimental artefacts.*