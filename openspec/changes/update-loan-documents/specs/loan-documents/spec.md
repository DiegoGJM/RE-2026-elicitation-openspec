# Spec Delta

## MODIFIED Requirements

### Requirement: Loan agreement
The system SHALL generate the loan agreement automatically when the head of the registrar's office approves a loan, containing the barcode of the work, the borrower's name, the lender's name, the dates, the loan terms and the contact information taken from the loan request.

#### Scenario: Record an agreement
- **WHEN** the head of the registrar's office approves a loan
- **THEN** the system generates its loan agreement from the data of the request and stores it with the loan
- **AND** records the date it was generated

#### Scenario: No agreement before approval
- **WHEN** a user opens a request that has not been approved
- **THEN** the system shows that it has no loan agreement

### Requirement: Condition report made before the work leaves
The system SHALL keep a condition report of each work made before it leaves the museum, with its author and the date it was made, as the reference report for the check when the work returns.

#### Scenario: Report stored before shipment
- **WHEN** a condition report made before departure is recorded for a loan with its author and date
- **THEN** the system stores it with the loan
- **AND** shows it as the reference report for the check on return, with its author and date

#### Scenario: Report without author or date
- **WHEN** a user tries to record a condition report made before departure without its author or its date
- **THEN** the system does not store the report
- **AND** says which of the two is missing

## ADDED Requirements

### Requirement: Corrections by note, never by deletion
The system SHALL let the head of the registrar's office correct a mistake in a loan document only by adding a note to it, and SHALL keep the original content of the document unchanged.

#### Scenario: Head corrects a document
- **WHEN** the head of the registrar's office adds a correction note to a loan agreement
- **THEN** the system stores the note with its author and date
- **AND** shows the original agreement together with the note

#### Scenario: Attempt to change or delete the original
- **WHEN** any user tries to overwrite or delete the content of a loan document
- **THEN** the system refuses the action
- **AND** leaves the document as it was

#### Scenario: Someone else tries to add a correction
- **WHEN** a user who is not the head of the registrar's office tries to add a correction note to a loan document
- **THEN** the system refuses the action
