# refund-service

Decides refund requests: reason, 30-day window, instant approval under 2,000 or manager review.

- Squad: Refunds · Tech lead: Farhan Qureshi
- Baseline: GateMarshal was installed at the start of sprint 6. Rules from sprints 1-5 were read from the code on that day (T39 baseline) and confirmed by each squad's tech lead.
- Ledger built from main at `35ac339`

## Current rules

- [[payment.refund_payout]]: A refund that refund-service approved instantly (under 2,000) is paid back to the customer's card at once; every other refund is paid out only after a manager approves it.
- [[refund.reason_required]]: Every refund request has a reason (DAMAGED, WRONG_ITEM, NOT_DELIVERED or OTHER), and OTHER needs a note; otherwise it is REJECTED_MISSING_REASON.
- [[refund.window_days]]: A refund can be requested up to 30 days after the order date (day 30 included); later requests are REJECTED_WINDOW_EXPIRED.
- [[refund.instant_under_2000]]: A refund under 2,000 that passes the reason and 30-day checks is approved at once (APPROVED_INSTANT) and paid out immediately; payment-service uses the same 2,000 limit.
- [[refund.manager_review]]: A refund of 2,000 or more waits for a manager's review (PENDING_REVIEW).

## Story history

- Sprint 1: [[REF-1]] Customers can request a refund
- Sprint 3: [[REF-2]] Refunds only within 15 days of the order
- Sprint 5: [[REF-3]] Refunds requested on day 15 were rejected
- Sprint 6: [[REF-5]] Allow refunds within 30 days of the order
- Sprint 6: [[REF-6]] Require a reason code for every refund
- Sprint 7: [[REF-8]] Approve refunds under 2,000 instantly
