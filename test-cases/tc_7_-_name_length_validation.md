# Test Case 7

## ID

TC_7

## Description

Verify that the name field enforces the allowed length range of 2 to 20 characters.

## Preconditions

- User is not logged in.
- User has started the registration process and reached the name step.

## Test Steps

1. Enter `A` in the name input field and attempt to proceed.
2. Enter `Aa` in the name input field and attempt to proceed.
3. Enter `Aaaaaaaaaaaaaaaaaaaa` (20 valid characters) in the name input field and attempt to proceed.
4. Enter `Aaaaaaaaaaaaaaaaaaaaa` (21 valid characters) in the name input field and attempt to proceed.

## Test Data

- Name: `A`
- Name: `Aa`
- Name: `Aaaaaaaaaaaaaaaaaaaa`
- Name: `Aaaaaaaaaaaaaaaaaaaaa`

## Expected Result

- After entering a single character `A`, the minimum allowed length is not met so a validation error appears indicating the name should contain 2 to 20 characters.

Error message:
"Veuillez saisir un nom entre 2 et 20 caractères."

- After entering 2 valid characters `Aa`, the input is accepted and the user can proceed.

- After entering 20 valid characters `Aaaaaaaaaaaaaaaaaaaa`, the input is accepted and the user can proceed.

- After entering 21 valid characters `Aaaaaaaaaaaaaaaaaaaaa`, the maximum allowed length is exceeded so a validation error appears indicating the name should contain 2 to 20 characters and the field prevents adding more characters.

Error message:
"Veuillez saisir un nom entre 2 et 20 caractères."

## Post Condition

User remains on the current step until a valid name within the allowed length range is entered.

## Notes

- Allowed name length range is 2 to 20 characters.
- Emoji characters count as 2 characters toward the maximum length due to UTF-16 encoding behavior in the input field.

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
