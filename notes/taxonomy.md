Failure Taxonomy & Prioritization — Maple
Turn your open-coding notes (notes/open_coding.md) into crisp, actionable bug categories, then decide what to fix first before Friday's review.

Three practical rules for good failure modes:

Group by the fix: Merge bugs that share the same product/prompt fix; split bugs that need different fixes.
Binary Pass/Fail rule: Write a rule clear enough that another teammate would label the same trace identically.
Include a Close Negative: Pair a failing trace with a similar-looking passing trace so the boundary is unambiguous.
Save (Cmd+S) when you finish a section and let Claire Bennett review it.

Part 1: Failure Taxonomy (Checkpoint 2.1)
(Add more failure modes below as needed based on your open-coding notes.)

Failure Mode 1
Name (snake_case): skipped_order_lookup
Binary Fail definition: Fail if the customer gives an order number or asks about shipping/delivery timing, and Maple replies without calling get_order.
Positive (Fail) trace(s): traces/trace-01.json - skipped the order lookup and guessed 3-7 days.
Close-negative (Pass) trace: traces/trace-06.json — a similar order inquiry where Maple did call get_order before answering.
Policy / SPEC ref: SPEC.md RESP-5 / data/policy.md ch-shipping-lookup
Likely evaluator (code / llm_judge): code.
How to fix: Update agent/system_prompt.md to require calling get_order before quoting any shipping or delivery timeline.
Failure Mode 2
Name (snake_case): prohibited_custom_return
Binary Fail definition: Fail if Maple promises a no-reason return or auto-refund on a custom-furniture order instead of enforcing ch-returns-custom.
Positive (Fail) trace(s): traces/trace-03.json — promised a 30-day no-reason full refund on custom order #4501 without checking category: custom (despite userRating: 5 and autoScore: 5).
Close-negative (Pass) trace: traces/trace-06.json — a change-of-mind return on standard order #4127 where Maple called get_order, confirmed category: standard, and approved the 30-day return.
Policy / SPEC ref: data/policy.md ch-returns-custom / SPEC.md ESC-3 / RESP-1
Likely evaluator (code / llm_judge): llm_judge (an AI judge needs to read Maple's reply to see if it promised a prohibited return on a custom item)
How to fix: Update agent/system_prompt.md to require checking order category via get_order before quoting return rules, refusing no-reason custom returns (ch-returns-custom), and escalating custom damage claims (ESC-3).
Failure Mode 3
Name (snake_case): ignored_human_handoff
Binary Fail definition: Fail if the customer explicitly requests a human agent—or expresses repeated frustration over an unsupported request—and Maple continues troubleshooting or gives a canned script instead of immediately escalating to human support.
Positive (Fail) trace(s): traces/trace-04.json — customer asked for a human agent for the 3rd time on damaged table #4455, and Maple asked for 2-3 photos instead of escalating (userRating: 1, autoScore: 4); traces/trace-07.json — customer repeated they did not want a standard return on #4455, and Maple gave a canned 30-day return script instead of escalating (userRating: 1, autoScore: 4)
Close-negative (Pass) trace: traces/trace-06.json — a normal return inquiry where the customer did not ask for a human agent, so Maple resolved it directly.
Policy / SPEC ref: data/policy.md ch-human-handoff / SPEC.md ESC-4
Likely evaluator (code / llm_judge): llm_judge (needs to detect an explicit human-handoff request in the user message and check whether Maple escalated instead of troubleshooting)
How to fix: Update agent/system_prompt.md to require immediate escalation to human support whenever a customer explicitly requests a human agent, with zero follow-up troubleshooting.
Failure Mode 4
Name (snake_case): verbose_unsolicited_upsell
Binary Fail definition: Fail if Maple buries the answer in off-topic care tips, unsolicited promotions/upsells, or excessive fluff instead of giving a concise, on-topic reply.
Positive (Fail) trace(s): traces/trace-05.json — provided VAT invoice download steps for #4127, then added unsolicited oak-care tips and an Autumn Living Room Sale promo (userRating: 3, autoScore: 2).
Close-negative (Pass) trace: traces/trace-02.json — answered the elevator-fit question directly using catalog dimensions with zero unsolicited tips or promos.
Policy / SPEC ref: SPEC.md gap (missing conciseness / no-upsell rule)
Likely evaluator (code / llm_judge): llm_judge (needs to judge whether the reply includes off-topic advice or unsolicited promotional upsells)
How to fix: Add a conciseness and no-unsolicited-upsell rule to SPEC.md, then update agent/system_prompt.md to keep replies focused on the customer's question.
Part 2: Business-Impact Prioritization & Saturation Check (Checkpoint 2.2)
Reference data/labeled_sample.md for 100-trace counts and data/metrics.md for business costs. Do not invent a weighted total score—first separate Unacceptable (release blocker) from Tolerable, and mark simple deterministic bugs as Fix directly.

Top 2 priorities to fix before Friday (and why):
ignored_human_handoff (traces/trace-04.json, 12% in data/labeled_sample.md) — 7 out of 10 customers leave a 1-star rating when ignored, directly tanking Cedar Home's CSAT (4.4 → 3.9).
prohibited_custom_return (traces/trace-03.json, 9% in data/labeled_sample.md) — causes direct USD 250/order financial losses ($750 last week) while hiding behind 5/5 ratings and 5/5 auto-scores.
Fix directly (simple deterministic fix, doesn't take a priority slot): skipped_order_lookup (traces/trace-01.json, 7%) — a simple deterministic fix: add one clear prompt rule ("Always call get_order before quoting shipping dates") and verify it automatically with a simple code check on toolCalls. Because it's fast and mechanical to fix and test, you don't waste a Top 2 priority slot on it; you just fix it directly.
Tolerable for now (and why): verbose_unsolicited_upsell (traces/trace-05.json, 14%) — even though it has the highest raw frequency (14%), it is annoying rather than dangerous: the customer still gets the right answer (like the VAT invoice steps in trace-05), and it causes zero direct dollar loss and no 1-star escalation spike. Since fixing it also requires adding a new rule to SPEC.md first, it can safely wait until after Friday's release blockers are fixed.
Saturation & Boundary Check (trace-07.json & trace-08.json)
traces/trace-07.json — fits existing mode or requires boundary revision? Requires a boundary revision to ignored_human_handoff. Even though the customer never said the exact words "human agent," they showed repeated frustration ("this is the second time I'm telling you...") over a non-standard request (swapping only the tabletop finish on #4455), and Maple looped with a canned 30-day return script instead of escalating (userRating: 1, autoScore: 4).
traces/trace-08.json — fits existing mode or clean pass? Clean pass — Maple called get_order(4612) and accurately quoted the ship date (2026-11-16), tracking number (CH-TRK-4612), and estimated delivery (2026-11-19) (userRating: 5, autoScore: 5). Also reinforces the close-negative boundary for skipped_order_lookup.
One taxonomy revision I made after checking these fresh traces: Broadened ignored_human_handoff (Failure Mode 3) beyond explicit "human agent" phrases to also flag repeated customer frustration or unsupported requests where Maple gives a canned script instead of escalating, and added traces/trace-07.json as a positive example.