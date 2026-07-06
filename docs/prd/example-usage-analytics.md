---
title: Usage Analytics Dashboard
date: 2026-07-06
status: idea
owner: "@alice"
priority: low
tags: [backend, analytics]
depends_on: [example-api-rate-limiting]
---

# Usage Analytics Dashboard

Raw thought: now that the API will have rate limiting, we'll be counting
requests anyway — we should surface that data to customers as a usage
dashboard instead of letting it die in logs.

An AI agent should elaborate this into a full PRD (see chorus-rules.md
Rule 10) before it can move to `draft`.

## Open Questions

- [ ] **Q:** Is this customer-facing, internal-only, or both?
      **A:** _(unanswered)_
- [ ] **Q:** Real-time or daily-aggregated numbers?
      **A:** _(unanswered)_
