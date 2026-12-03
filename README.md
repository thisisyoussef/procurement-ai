# Procurement AI

[![CI](https://github.com/thisisyoussef/procurement-ai/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thisisyoussef/procurement-ai/actions/workflows/ci.yml)

A buyer can describe a product in a sentence, but choosing a supplier means checking what each manufacturer can make, comparing lead times and landed costs, and asking for quotes when the numbers are uncertain. Procurement AI turns that brief into a ranked shortlist and a request for quote (RFQ) workflow.

[Live demo](https://frontend-production-9cd3.up.railway.app/) · [Sourcing workspace](https://frontend-production-9cd3.up.railway.app/product) (Google sign-in)

## Architecture

```mermaid
flowchart TD
    UI["Next.js workspace"] --> API["FastAPI project API"]
    Eval["Agentic Suite"] -->|"HTTP"| API
    API --> Parse["Parse requirements"]
    Parse --> Discover["Discover suppliers"]
    Discover --> Verify["Verify candidates"]
    Verify --> Compare["Compare cost, lead time, and risk"]
    Compare --> Recommend["Rank suppliers"]
    Parse -->|"Missing requirements"| Clarify["Ask buyer to clarify"]
    Clarify --> Discover
    Search["Supplier memory and web search"] --> Discover
    API <-->|"Project state and progress"| DB[("PostgreSQL")]
    Recommend --> Manual["Draft RFQs and approve manually"]
    Recommend --> Auto["Queue or send RFQs when configured"]
    Manual --> Email["Email delivery"]
    Auto --> Email
```

The [LangGraph definition](app/agents/orchestrator.py) wires the five sourcing stages and an optional outreach node. The [FastAPI project runner](app/api/v1/projects.py) calls the same stage functions in sequence, saving progress and pausing for clarification or, when enabled, steering input. The [outreach API](app/api/v1/outreach.py) supports manual approval and configurable automatic sending. The automatic start path filters candidates by verification score and caps the number contacted. The [scheduler](app/core/scheduler.py) processes queued drafts and follow-ups.

## Evals and results

| Check | What it measures | Evidence |
| --- | --- | --- |
| Sourcing scenarios | The external runner uses the HTTP API, handles clarifying questions, and records terminal status, duration, supplier counts, and logs. The completion rate is the share of runs that reach status `complete`. | [Bundled scenarios](agentic_suite/scenarios/default_scenarios.json) · [Runner](agentic_suite/runner.py) · [Aggregation](agentic_suite/aggregate.py) · [Artifact format](agentic_suite/README.md#output) |
| API regressions | 140 tests passed locally. The suite covers project lifecycle, dashboard queries, outreach approval, retries, and error handling. The API job uploads an `api-test-results` JUnit report. | [Test cases](tests/test_api/) · [CI results and artifacts](https://github.com/thisisyoussef/procurement-ai/actions/workflows/ci.yml) |

Live sourcing scores have not been published. The dry run checks report generation with simulated outcomes.

```bash
python -m agentic_suite --runs 5 --dry-run --disable-llm
```

For a live evaluation, start the API, configure [suite authentication](agentic_suite/README.md#auth), and run `python -m agentic_suite --runs 5 --base-url http://localhost:8000`. The suite writes per-run JSON and `aggregate_report.json` under `agentic_suite_outputs/<suite_id>/`.

## Run locally

Use Python 3.12 and Node.js 24. Run these commands from the repository root.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PROJECT_STORE_BACKEND=inmemory python -m uvicorn app.main:app --reload --port 8000
```

Start the frontend in a second terminal.

```bash
cd frontend
npm ci
npm run dev
```

Open the [local UI](http://localhost:3000) or [API docs](http://localhost:8000/docs). The in-memory store is enough to start the API and check [health](http://localhost:8000/health).

For signed-in sourcing, use [`.env.example`](.env.example) to create a local `.env`. Set `PROJECT_STORE_BACKEND=database`, point `DATABASE_URL` at PostgreSQL, and apply migrations with `python -m alembic upgrade head`. Set an `APP_SECRET_KEY`, an `ANTHROPIC_API_KEY`, and search credentials for the providers you plan to use. Set `GOOGLE_CLIENT_ID` on the backend and the matching `NEXT_PUBLIC_GOOGLE_CLIENT_ID` in [`frontend/.env.local`](frontend/.env.example) for Google sign-in. Supply `RESEND_API_KEY` and a verified `FROM_EMAIL` for email sending.

## Tests and CI

```bash
python -m pytest tests/test_api/
python -m pip install ruff==0.17.6
ruff check --select E9,F --ignore F401,F841 app automotive agentic_suite tests alembic
cd frontend
npm ci
npm run lint
npm run typecheck
```

GitHub Actions runs the API regression suite, Python lint, frontend lint, and TypeScript checks on pushes to `main` and on pull requests. [Workflow](.github/workflows/ci.yml)

## Design decisions

- **Save progress at stage boundaries.** The API records intermediate results for inspection and allows restarts from parsing or discovery. The project runner uses a background task in the API process, so startup recovery marks stale runs for retry. [Runner](app/api/v1/projects.py) · [Project store](app/services/project_store.py)
- **Combine stored leads with fresh search.** Discovery merges and deduplicates candidates from supplier memory and current web sources. A separate verification stage checks signals such as website quality, reviews, and business registration. [Discovery](app/agents/supplier_discovery.py) · [Verification](app/agents/supplier_verifier.py)
- **Escalate uncertain freight estimates.** A comparison rule replaces implausibly low international shipping estimates on heavy products with `Freight quote required`. Regression cases cover the guard and its domestic and high-volume exceptions. [Rule](app/agents/comparison_agent.py) · [Regression cases](tests/test_agents/test_comparison_agent.py)

## What's next

- Add a smoke test for project creation through RFQ drafting with delivery mocked.
- Add contract checks for the FastAPI response schemas and the frontend's TypeScript types.
- Publish redacted live eval reports with model and scenario versions, and score shortlist quality separately from project completion.

[Refactoring tracker](docs/REFACTORING_TRACKER.md) · [MIT license](LICENSE)
