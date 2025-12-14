ERP RAG System – Documentation
# ERP RAG System Documentation

Welcome to the official documentation for the ERP RAG System.

## Overview
This project implements a Retrieval-Augmented Generation (RAG) based
Question-Answering system for ERP documentation using a local LLM.

## Key Modules
- ingestion.py – ERP document processing
- embeddings_store.py – Vector database handling
- llm_generation.py – LLM inference logic
- ui.py – Gradio-based user interface
- quick_start.py – Entry point for setup and demo

## How It Works
1. ERP documents are ingested and chunked
2. Embeddings are generated and stored in FAISS
3. User queries are converted into embeddings
4. Relevant documents are retrieved
5. LLM generates answers with source citations

## Setup
Refer to README.md for setup and execution steps.

## Limitations
- CPU-only inference leads to higher response time
- No real-time document updates

## Future Enhancements
- GPU acceleration
- Caching responses
- Multi-language support
