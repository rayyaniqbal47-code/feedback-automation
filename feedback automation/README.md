# Feedback Automation (n8n Workflow)

This is an automation system built using n8n to collect, analyze, and route user feedback automatically.

---

## Features

- Collects user feedback via form
- Uses AI to classify feedback into:
  - Complaint
  - Compliment
  - Feature request
- Stores data in Airtable
- Sends notifications to Slack channels
- Sends email responses for complaints

---

## Workflow Overview

1. User submits feedback form
2. AI model classifies the feedback type
3. Based on classification:
   - Complaint → stored in Airtable + Slack + email sent
   - Compliment → stored in Airtable + Slack
   - Feature request → stored in Airtable + Slack
4. Notifications are sent automatically

---

## Tools Used

- n8n
- OpenAI (GPT-4o-mini)
- Airtable
- Slack API
- Gmail API

---

## Use Case

This workflow can be used for:
- Customer feedback management
- Support ticket automation
- Product improvement tracking
- Team notification system

---

## Setup

1. Import workflow into n8n
2. Connect OpenAI, Airtable, Slack, and Gmail credentials
3. Activate workflow
4. Share form link with users

---
