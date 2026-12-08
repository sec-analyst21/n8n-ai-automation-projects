# Hotel Guest Feedback Routing

**Problem:** A hotel needs to know quickly when a guest is unhappy.

**What it does:** A web form collects guest feedback. A language model (openai/gpt-oss-120b on Groq) labels it Positive, Neutral or Negative. Positive and neutral guests get a reply by Gmail; negative feedback sends an alert to the manager. Records go to Google Sheets.

**Tools:** n8n Form Trigger, Edit Fields, LLM chain, Switch, Gmail, Google Sheets.

## Screenshots

### Workflow
![Workflow](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Workflow.png)

### Form
![Form](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Form.png)

### Google Sheet
![Google Sheet](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Sheet.png)

### Email
![Email](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Positive%20Email%20Alert.png)

### Email
![Email](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Neutral%20Email%20Alert.png)

### Email
![Email](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/hotel-feedback-sentiment-routing/Negative%20Email%20Alert.png)



