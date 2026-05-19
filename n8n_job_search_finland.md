# n8n Job Search Automation — Finland
**Tailored for:** Alpa Midha | XAMK Master's in Digital Industry & AI

---

## Your Target Profile (from Both CVs)

| Category | Details |
|---|---|
| **Name** | Alpa Midha |
| **Based in** | Finland 🇫🇮 (already residing — no relocation needed) |
| **Availability** | Immediately available (Wipro ended Dec 2025) |
| **Education** | M.Tech Communication Engineering (EQF Level 7) + XAMK Master's in Digital Industry & AI |
| **Experience** | 10+ years across IT Administration, Data, Banking (HSBC), and Service Management |
| **Primary Tech Skills** | Python, SAS 9.0 (BASE SAS, PROC SQL, SAS MACROS, ODS), SQL, HP UCMDB/UD, BDNA |
| **Data Skills** | EDA, Linear/Logistic Regression, Data Validation, Data Cleansing, Report Automation |
| **Tools** | Azure DevOps, Splunk, xMatters, Microsoft Office (Word, Excel, PowerPoint) |
| **Soft Skills** | Leadership, Project Management, Team Building, Problem Solving, Stakeholder Management |
| **Languages** | English **C2** (Proficient) · Hindi & Punjabi (Native) |
| **Ideal Roles** | Data Analyst, Data Engineer, AI/ML Engineer, BI Analyst, IT Consultant, Digital Transformation |
| **Location** | Finland (on-site/hybrid) **+ Remote worldwide** |
| **Salary** | Minimum **€4,500/month** (€54,000/year) |
| **Work Mode** | Remote or Hybrid only |

---

## Workflow Overview

```
[Schedule Trigger] → [Search Job Boards] → [Filter: Remote + €4500+] → [Filter by Keywords] → [AI Match Score] → [Notify via Email/Telegram]
```

---

## Step-by-Step n8n Workflow

### 1. Schedule Trigger
- **Node:** `Schedule Trigger`
- **Setting:** Every day at 8:00 AM
- This kicks off the automation daily so you always see fresh listings.

---

### 2. Job Board HTTP Requests

Use `HTTP Request` nodes to pull listings from Finnish job portals.

#### Option A — Duunitori (Finnish job board)
```
GET https://duunitori.fi/api/v1/jobentries/?search=data+analyst&area=helsinki
```

#### Option B — TE-palvelut (Finnish Employment Service)
```
GET https://paikat.te-palvelut.fi/tpt-api/jobs?keyword=python+data&location=finland
```

#### Option C — LinkedIn (via RapidAPI)
```
GET https://linkedin-jobs-search.p.rapidapi.com/
Headers: x-rapidapi-key: YOUR_KEY
Params: query=data analyst AI, location=Finland, f_WT=2
```
> `f_WT=2` is LinkedIn's filter code for **Remote** jobs.

#### Option D — Remote-First Job Boards (new)
```
GET https://remotive.com/api/remote-jobs?category=data&search=python
GET https://www.weworkremotely.com/remote-jobs.json?term=data+analyst
GET https://jobicy.com/api/v2/remote-jobs?geo=finland&tag=python
```
> These boards specialise in remote roles and often list salary ranges upfront.

---

### 3. Merge All Results
- **Node:** `Merge` (mode: Append)
- Combines listings from all job boards into one stream.

---

### 4. Filter: Remote Work + Salary ≥ €4,500/month
- **Node:** `IF` (add two conditions)

**Condition 1 — Remote work:**
```javascript
{{ $json.remote === true || 
   $json.work_type.toLowerCase().includes('remote') || 
   $json.description.toLowerCase().includes('remote') ||
   $json.description.toLowerCase().includes('work from home') }}
```

**Condition 2 — Salary ≥ €4,500/month:**
```javascript
{{ 
  // If salary is given as monthly
  ($json.salary_min >= 4500) ||
  // If salary is given as annual
  ($json.salary_min >= 54000) ||
  // If salary is embedded in description text (rough match)
  $json.description.match(/([4-9]\d{3}|[1-9]\d{4})\s*[€e]/) !== null
}}
```

