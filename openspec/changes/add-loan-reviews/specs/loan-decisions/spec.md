# Spec Delta

## ADDED Requirements

### Requirement: Curator reviews the loan period and return date
The system SHALL let a curator see the loan agreement and the condition report of a request under review, and record whether the curator agrees with the loan period and the return date.

#### Scenario: Curator agrees
- **WHEN** a curator opens a request under review and records agreement with its loan period and return date
- **THEN** the system stores the curator's agreement, the curator's name and the date with the request

#### Scenario: Curator disagrees
- **WHEN** a curator records disagreement with the loan period or the return date of a request under review
- **THEN** the system stores the disagreement, the curator's name and the date with the request

#### Scenario: Curator sees the documents
- **WHEN** a curator opens a request under review to record a review
- **THEN** the system shows its loan agreement and condition report in read-only form

### Requirement: Conservator checks that each work is fit to travel
The system SHALL let the conservator record, for each work of a request under review, whether the work is fit to travel.

#### Scenario: Work fit to travel
- **WHEN** the conservator records that a requested work is fit to travel
- **THEN** the system stores the result, the date and the conservator's name with the request

#### Scenario: Work not fit to travel
- **WHEN** the conservator records that a requested work is not fit to travel
- **THEN** the system stores the result, the date and the conservator's name with the request

#### Scenario: Someone else tries to record fitness to travel
- **WHEN** a user who is not the conservator tries to record whether a work is fit to travel
- **THEN** the system refuses the action

### Requirement: Head sees both reviews before deciding
The system SHALL show the head of the registrar's office the curator's review and the conservator's fitness-to-travel result when she decides on a request, and SHALL NOT record her decision until both have been recorded.

#### Scenario: Both reviews recorded
- **WHEN** the head of the registrar's office opens a request under review that has a curator's review and a fitness-to-travel result
- **THEN** the system shows both results
- **AND** lets her approve or reject the request

#### Scenario: A review is missing
- **WHEN** the head of the registrar's office tries to approve or reject a request that has no curator's review or no fitness-to-travel result
- **THEN** the system does not record the decision
- **AND** says which review is missing

#### Scenario: Head decides against a review
- **WHEN** the head of the registrar's office approves a request whose curator disagreed with the return date
- **THEN** the system records the approval
- **AND** keeps the curator's disagreement with the request
