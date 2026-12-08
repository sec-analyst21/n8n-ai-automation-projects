# Customer Feedback Logging 

**Problem:** Customer feedback gets lost when it is collected by hand.

**What it does:** A web form collects name, email, product, rating (1 to 5) and comments. n8n adds a feedback ID, customer ID, source, status and timestamp, saves the record to Google Sheets, then checks the rating. A rating of 4 or 5 sends the customer a thank-you email; 1 to 3 alerts the team to follow up.

**Tools:** n8n Form Trigger, Edit Fields, Google Sheets, If, Gmail.

## Screenshots

### Workflow
![Workflow](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/customer-feedback-logging/Workflow.png)

### Form
![Form](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/customer-feedback-logging/Form.png)

### Email Alert1
![Email](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/customer-feedback-logging/Email%20Alert%202.png)

### Email Alert2
![Email](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/customer-feedback-logging/Email%20Alert%201%20.png)

### Google Sheet
![Google Sheet](https://github.com/sec-analyst21/n8n-ai-automation-projects/blob/main/customer-feedback-logging/Sheet.png)

