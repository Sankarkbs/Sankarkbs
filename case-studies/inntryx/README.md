# Vendor approval before ordering

**INNTRYX module coverage** — Vendor Management supports **Web + Mobile**.

**Synthetic portfolio demonstration** · Fictional requirements for a hospitality purchasing team. This example describes proposed behavior only.

My INNTRYX contribution included requirements, MVP planning, workflow reviews and validation. A mockup shows a layout, a prototype demonstrates interactions, development implements features and production serves live users. This sample assigns no release stage to any INNTRYX module.

## MVP scope

A kitchen buyer needs to distinguish vendors that are ready for orders from vendors awaiting review.

- **Include** vendor submission, approval or return with a reason, resubmission and an eligibility check when placing an order.
- **Defer** bulk imports, automated document checks and supplier ratings.

## User stories

- **US-01** As a reviewer, I want to return an incomplete vendor record with a reason so the buyer knows what to correct.
- **US-02** As a buyer, I want the order form to show eligible vendors so I can avoid placing an order before approval.

## Acceptance criteria

**US-01** — Given a submission is pending, when the reviewer returns it with a blank reason, then keep it pending and request a reason.

**US-01** — Given a submission is pending, when the reviewer returns it with a reason, then mark it as returned and show the buyer the reason for correction.

**US-01** — Given a record was returned, when the buyer corrects and resubmits it, then move it to pending review, with ordering blocked.

**US-02** — Given a reviewer approves a pending record, when the buyer opens the selector, then include the approved vendor and exclude pending and returned vendors.

**US-02** — Given an open order references a vendor that is no longer approved, when the buyer submits the order, then block submission and ask for an eligible vendor.

**Open question** — Who can revoke approval, and should existing orders be paused? The last criterion covers new submissions only.

[Return to portfolio](../../README.md)