> **Note:** Many listings don't publish salary. Use the AI Match Score step (Step 6) to flag those for manual review rather than discarding them entirely.

---

### 5. Filter by Relevant Keywords
- **Node:** `IF` or `Filter`
- Keep only listings that contain any of:

```
python | SAS | SQL | machine learning | AI | data analyst | data engineer |
UCMDB | BI | business intelligence | digital | EDA | Azure DevOps |
Splunk | logistic regression | data cleansing | report automation | IT service
```

**n8n Expression example:**
```javascript
{{ $json.title.toLowerCase().includes('data') || 
   $json.title.toLowerCase().includes('python') || 
   $json.title.toLowerCase().includes('ai') ||
   $json.title.toLowerCase().includes('analyst') ||
   $json.title.toLowerCase().includes('machine learning') ||
   $json.description.toLowerCase().includes('sas') }}
```

---

### 6. AI Match Score (Claude API)
- **Node:** `HTTP Request` → Anthropic API
- Send each job description to Claude and ask it to rate relevance 1–10 based on your profile.

**Prompt to use:**
```
You are a job match assistant. Rate this job listing from 1-10 based on fit for this candidate:

CANDIDATE PROFILE:
- Name: Alpa Midha
- Location: Finland (already based here, no visa/relocation needed)
- Availability: Immediately available
- Education: M.Tech in Communication Engineering (EQF Level 7, GNDU 2018) +
  XAMK Master's in Digital Industry & AI (ongoing)
- Experience: 10+ years in IT, Data Administration, Banking (HSBC via Wipro)
- Primary Skills: Python, SAS 9.0 (BASE SAS, PROC SQL, SAS MACROS, ODS), SQL, HP UCMDB/UD, BDNA
- Data Skills: EDA, Linear Regression, Logistic Regression, Data Validation, Data Cleansing,
  Report Automation, Descriptive Statistics
- Tools: Azure DevOps, Splunk, xMatters, Microsoft Office (Excel, Word, PowerPoint)
- Languages: English C2 (Proficient), Hindi & Punjabi (Native)
- Requirements: MUST be remote-friendly AND salary >= €4,500/month (if mentioned)
- If salary is not stated, flag it as "salary_unknown": true

STRONG MATCH signals: Python, SAS, SQL, ML, Data Analyst, BI, Azure DevOps, banking/fintech
WEAK MATCH signals: only hardware/embedded/telecom roles, requires Finnish language

Job Title: {{title}}
Job Description: {{description}}
Salary Info: {{salary}}
Work Type: {{work_type}}

Return ONLY a JSON:
{
  "score": 8,
  "reason": "Strong Python + ML match, fully remote, banking domain aligns with HSBC experience",
  "remote_confirmed": true,
  "salary_unknown": false,
  "estimated_salary_ok": true,
  "finnish_required": false
}
```

**Filter:** Keep only jobs with `score >= 6`.

---

### 7. Remove Duplicates
- **Node:** `Remove Duplicates`
- Deduplicate by `job_id` or `url` so you don't get notified about the same listing twice.

---

### 8. Save to Google Sheets
- **Node:** `Google Sheets` → Append Row
- Track all matches with columns:

| Date | Title | Company | Location | Remote | Salary | Score | Reason | Salary Unknown? | Finnish Required? | URL | Applied? |
|---|---|---|---|---|---|---|---|---|---|---|---|

---

### 9. Send Daily Digest
- **Node:** `Gmail` or `Telegram`
- Send a summary of today's top matches (score ≥ 7).

**Email template:**
```
Subject: 🇫🇮 Your Daily Finland Job Matches — {{date}}

Hi Alpa,

Here are today's top remote job matches (€4,500+/month):

1. [Job Title] at [Company] — Score: 9/10
   💻 Remote: Yes | 💶 Salary: €5,000/month
   Reason: Strong ML and Python alignment
   Link: https://...

2. [Job Title] at [Company] — Score: 7/10
   💻 Remote: Yes | 💶 Salary: Not stated (check manually)
   ...

Good luck! 🎯
```

