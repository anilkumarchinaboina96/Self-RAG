# Self-RAG

Self-RAG is a Jupyter notebook demonstration of a self-reflective retrieval-augmented generation workflow. A LangGraph state machine retrieves documents for every question, checks retrieved passages for relevance, and verifies generated answers against their source context. Answers are limited to retrieved document content; when that content does not support an answer, the notebook abstains.

## How it works

1. Load PDF documents with `PyPDFLoader`.
2. Split the documents into chunks of 600 characters with 150 characters of overlap.
3. Generate local embeddings with `sentence-transformers/all-MiniLM-L6-v2` and index them in FAISS. Retrieval returns the top four chunks.
4. Retrieve documents for every question. There is no general-knowledge answer path.
5. Ask the chat model to judge whether each retrieved document is relevant to the question.
6. Generate an answer only from relevant context, then check whether its claims are supported. Unsupported answers can be revised up to 10 times; if support is still insufficient, the notebook abstains.
7. Check whether the answer is useful. If not, rewrite the retrieval query and search again, up to three rewrites.

## Models and services

- **Chat:** `Qwen/Qwen2.5-72B-Instruct` through Hugging Face Inference Providers (`provider="auto"`).
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2`, downloaded from Hugging Face and run locally. The first run downloads the model files; embedding requests do not use a hosted inference API.
- **Vector store:** FAISS, stored in memory while the notebook runs.
- **Orchestration:** LangGraph.

Hugging Face Inference Providers require a Hugging Face access token with inference access. Provider availability, quota, and charges depend on your Hugging Face account and the selected provider.

## Setup on Windows

Python 3.12 is recommended for the dependencies, including the Windows FAISS wheel. From PowerShell in the project directory:

```powershell
py -3.12 -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The execution-policy command is only needed if PowerShell blocks activation; its effect is limited to the current PowerShell session.

Create a `.env` file in the project directory and add your Hugging Face token:

```dotenv
HUGGINGFACEHUB_API_TOKEN=hf_your_token_here
```

The notebook loads `.env` and prompts for a token if this variable is not set. Do not commit `.env` or share your token.

## Run the notebook

1. Open `self_rag.ipynb` in VS Code.
2. Select the project's `.venv` as the notebook kernel.
3. In the document-loading cell, replace the example PDF paths with paths to your own files. The current paths point to a local `Documents\s3workspace` directory and those PDFs are not included in the repository.
4. Run the notebook cells from top to bottom.

The final cell runs the graph once and prints retrieved sources, support evidence, usefulness assessment, and final answer. Model calls require access to the configured Hugging Face Inference Provider. Its text-generation endpoint uses greedy decoding (`do_sample=False`); hosted inference may still vary across provider implementations or model updates.

## Dependencies

Install the project's Python dependencies with:

```powershell
python -m pip install -r requirements.txt
```
