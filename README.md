# n8n Job Search Automation — Finland

Automated job search workflow for finding Remote or Hybrid roles in Finland with a minimum salary of €4,500/month.

## 🚀 Overview

This project uses **n8n** to:
1. **Trigger** daily job searches.
2. **Fetch** listings from multiple sources (Duunitori, TE-palvelut, LinkedIn, Remotive, etc.).
3. **Filter** results based on location, remote availability, and salary.
4. **Score** matches using **Claude AI** based on a candidate profile.
5. **Deduplicate** and store results in **Google Sheets**.
6. **Notify** via Email/Telegram with a daily digest.

## 🛠️ Tech Stack
- **n8n**: Workflow automation.
- **Anthropic Claude API**: AI-powered job matching and scoring.
- **Google Sheets**: Persistent storage for job tracking.
- **Job APIs**: Duunitori, LinkedIn (RapidAPI), Remotive, etc.

## 📋 Profile Target
- **Candidate**: Alpa Midha
- **Skills**: Python, SAS, SQL, ML, Azure DevOps, IT Service Management.
- **Experience**: 10+ years (Banking/IT).
- **Target**: €4,500+/month, Remote/Hybrid in Finland.

## 📁 Repository Structure
- `README.md`: Project documentation.
- `workflow.json`: n8n workflow export (to be added).
- `.gitignore`: Files to exclude from version control.

## 🔧 Setup
1. **Install n8n**:
   ```bash
   npx n8n
   ```
2. **API Keys Required**:
   - Anthropic (Claude)
   - LinkedIn (RapidAPI)
   - Google Cloud (for Sheets/Gmail)
3. **Import Workflow**: Import the `workflow.json` into your n8n instance.

---
*Created for Alpa Midha — Master's in Digital Industry & AI (XAMK)*
