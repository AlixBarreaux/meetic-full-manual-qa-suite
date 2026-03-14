# Test Execution 1

## ID

TE_1

## Test Case ID

TC_1

## Test Case Reference

[Test Case 1 - Valid Registration Inputs](../test-cases/tc_1_-_valid_registration_inputs.md)

## Executed By

Alix Barreaux

## Date of Execution

2026/03/12

## Environment

Browser: Brave
Browser Version: 1.87.192 Chromium: 145.0.7632.160 (Official Build) (64-bit)
User Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36
Screen Resolution: 1920x1080
Revision: 51cd60449d70999ad4b62e7ada7522b2c368c708
JavaScript: V8 14.5.201.17
OS: Linux Mint 21.3 x86_64
Kernel: 5.15.0-171-generic

## Actual Result

- The homepage form accepts the selected gender preference, age range, and city input.

- Clicking "Voir les célibataires" successfully starts the registration process.

- Birthday, name, email, and password inputs are accepted without validation errors.

- The Invites and Offers step allows the user to continue by clicking "Ignorer".

- The required consent checkboxes are validated correctly on the final step.

- The optional promotional email checkbox does not block progression.

- Clicking "Créer mon compte gratuit" successfully completes the registration flow.

- The user account was created.

## Status

Pass

Reason:
The registration flow accepted all valid inputs and allowed the user to complete the account creation process without errors.

## Linked Bugs

None

## Comments

Test executed during manual exploratory testing of the registration workflow.
