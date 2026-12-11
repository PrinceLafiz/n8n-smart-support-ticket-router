# Smart Support Ticket Router (n8n + Google Gemini)

An automated support ticket routing and AI triage workflow built with **n8n**, **Google Gemini**, **Telegram**, **Gmail**, and **Google Sheets**. Incoming support tickets are ingested via a webhook, segmented by customer plan (`Pro` vs. `Free`), analyzed by AI for severity, priority, SLA, root cause hypothesis, and suggested reply drafts, and routed to notifications and logging.

## Workflow Architecture

```text
Incoming Ticket POST (/webhook/...)
  └── Plan Type Check (If Node)
        ├── Pro Plan (true)
        │     └── Edit Fields -> Google Gemini -> Code in JavaScript
        │           -> Telegram Bot -> Gmail / SMTP -> Google Sheets -> Respond to Webhook
        └── Free Plan (false)
              └── Edit Fields1 -> Respond to Webhook
```

- **Webhook Ingestion:** Receives incoming ticket payloads (`ticket_id`, `customer_name`, `plan_type`, `issue_text`) via HTTP `POST` and responds asynchronously using the **Respond to Webhook** node.
- **Plan-Based Routing (`If`):** Routes `Pro` tickets into the AI triage and alerting pipeline, while directing `Free` tickets down a separate branch (`Edit Fields1`) before converging at a single **Respond to Webhook** node.
- **AI Triage & Enrichment (`Edit Fields` → Gemini → `Code in JavaScript`):** Normalizes ticket fields, runs AI triage using Google Gemini, and structures outputs (`severity`, `category`, `queue_priority`, `sla_time`, `root_cause`, `reply_draft`).
- **Instant Escalation (`Telegram`):** Sends real-time text alerts containing ticket metadata, root cause hypothesis, and suggested reply draft.
- **Team Notification (`Gmail`):** Dispatches structured triage details via email with explicit node referencing (`$('Code in JavaScript')`) to keep subject and body fields consistent across branches.
- **Ticket Tracking (`Google Sheets`):** Logs and updates ticket records using `Append or Update Row` matched on `ticket_id`.

## Tech Stack

- **Workflow Automation:** n8n (v1.x)
- **AI Model:** Google Gemini
- **Messaging & Notifications:** Telegram Bot API, Gmail / SMTP
- **Data Logging:** Google Sheets
- **Testing:** PowerShell (`Invoke-RestMethod`)

## Sample Test Payload (PowerShell)

```powershell
$body = @{
  ticket_id     = "TCK-1005"
  customer_name = "Nafis Chowdhury"
  plan_type     = "Pro"
  issue_text    = "Production payment gateway is completely down and failing 100% of Pro transactions."
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5678/webhook/<your-webhook-id>" -Method Post -Body $body -ContentType "application/json"
```

## Notes on Reliability

- **Single Exit Response:** All active branches connect to a single **Respond to Webhook** node to avoid dangling connections or unhandled webhook responses.
- **Explicit Node Referencing:** Downstream notification and sheet nodes reference `Code in JavaScript` directly so intermediate nodes do not cause missing values.
- **Unique Ticket IDs:** Use distinct `ticket_id` values when testing new rows in Google Sheets (`Append or Update Row` updates existing rows when `ticket_id` matches).
