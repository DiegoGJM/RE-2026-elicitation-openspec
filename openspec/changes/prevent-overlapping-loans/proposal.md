# Proposal

## Why

A work can only be in one place at a time. Today the system only stops a second loan when the work is shipped (`work-location`), which is too late: by then the museum may have promised the same work to two borrowers. The head of the registrar's office must be stopped from approving a second loan of a work for dates when it is already lent.

## What Changes

- The head of the registrar's office cannot approve a loan whose dates overlap with another approved loan of the same work. The system says which work and which loan are in the way.
- Requests that overlap only with pending or rejected requests can still be approved.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-decisions`: adds a requirement that refuses approval of a loan that overlaps with another approved loan of the same work. The request named this capability `loan-approval`; no capability has that name, and `loan-decisions` is the one that covers the head's approval.

## Impact

- Complements `work-location`, whose rule "A work cannot be out on two loans at once" stays as a check at shipment.
- The change `add-loan-reviews`, not yet archived, also adds requirements to `loan-decisions`. Both only add requirements, so they can be archived in either order.
- `design.md` records how this change reads "overlap" (decisions D1 to D3).
