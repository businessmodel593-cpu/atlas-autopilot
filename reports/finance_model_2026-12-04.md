# Atlas Autopilot Financial Snapshot & Cost Model - Early Stage

**Date:** 2026-12-04  
**Employee:** Finance Analyst / Finance Lead  
**Status:** Completed (analysis and template)

## Assumptions (Public Knowledge / Estimates)

- Product: All-AI-tools subscription platform.
- Target pricing: $20-50/month per user (typical for multi-model AI access).
- Initial users: Pre-revenue or low volume.
- Major costs: AI API calls (OpenAI, Anthropic, etc.), hosting (Netlify/Vercel/Supabase), marketing, payment processing (2.9% + fees).

## Estimated Monthly Cost Structure (for 100 active users)

| Category              | Estimate (USD) | Notes |
|-----------------------|----------------|-------|
| AI API Usage          | 300-800       | Depends on usage volume; key variable cost |
| Hosting / Infra       | 50-150        | Supabase + frontend hosting |
| Payment Processing    | ~3% of revenue| Stripe standard |
| Marketing / Content   | 100-300       | Organic + light paid |
| Tools / Subscriptions | 50-100        | Analytics, email, etc. |
| **Total OpEx**        | **500-1400**  | |

## Break-even Analysis

- At $29/mo ARPU, need ~20-50 paying users to cover basic costs.
- Focus on usage-based limits and efficient model routing to control AI costs.
- Track unit economics: Cost per active user, gross margin after API costs.

## Recommendations

1. Instrument usage tracking per model/tool for accurate cost allocation.
2. Set clear free-tier limits to prevent abuse.
3. Monitor API spend daily once live.
4. Build simple Google Sheet or internal dashboard for monthly P&L.

**No actual transaction data available** — this is a planning model based on industry benchmarks.

**Result:** Cost model created for decision-making. Improves financial visibility.

**Verification:** Artifact committed to repo.
