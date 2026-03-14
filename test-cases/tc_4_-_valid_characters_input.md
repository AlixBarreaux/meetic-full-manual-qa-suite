# Test Case 4

## ID

TC_4

## Description

Verify that the name field accepts valid characters used in French names.

## Preconditions

- User is not logged in.
- User has started the registration process and reached the name step.

## Test Steps

1. Enter `Aa` in the name field and attempt to proceed.
2. Enter `Éé` in the name field and attempt to proceed.
3. Enter `Ïï` in the name field and attempt to proceed.
4. Enter `J-L` in the name field and attempt to proceed.
5. Enter `O'N` in the name field and attempt to proceed.

## Test Data

- Name: `Aa`
- Name: `Éé`
- Name: `Ïï`
- Name: `J-L`
- Name: `O'N`

## Expected Result

The input is accepted and the user can proceed to the next step of the registration process.

## Post Condition

User proceeds to the next step of the registration process.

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
