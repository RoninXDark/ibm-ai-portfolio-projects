# Nonprofit Annual Report RAG Analysis

RAG notebook for analyzing a nonprofit annual report PDF with document conversion, vector search, and grounded question answering.

## What This Project Shows

- Converts an annual report PDF from a public archived source.
- Extracts and filters text chunks with Docling.
- Builds a Chroma vector store using MiniLM embeddings.
- Retrieves evidence for a finance and impact question.
- Uses Gemini to answer only from retrieved report context.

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
jupyter lab nonprofit-report-rag.ipynb
```

## Portfolio Notes

This project is a clear applied AI example: it turns a long PDF report into searchable evidence and answers a business-style question from that evidence.
