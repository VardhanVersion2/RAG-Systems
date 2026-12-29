# RAG Systems

A structured learning repository for building and understanding retrieval-augmented generation systems.

## Learning areas

- Document ingestion and parsing
- Text chunking strategies
- Embedding generation
- Vector and hybrid retrieval
- Prompt construction
- Citation-aware answer synthesis
- Retrieval and answer evaluation
- Traditional RAG
- Agentic RAG and tool-driven retrieval

## Suggested experiment structure

```text
data/             Source documents and prepared datasets
notebooks/        Retrieval, embedding, and evaluation experiments
src/
  ingestion/      Parsing and chunking
  indexing/       Embeddings and vector storage
  retrieval/      Search and reranking
  generation/     Context assembly and model calls
  evaluation/     Retrieval and answer-quality checks
```

## Evaluation goals

A RAG system should be evaluated beyond “answers look correct.” Useful measures include:

- Retrieval recall and precision
- Mean reciprocal rank
- Groundedness
- Citation coverage
- Answer correctness
- Latency
- Cost per successful answer
- Failure behavior for unknown or contradictory sources

## Engineering principles

- Keep source provenance through every processing step
- Version prompts, chunks, embeddings, and datasets
- Use baseline retrieval before adding agent complexity
- Separate retrieval quality from generation quality
- Test with an adversarial and out-of-domain query set
- Cache and monitor repeated retrieval paths
- Treat external model responses as untrusted output

## Status

This repository is an active learning and experimentation workspace. Experiments should include reproducible setup instructions and documented results before they are presented as production patterns.
