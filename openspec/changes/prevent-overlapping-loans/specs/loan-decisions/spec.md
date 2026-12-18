# Spec Delta

## ADDED Requirements

### Requirement: A work is lent only once at a time
The system SHALL NOT let the head of the registrar's office approve a loan if any of its works has another approved loan whose dates, from start date to return date, overlap with the dates of this loan.

#### Scenario: Loans of the same work that do not overlap
- **WHEN** the head of the registrar's office approves a loan of a work from 1 June to 31 August, and the only other approved loan of that work runs from 1 February to 30 April
- **THEN** the system records the approval

#### Scenario: Loans of the same work that overlap
- **WHEN** the head of the registrar's office tries to approve a loan of a work from 1 June to 31 August, and another approved loan of that work runs from 1 May to 15 June
- **THEN** the system does not record the approval
- **AND** says which work overlaps and with which loan

#### Scenario: Return date on the start date of the next loan
- **WHEN** the head of the registrar's office tries to approve a loan of a work starting on 30 April, and another approved loan of that work has 30 April as its return date
- **THEN** the system does not record the approval
- **AND** says which work overlaps and with which loan

#### Scenario: Overlap only with a pending or rejected request
- **WHEN** the head of the registrar's office approves a loan whose dates overlap with a pending or rejected request for the same work
- **THEN** the system records the approval
