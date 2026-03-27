# Monthly Grocery Price Calculator & WhatsApp Bot

An automated inventory and expense calculation system built using n8n, Google Sheets, WhatsApp, and Vision AI.

This system allows users to add grocery items via a WhatsApp chatbot, and runs a scheduled batch process to scrape real-time discounted prices from Zepto using visual AI extraction.

---

## Overview

This module consists of three interconnected workflows:

1. **WhatsApp Grocery Manager:** A conversational bot to add, list, and delete groceries from a Google Sheet.
2. **Monthly Expense Calculator:** A scheduled batch processor that iterates through the grocery list to update prices.
3. **Zepto Web Scraper Sub-Workflow:** A dedicated scraper that searches Zepto, captures a screenshot, and extracts pricing using Vision AI.

---

## System Components

- **WhatsApp API:** For user interaction and list management.
- **Google Sheets:** Acts as the central database for the grocery list.
- **n8n AI Agent:** Handles conversational routing and tool execution.
- **ScrapingRobot API:** Navigates to Zepto and captures screenshots of search results.
- **Google Gemini (Vision):** Analyzes the screenshots to extract the correct price and match it to the requested item.

---

## Key Engineering Concepts Demonstrated

- Multi-workflow orchestration (Parent/Child workflows).
- AI Agent Tool Calling with Google Sheets integration.
- Automated web scraping and screenshot generation.
- Vision AI data extraction (Image-to-Text reasoning).
- Looping and batch processing over tabular data.