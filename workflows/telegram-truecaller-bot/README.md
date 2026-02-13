# Telegram Phone Number Lookup Bot (Truecaller-style)

A Telegram bot built using n8n that performs structured phone number lookup via RapidAPI-based Caller ID services.

The system includes validation, API key rotation, daily usage limiting, and structured response formatting.

---

## Overview

This workflow automates the following process:

1. Receives a phone number via Telegram.
2. Validates and normalizes input.
3. Checks daily usage limits from n8n data tables.
4. Randomly selects an API key from stored key pool.
5. Performs external API lookup.
6. Formats and returns structured contact details.
7. Updates usage counters.

---

## Architecture Layers

- Telegram Trigger (Entry point)
- Validation & Date Limiting
- API Key Retrieval (Randomized selection)
- Smart Routing (Command handling)
- API Lookup & Fulfillment
- Communication & Error Handling

Architecture diagram available in:
images/workflow-overview.png

---

## Key Engineering Highlights

- API key rotation using randomized selection
- Daily request limit enforcement via persistent storage
- Input normalization (standardized number formatting)
- Command-based routing using switch logic
- Structured error messaging
- Response formatting abstraction
- Usage tracking with reset-by-date logic

---

## Rate Limiting Strategy

- User request count stored in n8n data table
- Date validation ensures counter resets daily
- Hard threshold enforced before API call
- Prevents abuse and unnecessary API consumption

---

## API Key Rotation Strategy

- Multiple RapidAPI keys stored in data table
- Keys retrieved dynamically
- Random selection ensures load distribution
- Prevents single key exhaustion

---

## Security Considerations

- No API keys stored in repository
- Keys retrieved from n8n Data Tables
- No credentials embedded in workflow export
- External API calls abstracted

---

## Potential Enhancements

- LLM-based response enrichment
- Caching recent lookups
- Redis-based rate limiting
- Docker deployment
- Multi-API fallback system
- Logging & monitoring integration
