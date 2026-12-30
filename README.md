# LaunchGood Ops Copilot

A human-review workflow prototype for **synthetic campaign cases**. It brings campaign context, evidence, local policy references, structured assessments, reviewer decisions, and an audit history into one interface.

> AI prepares the decision; humans own the consequence.

**[Open the demo](https://launchgood-ops-copilot.vercel.app/) · [API documentation](https://launchgood-ops-copilot-m9jo.onrender.com/docs) · [Backend health](https://launchgood-ops-copilot-m9jo.onrender.com/health) · [Engineering docs](docs/README.md)**

The implemented assessment provider is deterministic (`mock`), and retrieval uses local hash-based embeddings over two synthetic policy documents. This demonstrates the review workflow and its boundaries; it does not establish live-LLM quality or real LaunchGood policy verification. The project uses synthetic fixtures rather than real campaign records.

![Synthetic campaign review dashboard](docs/assets/screenshots/07-verified-queue.jpg)

*10 November local review capture with synthetic fixtures. Pending risk is separate from assessed risk; case counts reflect the QA state. Confidence is a demo score, and estimated time saved assumes 18 minutes per assessed case rather than a measured productivity improvement.*

## Walk through a case

1. **Open a case** from the queue and inspect campaign details, support messages, updates and initial risk signals.
2. **Run an assessment** to normalize the case, retrieve local policy excerpts, extract evidence, identify conflicts and validate a structured recommendation.
3. **Review the result** across Evidence, Retrieved Policies, Source Timeline and Uncertainty & Conflicts.
4. **Record a human decision**: approve, modify, reject or escalate, with optional overrides and reviewer notes. The backend checks the case lifecycle before recording the decision and related audit event.

![Conflict assessment and recorded human decision](docs/assets/screenshots/08-verified-conflict-review.jpg)

*Verified local case 1003: the HIGH/HIGH AI assessment, LOW demo confidence, conflict flags and recorded reviewer overrides remain distinct. Synthetic reviewer notes are shown; this is not a real campaign decision.*

<details>
<summary>Mobile recorded-decision view</summary>

<img src="docs/assets/screenshots/09-verified-mobile-decision.jpg" alt="Recorded human decision on a 390-pixel-wide browser" width="390" />

</details>

## Implemented scope

| Area | Current implementation |
| --- | --- |
| Interface | Next.js 14 / React / Tailwind dashboard, case workspace and evaluation page |
| API and services | FastAPI routes for cases, assessment, decisions, audit history and evaluation |
| Workflow | Explicit sequential Python runner with bounded assessment-validation retries |
| Assessment provider | `FakeLLMProvider`, using normalized synthetic signals and a validated response schema |
| Retrieval | `LocalPolicyIndex` with 256-dimensional token-hash vectors, cosine ranking and grounding thresholds |
| Policy corpus | Two versioned, explicitly synthetic Markdown policies under `data/policies/` |
| Persistence | SQLite-backed cases, assessments, decisions and audit events; evaluation-run lookup is held in memory |
| Demo data | Five synthetic case fixtures, seeded when the API starts and their IDs are absent |

```mermaid
flowchart TD
    UI[Next.js reviewer interface] --> API[FastAPI routes and services]
    API --> WF[Sequential assessment workflow]
    WF --> RET[Hash vectors and cosine retrieval]
    RET --> POL[Two synthetic policy documents]
    WF --> MOCK[Deterministic assessment provider]
    MOCK --> VAL[Schema validation and uncertainty flags]
    VAL --> REVIEW[Human review and decision]
    REVIEW --> DB[SQLite records and audit events]
```

The active runner is [AssessmentWorkflow](app/workflow/runner.py), rather than a compiled LangGraph graph. A FAISS index adapter exists in [app/rag/index.py](app/rag/index.py), but the API constructs the local cosine index. Installing optional `rag` dependencies does not switch that wiring to FAISS or a trained embedding model.

The [provider factory](app/providers/factory.py) accepts `mock`, `fake` and `deterministic` aliases. OpenAI, Anthropic and Gemini are reserved options that raise configuration/implementation errors; adding an API key alone does not enable a live adapter.

## Run locally

Use **Python 3.11+** and **Node.js 20** (the version used by CI).

### Backend

```bash
git clone https://github.com/KhuzaimaHassan/launchgood-ops-copilot.git
cd launchgood-ops-copilot
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash, then run:

```bash
python -m pip install -e ".[api,dev]" httpx python-dotenv
cp .env.example .env
python -m uvicorn app.api.main:app --env-file .env --host 127.0.0.1 --port 8000
```

The explicit `--env-file` loads `.env`; `AppConfig.from_env()` otherwise reads the process environment. `python-dotenv` enables that Uvicorn option, and `httpx` supports the API tests.

The supplied configuration uses `LLM_PROVIDER=mock`, so no external model key is required. SQLite and the local policy corpus are initialized by the application. Open [local health](http://localhost:8000/health) and [local API docs](http://localhost:8000/docs). The health route returns `{"status":"ok"}`; it is not a quality evaluation.

### Frontend

Create `frontend/.env.local` with:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Set this explicitly for local work: the current frontend default points to the hosted Render backend. In another terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The dashboard and case pages use this API URL. An optional Streamlit interface also exists at `app/ui/streamlit_app.py`; the screenshots above show the Next.js interface.

## Connected mode and offline preview

The [frontend API client](frontend/src/lib/api.ts) can substitute bundled cases and assessment/evaluation examples when a network request fails. These fallback assessments are labeled as offline demo results and are not persisted. A visible interface alone therefore does not prove that analysis reached FastAPI.

Decision submission requires a successful backend request. The client reports failure when it cannot record a decision; it does not manufacture a successful offline decision. Backend HTTP errors are generally surfaced instead of being treated as network-fallback results.

The hosted backend may sleep or restart. With the checked-in free-tier Render setup, its local SQLite file is instance-bound and can be reset during restarts/redeploys. Evaluation-run lookup is in memory and is also lost when the process restarts.

## Verification and five-case evaluation

From the repository root, with the backend environment active:

```bash
python -m pytest tests -q
python -m ruff check app tests
```

Actual browser clicks, reloads and resized layouts passed on the isolated local stack at **390×844, 1024×768 and 1440×900** on 10 November. This covers queue filters, assessment, MODIFY submission, persisted summary, uncertainty/audit controls and benchmark behavior; all four decision actions have API test coverage. It is not a physical-device or production deployment claim.

CI runs the backend tests/lint and a frontend production build. A local source check on **November 10, 2026** passed **37 tests**, including provider selection, retrieval, case lifecycle, decision recording, evaluation and API integration using synthetic data.

The local deterministic evaluation over all five committed case fixtures produced:

| Dimension | Matching cases | Agreement |
| --- | ---: | ---: |
| Category | 5 / 5 | 100% |
| Recommended action | 5 / 5 | 100% |
| Escalation flag | 5 / 5 | 100% |
| Risk | 5 / 5 | 100% |
| Priority | 5 / 5 | 100% |

All five workflows completed without execution errors and matched the unchanged expected labels. The 6 November baseline scored 80% for risk/priority because case-1003 ignored conflicts when no intake risk signal existed; the corrected mock rule now considers detected conflicts. Completion counts and label agreement remain separate measures; `succeeded=5` alone does not establish agreement.

These are exact-match fractions on a small synthetic fixture set, not live-model, real-campaign or independently held-out quality measurements. The benchmark page starts without results until run. Its bundled offline benchmark remains a separately labeled static example and identifies a different mismatch (`case-1004`); it is not execution evidence. New assessments apply documented uncertainty caps; saved historical scores remain unchanged. See [review semantics](docs/product/review-semantics.md) and the [acceptance evidence](docs/testing/acceptance-matrix.md) for scope and browser-verification limits. The [evaluation test](tests/test_evaluation.py), [service](app/services/services.py), and [ground truth](data/evaluation/ground_truth.json) define the actual backend evaluation.

## More interface views

<details>
<summary>Open the existing screenshot gallery</summary>

These captures illustrate interface layouts and captured states. Some case pages were captured before analysis; filenames alone do not establish that a conflict, citation warning or decision submission is visible. The benchmark image is an existing UI capture rather than the fresh local evaluation above.

**Conflicting-information case, before assessment**

![Conflicting-information case awaiting assessment](docs/assets/screenshots/03-case-1003-conflicting-evidence.png)

**No-policy scenario page**

![No-policy case workspace](docs/assets/screenshots/04-case-1004-no-policy-grounding.png)

**Decision rail, with assessment still required**

![Decision rail before assessment](docs/assets/screenshots/05-decision-rail-submission.png)

**Evaluation interface and captured example results**

![Existing evaluation interface capture](docs/assets/screenshots/06-evaluation-benchmark.png)

**Tablet and phone layout captures**

![Tablet layout at 1024 by 768](docs/assets/screenshots/07-responsive-tablet-1024x768.png)

![Phone layout at 390 by 844](docs/assets/screenshots/08-responsive-mobile-390x844.png)

</details>

## Prototype boundaries

- **Human review is a workflow boundary.** Decisions are recorded with a supplied reviewer ID; the API does not implement reviewer authentication or role-based authorization.
- **Audit history is application data.** Events are stored in SQLite; the UI label “Immutable Audit Trail” does not establish cryptographic tamper resistance or durable archival storage.
- **Policy grounding is local and synthetic.** Source IDs and excerpts support inspection, but the prototype does not verify compliance against an authoritative LaunchGood policy service.
- **Assessment scores are deterministic.** Confidence values are demo heuristics rather than calibrated probabilities. The dashboard's time-saved estimate is an assumption.
- **Live providers and LangGraph orchestration remain future work.** Existing docs/UI labels describing those designs should be read alongside the active implementations linked above.

## Engineering references

Comprehensive engineering documentation is available under [`docs/`](docs/README.md):

- **Product ([`docs/product/`](docs/product/README.md)):** [`PRD.md`](docs/product/PRD.md), [`requirements.md`](docs/product/requirements.md), [`user-flows.md`](docs/product/user-flows.md), [`decision-log.md`](docs/product/decision-log.md) (D-001 through D-009)
- **Architecture ([`docs/architecture/`](docs/architecture/README.md)):** [`architecture.md`](docs/architecture/architecture.md), [`system-design.md`](docs/architecture/system-design.md), [`ai-workflow.md`](docs/architecture/ai-workflow.md), [`rag-design.md`](docs/architecture/rag-design.md), [`data-model.md`](docs/architecture/data-model.md), and ADRs ([`ADR-001`](docs/architecture/adr/ADR-001-architecture-style.md), [`ADR-002`](docs/architecture/adr/ADR-002-agent-orchestration.md), [`ADR-003`](docs/architecture/adr/ADR-003-rag-storage.md), [`ADR-004`](docs/architecture/adr/ADR-004-llm-strategy.md), [`ADR-005`](docs/architecture/adr/ADR-005-deployment-strategy.md))
- **AI & Evaluation ([`docs/ai/`](docs/ai/README.md)):** [`evaluation.md`](docs/ai/evaluation.md), [`model-strategy.md`](docs/ai/model-strategy.md), [`prompts-and-schemas.md`](docs/ai/prompts-and-schemas.md)
- **Data & Knowledge Base ([`docs/data/`](docs/data/README.md)):** [`data-contracts.md`](docs/data/data-contracts.md), [`policy-knowledge-base.md`](docs/data/policy-knowledge-base.md), [`synthetic-dataset.md`](docs/data/synthetic-dataset.md)
- **Development ([`docs/development/`](docs/development/README.md)):** [`setup.md`](docs/development/setup.md), [`implementation-plan.md`](docs/development/implementation-plan.md), [`coding-standards.md`](docs/development/coding-standards.md)
- **Testing & QA ([`docs/testing/`](docs/testing/README.md)):** [`test-strategy.md`](docs/testing/test-strategy.md), [`acceptance-matrix.md`](docs/testing/acceptance-matrix.md), [`failure-cases.md`](docs/testing/failure-cases.md)
- **Deployment & Operations ([`docs/deployment/`](docs/deployment/README.md)):** [`deployment-guide.md`](docs/deployment/deployment-guide.md), [`configuration.md`](docs/deployment/configuration.md), [`operations.md`](docs/deployment/operations.md), [`health-check.md`](docs/deployment/health-check.md), [`demo-checklist.md`](docs/deployment/demo-checklist.md)
