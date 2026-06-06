# IBM AI Portfolio Projects

Cleaned portfolio versions of four IBM AI lab notebooks. Each project is split into its own folder, has a descriptive name, includes reproducible setup notes, and keeps API keys out of source control.

## Projects

| Folder | Project | Focus |
| --- | --- | --- |
| `01-energy-demand-forecasting` | Energy Demand Forecasting with Granite TTM | Zero-shot time-series forecasting for hourly electricity demand |
| `02-walden-summary-pipeline` | Long-Form Book Summarization Pipeline | Document conversion, chunking, and map-reduce style summarization |
| `03-ufc-rag-assistant` | UFC Rules and Fight Results RAG Assistant | Multi-source RAG over a UFC article and MMA rules PDF |
| `04-nonprofit-report-rag` | Nonprofit Annual Report RAG Analysis | PDF RAG for financial and impact analysis |

## Repository Layout

```text
.
├── 01-energy-demand-forecasting/
├── 02-walden-summary-pipeline/
├── 03-ufc-rag-assistant/
├── 04-nonprofit-report-rag/
└── reference-notebooks/
```

The `reference-notebooks` folder contains the original supporting notebooks that are not part of the four polished portfolio projects.

## Security

No API keys are committed. Projects that use Gemini include a `.env.example` file and read `GOOGLE_API_KEY` from the environment or ask for it at runtime with `getpass`.

Before publishing, run:

```bash
rg -n -i "api[_-]?key|secret|token|password|authorization|bearer|sk-|AKIA" .
```

## Running a Project

Open one project folder, install its requirements, then launch the notebook:

```bash
pip install -r requirements.txt
jupyter lab
```

Some notebooks download public web/PDF data and model files, so first execution can take a few minutes.
