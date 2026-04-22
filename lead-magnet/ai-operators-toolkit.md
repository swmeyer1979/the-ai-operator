# The AI Operator's Toolkit

**By Sam Meyer | AI/ML Platform Architect**

*The exact automations, prompts, and templates I use to run a fractional CTO practice and ship AI products.*

---

## Part 1: 10 AI Automations I Actually Use

### 1. ProposalForge: RFP Response Pipeline
**What it does:** Reads RFPs, retrieves past proposals, generates tailored drafts in Google Docs.
**Stack:** Python + pymupdf + OpenRouter + Airtable + Google Apps Script + Make.com
**Monthly cost:** ~$86
**ROI:** 8-12 hours saved per week

### 2. JobScout: Automated Job Application Agent
**What it does:** Scrapes job boards, scores fit, tailors resume/cover letter, submits applications.
**Stack:** Python + Playwright + SQLite + OpenRouter + WeasyPrint
**Monthly cost:** ~$20
**ROI:** 17 applications/week with 4 recruiter screens booked

### 3. Inbound Qualifier Bot
**What it does:** Scores leads from Typeform and auto-routes high-fit prospects to my calendar.
**Stack:** Typeform + Make.com + OpenRouter + Slack + Cal.com
**Monthly cost:** ~$25
**ROI:** Reduced discovery calls from 8/week to 3/week with higher close rate

### 4. Meeting Memory Agent
**What it does:** Transcribes Zoom calls, extracts decisions and action items, appends to client Notion pages.
**Stack:** Otter.ai + Make.com + OpenRouter + Notion
**Monthly cost:** ~$30
**ROI:** Zero "what did we decide?" emails; client satisfaction up 30%

### 5. Scope-Creep Sentinel
**What it does:** Weekly diff of project deliverables against signed SOW; flags deviations >10%.
**Stack:** Notion + n8n + OpenRouter + Email
**Monthly cost:** ~$15
**ROI:** $18K in out-of-scope work caught last quarter

### 6. Content Repurposer
**What it does:** Turns one newsletter issue into 3 LinkedIn posts, 1 Twitter thread, 1 YouTube outline, 2 email subject lines.
**Stack:** Make.com + OpenRouter + Buffer
**Monthly cost:** ~$20
**ROI:** 9 content pieces/week from 1 hour of writing

### 7. Invoice Intelligence Layer
**What it does:** Auto-drafts invoices from Toggl time entries and sends payment reminders.
**Stack:** Toggl + Python (AWS Lambda) + Stripe + Email
**Monthly cost:** ~$5
**ROI:** Days-to-payment dropped from 34 to 12

### 8. Git Commit Summarizer
**What it does:** Daily summary of commits across client repos with risk flags and blockers.
**Stack:** GitHub API + OpenRouter + Slack webhook
**Monthly cost:** ~$5
**ROI:** Executive visibility without standup meetings

### 9. Competitive Intel Scanner
**What it does:** Monitors competitor pricing pages and changelog RSS feeds; alerts on changes.
**Stack:** Python + Scrapy + OpenRouter + Airtable + Email
**Monthly cost:** ~$10
**ROI:** First-mover advantage on 3 pricing changes this year

### 10. Documentation Translator
**What it does:** Auto-translates technical docs to executive summaries for client stakeholders.
**Stack:** Google Drive + Make.com + OpenRouter + Notion
**Monthly cost:** ~$10
**ROI:** Eliminated 2 hours/week of stakeholder update meetings

---

## Part 2: AI Experiments Tracking Template

### Notion / Airtable Schema

**Table: AI Experiments**

| Field | Type | Description |
|-------|------|-------------|
| Experiment Name | Title | Short, descriptive name |
| Status | Select | Backlog / Running / Paused / Failed / Scaled |
| Category | Select | Content / Sales / Ops / Product / Finance |
| Hypothesis | Long text | "If I automate X, then Y will improve by Z" |
| Stack | Multi-select | Tools used (OpenRouter, Make, n8n, etc.) |
| Monthly Cost | Number | Hard costs in USD |
| Time Invested (hrs) | Number | Setup + maintenance |
| Success Metric | Text | The one number that proves it works |
| Baseline | Number | Metric before automation |
| Current | Number | Metric after automation |
| ROI Calculation | Formula | `(Time Saved * Hourly Rate - Monthly Cost * 12) / (Time Invested * Hourly Rate)` |
| Date Started | Date | |
| Date Evaluated | Date | When you decide scale or kill |
| Kill Criteria | Long text | Conditions under which you shut it down |
| Notes | Long text | War stories, failures, iterations |
| Screenshots / Loom | URL | Documentation of the system |

