---
title: "The $100K Proposal Bot: How I Cut RFP Response Time from 4 Hours to 12 Minutes"
subtitle: "The exact stack, prompts, and architecture I use to automate proposal writing"
audience: everyone
send_email: true
---

**I was losing money to Microsoft Word.**

Every RFP that hit my inbox meant 4 hours of copy-paste, format-wrestling, and chasing version history. I billed $250/hour as a fractional CTO. That meant every proposal cost me $1,000 in opportunity cost—before I even won the deal.

Last quarter I stopped. I built ProposalForge, an agentic pipeline that reads an RFP, pulls my past winning proposals from Airtable, assembles a tailored response in Google Docs, and schedules the follow-up in my calendar.

**Average response time now: 12 minutes.**

Win rate went up, not down. Because the bot doesn't get tired, doesn't forget to include security architecture sections, and doesn't send proposals with the wrong client name in the header.

Here is exactly how it works.

## The Pipeline

**Input:** PDF or email containing RFP requirements.

**Step 1 - Extract:** A Python script using `pymupdf` rips text from the PDF. If it arrives by email, a Make.com webhook catches it and drops the payload into an S3 bucket.

**Step 2 - Parse:** The text hits an OpenRouter call to `anthropic/claude-3.5-sonnet` with this prompt:

```
You are a proposal analyst. Extract:
1. Required sections (e.g., Technical Approach, Team Qualifications, Pricing)
2. Mandatory compliance items (certifications, insurance, small-business status)
3. Evaluation criteria weights if stated
4. Page limits and format requirements

Return structured JSON only.
```

**Step 3 - Retrieve:** The JSON requirements query my Airtable base of past proposals. I use a simple vector search—embeddings generated via OpenAI's `text-embedding-3-small`, stored in Airtable with a hash index. I retrieve the top-3 matching past proposals.

**Step 4 - Generate:** Another OpenRouter call synthesizes a first draft. The prompt includes:
- The RFP requirements JSON
- The 3 retrieved past proposals as context
- My voice guidelines (terse, outcomes-first, no filler)

Output is a markdown draft.

**Step 5 - Polish:** A Google Apps Script converts the markdown to a formatted Google Doc using my branded template. It auto-inserts:
- Client name and date
- Pricing tables from my approved rate card
- Boilerplate legal (liability, IP ownership)

**Step 6 - Review:** I get a Slack ping. I read the draft. 90% of the time I make 2-3 edits and send. 10% of the time I reject and trigger a rewrite with notes.

**Step 7 - Follow-up:** Airtable automation creates calendar reminders for submission deadline minus 24 hours and a post-submission follow-up email sequence via Instantly.

## The Stack

| Layer | Tool | Cost/Month |
|-------|------|------------|
| PDF extraction | `pymupdf` + AWS Lambda | $3 |
| LLM routing | OpenRouter | ~$15 |
| Embeddings | OpenAI API | $2 |
| Knowledge base | Airtable Pro | $20 |
| Doc generation | Google Apps Script | $0 |
| Orchestration | Make.com (Core plan) | $9 |
| Notifications | Slack Webhooks | $0 |
| Email follow-up | Instantly | $37 |

**Total: ~$86/month.**

At my rate, the system pays for itself if it saves me 21 minutes per month. It saves me 8-12 hours.

## The Real Win

Speed is nice. Consistency is better. Every proposal now hits the same quality bar because the agent doesn't skip steps when it's 11 PM.

The $100K figure? That's additional revenue I've closed in the last 90 days from proposals I would have skipped because I didn't have bandwidth. The bot created bandwidth.

**Build your own.**

If you write more than 2 proposals or SOWs per month, this is worth an afternoon. Start with Step 2 and Step 4 using n8n or Make. Add retrieval later. The 80/20 is just structured extraction + LLM synthesis + your past wins as context.

No code required for v1. n8n + Airtable + OpenRouter gets you there.

If you want my exact Airtable schema and n8n workflow JSON, reply to this email. I'll send it.

—Sam

*AI/ML Platform Architect. I ship systems that ship revenue.*
