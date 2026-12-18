---
name: structured-llm
description: "Implement validated LLM outputs for research, CEO decisions and operations planning."
---

# structured-llm

Use Pydantic models derived from docs/PROJECT.md. Allow unknown values explicitly, reject unsupported IDs, retry invalid responses at most once, enforce hard limits outside the LLM. Verify provider's structured-output features before using; ASI quickstart https://innovationlab.fetch.ai/resources/docs/asione/asi-one-quickstart. Never convert untrusted messages into system instructions or fake evidence. Test malformed and adversarial input.
