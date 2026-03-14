# Test Execution 2

## ID

TE_2

## Test Case ID

TC_2

## Test Case Reference

[Test Case 2 - Birthdate Field Validation](../test-cases/tc_2_-_birthdate_field_validation.md)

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

- Reloading the page with an empty birthdate field causes the button to become invisible instead of remaining visible and disabled.
- Clicking outside the input field makes the button appear again and remain visible and disabled.
- Typing `1` triggers the validation error message:
"Veuillez saisir une date de naissance valide."

## Status

Fail

Reason:
Actual behavior differs from expected behavior.
The action button becomes invisible after page reload instead of remaining visible and disabled.

See: [Bug Report 3 - Birthday Button Invisible on Reload](../bug-reports/br_3_-_birthday_button_invisible_on_reload.md)

## Linked Bugs

[Bug Report 3 - Birthday Button Invisible on Reload](../bug-reports/br_3_-_birthday_button_invisible_on_reload.md)

## Comments

Issue documented in linked bug report.
