# Hotel Guest Feedback Routing (n8n, class project)

**Problem:** A hotel needs to know quickly when a guest is unhappy.

**What it does:** A web form collects guest feedback. A language model (openai/gpt-oss-120b on Groq) labels it Positive, Neutral or Negative. Positive and neutral guests get a reply by Gmail; negative feedback sends an alert to the manager. Records go to Google Sheets.

**Tools:** n8n Form Trigger, Edit Fields, LLM chain, Switch, Gmail, Google Sheets.

## Screenshots

### Workflow
![Workflow](workflow.png)

### Form
![Form](form.png)

### Email
![Email](email.png)

### Google Sheet
![Google Sheet](sheet.png)

