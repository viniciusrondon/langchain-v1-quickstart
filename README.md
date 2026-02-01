# LangChain v1: A Concise Overview of Modern AI Pipeline Development

A structured exposition of the latest LangChain framework updates (v1.x) and their role in streamlining the design, implementation, and deployment of AI pipelines and agentic workflows.

---

## Overview

This repository provides an introductory yet systematic exploration of the LangChain v1 ecosystem, with emphasis on the architectural and API improvements that facilitate the construction of production-grade AI applications. The material is organized as a series of Jupyter notebooks, each addressing a core concept through hands-on examples and code.

The framework's evolution toward a unified, middleware-driven architecture—coupled with native support for multi-provider model integration, structured outputs, and tool orchestration—significantly reduces the complexity traditionally associated with building reliable AI pipelines.

---

## Target Audience

This project is intended for:

- Developers transitioning from earlier LangChain versions to v1
- Practitioners seeking a rapid understanding of the current best practices for AI pipeline design
- Researchers and engineers exploring agent-based systems and LLM integrations

---

## Prerequisites

- **Python** ≥ 3.12  
- **Package manager**: [uv](https://github.com/astral-sh/uv) (recommended) or pip  

### API Keys

Configure the following environment variables (e.g., via `.env`):

- `OPENAI_API_KEY` — for OpenAI models (e.g., GPT-4)  
- `GOOGLE_API_KEY` — for Google Gemini models  

---

## Installation

```bash
# Using uv (recommended)
uv sync

# Or using pip
pip install -e .
```

---

## Project Structure

```
├── 01.setup.ipynb              # Initial setup and environment configuration
├── 01.updated_langchain/
│   ├── 01.langchain_intro.ipynb      # Introduction to agents and LLM orchestration
│   ├── 02.model_integration.ipynb    # Multi-provider model integration (OpenAI, Gemini)
│   ├── 03.tools.ipynb                # Tool definition and function calling
│   ├── 04.messages.ipynb             # Message handling and conversation structure
│   ├── 05.structured_output.ipynb    # Schema-enforced outputs (Pydantic, TypeDict)
│   └── 06.middleware.ipynb           # Middleware for logging, retries, and guardrails
├── main.py
├── pyproject.toml
└── README.md
```

---

## Contents

| Notebook | Topic | Description |
|----------|-------|-------------|
| **01.langchain_intro** | Agents & LLM Orchestration | Conceptual foundations of agent-based systems and the role of external tools (APIs, search, databases) in extending LLM knowledge. |
| **02.model_integration** | Model Integration | Unified initialization of chat models across providers via `init_chat_model()` (OpenAI, Google Gemini). |
| **03.tools** | Tools & Function Calling | Defining tools and binding them to models for structured, tool-augmented interactions. |
| **04.messages** | Message Handling | Construction and management of conversation messages (`HumanMessage`, `AIMessage`, `SystemMessage`). |
| **05.structured_output** | Structured Output | Enforcing response schemas with Pydantic and TypeDict for reliable downstream processing. |
| **06.middleware** | Middleware | Observability (logging, analytics), prompt/tool transformation, retries, fallbacks, and guardrails. |

---

## Key Framework Capabilities

- **Unified Model Interface**: Single entry point (`init_chat_model`) for multiple model providers.  
- **Structured Outputs**: Schema-validated responses suitable for APIs and automated workflows.  
- **Tool Orchestration**: Native function/tool calling for agentic behaviors.  
- **Middleware Pipeline**: Extensible interception layers for monitoring, transformation, and safety.  

---

## Dependencies

Core dependencies are specified in `pyproject.toml`:

- `langchain` ≥ 1.2.7  
- `langchain-openai` ≥ 1.1.7  
- `langchain-google-genai` ≥ 4.2.0  
- `langchain-community` ≥ 0.4.1  
- `python-dotenv` ≥ 1.2.1  

---

## Usage

1. Create a `.env` file in the project root with `OPENAI_API_KEY` and `GOOGLE_API_KEY`.  
2. Open the notebooks in order (01 → 06) and execute the cells.  
3. Optionally run `main.py` for a minimal CLI or script-based example.

---

## License

This project is provided as educational material. Please refer to the individual LangChain and third-party library licenses for usage and redistribution terms.


