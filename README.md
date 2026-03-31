# n8n Automations — Joshua Kon

A portfolio of production-grade automation workflows built with [n8n](https://n8n.io), demonstrating real-world use of AI, APIs, and data pipelines. Built and self-hosted via Docker on Windows 11.

---

## Stack

- **Automation:** n8n (self-hosted via Docker)
- **AI:** OpenAI GPT-4o, Google Gemini
- **Database:** Supabase (PostgreSQL + Vector Search)
- **Notifications:** Slack
- **Triggers:** Gmail, webhooks, manual

---

## Workflows

### 📁 portfolio/

#### Invoice Processing Pipeline
> `portfolio/invoice-processing-pipeline.json`

A three-workflow system that handles the full lifecycle of invoice intake, validation, and approval routing — triggered entirely by email.

**How it works:**
1. Gmail polls for incoming emails with PDF attachments
2. Validates the attachment exists and is a PDF — auto-replies if not
3. Checks Supabase for duplicate invoice numbers before processing
4. Extracts PDF text and sends to GPT-4o for structured data extraction (supplier, total, VAT, due date, currency, etc.)
5. Runs a validation layer — flags invoices with missing fields, VAT mismatches, past due dates, or non-GBP currency
6. Routes by status:
   - **Flagged** → Slack `#invoice-flags` alert
   - **Auto-approved** (under £500) → Slack `#invoices` confirmation
   - **Pending** → Email approval request with one-click Approve/Reject buttons
7. All invoices logged to Supabase with full raw JSON and confidence scores

**Nodes:** 19 | **Status:** Active  
**Tech:** Gmail · OpenAI · Supabase · Slack · JavaScript (Code nodes)

---

#### Approval Callback
> `portfolio/approval-callback.json`

Webhook-based workflow that handles the Approve/Reject decisions from the approval emails sent by the Invoice Pipeline. Updates the invoice status in Supabase and sends confirmation back to the relevant Slack channel.

**Nodes:** 13 | **Status:** Active

---

#### Error Handler
> `portfolio/error-handler.json`

A shared error workflow connected to the Invoice Pipeline. Catches execution failures and posts a structured error alert to Slack with workflow name, node, and error message.

**Nodes:** 3 | **Status:** Active

---

### 📁 content-automation/

#### Gaming Blog Writer
> `content-automation/gaming-blog-writer.json`

End-to-end AI content pipeline that generates SEO-optimised gaming articles from a Supabase content ideas table.

**How it works:**
1. Fetches pending content ideas from Supabase and locks them to prevent duplicate processing
2. Uses Tavily for real-time web research on the topic
3. Generates a Gemini embedding of the topic and runs a vector similarity search to find related internal articles
4. Constructs a link injection prompt with both internal and external sources
5. Sends to GPT-4o with a strict JSON schema response (excerpt, meta description, keywords, category, content)
6. Searches for and downloads an official game image via SerpAPI + Google Images
7. Uploads thumbnail to Supabase storage, saves the full article, and marks the idea as completed

**Nodes:** 22 | **Tech:** OpenAI · Gemini Embeddings · Supabase Vector Search · Tavily · SerpAPI

> ⚠️ Note: SerpAPI and Tavily keys have been redacted. Add your own credentials before using.

---

#### Trend Scout 
> `content-automation/trend-scout.json`

Researches trending topics in a given niche and generates article title ideas, storing them in Supabase as content ideas for the Gaming Blog Writer to pick up.

**Nodes:** 22

---



### 📁 outreach/

#### Streamer Outreach V2
> `outreach/streamer-outreach-v2.json`

Automates outreach targeting for Twitch streamers — fetches streamer data, filters by criteria, and prepares personalised outreach sequences.

**Nodes:** 10


---

#### Lead Nurture
> `outreach/lead-nurture.json`

A large multi-step lead nurturing sequence workflow.

**Nodes:** 110

---

### 📁 Lead Generation/


#### Twitch Streamer Targets
> `outreach/twitch-streamer-targets.json`

Companion workflow for building and maintaining a database of target streamers based on game, viewer count, and engagement metrics.

**Nodes:** 22

## Setup

These workflows are exported from a self-hosted n8n instance. To import:

1. Open your n8n instance
2. Go to **Workflows → Import**
3. Upload the `.json` file
4. Reconnect credentials (Supabase, OpenAI, Gmail, Slack etc.) in the **Credentials** panel
5. Replace any `_KEY_HERE` placeholders with your own API keys

---

## Notes

- Credentials are **not** included — all sensitive values are stored in n8n's encrypted credential store or replaced with placeholders
- Workflows were built and tested on n8n v2.13.4
- Self-hosted via Docker on Windows 11 with data persisted to a local volume mount

---

*Built by [Joshua Kon](https://github.com/joshuakon-git)*