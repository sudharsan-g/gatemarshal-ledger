# REF-6: Require a reason code for every refund

- Service: [[refund-service]] · Epic: REF-4
- Sprint 6 · Done · Merged
- Pull request: [#3](https://github.com/sudharsan-g/refund-service/pull/3)

## Rules

- [[refund.reason_required]]

## Story

Owner: Sneha Pillai (Developer, Refunds squad). Reporter: Ananya Rao (Product Owner).
Support wants to see why customers return things.
Rules:
- Every refund request has a reason: DAMAGED, WRONG_ITEM, NOT_DELIVERED or OTHER.
- A request with reason OTHER must include a note.
- Requests without a reason, or OTHER without a note, are rejected with REJECTED_MISSING_REASON.
