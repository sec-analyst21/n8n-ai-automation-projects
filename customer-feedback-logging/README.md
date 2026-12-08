# Customer Feedback Logging (n8n, class project)

**Problem:** Customer feedback gets lost when it is collected by hand.

**What it does:** A web form collects name, email, product, rating (1 to 5) and comments. n8n adds a feedback ID, customer ID, source, status and timestamp, saves the record to Google Sheets, then checks the rating. A rating of 4 or 5 sends the customer a thank-you email; 1 to 3 alerts the team to follow up.

**Tools:** n8n Form Trigger, Edit Fields, Google Sheets, If, Gmail.

## Screenshots

### Workflow
![Workflow](workflow.png)

### Form
![Form](form.png)

### Email
![Email](email.png)

### Google Sheet
![Google Sheet](sheet.png)

