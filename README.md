<div align="center">

# 🏠 RealtyLeadFlow

### Agentic AI-Powered Real Estate Lead Ingestion, Scoring & Multi-Lingual Qualification

[![n8n](https://img.shields.io/badge/Powered%20By-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![OpenAI](https://img.shields.io/badge/AI%20Engine-OpenAI%20LLM-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Gmail](https://img.shields.io/badge/Email%20Provider-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://gmail.com/)
[![License](https://img.shields.io/badge/License-Non--Commercial-orange?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-22c55e?style=for-the-badge)]()

<br/>

> **RealtyLeadFlow** is an automated, two-stage lead qualification pipeline built for real estate agencies and property developers. 
> - **Stage 1 (Ingestion):** Inbound enquiries (via webhook or Gmail) trigger an Agentic AI copilot that instantly drafts and sends a multi-lingual qualification email to the prospect.
> - **Stage 2 (Scoring):** Once the prospect replies, a local JavaScript engine parses their answers, calculates a readiness score, classifies the lead temperature (**HOT**, **WARM**, or **COLD**), and routes a prioritized summary directly to the agent.
> 
> *Automating follow-ups. Classifying opportunities. Empowering agents.*

<br/>

</div>

---


## 🎯 Why RealtyLeadFlow?

| Problem | RealtyLeadFlow's Answer |
|---|---|
| **Delayed Lead Response** | Agentic AI drafts and sends custom follow-up qualification emails within seconds. |
| **Manual Lead Grading** | Points-based calculator categorizes prospects into **HOT**, **WARM**, or **COLD** tiers. |
| **Robotic Templates** | OpenAI crafts fluid, context-aware responses incorporating property and agency brand details. |
| **Language Barriers** | Auto-detects the inbound language and responds natively (e.g. Spanish, German, French). |
| **High Token Costs** | Dynamic agency config packs load target parameters on the fly, reducing overall prompt size. |
| **Lead Leakage** | Unified webhook and Gmail trigger ensure no property inquiry is missed or dropped. |

---

## 📊 Complete Workflow

Below is the workflow architecture showing the path of a lead from submission to agent notification:

![RealtyLeadFlow Complete Workflow](images/workflow.png)

---

## ⚡ Core Capabilities

### 🛡️ 1. Multi-Channel Lead Ingestion
-   **Carrd Form Integration (Webhook):** Ingests real-time property enquiries via the secure n8n webhook endpoint path `/property-enquiry`.
-   **Gmail Inbound Parser:** Monitors unread emails in the inbox, automatically extracting candidate details from prospect email threads.

---

### 🧠 2. Dynamic Config Pack System
Easily manage multiple agents or agencies on a single workflow with zero code changes. Configurations are loaded dynamically:
```javascript
const agencyConfigs = {
  'agency_001': {
    agency_name: 'Prestige Properties',
    agent_email: 'agent@prestigeproperties.com',
    agent_name: 'James',
    tone: 'professional',
    currency: 'GBP',
    expected_budget_min: 100000,
    expected_budget_max: 1000000,
    demo_mode: false
  },
  'agency_002': {
    agency_name: 'London Elite Estates',
    agent_email: 'agent@londonelite.com',
    agent_name: 'Sarah',
    tone: 'luxury',
    currency: 'GBP',
    expected_budget_min: 500000,
    expected_budget_max: 5000000,
    demo_mode: false
  },
  'demo': {
    agency_name: 'Property Assistant AI',
    agent_email: 'Propertyassistantai@outlook.com',
    agent_name: 'Thomas',
    tone: 'professional',
    currency: 'GBP',
    expected_budget_min: 50000,
    expected_budget_max: 2000000,
    demo_mode: true
  }
};
```

---

### 📝 3. Agentic AI Qualification Emails
Routes actionable leads to the OpenAI Large Language Model (LLM) to write a personalized reply:
-   Automatically embeds the **6 core qualification questions** (Buy/Rent, Budget, Timeline, Mortgage Status, Property Type, Preferred Location).
-   Injects agent profile signatures natively.
-   Outputs clean HTML responsive styling ready for Gmail distribution.

---

### 📊 4. Lead Temperature Scoring
Evaluates lead replies locally using a lightweight JavaScript script within n8n rather than calling costly AI API endpoints. This ensures 100% reliable calculations with zero hallucination. Prospects are scored out of a maximum of **75 points** (note: the agent notification email template outputs this score out of 100) using this deterministic engine:
-   **Budget Matches Target Range (200k to 2M):** +25 points
-   **Timeline Urgency (< 3 months):** +20 points
-   **Mortgage Pre-Approved:** +20 points
-   **Actively Engaged (Answered $\ge$ 5/6 questions):** +10 points

---

### 🚀 5. Intelligent Routing & Agent Notification
Based on the calculated score, the workflow routes the lead into one of three actionable tiers and triggers a customized HTML notification email to the agent's inbox:

#### 🔥 HOT LEAD (70+ points)
*Requires a perfect match across all criteria (Budget + Timeline + Mortgage + Engagement = 75 points). Immediate notification email sent to the agent's inbox recommending follow-up within 1 hour.*
![Hot Lead Example](images/hot-lead.png)

#### 🟡 WARM LEAD (40-69 points)
*Prospect matches some criteria (e.g. Budget + Timeline = 45 points, or Budget + Mortgage + Engagement = 55 points). Notification email sent to the agent recommending standard nurture sequence placement and follow-up in 14 days.*
![Warm Lead Example](images/warm-lead.png)

#### 🔵 COLD LEAD (< 40 points)
*Low priority. The prospect has minimal matching criteria (e.g. only answered questions = 10 points, or only budget matched = 25 points). Notification email sent to the agent suggesting cold list archival and quarterly review.*
![Cold Lead Example](images/cold-lead.png)

---

## 🛠️ Technical Stack

| Component | Technology | Role |
|:---|:---|:---|
| **Workflow Engine** | [n8n](https://n8n.io/) (n8n Cloud) | Workflow orchestration and API integrations |
| **Cognitive Engine** | [OpenAI LLM](https://platform.openai.com/docs/models) | Language detection & HTML qualification draft generation |
| **Ingestion Interfaces** | Webhooks (`/property-enquiry`) + Gmail API | Real-time property inquiry triggers |
| **Answers Interfaces** | Webhooks (`/qualification-answers`) + Gmail API | Captures answers from the prospect to calculate lead score |
| **Scoring Engine** | n8n JavaScript Runtime | Point-based scoring calculation and temperature classification |
| **Notification Engine** | Gmail API (OAuth2) | Auto-responds to prospects and triggers agent alerts |

---

## 🔒 Safety, Privacy & Sovereignty

-   **Explicit Human Bounds:** The system automates qualification questions, but routing classification keeps agents fully in charge of formal transaction agreements.
-   **Data Privacy & Control:** Built to run securely on n8n Cloud, ensuring sensitive client data, budget preferences, and property records remain managed within your agency's designated cloud space.
-   **Email-Based Audit Trail:** Full lead data, qualification responses, and scoring breakdowns are delivered directly to the agent's inbox, creating a search-ready, compliance-friendly history in the agent's email client.

---

## 🚀 Getting Started

### Prerequisites
-   An active n8n Cloud instance or account.
-   An OpenAI API key with access to chat completion models.
-   A Gmail account with OAuth2 credentials configured.
-   A Carrd account (optional, for form hook testing).

### Setup & Installation

**1. Get the repository from the author**
To get access to the official project files and workflow configuration (`realty-lead-flow.json`), please contact the author ([Md. Rifat Aknda](https://github.com/rifatmilon)) directly. Once you receive the project directory, navigate into it:
```bash
cd realty-lead-flow
```

**2. Import the workflow into n8n**
- Open your n8n dashboard.
- Go to **Workflows** → **Import from File**.
- Choose the `realty-lead-flow.json` file.

**3. Configure Credentials**
Assign the following credentials in your n8n workspace:
- `Gmail OAuth2 API` (type: `gmailOAuth2` — for Gmail triggers and notifications)
- `OpenAi account` (type: `openAiApi` — for the OpenAI model node)

**4. Configure Webhooks**
- Configure your property landing page form in Carrd to post to:
  `https://your-n8n-instance.com/webhook/property-enquiry`
- Configure the prospect answers form/webhook to post to:
  `https://your-n8n-instance.com/webhook/qualification-answers`

**5. Activate Workflow**
Toggle the workflow status to **Active** in n8n and watch your automated real estate pipeline qualify, score, and sort property leads!

---

## 📄 License

This project is licensed under a **Non-Commercial & Educational License** — see the [LICENSE](LICENSE) file for details.

-   **Allowed:** Free use, modification, distribution, and study for personal, research, academic, and educational purposes.
-   **Prohibited:** Commercial use, distribution, or integration into commercial property products without explicit written permission from the author.

---

## 👤 Author

<div align="center">

**Md. Rifat Aknda**

*AI/ML Engineer · AI/ML & IoT Researcher*

[![GitHub](https://img.shields.io/badge/GitHub-rifatmilon-181717?style=for-the-badge&logo=github)](https://github.com/rifatmilon)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md.%20Rifat%20Aknda-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/rifatmilon/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Md.%20Rifat%20Aknda-4285F4?style=for-the-badge&logo=googlescholar)](https://scholar.google.com/citations?user=qPC0U2gAAAAJ)

</div>

---

<div align="center">

*Automating the funnel. Empowering the agent.*

</div>
