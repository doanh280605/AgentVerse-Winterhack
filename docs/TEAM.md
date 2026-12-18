# Team coordination

Six independent Codex sessions in the same checkout, managed by Doanh. Use GPT-6.2 Sol High for Architect, Forge, Nexus and Sentinel; Medium for Scout and Canvas. Max or Astra only for a specific hard blocker if available. Do not spawn extra agents by default.

| Name | Ownership | Initial parallel task |
|---|---|---|
| Architect | shared/, architecture, contracts, decisions, integration scripts/manifests, progress | Define interfaces and coordinate real API proof |
| Scout | research/, RESEARCH.md | Verify Fetch.ai SDK, discovery, ACP, registration, marketplace/manual flow |
| Forge | agents/ | Prove one independent agent and ACP communication |
| Nexus | backend/ | Prepare SQLite, FastAPI skeleton and domain service boundaries |
| Canvas | frontend/ | Mobile-first interview and operator dashboard, fixtures only until contracts ready |
| Sentinel | tests/ | Acceptance matrix and executable tests after interfaces ready |

Coordinate directly with peers when supported by your actual client and record consequential requests, decisions, and handoffs in the shared knowledge base. Each owner edits only its own handoff; recipient acknowledges in its own file. Architect records cross-team decisions and contract changes in canonical docs. If messaging is unavailable, use the files and manager notifications; no automatic delivery is assumed. Each agent reports STATUS, COMPLETED, FILES MODIFIED, TEST RESULTS, DEPENDENCIES, BLOCKERS, NEXT ACTION.

Sequence: parallel discovery/prototypes -> Architect publishes READY contracts informed by verified feasibility -> parallel implementation -> integration -> independent QA -> manager submits. Reserve final 40 minutes for demo/submission. Do not sacrifice the required three published agents/two genuine purchases to polish the dashboard.