---

## Full Workflow Diagram

```
Schedule (Daily 8AM)
        │
        ▼
 ┌──────────────────────────────────┐
 │  HTTP Request: Duunitori         │
 │  HTTP Request: TE-palvelut       │
 │  HTTP Request: LinkedIn API      │
 │  HTTP Request: Remotive          │
 │  HTTP Request: We Work Remotely  │
 └──────────────┬───────────────────┘
                │
                ▼
           Merge Results
                │
                ▼
  Filter: Remote ✅ + Salary ≥ €4,500
                │
                ▼
     Filter by Keywords
                │
                ▼
    AI Match Score (Claude API)
                │
                ▼
     Keep Score >= 6 (IF node)
                │
                ▼
       Remove Duplicates
                │
         ┌──────┴──────┐
         ▼             ▼
  Google Sheets    Email / Telegram
 (Log all + salary  (Top matches only)
  unknown flag)
```

---

## Recommended Job Boards for Finland

| Platform | URL | Notes |
|---|---|---|
| Duunitori | duunitori.fi | Largest Finnish job board |
| TE-palvelut | te-palvelut.fi | Finnish Employment Office |
| LinkedIn | linkedin.com | Filter: Remote + Finland |
| Jobly | jobly.fi | Tech-focused Finnish listings |
| Indeed Finland | fi.indeed.com | International companies |
| Glassdoor | glassdoor.fi | Also shows company reviews |
| Academic Work | academicwork.fi | Good for graduates & students |
| **Remotive** | **remotive.com** | **Remote-only, shows salary** |
| **We Work Remotely** | **weworkremotely.com** | **Remote-only tech jobs** |
| **Jobicy** | **jobicy.com** | **Remote jobs, filterable by Finland** |
| **EuroJobs** | **eurojobs.com** | **European roles, many remote** |

---

## Best Job Titles to Search

Based on both CVs and XAMK studies, prioritize these in your search queries:

**Data & Analytics (strongest match)**
- Data Analyst
- Business Intelligence (BI) Analyst
- SAS Developer / SAS Programmer
- Data Engineer
- Reporting Analyst

**AI & Machine Learning (XAMK studies advantage)**
- AI/ML Engineer (Junior/Mid)
- Machine Learning Engineer
- Data Scientist

**IT & Infrastructure (Wipro/HSBC experience)**
- IT Service Management Analyst
- Software Asset Manager (SAM)
- ITSM Consultant
- Azure DevOps Engineer

**Digital & Consulting (cross-skill)**
- Digital Transformation Consultant
- IT Business Analyst
- Python Developer

> **💡 Finland tip:** Since you're already residing in Finland with English C2, emphasise "based in Finland, immediately available" in your applications — this is a significant advantage over overseas applicants.

---

## n8n Setup Tips

- **Self-host n8n** for free: `npx n8n` or via Docker
- **n8n Cloud** (paid): n8n.io/cloud — easiest to start
- Store API keys in n8n **Credentials**, never hardcode them
- Use the `Wait` node between API calls to avoid rate limiting
- Test each node individually before running the full workflow

---

## Quick Start Checklist

- [ ] Install n8n (local or cloud)
- [ ] Get a LinkedIn Jobs API key (RapidAPI)
- [ ] Sign up on Remotive / We Work Remotely for API or RSS access
- [ ] Connect Google Sheets credential
- [ ] Connect Gmail or Telegram credential
- [ ] Get Anthropic API key for AI scoring
- [ ] Set salary threshold variable to `4500` in n8n workflow settings
- [ ] Import workflow JSON and configure credentials
- [ ] Run a test execution
- [ ] Enable the Schedule Trigger

---

*Built for Alpa Midha — Based in Finland 🇫🇮 | Immediately Available | English C2*
*XAMK Master's in Digital Industry & AI | 10+ years IT & Data experience*
*Min Salary: €4,500/month | Remote or Hybrid | Skills: Python, SAS, SQL, ML, Azure DevOps*
