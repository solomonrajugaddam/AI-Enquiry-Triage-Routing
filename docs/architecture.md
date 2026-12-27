# System Architecture

## Purpose
The workflow automates enquiry intake, validation, AI classification, category routing, CRM recording and internal notification.

## Main workflow
```text
Customer application → HTTP POST → Webhook → Prepare_Enquiry_Data
                                           |
                                  IF: enquiry is empty?
                                      /          \
                                   TRUE          FALSE
                                    |              |
                                Edit Fields     OpenAI
                                (rejection)       |
                                    |         Parse AI response
                                    |              |
                                    |        Category Switch
                                    |              |
                                    +------> Google Sheets CRM
                                                   |
                                           Send an Email
                                      (valid enquiry path)
```
The empty-enquiry path bypasses OpenAI and the normal email notification. It prepares a rejection record and writes it to the CRM. A separate error-monitoring workflow handles failed executions.

## Component responsibilities
| Component | Responsibility |
|---|---|
| Webhook | Receives the incoming HTTP POST request. |
| Prepare_Enquiry_Data | Extracts customer name, email, enquiry and request ID. |
| IF | Checks whether enquiry text is empty. |
| Edit Fields | Prepares rejection status and error message. |
| OpenAI Message a Model | Classifies a non-empty enquiry. |
| Parse_AI_Classification | Parses the model response into structured JSON using JavaScript. |
| Route_Enquiry_By_Category | Routes Sales, Technical Support, General Inquiry and Billing enquiries. |
| Google Sheets | Appends or updates CRM records using `request_id`. |
| Send an Email | Sends a dynamic internal notification for the normal enquiry path. |
| Day_18_Error_Monitoring | Receives workflow failures and sends an email alert. |

## Data fields
Incoming request: `customer_name`, `email`, `enquiry`, `request_id`.

AI classification: `category`, `urgency`, `summary`, `recommended_team`.

CRM fields also include a received timestamp and `follow_up_status`.

## Validation behaviour
- Empty enquiry: TRUE branch prepares a rejection record, writes it to CRM and bypasses OpenAI and the normal notification path.
- Missing email: a non-empty enquiry can still be classified and recorded; CRM follow-up status flags the missing email.
- Duplicate request ID: Google Sheets Append or Update Row matches on `request_id` and updates the matching row.

## Integrations and security
OpenAI API provides classification; Google Sheets stores CRM data; Gmail SMTP sends notifications and error alerts; HTTP POST webhook receives external enquiries. Credentials are configured in n8n and must not be embedded in documentation or public workflow exports.
