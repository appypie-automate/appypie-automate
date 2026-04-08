# Appy Pie Automate

<p align="center">
  <a href="https://appypieautomate.ai"><strong>appypieautomate.ai</strong></a> ·
  <a href="https://helpdesk.appypieautomate.ai/portal/en/kb/automate">Docs</a> ·
  <a href="https://www.appypieautomate.ai/integrate/app-directory">Integrations</a> ·
  <a href="https://accounts.appypie.com/register">Get Started Free</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/integrations-1000%2B-6c3ae8?style=flat-square" />
  <img src="https://img.shields.io/badge/no--code-automation-3a9bd5?style=flat-square" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

**Appy Pie Automate** is a no-code workflow automation platform that connects 1,000+ apps and services. Build multi-step automated workflows in minutes — no developer required.

## What is Appy Pie Automate?

Appy Pie Automate lets you connect your apps and automate workflows between them. When an event happens in one app (a **trigger**), Appy Pie Automate automatically performs actions in other apps.

**Example:** New Shopify order → Add row to Google Sheets → Send Slack notification → Create HubSpot deal

## Key Features

- **1,000+ integrations** — Connect Gmail, Slack, Shopify, HubSpot, Salesforce, Stripe, Trello, Notion, Airtable, Google Sheets, and many more
- **Visual workflow builder** — Drag-and-drop interface, no coding required
- **Multi-step automations** — Chain unlimited actions in a single workflow
- **Filters & conditions** — Add logic to run actions only when conditions are met
- **Formatters** — Transform data (text, numbers, dates) between apps
- **Webhooks** — Connect any app with a custom webhook trigger or action
- **AI-powered** — Smart data mapping and workflow suggestions

## Popular Use Cases

| Category | Example Automation |
|----------|-------------------|
| **Sales** | New form submission → Create HubSpot contact → Send welcome email |
| **E-commerce** | New Shopify order → Update inventory sheet → Notify fulfillment team |
| **Marketing** | New subscriber → Add to Mailchimp → Send onboarding sequence |
| **Support** | New Zendesk ticket → Create Jira issue → Alert team in Slack |
| **HR** | New hire form → Create accounts → Send welcome message |

## Getting Started

### 1. Sign up for free
Visit [appypieautomate.ai](https://appypieautomate.ai) and create a free account — no credit card required.

### 2. Create your first Connect
1. Click **Create a Connect**
2. Choose your **Trigger app** (e.g., Gmail)
3. Select a **Trigger event** (e.g., New Email)
4. Choose your **Action app** (e.g., Slack)
5. Select an **Action** (e.g., Send Channel Message)
6. Map your fields and **Test**
7. **Turn on** your automation

### 3. Use the SDK (optional)

```bash
npm install @appypie/automate
```

```javascript
const { AppyPieAutomate } = require('@appypie/automate');

const client = new AppyPieAutomate({
  apiKey: process.env.APPYPIE_API_KEY
});

// Trigger a workflow
await client.trigger('your-workflow-id', {
  email: 'user@example.com',
  name: 'John Doe'
});
```

## Integrations

Browse all 1,000+ integrations at [appypieautomate.ai/integrate/app-directory](https://www.appypieautomate.ai/integrate/app-directory)

**Popular categories:**
- 📧 Email: [Gmail](https://appypieautomate.ai/integrate/gmail), Outlook, Mailchimp, SendGrid
- 💬 Messaging: [Slack](https://appypieautomate.ai/integrate/slack), Discord, Telegram, WhatsApp
- 🛒 E-commerce: [Shopify](https://appypieautomate.ai/integrate/shopify), WooCommerce, BigCommerce
- 📊 CRM: [HubSpot](https://appypieautomate.ai/integrate/hubspot), [Salesforce](https://appypieautomate.ai/integrate/salesforce), Pipedrive
- 💳 Payments: [Stripe](https://appypieautomate.ai/integrate/stripe), PayPal, Square
- 📋 Project Management: [Trello](https://appypieautomate.ai/integrate/trello), Asana, Jira, Notion
- 📁 Storage: Google Drive, Dropbox, OneDrive, Box

## Documentation

Full documentation at [helpdesk.appypieautomate.ai](https://helpdesk.appypieautomate.ai/portal/en/kb/automate)

## License

MIT © [Appy Pie LLP](https://appypieautomate.ai)
