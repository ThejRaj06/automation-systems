# System Architecture – Monthly Grocery Calculator

The system follows a multi-layered, asynchronous design separated into three workflows.

---------------------------------------
Workflow 1: WhatsApp Interface
---------------------------------------
User sends WhatsApp Message
          ↓
WhatsApp Webhook Trigger
          ↓
AI Agent interprets intent (Add/Delete/List)
          ↓
Agent executes Google Sheets Tool
          ↓
Agent formulates response
          ↓
WhatsApp Send Message

---------------------------------------
Workflow 2: Batch Processing Engine (Scheduled)
---------------------------------------
Schedule Trigger (e.g., 1st of the month)
          ↓
Fetch all rows from Google Sheets
          ↓
Loop Over Items (1 by 1)
          ↓
Call Sub-Workflow (Passes Item Name)
          ↓
Receive scraped price data
          ↓
LLM calculates final price based on quantity
          ↓
Update row in Google Sheets

---------------------------------------
Workflow 3: Scraping & Vision Sub-Workflow
---------------------------------------
Triggered by Workflow 2
          ↓
Format search query for Zepto
          ↓
POST to ScrapingRobot API
          ↓
Convert Base64 response to Image File
          ↓
Vision AI analyzes image for best price match
          ↓
Format JSON Response
          ↓
Return to Workflow 2