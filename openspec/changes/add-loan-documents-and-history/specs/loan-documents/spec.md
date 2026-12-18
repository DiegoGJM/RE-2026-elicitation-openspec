# Spec Delta

## Purpose

Keeps together the documents of each loan (its loan agreement, its condition reports and its insurance certificate) so that the registrar's office finds them all in one place.

## ADDED Requirements

### Requirement: Each loan keeps its documents in one place
The system SHALL keep, for each loan, its loan agreement, its condition reports and its insurance certificate, and SHALL show all of them together when a loan is consulted.

#### Scenario: Consulting the documents of a loan
- **WHEN** a member of the registrar's office staff consults a loan that has a loan agreement, two condition reports and an insurance certificate
- **THEN** the system shows those four documents together, each labelled with its kind

#### Scenario: Loan with documents still missing
- **WHEN** a member of the registrar's office staff consults a loan that has no insurance certificate yet
- **THEN** the system shows the documents the loan has and shows that the insurance certificate is missing

### Requirement: Staff attach documents to a loan
The system SHALL allow staff of the registrar's office to attach a document to a loan, stating whether it is the loan agreement, a condition report or the insurance certificate.

#### Scenario: Attaching a document
- **WHEN** a member of the registrar's office staff attaches a document to a loan and states that it is the loan agreement
- **THEN** the system keeps the document with that loan as its loan agreement

#### Scenario: Attaching a document without its kind
- **WHEN** a member of the registrar's office staff tries to attach a document without stating its kind
- **THEN** the system does not attach it and asks for its kind

### Requirement: A loan has one agreement and one insurance certificate, and any number of condition reports
The system SHALL keep at most one loan agreement and at most one insurance certificate for each loan, and SHALL keep every condition report attached to it.

#### Scenario: Adding another condition report
- **WHEN** a member of the registrar's office staff attaches a condition report to a loan that already has one
- **THEN** the system keeps both condition reports with the loan

#### Scenario: Attaching a second loan agreement
- **WHEN** a member of the registrar's office staff tries to attach a loan agreement to a loan that already has one
- **THEN** the system does not attach it and says that the loan already has a loan agreement
