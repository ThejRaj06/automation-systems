# Setup Guide – AI GitHub PR Reviewer

This system requires configuration of GitHub, Pinecone, and LLM providers.

---

# 1. Prerequisites

- n8n (Self-hosted recommended)
- GitHub Personal Access Token
- Pinecone account
- Google Gemini API Key
- OpenAI API Key (optional, if used)
- Repository webhook access

---

# 2. GitHub Setup

## Create Personal Access Token

Go to:
GitHub → Settings → Developer Settings → Personal Access Tokens

Scopes required:

- repo
- pull_request
- contents
- metadata
- webhook

Add token to n8n credential.

---

## Configure Webhook

Inside target repository:

Settings → Webhooks → Add Webhook

Events:
- Pull Request
- Push (for main branch updates)

Webhook URL:
n8n webhook endpoint

---

# 3. Pinecone Setup

1. Create index
2. Configure dimension (based on embedding model)
3. Save API key
4. Add Pinecone credential in n8n

---

# 4. Embedding Configuration

Model used:
Google Gemini Embeddings

Ensure:
- API key configured
- Correct embedding dimension matches Pinecone index

---

# 5. PR Review Workflow Configuration

Nodes to verify:

- GitHub Trigger
- Validate PR State
- Fetch PR diff via HTTP
- Pinecone Vector Store query
- AI Agent reasoning block
- Decision JS logic
- GitHub Create Review API node

Test with:
- Small PR
- Large PR
- Non-JS files
- Edge cases

---

# 6. Vector Store Sync Workflow

Triggered when:

- PR merged
- Manual execution

Steps:

1. Delete all existing index records
2. Fetch main branch file tree
3. Filter relevant file types (.js currently)
4. Fetch raw file content
5. Merge metadata
6. Chunk text
7. Generate embeddings
8. Upsert into Pinecone

---

# 7. Testing Strategy

Test scenarios:

- New PR opened
- PR updated
- PR merged
- Large diff
- Conflicting code
- No relevant files

Validate:

- Correct review action
- Proper context retrieval
- No duplicate vector entries
- No infinite loop
