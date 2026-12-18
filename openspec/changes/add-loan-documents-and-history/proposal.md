# Proposal

## Why

An approved loan produces several documents and goes through several steps before the works come back. The museum needs each loan's documents kept together, a record of when each step happened, and an answer at any moment to the question "where is this work?".

## What Changes

- Each loan keeps its loan agreement, its condition reports and its insurance certificate in one place.
- Each loan keeps a history with the dates of request, approval, insurance, agreement, condition report, shipment and return.
- The museum can see at any moment where each work of the collection is.

## Capabilities

### New Capabilities

- `loan-documents`: keeping the loan agreement, condition reports and insurance certificate of each loan together.
- `loan-history`: recording and showing the dated steps of each loan, from request to return.
- `work-location`: showing where each work of the collection is at any moment.

### Modified Capabilities

None. This change builds on the loan requests and decisions of the change `add-loan-requests` (capabilities `loan-requests` and `loan-decisions`), which are not archived yet; it adds requirements and does not change theirs.

## Impact

- A new system with no code yet. Depends on `add-loan-requests`: a loan exists once a request is registered, and the request and approval dates come from there.
- Users: staff of the registrar's office, who attach documents and record dates, and anyone at the museum who needs to know where a work is.
- Several points of the statement can be read in more than one way. `design.md` records how this change reads each one (decisions D1 to D6); they should be confirmed with the head of the registrar's office.
