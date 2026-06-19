RezBot v2 — WhatsApp Restaurant Bot

A WhatsApp chatbot for restaurants built with n8n, OpenAI, Google Sheets, and Meta Cloud API.

Features

•	🍽️ Menu inquiries — sends full menu instantly
•	📦 Order taking — extracts order details via GPT and saves to Google Sheets
•	✅ Order confirmation — sends confirmation back to customer on WhatsApp

Stack

•	n8n — workflow automation (Docker)
•	OpenAI GPT-4o-mini — intent classification + order extraction
•	Meta WhatsApp Cloud API — messaging
•	Google Sheets — order database
•	ngrok — local tunnel for webhook
	
Flow

WhatsApp → Meta Webhook → n8n → GPT Intent Router → MENU or ORDER branch

Setup

1.	Clone this repo
2.	Import rezbot-v2.json into n8n
3.	Add your credentials: OpenAI API key, Meta Access Token, Google Sheets OAuth
4.	Set your webhook URL in Meta Developer Console
