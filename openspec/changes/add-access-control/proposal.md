# Proposal

## Why

Loan records and their documents are the museum's evidence of what it lent, to whom and under which conditions. Only the people who work with loans should get into the system, only the registrar's office should change loan documents, and no loan record should ever disappear.

## What Changes

- Only staff of the registrar's office (including its head), the four curators and the conservator can sign in. Anyone else is refused.
- Only staff of the registrar's office can change loan documents: attach, replace or remove the loan agreement, condition reports and insurance certificate.
- Nobody can delete a loan record once it is created, whatever its state and whoever asks.

## Capabilities

### New Capabilities

- `access-control`: who can sign in to the system, who can change loan documents, and the rule that loan records are never deleted.

### Modified Capabilities

None. This change builds on the capabilities of the earlier changes (`loan-requests`, `loan-decisions`, `loan-documents`, `loan-history`, `work-location`, `loan-extensions`, `loan-return-inspection`, `loan-damage`), which are not archived yet; it adds requirements and does not change theirs.

## Impact

- A new system with no code yet. Applies across every earlier change: every action needs a signed-in user, and every change to a loan document checks that user's role.
- Users: the curators are a new kind of user. The statement does not say what they do in the system beyond signing in.
- Several points of the statement can be read in more than one way. `design.md` records how this change reads each one (decisions D1 to D5); they should be confirmed with the head of the registrar's office.
