
# ResearchScout AI

**An agentic research and learning assistant with conditional web search, structured responses and self-evaluation.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-Validation-E92063?style=flat-square)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-536DFE?style=flat-square)
![Ollama](https://img.shields.io/badge/LLM-Ollama-000000?style=flat-square)
![Tavily](https://img.shields.io/badge/Search-Tavily-0891B2?style=flat-square)

[Live Application](https://researchscout-ai.streamlit.app/) ·
[Architecture](#architecture) ·
[Installation](#getting-started) ·
[Limitations](#limitations)

---

## Overview

ResearchScout AI is a Python-based research assistant that determines whether a user's question requires external information or can be answered using an LLM's existing knowledge.

Instead of performing web searches for every query, the application uses a conditional decision layer to route questions through either a direct synthesis workflow or an external retrieval workflow.

Generated responses undergo a structured reflection stage, with an additional revision pass when the initial response requires improvement.

I developed this project during the **Himshikhar Summer Programme at IIT Mandi (2026)** to explore agentic workflows, tool integration and structured LLM responses.

## Engineering Highlights

| Component | Implementation |
|---|---|
| Search routing | LLM-based classification with a keyword-based heuristic override |
| External retrieval | Tavily search with result normalisation |
| Model integration | DeepSeek API and local Ollama support |
| Structured responses | Pydantic models and JSON validation |
| Error recovery | Conditional JSON repair for malformed model responses |
| Reflection | Model-generated evaluation and conditional response revision |
| Observability | Search decisions, retrieved results, response time and reflection output |
| Interfaces | Streamlit dashboard and command-line interface |
| Export | Complete execution output as JSON |

## Architecture

ResearchScout uses a single orchestrator with multiple processing stages rather than independently autonomous agents.

```mermaid
flowchart TD
    A[User Question] --> B[LLM Search Decision]
    B --> C[Heuristic Override]
    C --> D{External Search Required?}

    D -->|No| E[Direct Synthesis]
    D -->|Yes| F[Tavily Search]

    F --> G{Results Available?}
    G -->|Yes| H[Search-informed Synthesis]
    G -->|No| I[Insufficient Evidence Response]

    E --> J[Reflection Review]
    H --> J
    I --> J

    J --> K{Revision Requested?}
    K -->|Yes, with notes| L[Response Revision]
    K -->|No| M[Final Response]
    L --> M

    M --> N[Streamlit UI or CLI]
    M --> O[JSON Output]
```

### Design decisions

**Conditional tool usage**

The search decision combines LLM-based classification with a deterministic heuristic for potentially time-sensitive questions. This is intended to avoid unnecessary search calls while still retrieving external information when appropriate.

**Structured model outputs**

Search decisions, search results, responses and reflection reviews are represented using Pydantic models. Invalid JSON can trigger a repair request before the output is rejected.

**Insufficient-evidence handling**

When a question requires external search but no results are available, the synthesis stage generates an explicit insufficient-evidence response rather than directly substituting an answer from internal model knowledge.

**Provider flexibility**

The LLM integration supports DeepSeek through an OpenAI-compatible API and Ollama for local model inference.

## Application Walkthrough

### 1. Dashboard

![ResearchScout dashboard](screenshots/dashboard.png)

The Streamlit interface provides a question input, provider information, example queries and session-level question history.

### 2. Direct synthesis

![Direct synthesis example](screenshots/linear_regression.png)

Example query:

> What is Linear Regression?

A foundational question can be routed directly to the synthesis stage without external search.

### 3. Search-informed synthesis

![External search example](screenshots/agentic_ai_search.png)

Example query:

> Latest developments in Agentic AI

Time-sensitive questions can trigger Tavily search. Retrieved results are passed to the synthesis stage as structured data.

### 4. Reflection and revision

![Reflection review](screenshots/reflection.png)

The reflection stage evaluates:

- Response completeness
- Educational value
- Source usage
- Whether revision is necessary

When revision is requested and actionable notes are available, the agent performs an additional generation pass.

## Technology Stack

| Layer | Technologies |
|---|---|
| Application | Python |
| User interface | Streamlit |
| Hosted LLM | DeepSeek |
| Local LLM | Ollama |
| Search | Tavily |
| Validation | Pydantic |
| Configuration | python-dotenv |
| Version control | Git and GitHub |

## Getting Started

### Prerequisites

- Python 3.11 or a compatible Python environment
- DeepSeek API credentials or a running Ollama installation
- Tavily API credentials for external web search

### 1. Clone the repository

```bash
git clone https://github.com/divyabhanu-rana/researchscout-ai.git
cd researchscout-ai
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env`.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Linux or macOS:

```bash
cp .env.example .env
```

#### DeepSeek configuration

```env
LLM_PROVIDER=deepseek
DEEPSEEK_API_KEY=your_api_key
DEEPSEEK_MODEL=deepseek-chat
DEEPSEEK_BASE_URL=https://api.deepseek.com
TAVILY_API_KEY=your_api_key
MAX_SEARCH_RESULTS=5
LLM_MAX_RETRIES=1
REQUEST_TIMEOUT_S=45
```

#### Optional: Ollama configuration

Install Ollama and download the configured model:

```bash
ollama pull qwen3:8b
```

Update `.env`:

```env
LLM_PROVIDER=ollama
OLLAMA_MODEL=qwen3:8b
```

Ensure the Ollama service is running before launching the application.

A local LLM does not make the entire application offline: external search still requires access to Tavily.

Never commit API credentials or your private `.env` file.

## Running the Application

### Streamlit interface

```bash
streamlit run app.py
```

Open:

http://localhost:8501

### Command-line interface

```bash
python cli.py "Explain retrieval-augmented generation"
```

The CLI returns the complete structured execution output as JSON, making it useful for debugging and manual evaluation.

## Response Structure

Each execution returns an `AgentRunOutput` containing:

| Field | Purpose |
|---|---|
| `user_query` | Original question |
| `decision` | Search-routing decision and explanation |
| `tool_used` | Selected search tool |
| `search_results` | Normalised retrieval results |
| `response` | Final educational response |
| `reflection` | Structured reflection review |

The Streamlit interface also allows users to download this execution output as a JSON report.

## Manual Evaluation

The following queries can be used to inspect different execution paths.

| Query | Expected behaviour |
|---|---|
| What is gradient descent? | Direct synthesis |
| Compare supervised and unsupervised learning | Direct synthesis |
| Latest developments in agentic AI | External search |
| Recent papers on explainable AI | External search |
| Empty question | Input validation |

These are suggested manual evaluation cases, not measured accuracy results.

Additional checks include inspecting malformed model responses, unavailable search services and the consistency of generated source references.

## Project Structure

```text
researchscout-ai/
├── agent.py            # LLM client and agent orchestration
├── app.py              # Streamlit interface
├── cli.py              # Command-line interface
├── config.py           # Environment-based configuration
├── models.py           # Pydantic schemas
├── prompts.py          # Decision and synthesis prompts
├── tools.py            # Tavily search integration
├── screenshots/       # Application demonstrations
├── requirements.txt   # Python dependencies
├── .env.example       # Configuration template
└── README.md
```

## Limitations

ResearchScout is an educational research prototype, not a production research verification service.

- Search classification is heuristic and model-dependent.
- Generated answers and citations are not independently fact-checked.
- Reflection is performed by an LLM rather than an external evaluator.
- The revision stage does not include a second reflection pass.
- Search failures and empty search results currently share the same fallback path.
- Configured request timeouts are not yet consistently enforced by the provider implementation.
- Session history is not persistent across application sessions.
- A dedicated automated regression test suite is not yet included.
- Latency, cost savings and response accuracy have not been systematically benchmarked.

Users should independently verify information before relying on generated research responses.

## Future Work

- Automated regression tests using mocked LLM and search responses
- Independent citation and source verification
- Improved search failure reporting
- Provider-level timeout and retry enforcement
- Evaluation of routing accuracy, latency and token consumption
- Research paper ingestion
- Persistent research sessions
- Vector-based document retrieval

## Author

**Divyabhanu Rana**

BSc (Honours) Data Science and Artificial Intelligence  
CHRIST (Deemed to be University), Delhi NCR

Developed during the IIT Mandi Himshikhar Summer Programme, 2026.

[GitHub](https://github.com/divyabhanu-rana) ·
[LinkedIn](https://www.linkedin.com/in/divyabhanu-rana-68a89a31b/)

---

*An exploration of conditional tool usage, structured generation and reliability in agentic AI applications.*
