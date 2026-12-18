# Integration contracts — Architect owned
Status: NOT READY
Version: 0 (planning)

Before dependent work, define and publish version 1 covering:
- Pydantic payloads and ownership: InterviewSession, PainEvidence, Opportunity, SupplierCandidate, BusinessPlan, PurchaseReceipt, Order, LedgerEntry as described in PROJECT.md.
- Agent request/response, correlation IDs, ACP acknowledgment/reply, timeout and failure behavior; public agent addresses supplied by env or config.
- Backend API paths, methods, status/error schemas, auth boundary and storage ownership.
- UI routes and request/response examples.
- Workflow state transitions, purchase approval, order validation and fallback.
- Ports, startup commands and test fixtures; ensure no overlapping schema implementations.
Declare READY only after evidence-backed interface review and manager-readable handoff. Mark revisions and notify impacted owners before changes.
