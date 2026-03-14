# Test Case 3

## ID

TC_3

## Description

Verify that the name field rejects names that start with a lowercase letter.

## Preconditions

- User is not logged in.
- User has started the registration process and reached the name step.

## Test Steps

1. Enter `aa` in the name field and attempt to proceed.
2. Enter `éé` in the name field and attempt to proceed.
3. Enter `ana` in the name field and attempt to proceed.

## Test Data

- Name: `aa`
- Name: `éé`
- Name: `ana`

## Expected Result

- An error message appears after entering two valid characters used in French names.
Error message:
"Votre prénom doit commencer par une majuscule."
- The user cannot proceed to the next registration step.

## Post Condition

User remains on the name step until a valid name starting with an uppercase letter is entered.

## Notes

None.

## Project Name

Meetic Web App

## Module Name

User Registration

## Reference Documents

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

## Created By

Alix Barreaux

## Date of Creation

2026/03/12

## Reviewed By

N/A

## Date of Review

N/A
