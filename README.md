# AI Enquiry Triage and Routing System

An AI-assisted customer enquiry workflow built with **n8n, OpenAI API, Google Sheets and Gmail**.

## Project overview
This project receives customer enquiries through an HTTP POST webhook, validates the enquiry, classifies valid messages with an AI model, routes them by category, stores the result in a Google Sheets CRM, and sends an internal email notification. A separate error-monitoring workflow captures failed executions and sends an email alert.

## What the workflow does
1. Receives customer name, email, enquiry text and request ID through a webhook.
2. Prepares the incoming fields.
3. Checks whether the enquiry text is empty.
4. Sends empty enquiries down a rejection-handling path and records their validation status in the CRM.
5. Sends non-empty enquiries to OpenAI for classification.
6. Parses the AI response into structured fields.
7. Routes the enquiry by category.
8. Appends or updates the CRM record using `request_id` as the matching key.
9. Sends an internal email notification with dynamic enquiry details.
10. Uses a separate error-monitoring workflow to send alerts when a workflow execution fails.

## Supported categories
- Sales
- Technical Support
- General Inquiry
- Billing

The AI classification output includes category, urgency, summary and recommended team.

## Technology stack
| Technology | Role |
|---|---|
| n8n | Workflow orchestration |
| OpenAI API | Enquiry classification |
| Google Sheets | CRM record storage and updates |
| Gmail SMTP | Internal notifications and error alerts |
| JavaScript | Parsing the AI response |
| PowerShell | Sending test and production HTTP requests |
| HTTP POST webhook | Enquiry intake |

## Workflow overview
```text
Incoming enquiry → Webhook → Prepare data → IF: enquiry empty?
    TRUE  → Rejection handling → Google Sheets CRM
    FALSE → OpenAI → Parse response → Category Switch
          → Google Sheets CRM → Internal email notification
```
A separate error-monitoring workflow handles execution failures.

## Example request
Send a `POST` request to your private production webhook with JSON similar to:
```json
{
  "customer_name": "Priya",
  "email": "priya@example.com",
  "enquiry": "I want pricing details for your AI automation services.",
  "request_id": "EXAMPLE-REQUEST-001"
}
```

## Validation and reliability
- Empty enquiries are routed to rejection handling before AI classification.
- Missing email addresses are retained in the CRM and flagged for follow-up.
- Duplicate request IDs update existing CRM records.
- Workflow failures trigger an email alert.
- Notifications use current enquiry data rather than fixed customer details.

## Test summary
Tests covered all four categories, duplicate request IDs, missing email, empty enquiry rejection, simulated workflow failure, production webhook processing and dynamic email content. See [test-cases.md](docs/test-cases.md).

## Deployment prerequisites
- n8n instance.
- OpenAI API credentials configured in n8n.
- Google Sheets OAuth credentials configured in n8n.
- Gmail SMTP credentials configured in n8n.
- Target CRM spreadsheet and worksheet.
- Separate error-monitoring workflow.

See [deployment-guide.md](docs/deployment-guide.md) for deployment notes and [architecture.md](docs/architecture.md) for the system design.

## Security
Keep API keys, SMTP passwords and OAuth tokens in n8n credentials. Never commit secrets, private production webhook URLs or real customer records. Sanitize workflow exports and screenshots before publishing.

## Project status
A working prototype with a published production webhook and tested AI classification, CRM integration, validation handling, email notification and error monitoring.

## Author
[Your Name]  
Applied AI Engineering | AI Workflow Automation
