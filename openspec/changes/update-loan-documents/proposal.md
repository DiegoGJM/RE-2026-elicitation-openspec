# Proposal

## Why

Typing each loan agreement by hand repeats data the system already holds and lets mistakes in. Documents must also never lose their original content: a mistake is corrected by the head of the registrar's office with a note, not by overwriting. And the return check is only fair if everyone knows which condition report it is compared with, who wrote it and when.

## What Changes

- **BREAKING** The loan agreement is no longer recorded by hand: the system generates it when the head of the registrar's office approves the loan, from the data of the request.
- The head of the registrar's office corrects a mistake in a loan document by adding a note to it. The original content is never deleted or overwritten.
- The condition report made before the work leaves is kept as the reference report, with its author and date.
- The conservator's check on return compares the returned work with that reference report, and shows its author and date.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-documents`: "Loan agreement" becomes generated on approval; "Condition report made before the work leaves" adds author and date and names it the reference report; a new requirement adds correction notes.
- `loan-return-inspection`: "Conservator's check against the earlier report" compares with the reference report and shows its author and date. The request named this capability `loan-return`; no capability has that name, and `loan-return-inspection` is the one with the conservator's check.

## Impact

- `access-control` has a scenario where a registrar's office user "changes a loan agreement" and the system saves the change. With correction notes, documents are not changed in place. That scenario conflicts with this change and should be modified in a later change (design D3).
- The pending change `add-loan-reviews` assumes curators see a draft loan agreement before approval (its design D5). If the agreement is only generated on approval, curators cannot see it before the decision. One of the two must change (design D4).
- `design.md` records the decisions D1 to D4.
