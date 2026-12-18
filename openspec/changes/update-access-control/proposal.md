# Proposal

## Why

The access rules written after the first interview left out the museum's director, did not say that borrowers have no access, and, read literally, would stop curators and the conservator from recording their reviews of a loan.

## What Changes

- The director can sign in and view loans, read-only.
- Borrowers cannot sign in, even if they have dealt with the museum before.
- Recording a curator's review or a conservator's review is not a change to loan documents, so curators and the conservator can do it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `access-control`: "Only museum users can sign in" adds the director and refuses borrowers; "Only the registrar's office changes loan documents" states that reviews are not changes to documents; "Non-registrars can read loan information" adds the director.

## Impact

- Settles the conflict noted in the pending change `add-loan-reviews` (its design D4); that change no longer needs to touch `access-control`.
- Does not settle the conflict noted in `update-loan-documents` (its design D3): the scenario "Registrar edits a document" is kept as it is, because this request does not change it.
- The Purpose of `access-control` does not mention the director. A delta cannot change a Purpose, so it must be edited in `openspec/specs/access-control/spec.md` after archiving.
