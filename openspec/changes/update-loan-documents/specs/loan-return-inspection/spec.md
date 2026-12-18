# Spec Delta

## MODIFIED Requirements

### Requirement: Conservator's check against the earlier report
The system SHALL allow the conservator to record, for each returned work, the result of comparing it with the reference report, the condition report made before it left, and SHALL show the reference report with its author and date during the check.

#### Scenario: Work matches the report
- **WHEN** the conservator records that the returned work matches the reference report
- **THEN** the system stores the result and the date with the loan

#### Scenario: Work differs from the report
- **WHEN** the conservator records that the returned work differs from the reference report
- **THEN** the system stores the differences and the date with the loan
- **AND** shows the loan as having a possible damage

#### Scenario: Conservator sees the reference report
- **WHEN** the conservator starts the check of a returned work
- **THEN** the system shows the reference report of that work with its author and date
