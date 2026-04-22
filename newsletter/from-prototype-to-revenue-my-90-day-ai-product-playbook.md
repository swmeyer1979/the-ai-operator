# From Prototype to Revenue: My 90-Day AI Product Playbook

**I shipped ProposalForge in 90 days. It did $4,200 MRR by day 120.**

I didn't raise money. I didn't hire. I built it between fractional CTO engagements using a strict playbook I've now repeated twice.

This is the exact timeline.

## Days 1-14: Problem Lock

Don't build until you have 3 people who promised to pay.

I had been complaining about RFPs in my newsletter for months. Three readers replied: "If you productize that, I'll buy it." I booked 20-minute calls with each. Same script every time:

1. Walk me through your last proposal.
2. What sucked?
3. What would you pay to fix it?

All three described the same pain: "I know what to write, but assembling it takes forever." Two said they'd pay $50/month. One said $150/month for a team plan.

That's your pricing research. It's also your first three customers.

## Days 15-30: Ugly MVP

I built a CLI tool. Not a web app. A Python script that took an RFP PDF and emitted a markdown draft.

Stack:
- `pymupdf` for extraction
- OpenRouter for generation
- A local JSON file as my "knowledge base" (3 past proposals)

No database. No auth. No frontend. I ran it on my machine, screenshared the output to my 3 promised customers, and asked: "Would you use this?"

Two said yes immediately. One wanted Google Docs integration. I added it in a weekend with Google Apps Script.

**Lesson:** If you can't demo the core value in a screenshare, you're building too much.

## Days 31-60: Paid Beta

I charged $30/month from day 31. This is critical. Free users give politeness. Paid users give truth.

I onboarded 8 beta users through my newsletter and LinkedIn. I did manual onboarding for every single one. I watched them use the product via Loom recordings they sent me. I fixed the bugs that blocked them, ignored the feature requests that didn't.

**The only metric I tracked:** activation. Did they upload an RFP and generate a draft within 72 hours of signup? If not, I emailed them. Usually the blocker was a PDF format my parser didn't handle. I added 3 more parsers.

By day 60, 6 of 8 beta users had generated at least 2 proposals. 4 were actively using it weekly.

## Days 61-75: Pricing Pivot

I originally planned a single $50/month tier. But usage patterns split:
- Solo consultants used it 2-3 times per month
- Small agencies used it 10+ times with multiple team members

I introduced two tiers:
- **Solo:** $49/month, 5 proposals
- **Team:** $149/month, unlimited proposals, shared template library

I emailed my 8 beta users. 2 solo users stayed on a grandfathered $30 plan. 2 agency users immediately upgraded to Team. New pricing page went live on Stripe Checkout.

## Days 76-90: Distribution System

Product was working. Now I needed a machine to feed it.

I built three acquisition channels:

**1. Content → Newsletter → Trial**
Every week I published a tactic from my own automation stack. At the bottom of each issue: "This is what ProposalForge does automatically. Start your free trial." Click-through rate: 4.2%. Trial-to-paid: 18%.

**2. LinkedIn Comment Strategy**
I didn't post about my product. I posted about proposal pain. When commenters agreed, I replied with a specific tip, then DM'd the most engaged: "I built something that handles this. Want to see it?" 30% of DMs became demos.

**3. Integration Partners**
I reached out to 5 Notion template creators and 3 Airtable consultants. Offered 30% recurring commission for referrals. Two Notion creators signed on. They drove 22% of month-3 revenue.

## Days 91-120: Revenue Acceleration

By day 90 I had 14 paying customers: 9 Solo, 5 Team. MRR: $1,186.

I reinvested one month of revenue into two moves:
- A proper web frontend (Next.js + Vercel, built in a week)
- A 90-second demo video (Loom, no editing)

The frontend reduced activation friction. The demo video replaced 80% of my sales calls. By day 120: 22 customers, $4,206 MRR.

## The Numbers

| Metric | Value |
|--------|-------|
| Build cost (my time) | ~120 hours |
| Hard costs to day 90 | $340 (OpenRouter, Vercel, Stripe) |
| First revenue | Day 31 |
| Break-even | Day 33 |
| MRR at day 90 | $1,186 |
| MRR at day 120 | $4,206 |
| Churn (first 90 days) | 0% |

## Why It Worked

1. **I was the customer.** I built for my own pain, so I knew when it was solved.
2. **I charged early.** Free beta is a trap. $30/month forces real commitment.
3. **I sold before I scaled.** Distribution was manual until revenue justified automation.
4. **I ignored features.** The product still doesn't have a dashboard. Users don't care.

## Your 90 Days

Week 1: Find 3 people who promise to pay.
Week 2-4: Build a CLI or script that solves the core pain.
Week 5-8: Charge money. Do manual onboarding. Watch usage.
Week 9-10: Adjust pricing based on usage patterns.
Week 11-13: Build one distribution channel that doesn't require your constant presence.

Ship fast. Charge early. Talk to users.

The rest is just execution.

—Sam

*Building systems that build revenue.*
