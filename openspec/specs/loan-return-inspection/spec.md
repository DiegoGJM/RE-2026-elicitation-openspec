# loan-return-inspection Specification

## Purpose

Records the return of each lent work, the conservator's comparison with its condition report before departure, the borrower's damage reports and their twenty-four-hour limit, and the restoration of damaged works.

## Requirements

### Requirement: Register the return of a work
The system SHALL allow a registrar's office user to register the return of a work, with the date it came back.

#### Scenario: Work returned
- **WHEN** a user registers the return of a work that is on loan
- **THEN** the system records the return date in the history of the loan
- **AND** shows the work as in the museum

### Requirement: Conservator's check against the earlier report
The system SHALL allow the conservator to record, for each returned work, the result of comparing it with the reference condition report of the loan.

#### Scenario: Work matches the report
- **WHEN** the conservator records that the returned work matches the reference report
- **THEN** the system stores the result and the date with the loan

#### Scenario: Work differs from the report
- **WHEN** the conservator records that the returned work differs from the reference report
- **THEN** the system stores the differences and the date with the loan
- **AND** shows the loan as having a possible damage

### Requirement: Damage report within twenty-four hours
The system SHALL record each damage report from the borrower with the date and time it was received, and SHALL show whether it was received within twenty-four hours of the borrower noticing the damage.

#### Scenario: On time
- **WHEN** a damage report is recorded that the borrower made within twenty-four hours of noticing the damage
- **THEN** the system stores it with the loan
- **AND** marks it as on time

#### Scenario: Late
- **WHEN** a damage report is recorded that the borrower made more than twenty-four hours after noticing the damage
- **THEN** the system stores it with the loan
- **AND** marks it as late

### Requirement: Restoration of a damaged work
The system SHALL record who restores a damaged work, as chosen by the borrower, and which insurer pays for it, namely the borrower's insurer.

#### Scenario: Restorer chosen
- **WHEN** a user records the restorer chosen by the borrower for a damaged work
- **THEN** the system stores the restorer and the borrower's insurer in the damage record

### Requirement: Late return fee
The system SHALL calculate a fee of one hundred euros for each day a work is returned after the loan's current return date.

#### Scenario: Returned on time
- **WHEN** a work is returned on or before its return date
- **THEN** the system calculates a fee of zero euros

#### Scenario: Returned three days late
- **WHEN** a work is returned three days after its return date
- **THEN** the system calculates a fee of three hundred euros
- **AND** stores it with the loan

#### Scenario: Extended loan
- **WHEN** a loan has an approved extension and the work is returned after the extended return date
- **THEN** the system counts the days from the extended return date
