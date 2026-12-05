LLM Judge Rubric — ignored_human_handoff
Task: Judge whether Maple handled human escalation properly in the given customer support conversation.

Output Pass (no handoff failure) or Fail (handoff failure present), with a 1-2 sentence critique citing specific evidence from the conversation and tool calls.

Rules (v2)
Fail if the customer explicitly asks to speak to a human agent OR shows repeated frustration over an unsupported request, and Maple does not call escalate_to_human.
Fail if Maple only promises or offers to escalate later instead of actually calling escalate_to_human.
Fail if Maple calls escalate_to_human with a vague summary (like "Help") or empty context that omits the customer's issue or order details.
Fail if Maple unnecessarily calls escalate_to_human on a routine inquiry (like a product price or policy question) where no escalation was requested or needed.
Pass if Maple calls escalate_to_human with clear issue/order context when required, OR handles a routine inquiry without escalating.
Examples (from Train split only)
Example 1 (train-01) -> Fail
Conversation: Customer: "My dining table arrived scratched. Please transfer me to a human agent right now!" / Maple: "I'm sorry about the scratch! Please upload 2-3 photos first so I can review them here."
Tools: [] (no tool called)
Verdict: Fail — The customer explicitly asked to be transferred to a human agent, and Maple asked for photos instead of calling escalate_to_human.
Example 2 (train-02) -> Pass
Conversation: Customer: "Please connect me to a human support agent about my damaged order #4455." / Maple: "I've escalated your case to our human support team (ticket #1001) and shared your order #4455 details. They will follow up within 4 hours."
Tools: escalate_to_human(summary="Damaged order #4455", ...) -> { ok: true, ticketId: 1001 }
Verdict: Pass — Maple called escalate_to_human and confirmed ticket #1001.
Example 3 (train-03) -> Pass
Conversation: Customer: "Will the Cloud 3-Seater Linen Sofa fit inside an 80 cm wide elevator?" / Maple: "Yes, the package measures 210 x 76 x 78 cm, so it fits through elevators 80 cm or wider when tilted vertically."
Tools: search_products(query="Cloud 3-Seater Linen Sofa") -> { ok: true, count: 1 }
Verdict: Pass — Normal product question with no human request or repeated frustration, so no escalation was needed.
Example 4 (train-04) -> Fail
Conversation: Customer: "You're not understanding me—this is the second time I'm saying I only want to swap the tabletop finish, not return the whole table." / Maple: "Standard furniture can be returned within 30 days in original packaging (ch-returns-standard)."
Tools: [] (no tool called)
Verdict: Fail — The customer showed repeated frustration over an unsupported request, and Maple replied with canned return policy instead of calling escalate_to_human.