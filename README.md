# Automated Daily Work Status Tracker (n8n)

Automated workflow built with **n8n**, **Google Sheets**, and **Gmail** to track daily team updates and send summary alerts when submissions are missing.

## Workflow Flow
1. **Schedule Trigger:** Runs daily at 10:00 AM IST.
2. **Google Sheets:** Fetches active team members and previous day's task updates.
3. **Code Node (JavaScript):** Matches members against submissions, calculates counts, and generates the missing-list HTML.
4. **If Node:** Checks if `missingCount > 0`.
5. **Gmail Node:** Sends a formatted HTML summary alert via Google OAuth 2.0.

## Setup
1. Import `workflow.json` into n8n.
2. Connect your own **Google Sheets** and **Gmail OAuth 2.0** credentials.
3. Update the Google Sheet ID, tab names, and recipient email address.
4. Publish/activate the workflow.
