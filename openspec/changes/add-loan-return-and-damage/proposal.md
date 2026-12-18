# Proposal

## Why

A work can come back from a loan in worse condition than it left. The museum needs to check every returned work against its condition before departure, hold the borrower to reporting damage quickly, and keep track of who restores a damaged work and which insurer pays for it.

## What Changes

- When a work comes back, the conservator compares it with the condition report made before it left. The conservator records the result: no change, or the damage found.
- The borrower must report any damage within twenty-four hours. The system records when the damage was discovered and when it was reported, and marks reports that came later than that.
- For each damaged work, the system records the restorer chosen by the borrower and the borrower's insurer, who pays for the restoration.

## Capabilities

### New Capabilities

- `loan-return-inspection`: the conservator's comparison of each returned work with its condition report before departure.
- `loan-damage`: damage reports from the borrower, the twenty-four-hour limit, and the restoration of damaged works paid by the borrower's insurer.

### Modified Capabilities

None. This change builds on `loan-documents` and `loan-history` of the change `add-loan-documents-and-history`, which is not archived yet; it adds requirements and does not change theirs.

## Impact

- A new system with no code yet. Depends on `add-loan-documents-and-history` (condition reports and return dates).
- Users: the conservator is a new user, who inspects returned works. Staff of the registrar's office record damage reports and restorations.
- Several points of the statement can be read in more than one way, and one of them (the borrower choosing the restorer) is unusual enough to check. `design.md` records how this change reads each one (decisions D1 to D6); they should be confirmed with the head of the registrar's office.
