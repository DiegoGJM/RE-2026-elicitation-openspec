# Proposal

## Why

The head of the registrar's office should not decide on a loan alone. A curator must agree with how long the work will be away and when it comes back, and the conservator must confirm that the work can travel. The head needs both opinions in front of her before approving or rejecting.

## What Changes

- Curators can see the loan agreement and the condition report of a request under review, and record whether they agree with the loan period and the return date.
- The conservator records whether each requested work is fit to travel.
- The head of the registrar's office sees both results when deciding, and cannot record a decision until both have been recorded.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-decisions`: adds the curator's review, the conservator's fitness-to-travel check, and the rule that the head sees both before deciding. The request named this capability `loan-approval`; no capability has that name, and `loan-decisions` is the one that covers the head's approval.

## Impact

- Curators and the conservator now record information on a loan before it is decided. `access-control` lets them view loan information "without changing it"; this change reads recording a review as adding their own opinion, not changing the loan (design D4).
- `loan-documents` keeps a loan agreement "for each approved loan", but curators must see it before the loan is approved. This change reads it as a draft agreement kept with the request under review (design D5); `loan-documents` may need a later change to say so.
- `design.md` records how this change reads the points that can be taken in more than one way (decisions D1 to D5).
