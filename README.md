---
title: openenv-sql-agent
emoji: 🤖
colorFrom: blue
colorTo: green
sdk: docker
---

# OpenEnv SQL Data Analyst Agent

An OpenEnv-compatible reinforcement/evaluation environment built for a **Meta Hackathon** (April 2026) that simulates an AI agent acting as a multi-turn SQL Data Analyst over a synthetic SQLite database.

**Links:** [Source Code](https://github.com/hemu1196/openenv-sql-agent)

---

## Overview

One-shot Text-to-SQL benchmarks often miss how analysts actually work with unfamiliar databases. This environment requires an agent to inspect database schemas, run iterative SQLite queries, recover from SQL errors, join across tables, and submit a final answer graded programmatically.

## Core Design

**Action Space (`SQLAgentAction`)**
- `action_type`: `"query"` (executes SQL capped at 50 rows) or `"submit"` (submits final text answer).
- `content`: Raw SQL statement or final answer string.

**Observation Space (`SQLAgentObservation`)**
- `feedback`: Error messages, query status, or task instructions.
- `rows_returned`: Integer row count.
- `columns`: Returned column names.
- `data`: Structured JSON list of rows.

**Task Tiers**
- **Easy:** Single-table lookup matching a parameter.
- **Medium:** Simple `JOIN` and aggregation (e.g., total revenue).
- **Hard:** Multi-table joins and grouping across the relational schema.

**Reward Logic**
- Maximum reward: `1.0`.
- Valid SQL exploration step: `+0.05`.
- Correct final answer matching the programmatic grader.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Environment Protocol | `openenv-core >= 0.2.2` | Multi-turn reset/step agent environment interface |
| API Server | FastAPI, Uvicorn, Pydantic | Containerized environment server (`server.app:app`) |
| Database | SQLite | Synthetic multi-table relational database |
| Inference Client | Python, OpenAI SDK | Baseline evaluation script (`inference.py`) |
| Packaging & Deploy | Docker, `uv.lock`, `pyproject.toml` | Hugging Face Spaces-compatible container (`port 7860`) |

## Screenshot

*No screenshot committed yet. Recommended capture: terminal output of `inference.py` or a client script running `reset()`, SQL schema inspection `step()`, and `submit()` reward output.*

## Getting Started

### Prerequisites
- Python 3.10+ (or Docker)

### Local Server (Docker)
```bash
git clone https://github.com/hemu1196/openenv-sql-agent.git
cd openenv-sql-agent
docker build -t openenv-sql-agent .
docker run -p 7860:7860 openenv-sql-agent
```

### Example Client Usage
```python
import asyncio
from client import SQLAgentEnv, SQLAgentAction

async def main():
    env = SQLAgentEnv(base_url="http://localhost:7860")
    await env.connect()

    result = await env.reset()
    result = await env.step(
        SQLAgentAction(action_type="query", content="SELECT name FROM sqlite_master WHERE type='table';")
    )
    print(result.observation.feedback)

    result = await env.step(SQLAgentAction(action_type="submit", content="Diana Prince"))
    print("Reward:", result.reward)

asyncio.run(main())
```

### Baseline Inference
`inference.py` wraps an OpenAI-compatible client (e.g., Hugging Face Inference endpoints) and logs `[START]`, `[STEP]`, and `[END]` markers to stdout.

## Known Limitations

- `openenv.yaml` and `pyproject.toml` still retain the starter package name `support-env` / `support_env`.
- No `.gitignore`, `.env.example`, automated `pytest` suite, or GitHub Actions CI workflow is currently included.
- Hosted Hugging Face Space URL is not linked in this repository.

## Roadmap (Planned)

- Rename `support_env` references cleanly across `openenv.yaml` and `pyproject.toml`.
- Add automated `pytest` tests verifying query row caps, SQL error feedback, and reward grading.
- Add `.gitignore`, `.env.example`, and a recorded terminal demo transcript.

## Author

**Hemachandra Pinjala** ([@hemu1196](https://github.com/hemu1196))

## License

No license file is currently included in this repository. All rights remain reserved by the author unless a license is explicitly added.
