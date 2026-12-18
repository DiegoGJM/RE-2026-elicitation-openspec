# Spec Delta

## MODIFIED Requirements

### Requirement: Only museum users can sign in
The system SHALL allow only staff of the registrar's office, the director, the four curators and the conservator to sign in. Borrowers SHALL NOT be able to sign in.

#### Scenario: Registered user
- **WHEN** a curator signs in with valid credentials
- **THEN** the system gives access to the loan information

#### Scenario: Director signs in
- **WHEN** the director signs in with valid credentials
- **THEN** the system gives access to the loan information

#### Scenario: Unknown person
- **WHEN** a person who is not a registered user tries to sign in
- **THEN** the system refuses access

#### Scenario: Borrower tries to sign in
- **WHEN** a person from a borrowing institution tries to sign in
- **THEN** the system refuses access

### Requirement: Only the registrar's office changes loan documents
The system SHALL allow only users from the registrar's office to create or change loan documents. Recording a curator's review or a conservator's review SHALL NOT count as changing loan documents.

#### Scenario: Registrar edits a document
- **WHEN** a registrar's office user changes a loan agreement
- **THEN** the system saves the change

#### Scenario: Non-registrar tries to edit
- **WHEN** a curator tries to change a loan agreement
- **THEN** the system refuses the change
- **AND** leaves the document as it was

#### Scenario: Curator records a review
- **WHEN** a curator records a review of a loan
- **THEN** the system stores the review
- **AND** leaves the loan documents as they were

#### Scenario: Conservator records a review
- **WHEN** the conservator records a review of a work of a loan
- **THEN** the system stores the review
- **AND** leaves the loan documents as they were

### Requirement: Non-registrars can read loan information
The system SHALL allow the director, curators and the conservator to view loan information without changing it.

#### Scenario: Curator consults a loan
- **WHEN** a curator opens a loan
- **THEN** the system shows its documents and history in read-only form

#### Scenario: Director consults a loan
- **WHEN** the director opens a loan
- **THEN** the system shows its documents and history in read-only form

#### Scenario: Director tries to change a document
- **WHEN** the director tries to change a loan agreement
- **THEN** the system refuses the change
- **AND** leaves the document as it was
