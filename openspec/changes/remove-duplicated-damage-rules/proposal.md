# Proposal

## Why

The twenty-four-hour deadline for damage reports and the restoration of a damaged work are specified twice: in `loan-damage` and in `loan-return-inspection`. Two versions of the same rule can drift apart and leave readers unsure which one holds.

## What Changes

- The requirements "Damage report within twenty-four hours" and "Restoration of a damaged work" are removed from `loan-return-inspection`.
- `loan-damage` keeps its own versions, "Damage must be reported within twenty-four hours" and "The restoration of a damaged work is recorded", unchanged. They already cover everything the removed requirements said.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-return-inspection`: two requirements removed, now specified only in `loan-damage`.

## Impact

- No behaviour is lost:
  - The removed deadline requirement records the date and time a report was received and marks it on time or late. `loan-damage` records the moments of discovery and receipt and marks late reports, with scenarios at 20, 24 and 30 hours.
  - The removed restoration requirement records the restorer chosen by the borrower and the borrower's insurer. `loan-damage` records the same, and also refuses a restoration for a work with no damage recorded.
- The Purpose of `loan-return-inspection` mentions damage reports and restoration. A delta cannot change a Purpose, so it must be edited in `openspec/specs/loan-return-inspection/spec.md` after archiving.
- The pending changes `add-late-fee` and `update-loan-documents` touch other requirements of `loan-return-inspection` and are not affected.
