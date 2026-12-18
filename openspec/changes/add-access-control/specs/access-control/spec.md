# Spec Delta

## Purpose

Protects the museum's loan records by limiting who can sign in to the system, who can change loan documents, and by keeping every loan record for good.

## ADDED Requirements

### Requirement: Only authorised people can sign in
The system SHALL allow to sign in only people registered as staff of the registrar's office (including its head), as one of the curators, or as the conservator, and SHALL refuse anyone else.

#### Scenario: Registrar staff sign in
- **WHEN** a person registered as staff of the registrar's office signs in with valid credentials
- **THEN** the system lets them in

#### Scenario: Curator signs in
- **WHEN** a person registered as a curator signs in with valid credentials
- **THEN** the system lets them in

#### Scenario: Conservator signs in
- **WHEN** the person registered as the conservator signs in with valid credentials
- **THEN** the system lets them in

#### Scenario: Other museum employee tries to sign in
- **WHEN** a person who is not registered as registrar staff, curator or conservator tries to sign in
- **THEN** the system refuses the sign-in

#### Scenario: Wrong credentials
- **WHEN** a registered person tries to sign in with wrong credentials
- **THEN** the system refuses the sign-in without saying whether the person is registered

### Requirement: Every action needs a signed-in user
The system SHALL require a signed-in user for every consultation and every change of loan information.

#### Scenario: Consulting a loan without signing in
- **WHEN** someone who has not signed in tries to consult a loan or where a work is
- **THEN** the system refuses and asks them to sign in

### Requirement: Only the registrar's office changes loan documents
The system SHALL allow only staff of the registrar's office to attach, replace or remove a loan agreement, a condition report or an insurance certificate.

#### Scenario: Registrar staff attach a document
- **WHEN** a member of the registrar's office staff attaches a condition report to a loan
- **THEN** the system attaches it

#### Scenario: Curator tries to change a document
- **WHEN** a curator tries to attach, replace or remove a document of a loan
- **THEN** the system does not change the document and says that only the registrar's office can change loan documents

#### Scenario: Conservator tries to change a document
- **WHEN** the conservator tries to attach, replace or remove a document of a loan
- **THEN** the system does not change the document and says that only the registrar's office can change loan documents

#### Scenario: Others can still consult documents
- **WHEN** a curator or the conservator consults the documents of a loan
- **THEN** the system shows them without allowing any change

### Requirement: Loan records are never deleted
The system SHALL NOT allow anyone to delete a loan record once it is created, whatever its state, including pending, approved, rejected and returned loans.

#### Scenario: Head of the registrar's office tries to delete a loan
- **WHEN** the head of the registrar's office tries to delete a loan record
- **THEN** the system keeps the record and says that loan records cannot be deleted

#### Scenario: Rejected request is kept
- **WHEN** anyone tries to delete the record of a loan request that was rejected
- **THEN** the system keeps the record and says that loan records cannot be deleted
