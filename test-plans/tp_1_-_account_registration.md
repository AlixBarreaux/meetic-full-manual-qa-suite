# Test Plan 1

## ID

TP_1

## Introduction

This document describes the testing approach for the account registration feature of the Meetic web application.

The goal of this testing effort is to validate that the registration workflow functions correctly and that input validation handles both valid and invalid user inputs appropriately.

Testing activities include structured manual test cases as well as exploratory testing sessions to identify unexpected behaviors and edge cases.

## Test Items

Account registration feature including the multi step registration flow and associated frontend input validation.

## Features to be Tested

- Birthdate input validation
- First name input validation
- Email input validation
- Navigation between registration steps
- Handling of invalid or unexpected user input

## Features Not to be Tested

- Email delivery after registration
- Internal admin features
- Backend database validation
- Third party integrations
- API testing

## Approach

Testing will be conducted using a combination of exploratory testing and structured manual test cases.

Exploratory testing sessions were initially used to better understand the behavior of the registration workflow and to identify potential risk areas. Based on observations from those sessions, structured test cases were defined to cover key validation scenarios.

Testing techniques include:

- Boundary value testing for input fields
- Negative testing using invalid or malformed inputs
- Validation testing for correct user input handling
- Exploratory testing to identify unexpected behaviors or UI issues

## Item Pass / Fail Criteria

The registration feature is considered to pass testing if:

- All defined test cases execute successfully
- No critical or high severity defects remain unresolved
- Input validation behaves consistently for both valid and invalid inputs

The feature is considered to fail if critical defects prevent users from completing the registration workflow.

## Suspension / Resumption Criteria

Testing activities may be suspended if critical defects prevent further meaningful testing of the registration workflow.

Testing will resume once blocking issues are resolved or suitable workarounds are available.

## Environmental Needs

Browser: Brave
Browser Version: 1.87.192 Chromium: 145.0.7632.160 (Official Build) (64-bit)
JavaScript Engine: V8 14.5.201.17
Operating System: Linux Mint 21.3

Additional tools:

- Browser developer tools for DOM inspection and input manipulation
- Screen recording software for capturing bug reproduction steps

## Responsibilities

Test planning, test execution, documentation, and defect reporting are performed by the QA tester.

## Schedule

Testing activities follow a two-phase approach.

1. Exploratory testing session to understand the behavior of the registration workflow and identify potential risk areas.
2. Creation and execution of structured manual test cases based on observations from the exploratory session.

Approximately 60 minutes were allocated for exploratory testing. Additional time is allocated for documenting defects and producing testing artifacts.

## Risks and Contingencies

Risk: Limited testing time may reduce coverage of edge cases.

Contingency: Additional exploratory testing sessions may be conducted if time allows.

Risk: Backend validation cannot be fully verified through frontend testing alone.

Contingency: API or backend validation testing may be required in future testing phases.

## Test Deliverables

The following testing artifacts are produced during this testing effort:

- Exploratory Test Plan
- Exploratory Test Report
- Manual Test Cases
- Bug Reports
- Video recordings demonstrating bug reproduction steps

## References

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Exploratory Test Report 1 - Registration Session](../exploratory-test-reports/etr_1_-_registration_session.md)

[Traceability Matrix 1](../matrices/tm_1_-_traceability_matrix.md)

### Test Cases

[Test Cases](../test-cases/)

### Test Executions

[Test Executions](../test-executions/)

### Bug Reports

[Bug Reports](../bug-reports/)

### Bug Reproduction Videos

[Videos](../assets/videos/)

## Author

Alix Barreaux

## Date

2026/03/10

## Version

1.0
