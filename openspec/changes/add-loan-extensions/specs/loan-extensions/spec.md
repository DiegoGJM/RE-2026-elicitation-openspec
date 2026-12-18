# Spec Delta

## Purpose

Lets a borrowing institution keep the works of a loan longer than agreed, once and for at most three months, when the committee approves it, and keeps the loan's agreed return date up to date.

## ADDED Requirements

### Requirement: Each loan has an agreed return date
The system SHALL keep, for each approved loan, the date by which the works must be back at the museum, as recorded by staff of the registrar's office.

#### Scenario: Recording the agreed return date
- **WHEN** a member of the registrar's office staff records the agreed return date of an approved loan
- **THEN** the system shows that date as the loan's agreed return date

### Requirement: Staff register extension requests
The system SHALL allow staff of the registrar's office to register a request to extend a loan, with the new return date asked for and the date the request reached the museum.

#### Scenario: Registering an extension request
- **WHEN** a member of the registrar's office staff registers an extension request for a loan with its new return date and the date it reached the museum
- **THEN** the system records the extension request for that loan

#### Scenario: Extension request for a loan already returned
- **WHEN** staff try to register an extension request for a loan whose works have already been returned
- **THEN** the system does not record it and says that the loan has ended

### Requirement: An extension is at most three months
The system SHALL refuse an extension request whose new return date is more than three months after the loan's agreed return date.

#### Scenario: Extension of three months
- **WHEN** staff register an extension request whose new return date is exactly three months after the agreed return date
- **THEN** the system records the request

#### Scenario: Extension longer than three months
- **WHEN** staff try to register an extension request whose new return date is more than three months after the agreed return date
- **THEN** the system does not record it and says that an extension cannot be longer than three months

#### Scenario: New return date not later than the agreed one
- **WHEN** staff try to register an extension request whose new return date is on or before the agreed return date
- **THEN** the system does not record it and says that the new return date must be later than the agreed one

### Requirement: A loan can be extended only once
The system SHALL refuse an extension request for a loan that has already been extended.

#### Scenario: Second extension
- **WHEN** staff try to register an extension request for a loan whose return date has already been extended
- **THEN** the system does not record it and says that the loan has already been extended once

### Requirement: Late extension requests are rejected
The system SHALL reject an extension request that reached the museum less than thirty days before the loan's agreed return date, and SHALL record that it was rejected because it arrived late. A request that arrived thirty or more days before SHALL be left pending the committee's decision.

#### Scenario: Extension request received in time
- **WHEN** staff register an extension request that reached the museum 30 days before the agreed return date
- **THEN** the system records it as pending the committee's decision

#### Scenario: Extension request received too late
- **WHEN** staff register an extension request that reached the museum 29 days before the agreed return date
- **THEN** the system records it as rejected and records that it arrived less than thirty days before the return date

### Requirement: The committee decides on extension requests
The system SHALL allow staff of the registrar's office to record the committee's approval or rejection of a pending extension request. An approved extension SHALL make the new return date the loan's agreed return date.

#### Scenario: Committee approves an extension
- **WHEN** staff record that the committee approved a pending extension request
- **THEN** the system records the request as approved and the loan's agreed return date becomes the new return date of the request

#### Scenario: Committee rejects an extension
- **WHEN** staff record that the committee rejected a pending extension request
- **THEN** the system records the request as rejected and the loan's agreed return date does not change

#### Scenario: Deciding on an extension request already decided
- **WHEN** staff try to record a decision of the committee on an extension request that is already approved or rejected
- **THEN** the system keeps the existing decision and says that the request has already been decided
