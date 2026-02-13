# Setup Guide – Telegram Phone Lookup Bot

## 1. Prerequisites

- n8n (local or Docker or cloud hosted)
- Telegram Bot Token
- RapidAPI account with Caller ID API
- n8n Data Tables enabled

---

## 2. Telegram Bot Setup

1. Open Telegram and search for @BotFather
2. Create a new bot
3. Copy the bot token
4. Add token to Telegram Trigger node in n8n

---

# 3. RapidAPI Setup

1. Create account at https://rapidapi.com
2. Subscribe to a Caller ID / Phone Lookup API
3. Generate multiple API keys (recommended: 2+ keys)
4. Keep keys secure (do not store in repository)

---

# 4. Data Table Configuration (Important)

The workflow depends on two Data Tables:

------------------------------------------
A) Table Name: API_KEYS
------------------------------------------

Columns:

- API_KEY_NAME (Text)
- API_KEYS (Text / JSON array)

Insert a record like:

API_KEY_NAME: RAPID_API
API_KEYS: ["key1","key2","key3"]

Notes:

- API_KEYS must be a valid JSON array
- Workflow randomly selects one key per request
- This enables load balancing & key rotation

------------------------------------------
B) Table Name: PERSONAL_DATA
------------------------------------------

Columns:

- key (Text)
- DATE (Text or Date)
- COUNT (Number)

Insert initial record:

key: dailyCounter
DATE: <today's date>
COUNT: 0

Purpose:

- Tracks daily request count
- Prevents API abuse
- Resets when DATE != today

---

# 5. Rate Limiting Logic

The workflow performs:

1. Fetch PERSONAL_DATA record
2. Compare DATE with today's date
3. If different:
   - Reset COUNT to 0
   - Update DATE
4. If COUNT >= threshold:
   - Route to "Daily limit reached" message
5. Otherwise:
   - Increment COUNT
   - Continue to API call

This ensures daily request protection.

---

# 6. API Key Rotation Logic

1. Fetch API_KEYS table
2. Parse JSON array from API_KEYS field
3. Randomly select one key
4. Inject selected key into HTTP request header

This prevents single-key exhaustion.

---

# 7. Workflow Configuration Checklist

Before activating:

✔ Telegram token configured  
✔ API_KEYS table populated  
✔ PERSONAL_DATA initialized  
✔ API endpoint configured  
✔ Daily limit threshold verified  

---

# 8. Testing Scenarios

Test the following:

1. Valid phone number
2. Invalid number format
3. /start command
4. Exceed daily limit
5. API failure simulation

Verify:

- Correct routing
- Correct limit enforcement
- Proper error messaging
- Usage counter updates correctly

---

# 9. Security Notes

- No API keys are stored in this repository.
- All keys are stored inside n8n Data Tables.
- Do not export credentials when sharing workflow.
- Avoid exposing webhook URLs publicly without HTTPS.

---

# 10. Suggested Improvements (Optional)

- Store user-specific counters instead of global counter
- Implement Redis-based rate limiting
- Add key health monitoring
- Implement multi-provider fallback
- Add structured logging system