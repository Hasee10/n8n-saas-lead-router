# SaaS Smart Onboarding & Lead Routing Workflow

This n8n workflow automates the process of handling new user signups for a SaaS application, enriching lead data, and routing high-value prospects to the sales team while logging all activities to Discord.

## Overview

The workflow intelligently processes new user registrations by:
- Capturing signup data via webhook
- Enriching lead information with company data
- Identifying high-value prospects based on company size
- Routing VIP leads to sales team with priority alerts
- Logging all activities for team visibility

![Complete Workflow](saas_onboarding.png)

## Workflow Components

### 1. Webhook Trigger (New Signup)
**Node Type:** Webhook  
**Purpose:** Entry point for new user registrations

The workflow starts when a new user signs up on your SaaS platform. The webhook receives:
- Email address
- Full name  
- Company name

```json
{
  "email": "user@company.com",
  "name": "John Doe", 
  "company": "Acme Corp"
}
```

### 2. Data Enrichment (Mock Clearbit API)
**Node Type:** Code (JavaScript)  
**Purpose:** Enriches lead data with company information

This node simulates integration with Clearbit API to gather additional company intelligence:

```javascript
const email = $input.item.json.query.email || $input.item.json.body?.email;
const domain = email.split('@')[1];

let companySize = 'Unknown';
let revenue = 'Unknown';

// Simulate Data Enrichment logic
if (domain !== 'gmail.com' && domain !== 'yahoo.com') {
  companySize = 'Enterprise (1000+)';
  revenue = '$10M+';
} else {
  companySize = 'Startup (1-10)';
  revenue = '<$1M';
}
```

The enrichment logic:
- **Enterprise domains** (non-Gmail/Yahoo): Classified as large companies with 1000+ employees and $10M+ revenue
- **Personal email domains**: Classified as startups with 1-10 employees and <$1M revenue

![Data Enrichment Process](saas_onboarding_2.png)

### 3. Lead Qualification Filter
**Node Type:** IF Condition  
**Purpose:** Routes leads based on company size

The filter evaluates if the enriched data indicates a high-value prospect:
- **Condition:** `companySize === "Enterprise (1000+)"`
- **True Path:** VIP treatment with priority alerts
- **False Path:** Standard onboarding process

### 4A. VIP Lead Alert (High-Value Path)
**Node Type:** Discord Webhook  
**Purpose:** Immediate notification for enterprise prospects

When a high-value lead is detected, the team receives a priority Discord alert:

```
🚨 **VIP LEAD DETECTED** 🚨

👤 **Name:** John Doe
🏢 **Company:** Acme Corp  
💰 **Est. Revenue:** $10M+
📧 **Email:** john@acme.com

@everyone Please follow up immediately!
```

![VIP Alert Example](exec_vip.png)

### 4B. Standard Lead Log (Regular Path)
**Node Type:** Discord Webhook  
**Purpose:** Standard notification for regular signups

Regular signups receive a standard log entry:

```
ℹ️ **New User Signup**

👤 Name: Jane Smith
📧 Email: jane@gmail.com
📉 Status: Standard Tier (Startup)

Action: Added to welcome email sequence.
```

![Standard Alert Example](exec_standard.png)

### 5. CRM Update (HubSpot Integration)
**Node Type:** Set Values  
**Purpose:** Updates customer relationship management system

For VIP leads, the workflow updates the CRM with:
- **Status:** `queued_for_sales`
- **Priority:** `high`

This ensures high-value prospects are immediately flagged for sales team follow-up.

## Workflow Logic Flow

```mermaid
flowchart TD
    A[🌐 Webhook: New Signup] --> B[🔍 Data Enrichment<br/>Mock Clearbit API]
    B --> C{🎯 High Value Client?<br/>Enterprise Domain?}
    
    C -->|Yes: Enterprise| D[🚨 Discord VIP Alert<br/>@everyone notification]
    C -->|No: Personal Email| E[ℹ️ Discord Standard Log<br/>Regular notification]
    
    D --> F[📊 Update CRM<br/>Status: queued_for_sales<br/>Priority: high]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#ffebee
    style E fill:#e8f5e8
    style F fill:#fce4ec
```

## Key Features

### 🎯 **Smart Lead Scoring**
- Automatic company size detection based on email domain
- Revenue estimation for prospect prioritization
- Real-time lead qualification

### 🚨 **Priority Routing**
- VIP alerts for enterprise prospects
- Immediate sales team notifications
- Automated CRM status updates

### 📊 **Team Visibility**
- Discord integration for real-time notifications
- Different alert levels for different lead types
- Complete audit trail of all signups

### 🔄 **Scalable Architecture**
- Webhook-based trigger system
- Modular node structure
- Easy integration with existing tools

## Setup Instructions

### Prerequisites
- n8n instance (cloud or self-hosted)
- Discord webhook URLs for notifications
- CRM system access (HubSpot recommended)

### Configuration Steps

1. **Import the workflow** into your n8n instance
2. **Configure Discord webhooks:**
   - Create webhook URLs in your Discord server
   - Update the Discord nodes with your webhook credentials
3. **Set up the webhook trigger:**
   - Note the webhook URL from the first node
   - Configure your signup form to POST data to this endpoint
4. **Customize enrichment logic:**
   - Replace mock API with actual Clearbit integration
   - Adjust company size/revenue classification rules
5. **Configure CRM integration:**
   - Replace the Set node with actual HubSpot API calls
   - Set up proper authentication credentials

## Testing the Workflow

You can test the workflow by sending a POST request to the webhook URL:

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "ceo@enterprise.com",
    "name": "John Executive", 
    "company": "Big Corp Inc"
  }'
```

## Customization Options

### Lead Scoring Rules
Modify the enrichment logic to include additional factors:
- Industry classification
- Geographic location
- Company funding status
- Technology stack detection

### Notification Channels
Extend beyond Discord to include:
- Slack notifications
- Email alerts
- SMS for urgent VIP leads
- Microsoft Teams integration

### CRM Integration
Enhance CRM updates with:
- Lead source tracking
- Automated task creation
- Sales rep assignment
- Follow-up scheduling

## Monitoring and Analytics

The workflow provides visibility through:
- **Discord logs** for real-time monitoring
- **CRM updates** for sales pipeline tracking
- **n8n execution logs** for technical debugging

## Security Considerations

- Webhook endpoints should use HTTPS
- Implement rate limiting to prevent abuse
- Validate and sanitize all input data
- Use secure credential storage for API keys

## Future Enhancements

- **Machine Learning Integration:** Advanced lead scoring models
- **A/B Testing:** Different onboarding flows for different segments  
- **Multi-channel Routing:** Route leads to different teams based on criteria
- **Automated Follow-up:** Schedule personalized outreach sequences

---

*This workflow demonstrates the power of n8n for automating SaaS customer acquisition processes, ensuring no high-value lead falls through the cracks while maintaining efficient team communication.*