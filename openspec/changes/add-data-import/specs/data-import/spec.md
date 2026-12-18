# Spec Delta

## Purpose

Lets the registrar's office load the museum's past and current loans, with their dates and documents, from its paper files and spreadsheets, so that the system holds the full loan history of every work from the start.

## ADDED Requirements

### Requirement: Load loans from a spreadsheet
The system SHALL let a registrar's office user load loans from a spreadsheet, one loan per row, with the work's barcode, the borrower, the loan's dates and, when known, its request, approval, shipment and return dates.

#### Scenario: Valid spreadsheet
- **WHEN** a registrar's office user loads a spreadsheet whose rows all have a known work, a borrower and the loan's dates
- **THEN** the system creates one loan for each row
- **AND** reports how many loans were loaded

#### Scenario: Rows with errors
- **WHEN** a registrar's office user loads a spreadsheet where some rows have a barcode that is not in the collection or no loan dates
- **THEN** the system loads the valid rows
- **AND** lists each rejected row with the reason, so that it can be corrected and loaded again

### Requirement: Enter loans from paper files
The system SHALL let a registrar's office user enter a loan from the paper files by hand, with its dates, and attach scans of its documents as the loan agreement, condition reports or insurance certificate.

#### Scenario: Loan entered with its documents
- **WHEN** a registrar's office user enters a past loan with its dates and attaches the scan of its signed agreement
- **THEN** the system stores the loan with its dates
- **AND** keeps the scan as the loan's agreement

### Requirement: Imported loans keep their original data
The system SHALL mark loaded loans as imported, keep their original dates and documents, and SHALL NOT apply to them the rules for new requests: notice period, maximum length, reviews and approval by the head of the registrar's office.

#### Scenario: Past loan with short notice
- **WHEN** a registrar's office user loads a past loan whose request arrived ten days before the exhibition opened
- **THEN** the system loads the loan with its original dates
- **AND** marks it as imported

#### Scenario: Imported loan in the history
- **WHEN** a user opens the history of a work with imported loans
- **THEN** the system lists the imported loans with their dates, marked as imported

### Requirement: Current loans update where works are
The system SHALL show as on loan any work whose imported loan has a shipment date and no return date.

#### Scenario: Current loan loaded
- **WHEN** a registrar's office user loads a loan that was shipped and has not been returned
- **THEN** the system shows the work as on loan to that borrower

### Requirement: No duplicated loans
The system SHALL NOT load a loan that has the same work, borrower and dates as a loan already in the system.

#### Scenario: Same loan loaded twice
- **WHEN** a registrar's office user loads a spreadsheet with a loan that is already in the system
- **THEN** the system does not create it again
- **AND** lists the row as a duplicate

### Requirement: Only the registrar's office imports
The system SHALL let only registrar's office users load or enter imported loans.

#### Scenario: Curator tries to import
- **WHEN** a curator tries to load a spreadsheet of loans
- **THEN** the system refuses the action
