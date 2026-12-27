# Test Cases and Results

The following scenarios were exercised during development. Retain screenshots or execution IDs as evidence when preparing the public portfolio.

| ID | Scenario | Expected behaviour | Reported result |
|---|---|---|---|
| TC-01 | Sales enquiry | Classified and routed to Sales Team; CRM record created; internal notification sent | Passed |
| TC-02 | Technical Support enquiry | Classified and routed to Support Team | Passed |
| TC-03 | General Inquiry | Classified and routed to General Team | Passed |
| TC-04 | Billing enquiry | Classified and routed to Billing Team | Passed |
| TC-05 | Duplicate `request_id` | Existing CRM row updated rather than duplicated | Passed |
| TC-06 | Missing email with non-empty enquiry | Enquiry retained and follow-up status flagged | Passed |
| TC-07 | Empty enquiry | Rejection status recorded; OpenAI and normal notification path bypassed | Passed |
| TC-08 | Simulated workflow failure | Separate error-monitoring workflow runs and sends an email alert | Passed |
| TC-09 | Production webhook | Published production endpoint processes a request and writes a CRM record | Passed |
| TC-10 | Dynamic notification | Email reflects current enquiry rather than hardcoded test-customer data | Passed |

## Evidence to include
1. Main workflow canvas showing validation and normal paths.
2. Successful execution for a valid enquiry.
3. CRM row with normal follow-up status.
4. CRM row with missing-email follow-up status.
5. Empty-enquiry rejection execution and CRM row.
6. Duplicate request ID update result.
7. Error-monitoring execution and received alert (hide private information).
8. Production execution and corresponding CRM row.
9. Dynamic email notification with synthetic customer details.

## Publication notes
Use synthetic customer names and email addresses in public screenshots. Hide private webhook URLs, API keys, OAuth details and SMTP credentials. Do not claim accuracy percentages or performance guarantees unless measured.
