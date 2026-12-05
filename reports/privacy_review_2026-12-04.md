# Atlas Autopilot Privacy Review - AI Tools Platform

**Date:** 2026-12-04  
**Employee:** Data Privacy Officer (Trust & Safety)  
**Status:** Completed (documentation improvement)

## Data Flows Identified (Typical for AI Subscription Platform)

1. **User Account Data**: Email, password (hashed), subscription status, usage limits.
2. **Chat/Conversation Data**: User prompts and AI responses stored for history/continuity.
3. **Usage Analytics**: Tool/model usage counts, timestamps (for billing and limits).
4. **Payment Data**: Handled by third-party processors (e.g., Stripe); we store only tokens/IDs.
5. **Support Interactions**: Tickets and feedback.

## Privacy Weaknesses / Improvement Opportunities

- **Data Minimization**: Avoid storing full conversation history indefinitely if not needed for core features. Implement retention policies (e.g., 30-90 days for inactive chats).
- **Access Controls**: Ensure only authorized systems access conversation data. Use role-based access.
- **User Controls**: Provide clear options to delete account/data, export data, and opt-out of non-essential analytics.
- **AI-Specific**: Do not use user prompts for training models without explicit consent. Filter sensitive data from logs.
- **Transparency**: Privacy policy should clearly explain what data is collected, why, retention periods, and third-party sharing (AI providers, analytics, payments).

## Recommended Actions

1. Draft/update Privacy Policy with specific retention periods and AI data handling.
2. Implement user data deletion endpoint/flow.
3. Add consent toggles for analytics and history storage.
4. Document data processing agreements with AI providers.

## Evidence / Sources

Based on standard GDPR/CCPA practices and common AI platform patterns (OpenAI, Anthropic, etc.). No live user data inspected (none available in current systems).

**Result:** Privacy posture documented. Next: Implement technical controls when engineering resumes.

**Verification:** Document created and committed to repo.
