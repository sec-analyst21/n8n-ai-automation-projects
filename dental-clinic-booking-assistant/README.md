# Dental Clinic Booking Assistant (n8n)

**Problem:** Clinic staff spend time answering the same questions and writing down appointment requests.

**What it does:** A chat assistant for a fictional Apex Dental Clinic. It is instructed to look up prices, hours, HMOs and policies in an Airtable FAQ table before answering. It collects name, phone number, service and preferred date, then saves the request to an Airtable bookings table.

**Tools:** n8n Chat Trigger, AI Agent, Groq (openai/gpt-oss-120b) with Google Gemini as fallback, conversation memory, Airtable.

**Limitations:** It does not check whether a time slot is free or validate the phone number and date. Test data only.
