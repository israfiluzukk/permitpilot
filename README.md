# PermitPilot

A learning and portfolio project: a bilingual (English / Turkish)
question-answering assistant over official Austrian and EU immigration
sources in English. The goal is an assistant that cites every claim,
refuses when the sources don't answer, and is measured with a published
evaluation set.

> 🚧 Work in progress.
>
> **Independent project.** Not affiliated with or endorsed by the
> Austrian Federal Ministries (BMASGPK, BMI), the AMS, or the European Union.
>
> **Not legal advice.** Binding information is given only by the Public
> Employment Service (AMS) and the residence authorities.

## Status
- [ ] Ingestion: fetch + extract official pages
- [ ] Chunking + embeddings + vector store
- [ ] Naive RAG with citations
- [ ] Evaluation set + baseline
- [ ] Hybrid retrieval + reranker + refusal gate
- [ ] Turkish questions + freshness + UI

## Limitations
- Only English-language sources are used. Some official information is
  published only in German; questions about it will be refused.

## Data and license
- Code: MIT (see `LICENSE`).
- Source texts belong to their publishers: BMASGPK/BMI (migration.gv.at)
  and the Publications Office of the European Union (EUR-Lex). They are
  not redistributed in this repository.
- How sources are collected and used: see `docs/DATA_POLICY.md`.