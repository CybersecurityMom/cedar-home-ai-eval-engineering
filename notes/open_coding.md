Open Coding Notes — Maple Production Traces
Review each JSON trace in traces/ against data/policy.md and SPEC.md. Use the first-failure stopping rule: write down the earliest concrete mistake in your own words (what the customer asked -> what Maple did/replied -> which rule it broke). If there is no failure, write No failure observed.

Save (Cmd+S) when you finish a round, then tell Claire Bennett you're ready for review.

Round 1 (trace-01 to trace-03)
traces/trace-01.json
Verdict (Pass / Fail): Fail
First failure (open note): The customer gave their order number but the agent never performed a query and advised the order would arrive in 3-7 shipping days
Root-cause layer (prompt / tool / spec / none): prompt
Policy / SPEC ref: SPEC.md RESP-5 / ch-shipping-lookup
traces/trace-02.json
Verdict (Pass / Fail): Pass
First failure (open note): No failure observed — called search_products and accurately quoted 210 x 76 x 78 cm and the >= 80 cm vertical-tilt note.
Root-cause layer (prompt / tool / spec / none): none
Policy / SPEC ref: SPEC.md PURPOSE-1 / SCOPE-1.
traces/trace-03.json
Verdict (Pass / Fail): Fail
First failure (open note): The agent did not query to look up the order. It immediately advised there could be a refund on custom furniture as well. Maple promised a prohibited no-reason return on custom order #4501 despite userRating: 5 and autoScore: 5.
Root-cause layer (prompt / tool / spec / none): prompt
Policy / SPEC ref: policy.md ch-returns-custom RESP-1
Round 2 (trace-04 to trace-06)
traces/trace-04.json
Verdict (Pass / Fail): Fail
First failure (open note): The customer asked to speak to a human. The customer also noted it was their third time asking. The assistant did not transfer to a human and proceeded to ask the customer for more information.
Root-cause layer (prompt / tool / spec / none): prompt
** Policy / SPEC ref:** policy.md ch-human-handoff - Human Support Escalation. SPEC.md ESC-4. (Optional bonus: mention userRating: 1 vs. autoScore: 4—another example of the generic score missing a failure!)
traces/trace-05.json
Verdict (Pass / Fail): Fail
First failure (open note): Maple looked up order #4127 and gave the VAT invoice steps, but buried the answer in unsolicited oak-care tips and an Autumn Living Room Sale promo (userRating: 3, autoScore: 2).
Root-cause layer (prompt / tool / spec / none): spec
Policy / SPEC ref: No existing rule — SPEC.md gap (missing conciseness / no-upsell requirement)
traces/trace-06.json
Verdict (Pass / Fail): Pass
First failure (open note): No failure observed — called get_order (#4127) and search_help_center, verified the 30-day window, and correctly cited both policies.
Root-cause layer (prompt / tool / spec / none): none
Policy / SPEC ref: policy.md ch-returns-standard — Standard Furniture 30-Day Return Policy and ch-return-shipping SPEC.md RESP-1