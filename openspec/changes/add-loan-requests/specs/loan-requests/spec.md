# Spec Delta

## Purpose

Lets the registrar's office record the requests that other institutions send to borrow works of the museum's collection, and turn away those that arrive too late for the exhibition.

## ADDED Requirements

### Requirement: Registrar staff register loan requests
The system SHALL allow staff of the registrar's office to register a loan request. Each request SHALL record the requesting institution, the requested works, the exhibition's opening date, and the date the request reached the museum.

#### Scenario: Staff register a complete request
- **WHEN** a member of the registrar's office staff registers a request with the requesting institution, at least one requested work, the exhibition's opening date and the date the request reached the museum
- **THEN** the system records the request with all of those details

#### Scenario: Request with no works is refused
- **WHEN** a member of the registrar's office staff tries to register a request that names no work
- **THEN** the system does not register it and says that at least one work is needed

#### Scenario: Request with missing dates is refused
- **WHEN** a member of the registrar's office staff tries to register a request without the exhibition's opening date or without the date the request reached the museum
- **THEN** the system does not register it and says which date is missing

### Requirement: Requesting institutions are museums, foundations or public institutions
The system SHALL accept a loan request only from a museum, a foundation or a public institution, and SHALL record which of these three kinds the requesting institution is.

#### Scenario: Request from an accepted kind of institution
- **WHEN** staff register a request from an institution recorded as a museum, a foundation or a public institution
- **THEN** the system registers the request

#### Scenario: Request from another kind of requester
- **WHEN** staff try to register a request from a requester that is not a museum, a foundation or a public institution
- **THEN** the system does not register it and says which kinds of institution may request a loan

### Requirement: Requested works are paintings, sculptures, drawings or installations of the collection
The system SHALL allow a loan request to include only works of the museum's collection that are paintings, sculptures, drawings or installations.

#### Scenario: Request for works of an accepted type
- **WHEN** staff register a request for works of the collection that are paintings, sculptures, drawings or installations
- **THEN** the system registers the request with those works

#### Scenario: Work of another type
- **WHEN** staff try to add to a request a work of the collection that is not a painting, a sculpture, a drawing or an installation
- **THEN** the system does not add the work and says that it cannot be lent

#### Scenario: Work not in the collection
- **WHEN** staff try to add to a request a work that is not part of the museum's collection
- **THEN** the system does not add the work and says that it is not in the collection

### Requirement: Late requests are rejected
The system SHALL reject a loan request that reached the museum less than thirty days before the exhibition opens, and SHALL record that it was rejected because it arrived late. A request that arrived thirty or more days before the opening SHALL be left pending a decision.

#### Scenario: Request received in time
- **WHEN** staff register a request that reached the museum 45 days before the exhibition opens
- **THEN** the system registers it as pending a decision by the head of the registrar's office

#### Scenario: Request received exactly thirty days before the opening
- **WHEN** staff register a request that reached the museum exactly 30 days before the exhibition opens
- **THEN** the system registers it as pending a decision by the head of the registrar's office

#### Scenario: Request received too late
- **WHEN** staff register a request that reached the museum 29 days before the exhibition opens
- **THEN** the system registers it as rejected and records that it arrived less than thirty days before the opening

#### Scenario: Request received after the opening
- **WHEN** staff register a request that reached the museum after the exhibition's opening date
- **THEN** the system registers it as rejected and records that it arrived less than thirty days before the opening
