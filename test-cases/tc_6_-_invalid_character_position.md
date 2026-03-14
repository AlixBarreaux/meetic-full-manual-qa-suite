# Test Case 6

## ID

TC_6

## Description

Verify that hyphens `-` and apostrophes `'` cannot be used as the first character in the name field.

## Preconditions

- User is not logged in.
- User has started the registration process and reached the name step.

## Test Steps

1. Enter `-A` in the name input field and attempt to proceed.
2. Enter `'A` in the name input field and attempt to proceed.
3. Enter `--` in the name input field and attempt to proceed.
4. Enter `''` in the name input field and attempt to proceed.

## Test Data

- Name: `-A`
- Name: `'A`
- Name: `--`
- Name: `''`

## Expected Result

- After entering two characters, a validation error message appears under the input field.

Error message:
"Votre prénom doit commencer par une majuscule."

- The user can't proceed to the next registration step until a valid name starting with an uppercase letter is entered.

## Post Condition

User remains on the current registration step until valid input is provided.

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
