# REF-8: Approve refunds under 2,000 instantly

- Service: [[refund-service]] · Epic: REF-7
- Sprint 7 · Done · Merged
- Pull request: [#1](https://github.com/sudharsan-g/refund-service/pull/1)

## Rules

- [[refund.instant_under_2000]]
- [[refund.manager_review]]

## Story

Owner: Sneha Pillai (Developer, Refunds squad). Reporter: Ananya Rao (Product Owner).
Part of REF-6.
Rules:
- A refund under 2,000 that passes the reason and 30-day checks is approved at once with APPROVED_INSTANT.
- Refunds of 2,000 or more stay PENDING_REVIEW for a manager.
