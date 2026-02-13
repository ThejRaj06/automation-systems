# System Architecture – Telegram Lookup Bot

## High-Level Flow

Telegram Trigger
        ↓
Input Validation
        ↓
Daily Limit Check
        ↓
API Key Retrieval (Randomized)
        ↓
External API Request
        ↓
Response Formatting
        ↓
Usage Counter Update
        ↓
User Response

---

## Logical Segmentation

### 1. Ingestion Layer
Handles Telegram input parsing and normalization.

### 2. Protection Layer
Prevents abuse through daily rate limiting.

### 3. Resource Layer
Manages external API credentials.

### 4. Fulfillment Layer
Executes lookup and formats structured response.

### 5. Communication Layer
Handles success, error, retry, and limit messages.
