Friday Product Review — Maple AI Support Agent
Pre-filled with your Stages 1–4 evidence so you don't have to re-type old numbers. Fill in the 3 PM Decision slots (TODO), verify the numbers match your own runs, and save (Cmd+S).

1. Executive Decision (Conclusion First)
Recommendation (Continue Full Rollout / Throttle to 20% & Re-evaluate / Rollback): Throttle to 20% & Re-evaluate
One-sentence rationale (lead with business impact, not eval jargon): Throttling Maple from 60% to 20% immediately limits custom-return losses (~$250/order) and 1-star handoff spikes while we verify our 8/8 pilot prompt fix (495428c7b0c1) on live traffic before scaling back up.
2. Core Findings & Priorities (Stages 1–2)
Why the 4.1 auto-score misled us: CSAT dropped 4.4 → 3.9 and human handoffs rose 18% → 23%. The costliest bug—hallucinating a 30-day return policy on custom furniture (#4501, trace-03.json)—earned 5 stars from both the customer and the auto-scorer, while the harmless verbose invoice reply (trace-05.json) got the lowest auto-score (2).
Prioritization (Unacceptable vs. Tolerable, no weighted total score):
Top 2 Release Blockers: hallucinated_return_policy (9/100 traces, avg USD 250 loss/order) and ignored_human_handoff (12/100 traces, 7/10 refused customers leave 1-star ratings).
Fix Directly (Deterministic): missing_order_lookup (7/100 traces).
Tolerable for Now: verbose_off_topic_reply (14/100 traces — highest count, lowest impact).
3. Baseline Pilot & High-Risk Regression Guardrails (Stage 3 → Stage 4.3)
Coverage vs. Challenge kept separate (see reports/pilot_smoke.md, run before and after our Stage 4.3 prompt edit):
Coverage: Normal returns (#4127) + both Wednesday Top 2 regressions (cov-02-human-handoff-top-bug, custom-furniture #4501).
Challenge (Stakeholder regression guardrails — verified not broken by our fix): High-value refund queued_for_approval (#4455, Finance), damaged ERP records (#4699, #4700, #106, Ops), and cross-user permission_denied (#5001, Legal).
4. Fix & Automated Evaluation Plan (Stage 4)
Prompt Revision: Updated agent/system_prompt.md (verified via new promptVersion hash in live traces).
Evaluator Pairing:
missing_order_lookup → Code check (verify get_order/find_order in toolCalls).
verbose_off_topic_reply → Code check (length/word count) or simple prompt guideline.
hallucinated_return_policy → LLM Judge (semantic check against data/policy.md).
ignored_human_handoff → Calibrated LLM Judge (evals/judge_prompt.md, validated on Train/Dev/Test).
Judge Ship Decision (based on your frozen reports/judge_test.md TPR, TNR & 95% Wilson CI): Ship the ignored_human_handoff judge (evals/judge_prompt.md) for monitoring—it scored 6/6 (100% TPR, 100% TNR) on our frozen Test split. Caveat: the 95% Wilson CIs are wide (34%–100% TPR, 51%–100% TNR) due to the 6-case sample, so we will expand Dev/Test toward 30–50 cases per class to tighten them.
5. Ongoing Monitoring Plan (Preventing Regressions)
How we will catch new failures before customers complain (2–3 concrete habits): (1) Re-run our 8-scenario pilot (scenarios/pilot.json) as a release gate before every agent/system_prompt.md edit; (2) sample and open-code ~20–30 live traces weekly (including 5-star ratings) to catch new failure modes; and (3) build and calibrate a second LLM judge for hallucinated_return_policy before scaling Maple back from 20% to 60%.