# Proposal

## Why

Other museums, foundations and public institutions ask the museum to lend works from its collection for their exhibitions. The registrar's office needs one place to record these requests, turn away the ones that arrive too late, and have its head approve or reject the rest, recording the reason for every rejection.

## What Changes

- Staff of the registrar's office can register a loan request. A request comes from a museum, a foundation or a public institution and asks for one or more works of the collection: paintings, sculptures, drawings or installations.
- The request records when it reached the museum and when the exhibition opens. If it arrived less than thirty days before the opening, the system rejects it automatically.
- The head of the registrar's office approves or rejects each request that is still pending. Every rejection must state its reason.

## Capabilities

### New Capabilities

- `loan-requests`: registering incoming loan requests, including who is asking, which works they want, and the thirty-day rule that rejects late requests.
- `loan-decisions`: the head of the registrar's office approving or rejecting a pending loan request, with a stated reason for each rejection.

### Modified Capabilities

None. This is the first change in the project.

## Impact

- This is a new system. There is no existing code, API or specification to change.
- Users: staff of the registrar's office, who register requests, and the head of the registrar's office, who decides on them.
- The statement of the problem leaves several points open. `design.md` records how this change reads each one (decisions D1 to D6); they should be confirmed with the head of the registrar's office.
