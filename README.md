# LangChain Agent Fundamentals

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Framework-1C3C3C)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

Hands-on implementations of LLM integration, prompt engineering, tool calling, and composable AI workflows using LangChain and Google Gemini.

## Features

- LLM integration through a unified model interface
- Prompt engineering and dynamic templates
- Function-based agent tool calling
- LangChain Expression Language (LCEL)
- Runnable sequences
- Response and token usage inspection

## Architecture

```mermaid
flowchart LR
    A[Input Variables] --> B[Prompt Template]
    B --> C[Gemini Model]
    C --> D[AIMessage]
```

## Repository Structure

| Notebook | Implementation |
| --- | --- |
| `model_interaction.ipynb` | LLM initialization and invocation |
| `prompts.ipynb` | Prompt engineering techniques |
| `tools.ipynb` | Agent tool calling |
| `langchain_chains.ipynb` | LCEL and runnable sequences |

## Technology Stack

- Python 3.13
- LangChain
- Google Gemini
- Jupyter Notebook
- uv

## Getting Started

Install dependencies:

```bash
uv sync
```

Create a local environment file:

```bash
cp .env.example .env
```

On Windows CMD, use:

```cmd
copy .env.example .env
```

Configure your Google API key inside `.env`:

```env
GOOGLE_API_KEY=your_api_key_here
```

Open the notebooks in VS Code and select the project's virtual environment as the Jupyter kernel.

## Proof of Concept

A reusable chain composed using LCEL:

```python
chain = prompt_template | model
```

The chain accepts dynamic input variables and generates contextual responses through Google Gemini.

## Development Progress

- [x] LLM integration
- [x] Prompt engineering
- [x] Tool calling
- [x] Dynamic prompt templates
- [x] LCEL and runnable sequences

## About

An ongoing hands-on learning project focused on building practical foundations in generative AI and agentic AI development.