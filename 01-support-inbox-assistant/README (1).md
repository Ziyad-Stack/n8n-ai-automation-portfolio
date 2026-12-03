# 01 – Support Inbox Assistant

An AI-powered support assistant built with **n8n** and **Google Gemini**. It answers customer questions from a company FAQ, decides on its own when a question needs a human, and logs every case in **Google Sheets** so the support team can follow up.

![Workflow](Support%20Inbox%20Assistant.PNG)

## The problem

Support teams spend a lot of time answering the same questions about pricing, cancellations, refunds or password resets. At the same time, questions that really need a person can get lost in the inbox. This workflow automates the repetitive answers and makes sure the rest are clearly flagged for the team.

## How it works

1. **Form trigger** – A customer submits their name, email and question through an n8n form.
2. **AI Agent (Google Gemini)** – The agent answers using **only** the company FAQ in its system prompt. If the FAQ doesn't cover the question, it must not guess and instead marks the case for a human.
3. **Structured Output Parser** – The agent returns structured data instead of free text:
   ```json
   {
     "answer": "You can cancel anytime under Settings > Billing.",
     "category": "billing",
     "confidence": "high",
     "needs_human": false
   }
   ```
4. **If node** – Routes each case based on `needs_human`.
5. **Google Sheets** – Both branches append a row to the `Support Inbox` sheet:
   - `Auto-answered` when the AI could answer from the FAQ
   - `Needs Human Intervention` when a person has to take over

## Example results

| Question | Routed to | Status |
|---|---|---|
| "How do I cancel my subscription?" | false branch | Auto-answered |
| "Can I pay my invoice in Japanese yen?" | true branch | Needs Human Intervention |

## Tech stack

- **n8n** – workflow automation (Form Trigger, AI Agent, If, Google Sheets nodes)
- **Google Gemini** – LLM behind the AI Agent
- **Google Sheets** – case log for the support team, connected via OAuth 2.0 (Google Cloud project with the Sheets and Drive APIs enabled)

## Design decisions

- **Structured output instead of free text** – Routing on a boolean field is reliable; parsing a free-text answer is not.
- **Guardrail prompt** – The agent may only use the FAQ and must escalate instead of inventing prices, policies or promises.
- **Human in the loop** – Uncertain cases are never answered automatically; they are logged for the team.
- **Every case is logged** – Both branches write to the sheet, so the team has a complete history.

## How to run it yourself

1. Import `Support Inbox Assistant.json` into n8n (**⋯ → Import from File**).
2. Create a Google Sheet named `Support Inbox` with these headers in row 1:
   `Timestamp | Name | Email | Question | Answer | Category | Confidence | Needs Human | Status`
3. Add your own credentials in n8n:
   - **Google Gemini (PaLM) API** – API key from [Google AI Studio](https://aistudio.google.com/apikey)
   - **Google Sheets OAuth2 API** – OAuth client from your own Google Cloud project
4. In both Google Sheets nodes, select your sheet and refresh the column list.
5. Open the form's test URL, submit a question and check the sheet.

No API keys or credentials are included in this repository.

## What I learned

- Building an AI agent with structured output and conditional routing in n8n
- Setting up Google OAuth for a self-hosted n8n instance
- Mapping data between nodes with expressions (e.g. `$('AI Agent').item.json.output.answer`)
- Debugging real issues: mismatched form field names, outdated column schemas after changing sheet headers, and API rate limits on the Gemini free tier
- Keeping secrets out of Git (GitHub push protection, `.gitignore`)

## Next steps

- Show the AI's answer to the customer on the form's thank-you page
- Send an email alert to the team for cases that need a human
- Add an error-handling workflow (Error Trigger) for failed runs
- Move the FAQ into a vector-store knowledge base so the team can update it without editing the workflow
