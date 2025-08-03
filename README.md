# 🧩 n8n Lead Intake Automation

This workflow automates the intake of leads from a Tally form, scores them, stores the result in Airtable, and sends smart notifications via Slack.

 🔗 Tools Used

- n8n
- Tally.so
- Airtable
- telegram bot to simulate billed clio api
- Google Sheets (optional)
- Power BI (dashboard on top of sheets)

 📦 Included

- `n8n-lead-intake-workflow.json`: exported workflow ready to import into any n8n instance.

 📝 How It Works

1. Webhook receives lead info
2. Code node maps + validates fields
3. Lead is scored based on budget and urgency
4. Saved to google sheet
5. http reqest notification sent for telegram bot to Create Matter
6.  Data visualized via Power BI

---

📤 Created by Noureldeen Ehab – [LinkedIn](https://www.linkedin.com/in/noureldeen-ehab/)
