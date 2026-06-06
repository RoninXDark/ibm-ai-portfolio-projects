# UFC Rules and Fight Results RAG Assistant

Retrieval-augmented generation notebook that answers UFC event and rules questions using context from a UFC article and the Unified Rules of MMA PDF.

## What This Project Shows

- Compares direct LLM answers with retrieval-grounded answers.
- Converts web and PDF sources with Docling.
- Creates text chunks suitable for vector search.
- Uses Hugging Face sentence-transformer embeddings.
- Stores and retrieves chunks with Chroma.
- Uses Gemini to answer only from retrieved context.

## Tech Stack

- Python
- LangChain
- Gemini via `langchain-google-genai`
- Docling
- Chroma
- Hugging Face embeddings

## Environment

Copy `.env.example` to `.env` if you want to manage the Gemini key outside the notebook:

```bash
GOOGLE_API_KEY=your_google_api_key_here
```

The notebook also prompts securely for the key with `getpass` if the variable is not set.

## Run

```bash
pip install -r requirements.txt
jupyter lab ufc-rag-assistant.ipynb
```

## Portfolio Notes

This project demonstrates a practical RAG pattern: collect multiple sources, convert them into chunks, retrieve evidence, and force the answer to stay grounded in context.
