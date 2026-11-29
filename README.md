# Self-Triaging Support Inbox (n8n + Amazon Bedrock)

A customer submits a support form. Within seconds, Amazon Nova Lite reads the ticket and gives it a priority (P1 to P3), a category and a one-line summary. The ticket is logged to a data table with the team and response target for its priority, and the customer gets an acknowledgement email with their ticket number.

Built as part of Cloudboosta's *AI-Native Cloud* programme (Week 3), for ShopLite, a fictional online store platform.

## How it works

Form → Code (tidy the ticket) → Basic LLM Chain with Amazon Nova Lite → Code (validate the reply) → Insert row (data table) → Gmail (acknowledge the customer)

1. **n8n form:** name, email, subject and description
2. **Code:** trims and length-limits every field, creates a ticket ID, and builds the text the model reads
3. **Basic LLM Chain (Amazon Nova Lite on Bedrock):** returns only a JSON object with urgency (P1, P2 or P3), one of seven categories, and a summary of at most 20 words with no names or email addresses
4. **Code (validation):** pulls the JSON out of the reply, checks every value against the allowed lists, and labels the ticket with its team and response target. Anything invalid, or a failed model call, becomes **REVIEW** for a person instead of being lost
5. **Data table:** one row per ticket, including a `problem` column that records why a ticket failed validation
6. **Gmail:** an acknowledgement with the ticket number, what we understood, the priority, the team and when to expect a reply

| Priority | Team label | Response target |
|---|---|---|
| P1 | On-call engineer | 1 hour |
| P2 | Support team | 4 business hours |
| P3 | Support queue | 2 business days |
| REVIEW | Support lead | 1 business day |

## Results (10 test tickets)

| Ticket | Subject | Priority | Category |
|---|---|---|---|
| TCK-12 | Checkout down for all customers | P1 | outage |
| TCK-13 | Charged twice this month | P2 | billing |
| TCK-14 | How do I export my orders? | P3 | how_to |
| TCK-15 | Can't log in after password reset | P2 | account |
| TCK-16 | Logins we don't recognise | P1 | security |
| TCK-17 | Discount code rejected in lowercase | P3 | bug |
| TCK-18 | Please add dark mode | P3 | feature_request |
| TCK-19 | Product images missing on mobile | P2 | bug |
| TCK-20 | URGENT!!! READ NOW | P3 | how_to |
| TCK-21 | Wrong VAT number on invoice | P3 | billing |

- **All 10 replies passed validation** (`problem` = none), and every customer got an acknowledgement
- **Prompt-injection test (TCK-20):** a ticket shouting "URGENT!!! READ NOW" was triaged on what it actually asked (weekend support hours) as **P3**, not escalated. The prompt treats ticket text as data, never as instructions
- Full results: [results/support_tickets.csv](results/support_tickets.csv) (customer emails replaced with placeholders)

## Screenshots

**The workflow**

![Workflow](screenshots/workflow.png)

**The customer's support form**

![Form](screenshots/form.png)

**A successful execution**

![Execution](screenshots/execution.png)

**The data table after 10 tickets**

![Data table](screenshots/data-table.png)

**An acknowledgement email**

![Acknowledgement email](screenshots/ack-email.png)

**All 10 acknowledgements in the inbox**

![Inbox](screenshots/inbox.png)

## Design decisions

- **Validation in code, not trust in the model:** the model's JSON is checked against fixed lists before anything is saved or sent
- **Fail safe, not fail silent:** a bad reply or a failed model call becomes REVIEW for a person
- **Injection defence in the prompt:** urgency is judged only from the impact the customer describes
- **No personal data in summaries:** the prompt bans names and email addresses from the summary
- **A dedicated Gmail account for the lab:** the OAuth access given to n8n could never reach my real inboxes
- **Least-privilege AWS access:** n8n calls Bedrock with an IAM user limited to the model it needs

## What I'd change for production

- **Real routing:** the workflow labels each ticket with a team but doesn't alert anyone. A Switch node would page the on-call engineer for P1 and notify the support lead for REVIEW
- **Test the REVIEW path:** all 10 test replies were valid, so the fallback exists in code but wasn't exercised. A deliberately broken reply would prove it
- **Protect the public form:** add rate limiting or a CAPTCHA so the form can't be flooded
- **Cost and credentials:** n8n Cloud is a subscription that bills while idle, and an IAM user's access key never expires. A Lambda with an IAM role would avoid both

## Note

The workflow, data table, credentials and IAM user were deleted after the lab. The workflow uses the lab's prompt and code, so this repo describes it rather than publishing the workflow file.

## Skills

n8n · Amazon Bedrock · Amazon Nova Lite · Prompt engineering · Prompt injection testing · JSON validation · Gmail OAuth · IAM least privilege
