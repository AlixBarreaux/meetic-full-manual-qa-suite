# Bug Report 4

## ID

BR_4

## Title

[Web] [Production] First letter capitalization validation triggers only after clicking the continue button

## Project

Meetic (Web App)

## Environment

Browser: Brave
Browser Version: 1.87.192 Chromium: 145.0.7632.160 (Official Build) (64-bit)
User Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36
Screen Resolution: 1920x1080
Revision: 51cd60449d70999ad4b62e7ada7522b2c368c708
JavaScript: V8 14.5.201.17
OS: Linux Mint 21.3 x86_64
Kernel: 5.15.0-171-generic

## Severity

Minor

## Priority

Low

## Preconditions

- User is not logged in.
- User is on the name step of the registration process.

## Steps to Reproduce

1. Enter `aa` in the name input field.
2. Observe that no validation message appears.
3. Click the continue button.

## Actual Result

No validation message appears while typing a lowercase name.

After clicking the continue button, the following error message appears under the input field:

"Votre prénom doit commencer par une majuscule."

The user cannot proceed to the next registration step.

## Expected Result

Validation feedback should appear during input, consistent with other validation rules in the same field.

## Notes

UX / functional issue

Other validation rules for the same input field (Eg: Invalid characters or length constraints) display validation feedback immediately while typing.

The first letter capitalization rule only triggers after attempting to proceed, resulting in inconsistent validation timing.

## Reproducibility

5/5 times

## Attachments

[Video](../assets/videos/br_4_-_first_letter_uppercase_inconsistent_timing.mp4)

## References

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Test Case 3 - First Letter Uppercase Validation](../test-cases/tc_3_-_first_letter_uppercase_validation.md)

## Reported by

Alix Barreaux

## Date

2026/03/12