**Views you need:**
1. **Running Now** (filter: Status = Running)
2. **Evaluate This Week** (filter: Date Evaluated is within 7 days)
3. **Scaled Systems** (filter: Status = Scaled) — your playbook library
4. **Graveyard** (filter: Status = Failed) — learn from corpses

**Rule:** Every experiment gets 30 days or 10 iterations. If the success metric doesn't move, kill it. Document why. Move on.

---

## Part 3: Prompt Library

### Proposal Writing

**RFP Requirement Extractor**
```
You are a proposal analyst. Extract from the following RFP text:
1. Required sections (e.g., Technical Approach, Team Qualifications, Pricing)
2. Mandatory compliance items (certifications, insurance, small-business status)
3. Evaluation criteria weights if stated
4. Page limits and format requirements

Return structured JSON only. No markdown, no commentary.
```

**Proposal Draft Generator**
```
You are writing a proposal for {{CLIENT_NAME}}.

RFP Requirements:
{{RFP_JSON}}

Relevant Past Proposals (for style and substance):
{{PAST_PROPOSALS}}

Voice guidelines:
- Terse, direct, outcomes-first
- No filler words: "leverage", "synergy", "best-in-class"
- Use specific numbers and timeframes
- Every claim must tie to a business outcome

Write the {{SECTION_NAME}} section.
```

### Job Applications

**Resume Tailor**
```
Given my master resume below and this job description, generate a tailored resume.

Rules:
- Reorder skills to put the top 3 matches first
- Rewrite the summary for this company's stage and stack
- Select the 3 most relevant projects
- DO NOT fabricate technologies, extend dates, or invent roles
- Keep to one page

Master Resume:
{{MASTER_RESUME}}

Job Description:
{{JOB_DESCRIPTION}}
```

**Cover Letter Generator**
```
Write a 150-word cover letter for this role.

Structure:
- Sentence 1: Specific observation about the company's product or tech challenge
- Sentence 2-3: Relevant war story from my experience
- Sentence 4: Direct ask for a 15-minute conversation

Tone: confident, concise, no enthusiasm theater.

Role: {{ROLE_TITLE}}
Company: {{COMPANY_NAME}}
My relevant experience: {{RELEVANT_EXPERIENCE}}
```

### Outreach

**LinkedIn Connection Request**
```
Write a LinkedIn connection note (max 300 characters) to {{NAME}}, {{TITLE}} at {{COMPANY}}.

Context: I {{HOW_YOU_FOUND_THEM}}.
Goal: {{WHY_YOU_WANT_TO_CONNECT}}.

Rules:
- No "I'd love to pick your brain"
- No "hope you're well"
- One specific observation about their work
- One sentence on why connecting benefits both of us
```

**Cold Email (Consulting Lead)**
```
Write a 3-sentence cold email to {{NAME}} at {{COMPANY}}.

Sentence 1: Specific observation about their business or recent news
Sentence 2: Relevant result I achieved for a similar company (with number)
Sentence 3: Soft ask for a 10-minute conversation

Signature: Sam Meyer, AI/ML Platform Architect
```

**Follow-up (No Response)**
```
Write a 2-sentence follow-up email.

Sentence 1: Brief bump referencing my last email
Sentence 2: One-line value add (insight, article, relevant case study)

Rules:
- No guilt
- No "just circling back"
- Assume they missed it, not that they rejected it
```

### Content Creation

**LinkedIn Post from Newsletter**
```
Given this newsletter issue, generate 3 LinkedIn posts.

Constraint 1: One must be a contrarian take.
Constraint 2: One must include a specific number in the first line.
Constraint 3: One must ask a question to drive comments.

Tone: terse, direct, no fluff. No emojis.
Max length: 150 words each.
Include 3 relevant hashtags at the end.
```

**Executive Summary from Technical Doc**
```
Translate this technical document into an executive summary for non-technical stakeholders.

Rules:
- Max 200 words
- No jargon without definition
- Lead with business impact
- Include: what changed, why it matters, what decision is needed
- Format: bullets, not paragraphs
```

---

## How to Use This Toolkit

1. **Copy the tracking template** into Notion or Airtable today.
2. **Pick ONE automation** from Part 1 that matches your biggest time sink.
3. **Run it for 30 days** using the prompts in Part 3.
4. **Measure the metric.** If it moves, scale. If not, kill and pick the next one.

No complex stack required. Start with Make.com or n8n, OpenRouter for LLM access, and the tools you already pay for.

Questions? Reply to any AI Operator newsletter. I read every response.

—Sam Meyer
*AI/ML Platform Architect | Fractional CTO*
