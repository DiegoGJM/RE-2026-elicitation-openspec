# Proposal

## Why

Borrowers that keep a work past its return date hold up the museum's own plans for it. The museum charges a fee for each day of delay, and the amount must be calculated the same way every time, without staff counting days by hand.

## What Changes

- When the return of a work is registered after the loan's return date, the system calculates a late fee of one hundred euros per day of delay and records it with the loan.
- A work returned on or before its return date has no fee.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-return-inspection`: adds a requirement that calculates the late fee when a work is returned after its return date. The request named this capability `loan-return`; no capability has that name, and `loan-return-inspection` is the one that registers the return of a work.

## Impact

- Uses the return date of the loan, which an approved extension can move (`loan-extensions`).
- The fee is only calculated and recorded; invoicing and collecting it are outside the system as specified so far.
- `design.md` records how this change reads the points that can be taken in more than one way (decisions D1 to D4).
