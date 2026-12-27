# Deployment Guide

## Prerequisites
- n8n instance (the project was hosted through Hostinger).
- OpenAI API credential.
- Google Sheets OAuth credential.
- Gmail SMTP credential.
- Google Sheets CRM spreadsheet and worksheet.
- Separate error-monitoring workflow.

## Import or recreate
Import a sanitized n8n workflow export, or recreate the workflow using `architecture.md`. Inspect exports and remove credential values, tokens, private webhook URLs, personal email addresses and customer data. Configure credentials again inside n8n.

## Configure credentials
Configure OpenAI API, Google Sheets OAuth and Gmail SMTP through n8n's credential manager. Do not paste secrets into node descriptions, documentation, screenshots or GitHub.

## Configure the CRM
Confirm the target sheet contains the columns used by the workflow:
`request_id`, `customer_name`, `email`, `category`, `urgency`, `summary`, `recommended_team`, `received_at`, `follow_up_status`.

The Google Sheets node uses Append or Update Row and matches on `request_id`.

## Configure error handling
Ensure the main workflow's Error Workflow setting points to the intended error-monitoring workflow. Confirm that workflow is available and configured to send the alert email.

## Publish and obtain the production webhook
1. Save the workflow.
2. Publish it in n8n.
3. Open the Webhook node.
4. Select Production URL and copy the endpoint securely.
5. Use the production URL for live requests. The test URL is separate and requires the test listener.

Do not publish the real production URL in a public repository.

## Controlled production test
Use a synthetic customer record. Example PowerShell:
```powershell
$body = @{
    customer_name = "Priya"
    email = "priya@example.com"
    enquiry = "I want pricing details for your services."
    request_id = "DEPLOYMENT-TEST-001"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "PASTE_YOUR_PRIVATE_PRODUCTION_WEBHOOK_URL_HERE" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```
Replace the placeholder with the production URL from your own n8n instance. Do not commit that URL to GitHub.

## Verify deployment
- A new production execution appears in n8n.
- The enquiry is classified and routed as expected.
- The CRM row is created or updated.
- Follow-up status is appropriate.
- The internal notification contains current enquiry details.
- The error workflow remains configured.

## Security checklist
- [ ] No API keys or passwords in GitHub.
- [ ] No OAuth tokens or credential exports.
- [ ] No private production webhook URL in public files.
- [ ] Screenshots use synthetic or anonymised customer details.
- [ ] Exported workflow JSON has been inspected and sanitized.
- [ ] Public documentation does not reveal private infrastructure details.
