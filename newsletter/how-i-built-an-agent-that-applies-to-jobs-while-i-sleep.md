# How I Built an Agent That Applies to Jobs While I Sleep

**I don't job hunt. My agents do.**

Last month I wanted to test whether agentic pipelines could operate in unstructured, high-stakes environments. Job boards are perfect: messy HTML, inconsistent forms, no APIs, and high reward for successful submissions.

So I built JobScout. It finds fractional CTO and AI architect roles, tailors my resume and cover letter to each posting, and submits applications. It runs on a Raspberry Pi in my closet. I check it in the morning over coffee.

**17 applications submitted last week. 4 recruiter screens booked.**

Here is the architecture.

## Phase 1: Scraping

I target three sources: LinkedIn, Wellfound (AngelList), and niche Slack communities with #hiring channels.

**LinkedIn/Wellfound:** I use `playwright` in headless mode. A Python script runs nightly via `cron`. It searches for keywords: `fractional CTO`, `AI architect`, `ML platform lead`, `technical co-founder`.

The scraper extracts:
- Role title
- Company name and stage (if available)
- Full job description
- Application URL or "Easy Apply" indicator
- Posted date

Data lands in a SQLite database with deduplication by URL hash.

**Slack communities:** A separate bot monitors #hiring channels using Slack's `conversations.history` API. It filters for keyword matches and drops structured posts into the same SQLite DB.

## Phase 2: Scoring

Not every role is worth my time. An OpenRouter agent scores each posting:

```
Score this job posting for Sam Meyer (AI/ML Platform Architect, fractional CTO).

Positive signals:
- Mentions "AI strategy", "ML platform", "technical architecture"
- Remote or NYC/London time zones
- Series A+ or revenue-generating startup
- Equity + cash comp structure

Negative signals:
- "Full-stack developer" with CTO title
- On-site required outside my zones
- No salary range listed
- "Rockstar", "ninja", "10x" in description

Return JSON: {score_1_10, match_reasons, red_flags, estimated_comp_tier}
```

Posts scoring below 6 are archived. 6-7 are flagged for manual review. 8+ move to Phase 3.

## Phase 3: Resume Tailoring

I keep a master resume in markdown. For each high-score job, an agent generates a tailored version:

1. **Skill reordering:** The agent maps job requirements to my experience and reorders skills to put the top 3 matches first.
2. **Summary rewrite:** A 2-sentence "About" section is generated using the company's tech stack and stage.
3. **Project selection:** From my project database, the agent picks the 3 most relevant case studies.

**Guardrail:** I keep a `NEVER_INCLUDE` list. The agent cannot fabricate technologies I haven't used. It cannot extend dates. It cannot claim direct reports I didn't have.

The output is a PDF generated via `weasyprint` using my clean, single-column template.

## Phase 4: Cover Letter

Some forms require cover letters. I hate writing them. The agent doesn't.

It generates 150 words using this structure:
- Sentence 1: Specific observation about the company's product or tech challenge
- Sentence 2-3: Relevant war story from my portfolio (auto-selected)
- Sentence 4: Direct ask for a 15-minute conversation

**Example output:**
> "Scaling inference for a computer-vision product at your stage typically hits a cost wall around 10K daily active users. I architected a similar pipeline for a Series B healthtech company that cut inference spend 60% while doubling throughput. Worth a 15-minute call to see if the same approach fits your roadmap?"

## Phase 5: Submission

For LinkedIn Easy Apply, Playwright fills the form. For external URLs, the bot checks if the form is a standard Workday/Greenhouse/Lever instance. If yes, it fills known fields. If no, it flags for manual submission and moves on.

**Rate limiting:** Max 3 applications per night. Randomized timing between submissions. I don't want to trigger anti-bot systems or look desperate.

## What I Learned

1. **Hallucination is your enemy.** The first version invented a Kubernetes certification I don't have. I added explicit guardrails and a human approval gate before submission.

2. **Quality > quantity.** 17 applications in a week sounds high, but the scoring layer ensures I'm only applying to roles I'd actually take.

3. **The real value is signal.** Even if I don't want the job, the pipeline tells me which companies are hiring for AI platform roles, what they're paying, and what tech stacks are trending.

## Build Your Own

You don't need a Raspberry Pi. Run it on your laptop with `cron` or deploy to AWS Lambda. Start with scraping one board and manual submission. Add tailoring later. Full automation is the last 10%.

Stack: Python + Playwright + SQLite + OpenRouter + WeasyPrint. Under $20/month.

—Sam

*Currently employed by my own pipelines.*
