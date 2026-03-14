# Test Execution 5

## ID

TE_5

## Test Case ID

TC_5

## Test Case Reference

[Test Case 5 - Invalid Characters Input](../test-cases/tc_5_-_invalid_characters_input.md)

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

Entering `11`, `😀😀`, `!!`, `łł`, `中中`, and `غخ` triggers the validation message and prevents the user from proceeding.

## Status

Pass

Reason:
All tested invalid characters triggered the expected validation messages, preventing progression, and valid behavior for allowed inputs is confirmed.

## Linked Bugs

[Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md)

## Comments

Test executed during manual exploratory testing of the registration workflow.
