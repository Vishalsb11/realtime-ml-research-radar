# realtime-ml-research-radar
# Real-Time ML Research & Open-Weights Radar

An end-to-end, reproducible AI/ML intelligence pipeline built to ingest live research papers and trending open-weights models, deduplicate them via dense vector retrieval, extract strict structured technical metadata using a 4-bit quantized 7B LLM, and profile GPU inference trade-offs.

## System Architecture

```mermaid
flowchart LR
    A[Live arXiv API & HF Hub] --> B[BGE-Small Embeddings + FAISS Index]
    B --> C[Semantic Search & Cosine Deduplication]
    C --> D[4-Bit NF4 Qwen2.5-7B-Instruct]
    D --> E[Pydantic JSON Schema Validation]
    E --> F[T4 GPU VRAM & Throughput Profiler]
