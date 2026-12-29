# AI Operations Copilot

An incident-triage application for operational signal extraction, knowledge retrieval, SLA risk scoring and recommended next actions. It uses synthetic incident data and supports offline execution.

## Implemented capabilities

- Developed incident triage, signal extraction, similarity retrieval and rule-based SLA risk scoring.
- Integrated optional LangGraph orchestration with deterministic and Transformers-backed response composition.
- Built FastAPI and Streamlit interfaces for incident analysis and recommended actions.
- Included synthetic operational datasets and automated core-logic tests.

## Problem and approach

Given an incident, ticket, alarm burst, or noisy operational summary, the system:

1. extracts the likely service, severity, and key signals
2. searches similar incidents and knowledge-base articles
3. estimates SLA risk
4. drafts a grounded response
5. suggests next actions and escalation guidance
6. surfaces agentic AI tips for building similar systems

## Architecture

```mermaid
flowchart LR
  A[Incident / Ticket Text] --> B[Signal Extraction]
  B --> C[Similarity Search]
  B --> D[SLA Risk Scoring]
  C --> E[LangGraph Orchestration]
  D --> E
  E --> F[Response Composer]
  F --> G[FastAPI]
  F --> H[Streamlit UI]
  F --> I[JSON API]
```

## Advantages and trade-offs

Rule-based signal extraction and SLA scoring are separated from response composition. The default responder works without a model call, while an optional local model can compose responses. Retrieval and severity estimates are based on demo data and rules, not validated incident outcomes.

## Repository structure

- `src/agentic_ops_copilot/engine.py` - core orchestration and analysis
- `src/agentic_ops_copilot/graph_app.py` - optional LangGraph workflow
- `src/agentic_ops_copilot/llm_backends.py` - rule-based and Transformers-backed responders
- `src/agentic_ops_copilot/retrieval.py` - lightweight ranking and signal extraction
- `src/agentic_ops_copilot/api.py` - FastAPI service
- `src/agentic_ops_copilot/streamlit_app.py` - front-end application
- `data/` - synthetic incidents and KB articles
- `tests/` - core logic tests

## Installation and usage

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m agentic_ops_copilot.cli --sample 1
```

Run the API:

```bash
uvicorn agentic_ops_copilot.api:app --reload
```

Run the UI:

```bash
streamlit run src/agentic_ops_copilot/streamlit_app.py
```

## Optional local model mode

By default the application uses a rule-based responder so the repository stays usable offline and easy to understand.

If you install `transformers`, you can switch to a local text-generation backend:

```bash
COPILOT_BACKEND=transformers COPILOT_TRANSFORMERS_MODEL=distilgpt2 python -m agentic_ops_copilot.cli --sample 1
```

A vLLM-served endpoint can be integrated through a separate backend adapter.

## Engineering patterns

Engineering patterns covered by the application:

- keep tool outputs small and typed
- separate retrieval from reasoning
- use explicit review gates for risky steps
- measure latency and cost per node
- prefer fallbacks when context is weak
- use structured outputs for downstream automation

## Testing

```bash
python -m unittest discover -s tests -p "test_*.py"
```

## Incident data

Synthetic incident scenarios:

- packet loss
- alarm floods
- SMS delivery degradation
- billing delays
- authentication latency
- release-related incidents

## Notes on LangChain and LangGraph

This repo uses the current pattern of:

- tool functions for retrieval and policy checks
- graph orchestration for the step-by-step flow
- a responder that can be swapped between deterministic and model-backed output

The responder interface supports replacing the default rule-based backend with a model-backed implementation.

## Limitations

The application uses synthetic incidents. Operational deployment requires calibration against real incident outcomes.
