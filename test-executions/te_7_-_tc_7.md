# Test Execution 7

## ID

TE_7

## Test Case ID

TC_7

## Test Case Reference

[Test Case 7 - Name Length Validation](../test-cases/tc_7_-_name_length_validation.md)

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

- Entering `A`: Triggers the validation error indicating the name should contain 2 to 20 characters. (Minimum character length not met)

- Entering `Aa`: Input accepted, user can proceed.

- Entering 20 characters: Input accepted, user can proceed.

- Entering 21 characters: Triggers the validation error indicating the name should contain 2 to 20 characters. Adding more characters in the input field is **not** prevented.

See: [Bug Report 2 - Input Value Overflow](../bug-reports/br_2_-_input_value_overflow.md)

- Emoji length counting behaves as documented (2 characters per emoji).

## Status

Fail

Reason: Input allows more than 20 characters, triggering [Bug Report 2 - Input Value Overflow](../bug-reports/br_2_-_input_value_overflow.md)

## Linked Bugs

[Bug Report 2 - Input Value Overflow](../bug-reports/br_2_-_input_value_overflow.md)

## Comments

Status Fail: UX issue

Observation: Field allows more than 20 characters, causing input overflow. Input is **not capped**.
