# Bug Report 2

## ID

BR_2

## Title

[Web] [Production] Extremely long first name input value entered not capped to max amount of characters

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

Medium

## Priority

High

## Preconditions

- User is not logged in.
- User is on the name step of the registration process.

## Steps to Reproduce

1. Enter an extremely long string in the name input field with valid characters.
2. Verify the value entered in the name input field is not capped to the indicated max amount of characters stated in the error message under it

## Actual Result

After entering an extremely long string value in the first name input field with valid characters, the value is not capped to the indicated max amount of characters stated in the error message under it.

## Expected Result

After entering an extremely long string value in the first name input field with valid characters, the value is capped to the indicated max amount of characters stated in the error message under it.

## Notes

- Entering too much characters can cause the browser tab to crash.(Possible RAM usage overflow).
- Similar behavior may exist on other input fields such as the email field of the email step in the account registration.

## Reproducibility

5/5 times

## Attachments

[Video](../assets/videos/br_2_-_input_value_overflow.mp4)

## References

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Test Case 1 - Name Length Validation](../test-cases/tc_7_-_name_length_validation.md)

## Reported by

Alix Barreaux

## Date

2026/03/12
