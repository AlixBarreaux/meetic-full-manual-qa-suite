# Test Case 2

## ID

TC_2

## Description

Verify the birthdate field behavior when left empty or partially typed during registration.

## Preconditions

- User is not logged in.
- User has started the registration process.

## Test Steps

1. Observe the birthday step: Input value empty, no error, button visible and disabled.
2. Reload page: Input value empty, button visible and disabled.
3. Click outside the input field: Button is still visible and disabled, no error.
4. Type 1 in the input field.

## Test Data

Birthdate: (Empty)

## Expected Result

- Button stays visible and disabled.
- An error message indicating a valid birthdate is required is triggered after typing one character only and appears under the input field, preventing the user to proceed.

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
