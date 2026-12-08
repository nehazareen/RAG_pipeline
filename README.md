# RAG Pipeline Crash Course

A beginner-friendly, notebook-based course that teaches Retrieval-Augmented
Generation (RAG) from the ground up. The project builds a question-answering
system over a fictional company knowledge base and explains each stage before
combining it into a complete pipeline.

## What is RAG?

RAG gives an LLM relevant text at answer time instead of relying only on
information learned during training. A RAG pipeline has three stages:

1. **Retrieve** relevant chunks from a document collection.
2. **Augment** the prompt with those chunks and their source information.
3. **Generate** an answer grounded in the retrieved context.

This repository first implements every stage in plain Python, then shows the
same pipeline using LangChain.

## Sample knowledge base

The [data](data/) directory contains six fictional Aurora Dynamics documents:

- Company overview
- Carrier X2 product guide
- Employee leave policy
- Remote work policy
- Support runbook
- Q1 2025 update

The content is self-contained and fictional, making it useful for testing
retrieval and checking whether answers are grounded in supplied documents.

Example questions include:

- How many vacation days do employees receive?
- What is the Carrier X2 battery life?
- How many employees does Aurora Dynamics have?
- Where is the support escalation matrix?
- What are the remote-work rules outside an employee's country?

## Course notebooks

Run the notebooks in numerical order.

| Notebook | Topic |
|---|---|
| [01-what-is-rag.ipynb](notebooks/01-what-is-rag.ipynb) | RAG concepts and the retrieve/augment/generate loop |
| [02-calling-an-llm.ipynb](notebooks/02-calling-an-llm.ipynb) | OpenAI chat completions, roles, and temperature |
| [03-embeddings.ipynb](notebooks/03-embeddings.ipynb) | Text embeddings and cosine similarity |
| [04-chunking.ipynb](notebooks/04-chunking.ipynb) | Chunk sizing and overlap |
| [05-vector-search.ipynb](notebooks/05-vector-search.ipynb) | ChromaDB setup and semantic search |
| [06-build-a-rag-pipeline.ipynb](notebooks/06-build-a-rag-pipeline.ipynb) | A complete hand-built RAG pipeline |
| [07-rag-with-langchain.ipynb](notebooks/07-rag-with-langchain.ipynb) | Rebuilding the pipeline with LangChain |

The extra [what-is-rag.ipynb](notebooks/what-is-rag.ipynb) notebook is an
alternate introductory exercise.

## Prerequisites

- Python 3.10 or newer
- JupyterLab
- An OpenAI API key for the default notebook configuration
- Optional: Ollama for a local-model alternative

## Setup

Detailed cross-platform instructions are available in [SETUP.md](SETUP.md).

### Linux and macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```dotenv
OPENAI_API_KEY=your_api_key_here
```

Never commit `.env` or API keys to source control.

### Start Jupyter

```bash
jupyter lab
```

Open [01-what-is-rag.ipynb](notebooks/01-what-is-rag.ipynb) and run the cells
with **Shift+Enter**.

> The notebook working directory is normally `notebooks/`. Notebook 05 creates
> the local `chroma_db/` collection, and notebook 06 expects that collection to
> be present before it runs.

## Project structure

```text
.
├── data/                  # Six fictional source documents
├── notebooks/             # Sequential RAG course notebooks
├── requirements.txt       # Python dependencies
├── SETUP.md               # Detailed installation guide
├── LICENSE                # MIT license
└── README.md
```

## Dependencies

The requirements cover Jupyter, OpenAI, environment loading, tokenization,
ChromaDB, and LangChain:

- `jupyter`
- `python-dotenv`
- `openai`
- `tiktoken`
- `chromadb`
- `langchain`
- `langchain-openai`
- `langchain-chroma`
- `langchain-text-splitters`

## Cost

The default examples use `gpt-4o-mini` and
`text-embedding-3-small`. Completing the course should cost only a few cents
with a funded OpenAI account, though usage and pricing vary by provider.

[SETUP.md](SETUP.md) also describes using Ollama for local models.

## Troubleshooting

- **API key is not loaded:** confirm `.env` is in the project root and contains
  `OPENAI_API_KEY`.
- **Jupyter cannot import a package:** activate `.venv`, restart Jupyter, and
  launch it from the active environment.
- **Notebook 06 reports an empty collection:** run notebook 05 first.
- **An API request fails because of quota:** verify billing and API usage in
  your provider account.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
