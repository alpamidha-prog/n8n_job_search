# AI-Powered Job Application Pipeline (n8n Workflow)

This repository contains an automated, AI-driven job search and application pipeline built in **n8n**. The workflow automates the process of job ingestion, language filtering, deduplication, salary estimation, job fit scoring, CV/cover letter tailoring, logging, and notifications, as well as automatic interview preparation.

---

## 🚀 Workflow Overview

Here is the visual layout of the n8n workflow:

![n8n Workflow Canvas](workflow_canvas.png)

The pipeline consists of two primary operational flows:
1. **Job Application Processing Flow**: Automatically filters, analyzes, scores, and prepares application assets (tailored CV highlights, cover letters) for new job openings.
2. **Interview Prep Flow**: Automatically generates comprehensive company research and interview preparation packages upon receiving an interview invitation webhook.

```mermaid
graph TD
    A[Manual Start] --> B[Finnish Language Detector]
    B --> C[Skip Finnish Jobs]
    C --> D[Duplicate Detector]
    D --> E[Skip Duplicates]
    E --> F[Salary Estimator]
    F --> G[Job Match Scorer]
    G --> H[Keep Score >= 6]
    H --> I[CV Tailoring]
    I --> J[Cover Letter Generator]
    J --> K[Combine Job Data]
    K --> L[Log to Google Sheets]
    L --> M[Aggregate Jobs]
    M --> N[Daily Digest Generator]
    N --> O1[Send Email Digest]
    N --> O2[Send Telegram Digest]

    W[Interview Invite Webhook] --> X[Interview Prep Generator]
    X --> Y[Format Interview Prep]
    Y --> Z[Send Interview Prep via Gmail]
```

---

## 🛠️ Tech Stack & Integration Nodes

- **Automation Engine**: [n8n](https://n8n.io/) (Self-hosted or Cloud)
- **AI Core**: LangChain integration in n8n with **OpenAI GPT-5** / GPT models
- **Database / Sheets**: Google Sheets
- **Notifications**: Gmail & Telegram APIs
- **Webhook Services**: HTTP Triggers for external application updates

---

## 📋 Feature Breakdown

### 1. Language Filtering (Finnish Language Detector)
- **Node**: `Finnish Language Detector` (LangChain Agent) + `OpenAI GPT-5` + `Finnish Detector Parser` (Structured Output)
- **Function**: Automatically analyzes job postings to determine if Finnish language skills are required or highly preferred, outputting a boolean `isFinnish` and a confidence score.
- **Filtering**: Filters out jobs requiring Finnish (`Skip Finnish Jobs` node) to focus exclusively on English-friendly positions.

### 2. Duplicate Detection
- **Node**: `Duplicate Detector` (LangChain Agent)
- **Function**: Compares the incoming job title, company name, and description against previously seen posts to prevent processing duplicates.

### 3. Salary Estimation
- **Node**: `Salary Estimator` (LangChain Agent)
- **Function**: Estimates a realistic salary range based on role, location, and seniority if the job posting has no stated salary.

### 4. Job Match Scoring
- **Node**: `Job Match Scorer` (LangChain Agent)
- **Function**: Rates the job posting on a scale of 1–10 against a predefined candidate profile.
- **Filtering**: Keeps only jobs with a match score `≥ 6`.

### 5. Tailored Application Asset Generation
- **CV Tailoring**: Customizes the candidate's CV summary and compiles 3-5 highlights directly mapped to the job requirements.
- **Cover Letter Generator**: Generates a professional, personalized 3-4 paragraph cover letter customized for the specific company and role.

### 6. Logging & Notifications
- **Google Sheets**: Appends all job details (URLs, salaries, AI match scores, tailored summaries, and cover letters) for central tracking.
- **Daily Digest**: Aggregates all matching jobs and generates an email/Telegram notification summarizing the daily opportunities.

### 7. Interview Preparation Flow
- **Trigger**: Receives an event from `Interview Invite Webhook`.
- **Function**: Instantly generates comprehensive interview prep materials (company research, role analysis, technical topics, behavioral questions, and smart questions to ask).
- **Delivery**: Emails the formatted preparation document to the user.

---

## 📁 Repository Structure

- `Job_Application_Pipeline.json`: The complete export of the n8n LangChain-powered workflow.
- `n8n_job_search_finland.md`: Detailed documentation and strategies for targeting the Finnish job market, including local job boards, keywords, and AI prompt templates.
- `README.md`: Project documentation and architecture guide.
- `.gitignore`: Configured to exclude sensitive credentials and localized files.

---

## 🔧 Installation & Setup

### 1. Run n8n
If you are self-hosting, start n8n locally using:
```bash
npx n8n
```
Alternatively, deploy it on Docker or use [n8n Cloud](https://n8n.io/cloud).

### 2. Import the Workflow
1. In the n8n UI, create a new workflow.
2. Click the menu icon (top right) and select **Import from File**.
3. Select `Job_Application_Pipeline.json` from this repository.

### 3. Configure Credentials & API Keys
Before running, you must add and associate credentials for:
- **OpenAI API**: For GPT models.
- **Google Sheets API**: For logging matches.
- **Gmail API**: For daily digests and interview prep emails.
- **Telegram Bot API**: For quick mobile notifications.

### 4. Update Placeholders
Inside the workflow, configure the following values to match your setups:
- In `Send Email Digest` and `Send Interview Prep`, replace the `<__PLACEHOLDER_VALUE__your-email@example.com__>` with your actual email.
- In `Send Telegram Digest`, set your `<__PLACEHOLDER_VALUE__Your Telegram chat ID__>`.
- Set up the Google Sheet ID and Sheet Name in `Log to Google Sheets`.

---
*Created for Alpa Midha — Master's in Digital Industry & AI (XAMK)*
