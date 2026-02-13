# System Architecture – AI GitHub PR Automation

The system follows a two-phase design:

---------------------------------------
Phase 1: Knowledge Base Synchronization
---------------------------------------

Main Branch → Fetch File Tree
           → Filter Relevant Files
           → Fetch Raw Content
           → Chunk Text
           → Generate Embeddings
           → Upsert to Pinecone

---------------------------------------
Phase 2: PR Analysis & Review
---------------------------------------

PR Webhook
   ↓
Validate PR State
   ↓
Fetch PR Diff
   ↓
Retrieve Relevant Context from Pinecone
   ↓
AI Agent Reasoning
   ↓
Decision Engine
   ↓
GitHub Review Action

---------------------------------------

Design Principles:

- Decoupled context synchronization
- Retrieval-Augmented Generation (RAG)
- Stateless PR processing
- Persistent vector memory
- Deterministic decision routing
- Idempotent GitHub action execution
