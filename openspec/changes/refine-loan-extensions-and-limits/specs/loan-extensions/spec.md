# Spec Delta

## MODIFIED Requirements

### Requirement: Request an extension
The system SHALL allow a registrar's office user to register an extension request for an approved loan at any time, including after the loan's return date, stating the new return date.

#### Scenario: Valid request
- **WHEN** a user registers an extension request thirty days or more before the return date for a loan with no previous extension, asking up to three months more
- **THEN** the system registers the request as pending the committee's decision

#### Scenario: Request after the return date
- **WHEN** a user registers an extension request five days after the loan's return date, for a loan with no previous extension, asking up to three months more
- **THEN** the system registers the request as pending the committee's decision

### Requirement: Notice period for an extension
The system SHALL mark as late notice an extension request received fewer than thirty days before the loan's return date, or after it, and SHALL show that mark to the committee. A late notice SHALL NOT be a reason to reject the request.

#### Scenario: Request with enough notice
- **WHEN** an extension request is received thirty days before the return date
- **THEN** the system registers the request as pending the committee's decision
- **AND** does not mark it as late notice

#### Scenario: Request too late
- **WHEN** an extension request is received ten days before the return date
- **THEN** the system registers the request as pending the committee's decision
- **AND** marks it as late notice

#### Scenario: Committee sees the late notice
- **WHEN** a user opens a pending extension request marked as late notice to record the committee's decision
- **THEN** the system shows that the request was received with late notice

## ADDED Requirements

### Requirement: Maximum total length of a loan with its extension
The system SHALL reject an extension request that would make the loan last more than six months in total, counted from the start date of the loan to the new return date.

#### Scenario: Extension up to six months in total
- **WHEN** a request asks to extend by two months a loan that lasts four months
- **THEN** the system registers the request as pending the committee's decision

#### Scenario: Extension beyond six months in total
- **WHEN** a request asks to extend by three months a loan that lasts four months
- **THEN** the system rejects the request
- **AND** records "loan longer than six months" as the reason
