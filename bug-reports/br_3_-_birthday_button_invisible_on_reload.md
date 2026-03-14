# Bug Report 3

## ID

BR_3

## Title

[Web] [Production] Reloading page on birthday step with empty field doesn't show "Continuer" Button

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
- User is on the birthday step of the registration process.

## Steps to Reproduce

1. Observe the birthday step: Input value empty, no error, button visible and disabled.
2. Reload page: Input value empty, button invisible.

## Actual Result

- Reloading the page with an empty birthdate field makes the button invisible.

## Expected Result

- After reloading the page with an empty birthdate field, the button should be visible and disabled.

## Notes

UX / functional issue

## Reproducibility

5/5 times

## Attachments

[Video](../assets/videos/br_3_-_birthday_button_invisible_on_reload.mp4)

## References

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

[Test Case 2 - Birthdate Field Validation](../test-cases/tc_2_-_birthdate_field_validation.md)

## Reported by

Alix Barreaux

## Date

2026/03/12
