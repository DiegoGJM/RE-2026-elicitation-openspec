# Spec Delta

## Purpose

Records when each step of a loan happened, from the request to the return of the works, so that the museum can follow the progress of every loan and look back at it later.

## ADDED Requirements

### Requirement: Each loan keeps a dated history of its steps
The system SHALL keep, for each loan, the dates of its request, approval, insurance, agreement, condition report, shipment and return, and SHALL show them in date order when the loan is consulted.

#### Scenario: Consulting the history of a returned loan
- **WHEN** a member of the registrar's office staff consults a loan whose works have been returned
- **THEN** the system shows the dates of request, approval, insurance, agreement, condition report, shipment and return in date order

#### Scenario: Consulting the history of a loan in progress
- **WHEN** a member of the registrar's office staff consults an approved loan whose works have not been shipped yet
- **THEN** the system shows the dates recorded so far and shows that shipment and return have no date yet

### Requirement: Request and approval dates are recorded by the system
The system SHALL record the request date of a loan when the request is registered, and its approval date when the head of the registrar's office approves it.

#### Scenario: Approval adds its date to the history
- **WHEN** the head of the registrar's office approves a pending loan request
- **THEN** the history of that loan shows the date of the approval

### Requirement: Staff record the dates of the other steps
The system SHALL allow staff of the registrar's office to record the date of the insurance, the agreement, each condition report, the shipment and the return of an approved loan.

#### Scenario: Recording the shipment date
- **WHEN** a member of the registrar's office staff records the shipment date of an approved loan
- **THEN** the history of that loan shows that shipment date

#### Scenario: Recording a step of a loan that is not approved
- **WHEN** a member of the registrar's office staff tries to record the shipment date of a loan that is pending or rejected
- **THEN** the system does not record it and says that the loan has not been approved

### Requirement: Return cannot come before shipment
The system SHALL refuse a return date for a loan that has no shipment date, and a return date earlier than its shipment date.

#### Scenario: Return without shipment
- **WHEN** a member of the registrar's office staff tries to record the return date of a loan that has no shipment date
- **THEN** the system does not record it and says that the works have not been shipped

#### Scenario: Return dated before shipment
- **WHEN** a member of the registrar's office staff records a return date earlier than the loan's shipment date
- **THEN** the system does not record it and says that the return cannot be before the shipment
