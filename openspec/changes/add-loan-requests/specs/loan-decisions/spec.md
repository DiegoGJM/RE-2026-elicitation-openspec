# Spec Delta

## Purpose

Lets the head of the registrar's office decide whether the museum lends the works asked for in each pending loan request, and keeps the reason for every rejection.

## ADDED Requirements

### Requirement: Head of the registrar's office approves loan requests
The system SHALL allow the head of the registrar's office to approve a loan request that is pending a decision.

#### Scenario: Head approves a pending request
- **WHEN** the head of the registrar's office approves a request that is pending a decision
- **THEN** the system records the request as approved

### Requirement: Head of the registrar's office rejects loan requests with a reason
The system SHALL allow the head of the registrar's office to reject a loan request that is pending a decision, and SHALL require a reason for every rejection.

#### Scenario: Head rejects a pending request and gives a reason
- **WHEN** the head of the registrar's office rejects a request that is pending a decision and states the reason
- **THEN** the system records the request as rejected together with that reason

#### Scenario: Head rejects a request without a reason
- **WHEN** the head of the registrar's office tries to reject a request without stating a reason
- **THEN** the system does not record the rejection and asks for the reason

### Requirement: Only the head of the registrar's office decides on loans
The system SHALL allow only the head of the registrar's office to approve or reject a loan request.

#### Scenario: Other staff try to decide
- **WHEN** a member of the registrar's office staff who is not its head tries to approve or reject a request
- **THEN** the system does not record the decision and says that only the head of the registrar's office can decide

### Requirement: Only pending requests can be decided
The system SHALL allow a decision only on a loan request that is pending a decision. A request that is already approved or rejected, including one rejected because it arrived late, SHALL keep its decision.

#### Scenario: Decision on a request already decided
- **WHEN** the head of the registrar's office tries to approve or reject a request that is already approved or rejected
- **THEN** the system keeps the existing decision and says that the request has already been decided

#### Scenario: Approving a request rejected for arriving late
- **WHEN** the head of the registrar's office tries to approve a request that was rejected because it reached the museum less than thirty days before the opening
- **THEN** the system keeps the request rejected
