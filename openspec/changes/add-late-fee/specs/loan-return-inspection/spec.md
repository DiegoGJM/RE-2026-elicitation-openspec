# Spec Delta

## ADDED Requirements

### Requirement: Late fee for a work returned after its return date
The system SHALL calculate, when the return of a work is registered, a late fee of one hundred euros for each calendar day between the loan's return date and the date the work came back, and SHALL record the fee and the days of delay with the loan.

#### Scenario: Work returned on time
- **WHEN** a user registers the return of a work on the loan's return date
- **THEN** the system records no late fee

#### Scenario: Work returned early
- **WHEN** a user registers the return of a work three days before the loan's return date
- **THEN** the system records no late fee

#### Scenario: Work returned late
- **WHEN** a user registers the return of a work five days after the loan's return date
- **THEN** the system records five days of delay and a late fee of five hundred euros with the loan

#### Scenario: Return date moved by an extension
- **WHEN** a user registers the return of a work ten days after the original return date of a loan whose approved extension moved the return date one month later
- **THEN** the system records no late fee

#### Scenario: Two works of the same loan returned late
- **WHEN** a user registers the return of two works of the same loan two days after its return date
- **THEN** the system records a late fee of two hundred euros for each work
