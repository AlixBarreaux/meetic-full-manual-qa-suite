# Exploratory Test Report 1

## ID

ETR_1

## Objective

Explore account registration on Meetic for unexpected behavior, including input validation and state persistence.

## Project

Meetic (Web App)

## Scope

All registration steps and its frontend input fields. Also observed flow when manipulating DOM and using unusual inputs.

## Areas Explored and Observations

- Manipulate all elements until the validation to create the account is reached.
- Created an account but it got blocked right away after registration.
- Use special international characters, emojis, or any other unusual characters
- Use extremely long text strings
- Try to leave empty fields
- Resize browser window to test responsiveness
- Use refresh (soft and hard), previous and next features on the browser to come back and forth on different pages and verify if certain things are saved
- Refresh page right after clicking submit / validate buttons
- Manipulate the DOM with built in developer tools in the browser

## Bugs Found

[Bug Report 1 - Underage Validation Persists](../bug-reports/br_1_-_underage_validation_persists.md)

[Bug Report 2 - Input Value Overflow](../bug-reports/br_2_-_input_value_overflow.md)

## Time Spent

2 hours

## Environment

Browser: Brave
Browser Version: 1.87.192 Chromium: 145.0.7632.160 (Official Build) (64-bit)
User Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36
Screen Resolution: 1920x1080
Revision: 51cd60449d70999ad4b62e7ada7522b2c368c708
JavaScript: V8 14.5.201.17
OS: Linux Mint 21.3 x86_64
Kernel: 5.15.0-171-generic

## References

[Exploratory Test Plan 1 - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

## Tester

Alix Barreaux

## Date

2026/03/12
