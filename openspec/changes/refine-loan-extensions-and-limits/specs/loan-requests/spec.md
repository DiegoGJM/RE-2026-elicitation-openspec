# Spec Delta

## ADDED Requirements

### Requirement: Maximum length of a loan
The system SHALL reject a loan request whose dates make the loan last more than six months, counted from the start date of the loan to its return date.

#### Scenario: Loan of six months
- **WHEN** a request is registered for a loan that lasts exactly six months
- **THEN** the system accepts the request for review

#### Scenario: Loan longer than six months
- **WHEN** a request is registered for a loan that lasts seven months
- **THEN** the system rejects the request
- **AND** records "loan longer than six months" as the reason
