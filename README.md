# Chemical Property Retrieval

Hybrid search over chemical literature with structured property extraction and a ground truth evaluation set.

**Status:** Working prototype | **Stack:** Python, ChromaDB, Gemini | **Run:** `python src/main.py --help`

[Architecture](#system-architecture) · [Capabilities](#core-capabilities) · [Quickstart](#quickstart) · [Benchmarks](#benchmarks-and-evaluation)

## System Architecture

The pipeline reads PDF files page by page, keeps each extracted table as its own chunk, and splits body text at sentence boundaries. Default chunks hold 512 tokens with 64 tokens of overlap, counted with the `cl100k_base` tokenizer.

Chunks are embedded through the Gemini API and stored in a local ChromaDB collection with cosine distance. A query retrieves three times the requested count by vector similarity, adds a keyword bonus, and sends the top chunks to Gemini for structured extraction.

```text
[PDF files in data/raw]
      |
      v
[ingest.py page and table extraction]
      |
      v
[Sentence boundary chunks with source and page metadata]
      |
      v
[embed.py Gemini embeddings] > [ChromaDB collection chem_properties]
      |
      v
[Hybrid search with keyword bonus]
      |
      v
[extract.py structured property extraction]
      |
      v
[evaluate.py scoring against ground truth CSV]
```

## Core Capabilities

* **PDF Ingestion**: Extracts body text and tables with pdfplumber, falls back to PyMuPDF when pdfplumber fails, and records source file and page number on every chunk
* **Hybrid Search**: Retrieves 30 vector candidates for a default request of 10 chunks, then adds 0.15 per matched keyword term before ranking
* **Structured Extraction**: Returns boiling point, melting point, flash point, flammability details, molecular weight, density, vapor pressure, solubility, CAS number, and a confidence value through Pydantic models
* **Unit Handling**: Normalizes extracted temperatures to Celsius from Fahrenheit or Kelvin before display and scoring
* **Idempotent Indexing**: Derives each chunk ID from source, page, position, and text, then skips chunk IDs already present in the collection
* **Ground Truth Scoring**: Scores one compound at a time against CSV entries with per entry tolerances and reports precision, recall, and F1

## Tech Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| Language and CLI | Python and Typer | Command line pipeline with Rich output |
| PDF parsing | pdfplumber and PyMuPDF | Page text and table extraction |
| Embeddings | Gemini `text-embedding-004` by default | Document and query vectors through the Gemini API |
| Vector store | ChromaDB | Local persistent collection with cosine distance |
| Extraction model | Gemini `gemini-2.0-flash` by default | JSON property extraction at temperature 0 |
| Data validation | Pydantic | Typed chemical property schema |
| Evaluation | CSV ground truth and custom scoring | Tolerance based precision, recall, and F1 |

## Quickstart

### Prerequisites

* **Python**: Version 3.12 or higher, verified locally on Python 3.12.3
* **Gemini API key**: Required for ingest, query, evaluate, and stats commands
* **PDF documents**: Supplied by the user, since no PDF files are checked into the repository

### Local setup

1. Clone the repository and enter the project directory:

```bash
git clone https://github.com/stack-overflow-survivor/chem-rag.git
cd chem-rag
```

2. Create an environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Copy the configuration template and add a Gemini API key:

```bash
cp .env.template .env
```

Edit `.env` and set `GEMINI_API_KEY`. The template also sets `EMBEDDING_MODEL`, `CHAT_MODEL`, `CHROMA_PERSIST_DIR`, `CHUNK_SIZE`, and `CHUNK_OVERLAP`, and the CLI loads `.env` from the repository root.

4. Add PDF files and build the index:

```bash
mkdir -p data/raw
cp /path/to/your/documents.pdf data/raw/
python src/main.py ingest
```

A single file can be indexed with `python src/main.py ingest --pdf data/raw/documents.pdf`.

5. Query a compound and score it against the ground truth file:

```bash
python src/main.py query "Ethanol"
python src/main.py query "Toluene" --show-chunks
python src/main.py evaluate "Ethanol"
python src/main.py stats
```

## Benchmarks And Evaluation

The checked in evaluation set is small and its size is stated plainly here. The file `data/ground_truth/ground_truth.csv` holds 15 entries covering 6 compounds, with 3 entries each for Ethanol, Acetone, and Methanol and 2 entries each for Toluene, Benzene, and Hexane.

The 15 entries cover boiling point for 6 compounds, flash point for 6 compounds, and melting point for 3 compounds, all sourced from the NIST WebBook. Tolerances are 2 degrees Celsius for 13 entries and 3 degrees Celsius for 2 entries, and each evaluate run scores a single compound, so one run covers only 2 or 3 entries.

No PDF corpus, vector index, or extraction output is checked into the repository, so end to end precision, recall, and F1 could not be reproduced for this README. The earlier README reported perfect scores for Ethanol and Acetone only, and that claim is removed here because no supporting outputs are present to verify it.

| Metric | Baseline | Current System | Notes |
| --- | --- | --- | --- |
| Ground truth entries | Not applicable | 15 entries | Counted from the checked in CSV |
| Compounds covered | Not applicable | 6 compounds | Ethanol, Acetone, Methanol, Toluene, Benzene, Hexane |
| Property types covered | Not applicable | 3 types | Boiling point, flash point, melting point |
| End to end F1 | Not measured | Not reproduced | Needs a Gemini key and a user supplied PDF corpus |
| Offline scoring check | Not applicable | 3 of 3 exact values matched | Synthetic Ethanol values fed directly to the scorer |
| Offline chunking check | Not applicable | 6 chunks from 1 page | Synthetic PDF at 64 token chunks with 16 token overlap |

The offline checks verify scoring arithmetic, unit conversion, chunking, and keyword reranking only. They say nothing about extraction accuracy on real documents, which requires indexing a corpus and running the evaluate command per compound:

```bash
python src/main.py ingest
python src/main.py evaluate "Ethanol"
python src/main.py evaluate "Acetone"
```

## Project Structure

```text
src/main.py        Typer CLI with setup, ingest, query, evaluate, and stats commands
src/ingest.py      PDF text and table extraction plus sentence boundary chunking
src/embed.py       Gemini embedding function, ChromaDB storage, and hybrid search
src/extract.py     Pydantic property schema, Gemini extraction, and unit handling
src/evaluate.py    Ground truth loading and tolerance based scoring
data/ground_truth/ Checked in evaluation CSV with 15 entries
data/raw/          User supplied PDF files, created locally and not checked in
data/chroma_db/    Local vector store, created by ingest and not checked in
.env.template      Configuration template for key, models, storage, and chunking
requirements.txt   Python dependency list with minimum versions
```

## Limits And Next Steps

* **Evaluation size**: The ground truth set holds 15 entries across 6 compounds, and scoring runs one compound at a time, so results carry wide uncertainty
* **Scoring scope**: Precision counts only properties present in the ground truth file, so extra extracted properties are never penalized
* **Keyword bonus**: The 0.15 bonus applies per matched term with no cap, so hybrid scores can exceed 1 and are not probabilities
* **Corpus gap**: No documents or index ship with the repository, and scanned PDFs get no optical character recognition step
* **Test gap**: The repository has no test suite, no continuous integration workflow, and no license file
* **Next step one**: Index a named public corpus, run evaluate for all 6 compounds, and check in the extraction outputs with the commands used
* **Next step two**: Grow the ground truth file beyond 15 entries and add unit tests for chunking, scoring, and reranking

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
