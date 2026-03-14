# Test Execution 3

## ID

TE_3

## Test Case ID

TC_3

## Test Case Reference

[Test Case 3 - First Letter Uppercase Validation](../test-cases/tc_3_-_first_letter_uppercase_validation.md)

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

- No validation message appears while typing a lowercase name.
- After clicking the continue button, the following error message appears under the input field:
"Votre prénom doit commencer par une majuscule."
- The user cannot proceed to the next registration step.

## Status

Fail

Reason:
Validation is deferred until the continue button is clicked, causing the user to see no error while typing.

## Linked Bugs

[Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md)

## Comments

Fail status due to a known UX / functional inconsistency, see linked bug.

Observation: The first letter capitalization validation is **deferred** and triggers only after clicking continue, unlike other fields that validate instantly.
