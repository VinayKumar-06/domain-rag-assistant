---
title: Domain RAG Assistant
emoji: 📚
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---

# Domain RAG Assistant

Ask questions about a small document collection and check each answer against the retrieved text. Start with passages alone or connect a generation model.

[![Python 3.11](https://img.shields.io/badge/Python_3.11-4f46e5?style=flat-square)](#quick-start) [![FastAPI](https://img.shields.io/badge/FastAPI-1e293b?style=flat-square)](https://github.com/VinayKumar-06/domain-rag-assistant) [![MIT license](https://img.shields.io/badge/license-MIT-166534?style=flat-square)](LICENSE)

![PDF, TXT or MD to Qdrant retrieval to Cited passages](docs/workflow.svg)

### Try one document

After [starting the API and UI](#quick-start), upload [the fictional field note](examples/field-note.md) and click **Index document**. Leave the LLM settings blank for an extractive answer.

> Which instrument recorded the rainfall, and at what time?

Check **Retrieved passages and citations**. The note says **manual rain gauge** and **08:30**. A match should point to `field-note.md`. This exercise checks the evidence trail, not general answer quality.

> [!WARNING]
> Use a local test environment with non-sensitive files. The demo has no user authentication. Review the network bindings before using Docker on a shared machine.

## Quick start

Requires Python 3.11–3.14. Python 3.11 is used in CI and Docker. The pinned direct dependencies were selected from current package releases and their supported Python ranges; install them in a virtual environment.

```bash
git clone https://github.com/VinayKumar-06/domain-rag-assistant.git
cd domain-rag-assistant
cp .env.example .env
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn app.api.main:app --reload
```

In another terminal, open the same project folder and run the interface:

```bash
source .venv/bin/activate
streamlit run ui/streamlit_app.py
```

Open `http://localhost:8501`. The FastAPI docs are at `http://localhost:8000/docs`. On first indexing, Sentence Transformers downloads the configured model; model download and indexing are CPU-bound in the default configuration.

The interface includes an original local hero illustration and a three-step guide. The image is bundled with the app, so it works without an external image host.

## Interface images and implementation steps

The hero image lives at `assets/research-assistant-hero.webp`; the Streamlit page loads it relative to `ui/streamlit_app.py`, so it works when the app starts from the repository root or through Docker. To use your own image:

1. Add a licensed PNG, JPEG, or WebP image to `assets/` (for example, `assets/my-hero.png`). Keep it reasonably small and wide so it fits the header.
2. In `ui/streamlit_app.py`, update `HERO_IMAGE` to the new filename. Keep the `Path(__file__).resolve().parents[1]` prefix so the path does not depend on the launch directory.
3. Adjust the `st.image` caption and the three short onboarding cards if the image or workflow changes. Streamlit uses the adjacent columns to keep the title and image responsive.
4. Run the app with the Quick start commands above and confirm the image and onboarding cards render. If the image is missing, check the path and filename casing.
5. Commit the asset and UI changes together so Docker and hosted builds receive the image. Do not reference a file that exists only on your computer or an expiring image URL.

The numbered onboarding cards are regular Streamlit text components, so you can change their wording directly in `ui/streamlit_app.py` without adding a UI dependency. See `docs/interface-images.md` for the full asset checklist and deployment notes.

## Configure answer generation

Set `LLM_BASE_URL`, `LLM_MODEL`, and optionally `LLM_API_KEY` in `.env` for a compatible `/chat/completions` service. Keep secrets out of Git. Without an LLM configured, the app returns the highest-ranked retrieved passage as an extractive answer with its source label. Provider failures return an API error rather than an invented response.

## Documents and safety

- Supported types: PDF, UTF-8 text, and Markdown. The API checks extension, request size, and parse errors.
- A textless PDF is reported as likely scanned; OCR is not enabled in this baseline.
- Documents are content-addressed and re-indexing produces the same vector IDs.
- Delete a document in the sidebar or through `DELETE /documents/{document_id}`.
- Do not upload private or copyrighted material unless you have permission. For hosted use, use private storage and appropriate access controls.

## Docker

```bash
cp .env.example .env
docker compose up --build
```

The default Compose configuration publishes the UI (8501), API (8000) and Qdrant (6333) on 127.0.0.1 only. Open http://127.0.0.1:8501 on the Docker host. Container-to-container traffic still uses Compose service names. For remote use, provide authenticated access separately. Qdrant and application data use named Docker volumes. Back up those volumes or retain the source documents so the index can be rebuilt.

## Tests, lint, and evaluation

```bash
make test
make lint
```

Evaluation is intentionally not pre-populated with made-up benchmark rows. Review and add questions using `evaluation/README.md`, index the matching corpus, then run `make evaluate`. The script reports retrieval Recall@k and MRR at k=3, 5, and 8. Record corpus version, question-set version, hardware, embedding model, and date beside the output. Answer correctness and citation support require human-reviewed labels before reporting those metrics.

## Hugging Face Spaces

Create a Docker Space and push this repository. The container starts the Streamlit UI on port 7860 and the FastAPI service on an internal port. Set Space secrets/variables for the LLM provider and external Qdrant service. Do not rely on the Space's writable filesystem for durable documents or vectors. Persistent external Qdrant storage is recommended for a multi-session demo.

## Project map

- `app/ingestion/documents.py`: parsing, cleanup, content IDs, and overlapping chunks.
- `app/embeddings/model.py`: lazy CPU embedding model wrapper.
- `app/retrieval/store.py`: Qdrant collection, deterministic indexing, search, and deletion.
- `app/generation/answer.py`: grounded provider prompt and evidence-only fallback.
- `app/api/main.py`: validated upload, delete, health, and question endpoints.
- `ui/streamlit_app.py`: document manager and chat interface.
- `evaluation/`: reviewed data format and retrieval metrics.
- `docs/architecture.md`: component and persistence choices.

## Known limitations and next steps

The current retriever is dense semantic search; BM25, hybrid fusion, and reranking are follow-up improvements that should be compared on a reviewed question set. PDF layout and tables may be lost during text extraction. Scanned PDFs are detected but need an OCR pipeline. The app does not yet authenticate users, so do not expose it with sensitive documents. Generated citation labels are restricted to IDs from the retrieved passages, and an answer without a valid label is rejected; this checks citation identity, not whether the cited passage truly supports each claim. Measure semantic citation support before treating answers as reliable.

## License

Project code: MIT. See [LICENSE](LICENSE). This license does not change the terms of third-party libraries or documents you index.

## Get involved

[Contributing](CONTRIBUTING.md) · [Report sensitive issues](SECURITY.md) · [Open issues](https://github.com/VinayKumar-06/domain-rag-assistant/issues)
