# Bug Report 5

## ID

BR_5

## Title

[Web] [Production] Partial registration field persistence observed when using browser back navigation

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
- User has completed the registration steps up to the password step (birthday, name, email fields filled).

## Steps to Reproduce

1. Click the browser back button once. Observe the email field.
2. Click the browser back button again. Observe the name field.
3. Click the browser back button again. Observe the birthday field.

## Actual Result

- Email and name field values are cleared.
- Birthday field retains its value.
- Partial field persistence is inconsistent.

## Expected Result

- Either all field values persist when navigating back, or all field values are cleared. Partial persistence should not occur.

## Notes

- Possible client side in memory state persistence issue where previous validation state is not reset when restarting the registration flow.

- Behavior should be aligned with product / design team decision. See this [Test Case 8 - Navigation State Persistence](../test-cases/tc_8_-_navigation_state_persistence.md)

## Reproducibility

5/5 times

## Attachments

[Video](../assets/videos/br_5_-_navigation_field_persistence_partial.mp4)

## References

[Test Plan 1 - Meetic Web App](../test-plans/tp_1_-_account_registration.md)

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Exploratory Test Report 1 - Registration Session](../exploratory-test-reports/etr_1_-_registration_session.md)

[Test Case 8 - Navigation State Persistence](../test-cases/tc_8_-_navigation_state_persistence.md)

## Reported by

Alix Barreaux

## Date

2026/03/12
