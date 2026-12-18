# Proposal

## Why

The rules for extensions written after the first interview were stricter than how the museum works. An extension request is never turned away for arriving late; the committee is simply told that it came with short notice. What the museum does limit is the total length of a loan: no loan, with or without an extension, lasts more than six months.

## What Changes

- **BREAKING** An extension request is accepted at any time, including after the loan's return date. A request received less than thirty days before the return date is no longer rejected: it is marked as late notice, and the committee sees that mark when it decides.
- An extension is rejected if, with it, the loan would last more than six months in total.
- A loan request is rejected if it asks for a loan longer than six months.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-extensions`: "Request an extension" no longer requires thirty days' notice; "Notice period for an extension" marks late requests instead of rejecting them; a new requirement limits a loan with its extension to six months in total.
- `loan-requests`: a new requirement rejects requests for a loan longer than six months.

## Impact

- Changes the behaviour archived in session 1: late extension requests, rejected until now, reach the committee.
- The Purpose of `loan-extensions` says that a request must arrive at least thirty days before the return date. A delta cannot change a Purpose, so it must be edited in `openspec/specs/loan-extensions/spec.md` after this change is archived.
- Two points of the statement can be read in more than one way. `design.md` records how this change reads them (decisions D1 to D4).
