# Test Case 5

## ID

TC_5

## Description

Verify that the name field rejects special characters, emojis, and non Latin characters while allowing valid characters used in French names.

## Preconditions

- User is not logged in.
- User has started the registration process and reached the name step.

## Test Steps

1. Enter `11` in the name field and attempt to proceed.
2. Enter `😀😀` in the name field and attempt to proceed.
3. Enter `!!` in the name field and attempt to proceed.
4. Enter `łł` in the name field and attempt to proceed.
5. Enter `中中` in the name field and attempt to proceed.
6. Enter `غخ` in the name field and attempt to proceed.

## Test Data

- Name: `11`
- Name: `😀😀`
- Name: `!!`
- Name: `łł`
- Name: `中中`
- Name: `غخ`

## Expected Result

- A validation error message appears under the name input field when entering any invalid characters, emojis, or non Latin characters.

Error message:  
"Votre prénom ne doit pas comporter de caractère spécial. Veuillez le saisir à nouveau en utilisant des lettres, des traits d'union ou des apostrophes."

- The error message appears after typing two invalid characters.

- The user cannot proceed to the next registration step until the input contains only valid characters.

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
