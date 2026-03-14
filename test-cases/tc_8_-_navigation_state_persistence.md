# Test Case 8

## ID

TC_8

## Description

Verify the registration flow handles browser back navigation correctly and maintains field values consistently.

## Preconditions

- User is not logged in
- User has completed the registration steps up to the password step (birthday, name, email fields filled).

## Test Steps

1. Click the browser back button once and observe the email field.
2. Click the browser back button again and observe the name field.
3. Click the browser back button again and observe the birthday field.

## Test Data

- Birthdate: `01/01/1995`
- Name: `Celia`
- Email: `celiaqatestexample1995@outlook.com`

## Expected Result

- Current behavior:  
  - Email and name fields are cleared.  
  - Birthday field retains its value.

- Observation: Partial persistence of the values is inconsistent. Ideally, either all field values persist or all field values are cleared.

- See notes.

## Post Condition

User returns to previous registration steps using browser navigation.

## Notes

- UX inconsistency: Partial field persistence observed (birthday retained, others cleared).

- Behavior requires product/design decision to standardize field persistence.

See bug report in reference document.

## Project Name

Meetic Web App

## Module Name

User Registration

## Reference Documents

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Bug Report 5 - Navigation Field Persistence Partial](../bug-reports/br_5_-_navigation_field_persistence_partial.md)

## Created By

Alix Barreaux

## Date of Creation

2026/03/12

## Reviewed By

N/A

## Date of Review

N/A
