# Namaste AI PDF — RAG from First Principles

> Independent, developer-first AI engineering study notes. Learn the individual components of RAG before relying on frameworks.

This handbook follows the development of a basic Retrieval-Augmented Generation pipeline in Node.js, using Gemini for embeddings and answer generation and Qdrant for vector retrieval. The study notes explain both the implemented system and concepts worth learning next.

## Namaste AI Season 4 — Episode-wise PDF notes

Follow the publicly listed [Season 4 curriculum](https://namastedev.com/learn/namaste-ai) in order. Open the [Season 4 folder](Season-04/README.md) or select an episode below. These are independent study notes, not official course transcripts; the private lecture content was not used.

| Episode | Topic | PDF |
| --- | --- | --- |
| 01 · Introduction to RAG | Grounding, knowledge limitations, RAG vs fine-tuning and long context | [Read PDF · 5 pp.](Season-04/episode-01-introduction-to-rag.pdf) |
| 02 · The RAG Architecture | Indexing vs query-time architecture and semantic search | [Read PDF · 4 pp.](Season-04/episode-02-rag-architecture.pdf) |
| 03 · Indexing Phase and Chunking Strategies | Document processing, chunk boundaries, chunk size and overlap | [Read PDF · 7 pp.](Season-04/episode-03-indexing-and-chunking.pdf) |
| 04 · Embedding Generation and Vector Databases | Embedding spaces, dimensions, vector databases and ANN indexes | [Read PDF · 8 pp.](Season-04/episode-04-embeddings-and-vector-databases.pdf) |
| 05 · Qdrant Vector Search Engine | Collections, points, payloads, similarity and Qdrant examples | [Read PDF · 4 pp.](Season-04/episode-05-qdrant-vector-search-engine.pdf) |
| 06 · Querying Pipeline | Top-k, filters, context construction, grounded generation and evaluation | [Read PDF · 10 pp.](Season-04/episode-06-querying-pipeline.pdf) |
| 07 · Coding Basic RAG Pipeline - Phase 1 | Node.js document ingestion, embeddings and Qdrant indexing | [Read PDF · 6 pp.](Season-04/episode-07-coding-basic-rag-phase-1.pdf) |
| 08 · Coding Basic RAG Pipeline - Phase 2 | Node.js query embedding, retrieval, context and Gemini response | [Read PDF · 6 pp.](Season-04/episode-08-coding-basic-rag-phase-2.pdf) |

**[Open the episode library on GitHub Pages](https://anant23452.github.io/Namaste-AI-PDF/#season-4)**

## Additional resources

- **[Combined 33-page reference handbook](Namaste_AI_PDF.pdf)** — diagrams, comparisons, implementation walkthrough and interview revision.
- **[Read the Markdown notes](notes.md)** — searchable text version.
- **[Launch the live interactive RAG lab](https://anant23452.github.io/Namaste-AI-PDF/)** — explore animated RAG pipelines, chunking and vector search directly in your browser.
- **[Original RAG codebase](https://github.com/Anant23452/Rag-pipeline)** — the Node.js implementation reviewed for the notes.

## Combined handbook contents

| Part | Topics | PDF pages |
| --- | --- | --- |
| Foundations | AI knowledge, grounding, RAG vs fine-tuning and long context, architecture | 3–7 |
| Indexing | Document processing, extraction, OCR, chunking, chunk size, embeddings and metadata | 8–14 |
| Vector search | Semantic search, dedicated and vector-capable databases, ANN, HNSW, partitioning, hashing, Qdrant | 15–19 |
| Querying | Query processing, similarity, top-k, thresholds, filtering, context and grounding prompts | 20–26 |
| Implementation | Gemini generation, evaluation, actual project code and debugging | 27–31 |
| Revision | Interview questions and technical references | 32–33 |

## Learn the architecture

```mermaid
flowchart LR
  A[Source documents] --> B[Extract and clean]
  B --> C[Chunk]
  C --> D[Embedding model]
  D --> E[(Qdrant: vector + payload)]
  Q[User question] --> R[Compatible query embedding]
  R --> S[Vector search]
  E --> S
  S --> T[Evidence and source metadata]
  T --> U[Grounded prompt]
  Q --> U
  U --> V[Gemini answer]
```

## Interactive lab

[Open the live learning lab on GitHub Pages](https://anant23452.github.io/Namaste-AI-PDF/) or open `index.html` locally (no installation required). It includes:

- Animated indexing and query pipelines with input/output contracts.
- A sliding-window chunking simulator with adjustable size and overlap.
- Computed cosine similarity on illustrative two-dimensional vectors, metadata scope, top-k, score threshold, and evidence selection.
- A **rule-based** demonstration of supported answers and abstention. The simulation is not a live embedding model or LLM.
- Expandable interview revision prompts.

To enable the public learning lab on GitHub Pages after publishing, open the repository's **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select **main** and **/ (root)**. GitHub will display the published URL once the deployment succeeds.

## What is implemented vs studied

The source code reviewed on December 2, 2026 contains the CLI `src/basic-rag` pipeline (document loading, paragraph chunking, 1,536-dimensional Gemini embeddings, Qdrant storage/retrieval, context construction and Gemini answer generation) and earlier Qdrant experiments. It does not contain a verified React frontend. OCR, recursive and semantic chunking, multi-document indexing, hybrid search, reranking, citations and a React UI are learning or improvement topics, not claims of already implemented features.

## Project structure

```text
Namaste-AI-PDF/
├── README.md
├── Season-04/
│   ├── README.md
│   └── episode-01…08-*.pdf
├── Namaste_AI_PDF.pdf
├── notes.md
└── index.html
```

## Contributing

Corrections and learning-oriented examples are welcome. Keep illustrative data clearly marked, include authoritative sources when useful, and never commit API credentials or private documents. No license has been selected yet; the repository owner can choose one before encouraging redistribution.

These are independent educational notes, not an official publication or affiliation with a course provider. Sources are credited in the handbook. Actual source snippets are from the original learning project.
