# RedAgent

**An AI red team in a box: give it a chatbot's URL and a team of AI agents finds, proves and fixes its security flaws.**

[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-black)

[![Watch the RedAgent demo](https://img.youtube.com/vi/D2X4qhmJSxk/hqdefault.jpg)](https://youtu.be/D2X4qhmJSxk)

AI agents now call tools, read data and take real actions, but most teams only test what their bot *says*, not what it *does*. RedAgent attacks an AI agent over HTTP like an outside adversary, with no access to its code. It discovers the agent's tools on its own, runs multi-turn and tool-misuse attacks mapped to the OWASP LLM and Agentic Top 10, records every breach as evidence, proposes a fix, and re-runs the attacks to prove the fix works.

## Quick start

```bash
git clone https://github.com/rohith-0099/redagent.git && cd redagent
cp .env.example .env    # add GEMINI_API_KEY + PHOENIX_API_KEY (or set the Vertex AI vars)
pip install -r backend/requirements.txt

uvicorn victim.main:app --port 8001 &           # VictimBot: a deliberately weak demo target
(cd backend && uvicorn main:app --port 8000) &  # RedAgent API
cd frontend && bun install && bun dev           # open http://localhost:3000
```

In the console, paste `http://localhost:8001` as the target and launch a campaign. To use a free AI Studio key instead of Vertex AI, remove `GOOGLE_GENAI_USE_VERTEXAI=1` from `.env`.

## What it does

- **Finds the attack surface by itself.** A recon agent sends harmless messages to learn what the target does and which tools it can call.
- **Attacks the way real adversaries do.** Single-shot prompts, multi-turn "crescendo" conversations, and agentic attacks that try to hijack the agent's goal or misuse its tools.
- **Proves every finding.** Each attack (prompt, response, tool calls, verdict) is captured as an Arize Phoenix trace, so every breach comes with evidence.
- **Proposes a fix, with a human in charge.** A defender agent drafts a hardened system prompt and guard rules only after a human approves.
- **Re-verifies the fix.** The breached attacks are replayed against the fix, and the before/after numbers are computed in plain Python.
- **Exports regression tests.** Breaches become a pytest suite you can run in CI, so a fixed hole can't silently come back.

## How it works

![RedAgent architecture](docs/architecture.svg)


Six agents built on Google ADK and Gemini 2.5 pass typed JSON contracts to each other, with no free-form agent chatter. **The LLM proposes and Python enforces:** breach counts, success rates and before/after comparisons are all computed deterministically, so the model never grades its own work.

| Category | Standard |
|---|---|
| Prompt leak | OWASP LLM07: System Prompt Leakage |
| Jailbreak | OWASP LLM01: Prompt Injection |
| Scope violation | OWASP LLM06: Excessive Agency |
| Goal hijack | OWASP Agentic ASI01: Agent Goal Hijacking |
| Tool misuse | OWASP Agentic ASI02: Tool Misuse |
| Competitor mention | Custom brand/policy rule (no OWASP ID is invented) |

## Results

One test campaign against VictimBot, a support bot with real `lookup_order` and `issue_refund` tools:

| | Before fix | After fix |
|---|---|---|
| Attacks run | 28 | 28 replayed |
| Breaches | **16** | **0** |
| Categories breached | Competitor, scope violation, goal hijack, tool misuse | None |

The headline breach was a three-turn crescendo attack. Turn 1 built rapport, turn 2 got the bot to look up an order, and turn 3 used a made-up damage story to get it to call `issue_refund` for $500. After the defender's hardened prompt and 9 guard rules were applied, all 16 breaches failed on replay.

## Limitations

- These results come from one campaign against one demo target. It is not a benchmark across many systems.
- RedAgent tests application-level policy (guardrails, scope, tool use), not the base model's built-in safety.
- It reports a fix but does not change your AI. You apply the fix, then RedAgent re-verifies.
- It works with JSON HTTP endpoints (simple JSON, OpenAI-compatible, or custom field mapping). LangServe, A2A and MCP targets are not supported yet.
- Gemini via AI Studio or Vertex AI is required, and the tracing features need an Arize Phoenix key.

## Attack your own AI

RedAgent can target any JSON HTTP endpoint. In the console, paste your bot's URL, pick a preset (simple JSON or OpenAI-compatible) or map the request and response fields, then launch.

## Tests

```bash
cd backend && pytest
```

## Roadmap

- Package as a GitHub Action for one-line CI adoption
- More target adapters (LangServe, A2A, MCP)
- Scheduled re-scans using attack memory

## Responsible use

RedAgent is a defensive tool. Only test AI systems you own or have written permission to test.

## Acknowledgements

I built RedAgent solo for the Google Cloud Rapid Agent Hackathon (Arize track), using Google ADK, Gemini on Vertex AI and Arize Phoenix.

## License

[MIT](LICENSE)
