# AI-Powered GitHub PR Reviewer with Vector Store Sync

An intelligent pull request automation system built using n8n, LLMs, and vector search.

This system performs contextual code review on incoming PRs and maintains an up-to-date vector store of the main branch for improved reasoning accuracy.

---

## Overview

This module consists of two coordinated workflows:

1. PR Review Workflow
2. Vector Store Sync Workflow

The PR Review workflow analyzes pull requests using LLM reasoning and contextual embeddings.
The Vector Sync workflow updates the vector database when the main branch changes.

---

## Workflow 1: PR Review Engine

Triggered via GitHub webhook when a PR is opened or updated.

### Responsibilities

- Validate PR state
- Fetch PR diff
- Retrieve repository context from Pinecone
- Perform AI-based reasoning
- Decide action (Approve / Request Changes / Comment)
- Execute GitHub review API call

---

## Workflow 2: Vector Store Synchronization

Triggered when:

- PR is merged
- Main branch updated

### Responsibilities

- Fetch latest main branch files
- Process raw content
- Chunk using recursive text splitter
- Generate embeddings (Google Gemini)
- Upsert into Pinecone vector store
- Maintain fresh contextual memory

---

## Architecture Highlights

- RAG (Retrieval Augmented Generation)
- Context-aware PR analysis
- Vector embedding pipeline
- Multi-model LLM orchestration
- GitHub REST API integration
- Automated review action dispatch
- Memory-assisted reasoning

---

## Key Engineering Concepts Demonstrated

- Webhook-driven automation
- Diff parsing and contextual comparison
- Embedding-based code retrieval
- AI decision routing
- Branch-aware context management
- Vector store reset and re-indexing
- Modular workflow orchestration

---

## System Components

- GitHub Webhooks
- Pinecone Vector Store
- Google Gemini Embeddings
- OpenAI Chat Model
- Recursive Text Splitter
- n8n AI Agent
- GitHub REST API

---

## Why This Matters

Most AI PR bots analyze diffs in isolation.
This system enhances reasoning by:

- Injecting relevant codebase context
- Keeping embeddings synchronized with main branch
- Making decision-aware automated reviews

---

## Future Improvements

- Language-specific analysis modules
- AST-based diff analysis
- CI integration
- Multi-repo support
- Comment-level inline review mapping
- Vector store delta-updates instead of full reindex
