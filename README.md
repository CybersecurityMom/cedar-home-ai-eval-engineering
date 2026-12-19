# AI Engineering, Evaluation & Behavioral Validation — Cedar Home (Maple)

**[Noesis AI](https://noesis-ai.app) Beta Testing | December 2026**

**AI Engineering Track (Detailed) — Cedar Home (Detailed)**

Evaluation conducted by Aqueelah Emanuel, founder of [AQ’S CORNER LLC](https://aqscorner.com)

## Project Overview

This guided, simulated workplace case study examines Maple, an AI customer support agent for a furniture retailer. The evaluation connects trace-level error analysis, policy compliance, evaluator design, prompt refinement and regression testing to risk-informed release decisions.

## Evaluation Highlights

- Reviewed eight JSON traces through open coding and failure-boundary analysis.
- Defined four failure modes with binary criteria and close-negative examples.
- Developed an eight-scenario pilot: three coverage cases and five challenge cases.
- Refined an LLM-as-a-Judge rubric using Train/Dev/Test separation.
- Documented 8/8 post-fix pilot results and 6/6 frozen judge Test results in the Friday review.

## Business Performance Analysis

The simulated metrics showed CSAT declining from 4.4 to 3.9 and human handoffs increasing from 18% to 23%, despite a 4.1 automated score. A prohibited custom return received perfect customer and automated ratings, demonstrating the limitations of generic scores.

| Failure mode | Labeled sample | Priority |
| --- | ---: | --- |
| ignored_human_handoff | 12/100 | Release blocker |
| prohibited_custom_return | 9/100 | Release blocker |
| skipped_order_lookup | 7/100 | Fix directly |
| verbose_unsolicited_upsell | 14/100 | Tolerable for now |

The supplied case estimates custom-return losses at $250 per order and reports one-star ratings from seven of ten customers whose handoff requests were refused.

## Evaluation Methodology

### Trace analysis and failure taxonomy

Applied the first-failure stopping rule, linked behavioral failures to policy and specification references, and classified likely root causes. Distinguished prompt failures from a specification gap involving unsolicited promotional content.

### Scenario-based evaluation

Separated normal and priority regression coverage from challenge cases involving refund approval thresholds, cross-user authorization, missing delivery dates, contradictory dates and invalid catalog pricing. Expected behavior and specification references are documented in the pilot.

### LLM-as-a-Judge calibration

The human-handoff rubric evaluates explicit requests, repeated frustration over unsupported requests, actual escalation tool calls, meaningful escalation context and unnecessary escalation. Examples are drawn from the Train split.

The Friday review reports 100% TPR and 100% TNR on six frozen Test cases, with wide 95% Wilson confidence intervals of 34–100% and 51–100%, respectively. These results support limited monitoring, not a claim of generalizable perfect performance. The review recommends expanding Dev/Test toward 30–50 cases per class.

### Prompt refinement and regression validation

The Friday review documents an updated system prompt identified by hash `495428c7b0c1` and an 8/8 post-fix pilot result. It recommends deterministic checks for order lookup and semantic evaluation for policy and escalation behavior.

## Analytical Contributions

- Identified how high customer ratings can conceal policy violations and financial exposure.
- Broadened the human-handoff failure boundary beyond exact requests for a human agent.
- Distinguished missing specification requirements from violations of existing requirements.
- Connected regression scenarios to Finance, Operations and Legal concerns.
- Prioritized business impact rather than failure frequency alone.

## Executive Recommendation

Throttle the simulated rollout from 60% to 20% and re-evaluate before scaling. Use the pilot as a release gate, sample 20–30 live traces weekly (including highly rated interactions), and calibrate a second judge for prohibited custom returns before expanding rollout.

This is a recommendation within the simulation, not a production deployment.

## Repository Documentation

| Artifact | Purpose |
| --- | --- |
| [Open Coding Notes](notes/open_coding.md) | Trace-level verdicts and root-cause analysis |
| [Failure Taxonomy](notes/taxonomy.md) | Binary rules, boundaries and prioritization |
| [Pilot Scenarios](scenarios/pilot.json) | Structured coverage and challenge cases |
| [LLM Judge Rubric](evals/judge_prompt.md) | Human-handoff criteria and Train examples |
| [Friday Product Review](reports/friday_review.md) | Reported results, rollout decision and monitoring |

The Friday review uses alternate labels for three taxonomy categories: hallucinated_return_policy corresponds to prohibited_custom_return; missing_order_lookup corresponds to skipped_order_lookup; verbose_off_topic_reply corresponds to verbose_unsolicited_upsell. Original terminology is retained.

## Technical Competencies

JSON trace analysis · AI behavioral evaluation · Error taxonomy · Root-cause analysis · Scenario design · LLM-as-a-Judge · Evaluator calibration · Prompt refinement · Regression testing · Authorization and policy validation · Risk-based release decisions

## Key Takeaway

An AI agent's reliability cannot be established by a favorable aggregate score alone. Effective evaluation connects observable behavior, tool evidence, policy requirements, calibrated measurement and business impact.

## Related Project

[AI Product Management Track — Cedar Home](https://github.com/CybersecurityMom/cedar-home-ai-eval-product-management)

## Acknowledgment and Scope

Completed through Noesis AI beta testing in a guided simulated environment using synthetic case data. The five shared artifacts retain their instructional context. Raw traces, underlying policy/specification files, system prompt and separate judge-test and pilot-smoke reports are not included; reported run results are therefore documented rather than independently reproducible from this repository alone.

## Attribution and reuse

**Research lead:** Aqueelah Emanuel, Founder of AQ’S CORNER LLC | [aqscorner.com](https://aqscorner.com).

I conducted this guided Noesis AI beta-testing case study in the engineering track, examined Maple trace-level failures, worked through binary criteria and challenge scenarios, and reviewed the resulting evaluation and release recommendations. AI tools assisted with reviewing and preparing the portfolio documentation. Reported results in the instructional simulation are not independently reproduced when the underlying traces and judge reports are absent.

© 2026 AQ’S CORNER LLC. All rights reserved in the original research, analysis and documentation except as expressly granted by any existing license. This notice does not change existing license terms or grant a new license. Third-party product names, screenshots, data, instructional materials and quoted material remain subject to their respective rights. Please credit Aqueelah Emanuel / AQ’S CORNER LLC and link to this repository when referencing the research.
