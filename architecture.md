# Architecture Notes

This document describes the proposed architecture. It will be updated as implementation decisions are made.

## Core pipeline

1. User uploads a document.
2. API validates file type, size, and access permissions.
3. Parser extracts text, page numbers, and metadata; OCR may be used for scanned pages.
4. Text is split into chunks while preserving source metadata.
5. Embeddings and searchable text are stored.
6. User question is processed by hybrid retrieval.
7. Relevant passages are optionally reranked.
8. The answer model receives the question and retrieved evidence.
9. Response includes citations to document names and page references.
10. Evaluation and logs track quality, latency, and errors without exposing document contents unnecessarily.

## Design principles

- Keep ingestion, retrieval, and answer generation as separate modules.
- Make model providers replaceable.
- Never claim a citation exists unless it points to stored source evidence.
- Apply authentication and authorization before retrieving a user's documents.
- Add evaluation before optimizing based on subjective examples.
