# SponsorSense AI 📧

**SponsorSense AI** is an AI-powered email automation system built using **n8n, OpenAI, and Gmail**. It intelligently identifies sponsorship inquiries, classifies incoming emails, and generates professional replies automatically.

## ✨ Key Features

- **Automated Email Monitoring:** Detects incoming emails through Gmail.
- **AI-Powered Classification:** Identifies sponsorship-related inquiries using OpenAI.
- **Structured Output:** Generates JSON responses with classification and reasoning.
- **Smart Email Routing:** Separates sponsorship and regular emails using conditional logic.
- **AI Reply Generation:** Creates personalized and professional sponsorship responses.
- **Automated Replies:** Sends responses directly through Gmail.

## 🛠️ Tech Stack

- **Automation:** n8n
- **AI Models:** OpenAI GPT-4o & GPT-4o-mini
- **Email Integration:** Gmail API
- **Data Format:** JSON

## 🔄 Workflow

1. Gmail Trigger – Monitors incoming emails.
2. Edit Fields – Extracts email information.
3. AI Agent – Classifies sponsorship inquiries.
4. Structured Output Parser – Formats classification results.
5. IF Node – Routes emails based on classification.
6. Message a Model – Generates sponsorship replies.
7. Gmail Reply – Sends the generated response.

## ⚙️ Getting Started

1. Import the JSON workflow into n8n.
2. Connect your Gmail and OpenAI credentials.
3. Configure your sponsorship details and pricing.
4. Test with sample emails.
5. Activate the workflow.

## 🔐 Security

Credentials and API keys are excluded from the exported workflow. Configure your own credentials after importing.

