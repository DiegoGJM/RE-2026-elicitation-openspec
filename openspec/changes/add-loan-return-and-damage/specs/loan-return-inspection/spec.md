# Spec Delta

## Purpose

Makes sure that every work coming back from a loan is checked by the conservator against its condition before it left, so that any damage suffered during the loan is found and recorded.

## ADDED Requirements

### Requirement: The conservator inspects each returned work
The system SHALL allow the conservator to record, for each work of a returned loan, the result of comparing it with the condition report made before it left: either no change, or a description of the damage found.

#### Scenario: Work returned in the same condition
- **WHEN** the conservator records that a returned work shows no change from its condition report before departure
- **THEN** the system records the inspection of that work as "no change", with its date and the conservator who made it

#### Scenario: Work returned with damage
- **WHEN** the conservator records that a returned work shows damage and describes it
- **THEN** the system records the inspection of that work as "damaged", with the description, its date and the conservator who made it

#### Scenario: Damage recorded without description
- **WHEN** the conservator tries to record that a returned work is damaged without describing the damage
- **THEN** the system does not record the inspection and asks for the description

### Requirement: The inspection shows the condition report before departure
The system SHALL show the conservator the condition report made before the work left when the conservator inspects a returned work.

#### Scenario: Opening the inspection of a returned work
- **WHEN** the conservator starts the inspection of a returned work
- **THEN** the system shows the condition report made before that work left

#### Scenario: No condition report before departure
- **WHEN** the conservator starts the inspection of a returned work for which no condition report before departure exists
- **THEN** the system says that there is no condition report to compare with, and still lets the conservator record the inspection

### Requirement: Only returned works are inspected, only by the conservator
The system SHALL allow an inspection only for a work whose loan has a return date, and only by the conservator.

#### Scenario: Inspecting a work not yet returned
- **WHEN** the conservator tries to inspect a work whose loan has no return date
- **THEN** the system does not record the inspection and says that the work has not been returned

#### Scenario: Someone else tries to inspect
- **WHEN** someone who is not the conservator tries to record the inspection of a returned work
- **THEN** the system does not record it and says that only the conservator can inspect returned works

### Requirement: The museum can see which returned works are not yet inspected
The system SHALL show the returned works that have no inspection yet.

#### Scenario: Listing works waiting for inspection
- **WHEN** the conservator consults the works waiting for inspection
- **THEN** the system lists every returned work that has no inspection, with its loan and return date
