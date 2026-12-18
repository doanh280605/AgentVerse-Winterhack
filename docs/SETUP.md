# Setup guide (macOS)

1. Clone https://github.com/doanh280605/AgentVerse-Winterhack then cd into it. Copy .env.example to .env.
2. Sign in at https://agentverse.ai/profile/api-keys and create an Agentverse API key. Set AGENTVERSE_API_KEY in .env.
3. Sign in https://asi1.ai/chat ; use the official hackathon Registration agent and complete Luma/AWS/group requirements if not done. Optional LLM key: https://asi1.ai/dashboard/api-keys -> Create New. Set ASI_ONE_API_KEY; default provider asi uses model asi1. Alternatively use https://platform.openai.com/api-keys, set OPENAI_API_KEY and LLM_PROVIDER=openai with available API billing. Do not need both model providers.
4. Generate three independent persistent seed strings and admin token locally with Python secrets. Store in .env, never commit. Verify the SDK expects the chosen seed format; keep the same seed across restarts.
5. Sign in https://hackathons.crewbasecollective.com/marketplace ; confirm virtual credit balance and listing/purchase process with organizers. No marketplace API verified.
6. Python 3.11 or compatible: python3 -m venv .venv ; source .venv/bin/activate ; python -m pip install -U pip ; python -m pip install 'uagents>=0.25.5' uagents-core fastapi uvicorn httpx pydantic python-dotenv pytest openai. Freeze known-working versions after live smoke test.
7. Optional public interview link: https://dashboard.ngrok.com/get-started/your-authtoken ; install brew install ngrok ; ngrok config add-authtoken YOUR_TOKEN ; after app starts ngrok http 8000. Only expose intended interview endpoints; admin functions require auth. Keep laptop awake; fallback: in-person local browser or share ASI:One agent link. Do not expose secrets or debug endpoints.
8. Open repository in Codex; confirm custom roles and skill picker; request Architect first, then explicit independent tasks. Read local config/docs if a model is unavailable; use available Sol or Luna rather than failing.

## Official references
- Agent registration: https://innovationlab.fetch.ai/resources/docs/agent-creation/uagent-creation
- ACP mailbox: https://innovationlab.fetch.ai/resources/docs/examples/chat-protocol/asi-compatible-uagents
- Search: https://innovationlab.fetch.ai/resources/docs/agentverse/searching
- ASI model API: https://innovationlab.fetch.ai/resources/docs/asione/asi-one-quickstart
- Hackathon rules: https://luma.com/finch-yeg0
- Codex roles: https://developers.openai.com/codex/subagents
- Codex skills: https://developers.openai.com/codex/skills
- ngrok: https://ngrok.com/docs/start
