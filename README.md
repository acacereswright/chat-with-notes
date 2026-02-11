# Chat With Notes

A local RAG-based study tool that lets you chat with your own notes using a local LLM.

## Overview

Index your personal notes, summaries, and assignments into a vector database and query them through a conversational interface. Everything runs locally — your data never leaves your machine.

## Architecture

```
Notes (Markdown, PDF, Slides)
        │
        ▼
┌─────────────────┐
│    Ingestion     │  Parse and chunk documents
└────────┬────────┘
         ▼
┌─────────────────┐
│   Embeddings     │  Generate vectors, store in vector DB
└────────┬────────┘
         ▼
┌─────────────────┐
│      Chat        │  Query interface + local LLM generation
└─────────────────┘

Extension:
┌─────────────────┐
│    Planner       │  "Help me plan papers" mode
└─────────────────┘
```

## Project Structure

```
src/
├── ingestion/      # Document parsing (PDF, Markdown, PowerPoint)
├── embeddings/     # Embedding model and vector DB operations
├── chat/           # Chat interface and LLM interaction
└── planner/        # Paper planning assistant extension
data/               # Your notes go here (gitignored)
tests/              # Tests
```

## Setup

```bash
conda env create -f environment.yml
conda activate chat-with-notes
```

## Data Sources

Your notes are stored in `data/` which is gitignored to keep everything private and local.

- **Your notes**: Handwritten/typed notes, summaries, assignments
- **Course materials** (optional): Professor slides, textbook chapters — local-only, never shared
- **Annotations** (lighter option): Just your highlights/annotations from course materials
