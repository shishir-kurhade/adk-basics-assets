# ADK Basics — Workshop Notebooks

Three hands-on Colab Enterprise notebooks covering Google's [Agent Development Kit (ADK)](https://google.github.io/adk-docs/) from first principles through deployment and evaluation.

## Notebooks

| # | Notebook | What you'll learn |
|---|---|---|
| 1 | [`01_adk_basics.ipynb`](./01_adk_basics.ipynb) | Core ADK concepts — agents, tools, session state, and multi-agent patterns |
| 2 | [`02_adk_intermediate_and_deployment.ipynb`](./02_adk_intermediate_and_deployment.ipynb) | Callbacks, structured I/O with Pydantic, LoopAgent, and deploying to Vertex AI Agent Engine |
| 3 | [`03_adk_evaluation.ipynb`](./03_adk_evaluation.ipynb) | Testing and QA — built-in ADK evals, response quality metrics, Vertex AI Gen AI Evaluation Service, and CI/CD integration |

---

## Notebook 1 — ADK Basics (45 min)

Covers the foundational building blocks of ADK.

**Sections:**
- Setup — install `google-adk` and authenticate
- Section 1 — Your first `LlmAgent`
- Section 2 — Adding function tools (and how they work under the hood)
- Section 3 — `ToolContext` and session state (scoping: session / app / user / temp)
- Section 4 — Multi-agent systems: Sequential, Parallel, and LLM-driven delegation patterns
- Section 5 — Putting it all together: a complete multi-agent pipeline

**Prerequisites:** A Google Cloud project with Vertex AI API enabled.

---

## Notebook 2 — Intermediate & Deployment (60 min)

Builds on Notebook 1 with production-ready patterns.

**Sections:**
- Section 1 — Callbacks (before/after agent and model hooks)
- Section 2 — Structured I/O with Pydantic schemas + `AgentTool`
- Section 3 — `LoopAgent` for iterative refinement with state threading
- Section 4 — Deploying an agent to Vertex AI Agent Engine

**Prerequisites:** Complete Notebook 1 first.

---

## Notebook 3 — Evaluation & QA (60 min)

Covers how to measure and continuously improve agent quality.

**Sections:**
- Section 1 — ADK built-in evaluation (tool trajectory matching: exact, in-order, any-order)
- Section 2 — Response quality metrics and building eval datasets
- Section 3 — Vertex AI Gen AI Evaluation Service (pre-built metrics, scoring)
- Section 4 — CI/CD integration (running eval sets from the command line)

**Prerequisites:** Complete Notebooks 1 and 2 first.

---

## How to Use

### Option A — Open in Colab Enterprise (recommended)

1. In your Google Cloud Console, go to **Colab Enterprise**
2. Click **Import notebook** and paste the GitHub URL of any notebook, or clone this repo into your Colab environment
3. Run all cells top to bottom — setup cells install dependencies and configure auth automatically using Application Default Credentials

### Option B — Run locally

```bash
pip install google-adk>=1.25.1 google-cloud-aiplatform
jupyter notebook
```

Set the following environment variables before running:

```bash
export GOOGLE_CLOUD_PROJECT="your-project-id"
export GOOGLE_CLOUD_LOCATION="us-central1"
export GOOGLE_GENAI_USE_VERTEXAI="1"
```

---

## Requirements

- Python 3.10+
- Google Cloud project with Vertex AI API enabled
- `google-adk >= 1.25.1`
- Application Default Credentials (`gcloud auth application-default login`)

---

## Resources

- [ADK Documentation](https://google.github.io/adk-docs/)
- [ADK GitHub](https://github.com/google/adk-python)
- [Vertex AI Agent Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)
- [Vertex AI Gen AI Evaluation](https://cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-overview)
