# Proposal

## Why

A borrowing institution sometimes needs to keep the works longer than agreed. The museum allows this once per loan, for a limited time and only with the committee's approval, and needs the system to apply these limits and keep the return date up to date.

## What Changes

- A borrowing institution can ask to extend a loan. The registrar's office registers the extension request with the new return date asked for.
- An extension is allowed only once per loan and for at most three months beyond the agreed return date.
- The extension request must reach the museum at least thirty days before the agreed return date; otherwise it is rejected.
- The committee approves or rejects each extension request that is on time. If it approves, the loan's agreed return date becomes the new one.
- To make this possible, each loan has an agreed return date. Until now the system only kept the date the works actually came back.

## Capabilities

### New Capabilities

- `loan-extensions`: the agreed return date of a loan, and how an extension request is registered, checked and decided by the committee.

### Modified Capabilities

None. This change builds on the capabilities `loan-requests`, `loan-decisions` and `loan-history` of the changes `add-loan-requests` and `add-loan-documents-and-history`, which are not archived yet; it adds requirements and does not change theirs.

## Impact

- A new system with no code yet. Depends on `add-loan-requests` and `add-loan-documents-and-history`.
- Users: staff of the registrar's office, who register extension requests and record the committee's decision. The committee is a new party: the statement does not say who sits on it or how its decision reaches the system.
- Several points of the statement can be read in more than one way. `design.md` records how this change reads each one (decisions D1 to D6); they should be confirmed with the head of the registrar's office.
