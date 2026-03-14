# Bug Report 1

## ID

BR_1

## Title

[Web] [Production] Birthdate validation error persists after correcting invalid date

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

High

## Priority

High

## Preconditions

- User is not logged in.
- User is on the birthday step of the registration process.

## Steps to Reproduce

1. Enter `01/01/2026` in the birthdate input field.
2. Click button "Continuer".
3. Verify the error message appears stating the user must be at least 18 years old.
4. Repeat steps 1 to 3
5. Enter `01/01/1950` in the birthdate input field.
6. Click button "Continuer".
7. Verify the same error message appears and the user cannot proceed to the next step.

## Actual Result

After restarting registration and entering a valid birthdate, the error message stating the user must be at least 18 years old appears again and the user can't proceed to the next step.

## Expected Result

After restarting registration and entering a valid birthdate, the user should be able to proceed to the next step.

## Notes

Possible client side in memory state persistence issue where previous validation state is not reset when restarting the registration flow.

## Reproducibility

5/5 times

## Attachments

[Video](../assets/videos/br_1_-_underage_validation_persists.mp4)

## References

[Test Plan 1 - Meetic Web App](../test-plans/tp_1_-_account_registration.md)

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Exploratory Test Report 1 - Registration Session](../exploratory-test-reports/etr_1_-_registration_session.md)

[Test Case 8 - Navigation State Persistence](../test-cases/tc_8_-_navigation_state_persistence.md)

## Reported by

Alix Barreaux

## Date

2026/03/12
