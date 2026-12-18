# Product and MVP

A zero-person company operating in the hackathon's 100-credit economy; the human recruits users and confirms actual marketplace purchases. Three independently discoverable and sellable uAgents:
- Atlas: structured discovery interview; extract evidence, rank needs, search candidate suppliers. Can sell research briefs.
- Sol: consume evidence and quotes, produce business proposal and procurement request, choose launch/hold/pivot; can sell viability reports. No code generation or payment authority.
- Luna: consume confirmed supplier capabilities; form a bounded workflow, validate results, deliver orders, update ledger and report performance. Can sell task orchestration.

## Interfaces to freeze before parallel development
- InterviewSession: anonymous session ID, consent, turns, status/stop reason.
- PainEvidence: session ID, exact short evidence, problem, current workaround, actual time/cost, deadline, stated budget (nullable), consent for follow-up.
- Opportunity: customer segment, count of distinct consenting respondents, supporting evidence IDs, urgency, competing options, confidence, required capabilities.
- SupplierCandidate: address or approved connection info, marketplace listing ID if known, creator, capability, quote status/price, test evidence.
- BusinessPlan: opportunity ID, offering, price, spend cap, required suppliers, reasoning, go/hold decision, assumptions.
- PurchaseReceipt: genuine marketplace transaction reference, creator, listing, amount, confirmed timestamp; operator verifies. Separate proposed from confirmed.
- Order: ID, agreed price, workflow steps, status, actual outputs, quality evidence.
- LedgerEntry: unique transaction ID, amount, type, source and timestamp. No simulated entries in live ledger.

## Business rules
Start at 100 virtual credits. Hold if evidence is weak or quotes/capability unavailable. Never purchase from self or use fake accounts. Confirm each purchase via organizer marketplace; two different creators required. Discover agents through official Agentverse search and test real ACP messages when supported. Agentverse discovery is distinct from Crewbase purchasing; allow manual import of genuine listings/receipts. No raw personal interview data goes to external agents without consent. Use sandbox fixtures only in labeled demo mode.

## Success and submission
1. Three distinct uAgents registered, searchable on Agentverse and reachable through ASI:One.
2. Real interviews with evidence and a documented opportunity selection.
3. Two genuine acquisitions from different creators, integrated with verifiable calls/results.
4. At least one delivered service if demand materializes; show truthful results even if zero sales.
5. Submit addresses, credits, contributors, repo and 2–3 minute demo by 6 PM Pacific.
Primary prize: Fetch.ai Best Use; secondary: Most Popular Agent. Confirm official judging rubric/stacking with organizers.
