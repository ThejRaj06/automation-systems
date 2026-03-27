# Setup Guide – Monthly Grocery Calculator

## 1. Prerequisites

- n8n instance (Self-hosted or Cloud)
- Google Cloud Console account (for Sheets API and Gemini API)
- Meta Developer Account (for WhatsApp Cloud API)
- ScrapingRobot API Key

---

## 2. Google Sheets Setup

1. Create a new Google Sheet.
2. Define columns: `Item Name`, `Quantity`, `Price`, `Total`.
3. Enable the Google Sheets API in Google Cloud Console.
4. Add the Google Sheets credential to n8n.

---

## 3. WhatsApp Setup

1. Create a WhatsApp Cloud API app in the Meta Developer Console.
2. Generate a permanent access token.
3. Add the Webhook URL from the n8n WhatsApp trigger to the Meta console.
4. Verify the webhook token.

---

## 4. ScrapingRobot Configuration

1. Obtain an API key from ScrapingRobot.
2. Configure the `HTTP Request` node in the Sub-Workflow to send a POST request to the API.
3. Ensure the payload is configured to return a Base64 image (screenshot) of the Zepto search results page.

---

## 5. Vision AI Configuration

1. Obtain a Google Gemini API Key.
2. Ensure the model selected in the "Analyze an image" node supports multimodal/vision inputs (e.g., `gemini-1.5-flash` or `gemini-1.5-pro`).
3. Provide a strict prompt instructing the model to return ONLY the price as a number based on the most relevant product in the image.

---

## 6. Deployment Notes

- **Rate Limiting:** Ensure the "Loop Over Items" node has a slight delay if ScrapingRobot or Gemini limits your requests per minute.
- **Credentials:** Do not export credentials when saving the `workflow.json` files. Store all API keys securely within n8n.