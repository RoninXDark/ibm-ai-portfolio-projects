# Long-Form Book Summarization Pipeline

Document summarization workflow for Henry David Thoreau's *Walden* using Docling chunking, token-aware prompts, and a local Ollama model.

## What This Project Shows

- Converts a Project Gutenberg HTML source into structured document chunks.
- Groups chunks by chapter headings.
- Counts prompt and response tokens with the Granite tokenizer.
- Generates section summaries, then combines them into one unified summary.
- Keeps inference local through Ollama.

## Tech Stack

- Python
- Docling
- Hugging Face Transformers
- LangChain
- Ollama
- IBM Granite community utilities

## Prerequisites

Install Ollama and pull the model used by the notebook:

```bash
ollama pull llama3
```

Make sure Ollama is running before executing the generation cells.

## Run

```bash
pip install -r requirements.txt
jupyter lab walden-summary-pipeline.ipynb
```

## Portfolio Notes

This project is useful as a portfolio example because it shows a realistic long-context workflow: convert, chunk, summarize locally, and combine outputs into a final answer.
