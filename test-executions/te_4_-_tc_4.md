# Test Execution 4

## ID

TE_4

## Test Case ID

TC_4

## Test Case Reference

[Test Case 4 - Valid Characters Input](../test-cases/tc_4_-_valid_characters_input.md)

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

- Valid inputs like `Aa`, `Éé`, `Ïï`, `J-L`, and `O'N` are accepted, and the user can proceed to the next step.

- Validation error messages appear immediately for most invalid characters, emojis, and non Latin characters.

- For certain sequences like `--` or `''`, the error message only appears after clicking the button due to a known issue.

See: [Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md).

- The user cannot proceed until the input contains only valid characters.

## Status

Fail

Reason:
Validation for certain sequences (Eg:`--`, `''`) is deferred until the continue button is clicked, causing inconsistent immediate feedback for invalid characters.

## Linked Bugs

[Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md)

## Comments

Fail status due to deferred validation for sequences like `--` and `''`, as documented in linked bug.

Observation: Validation feedback for certain character sequences is **deferred until clicking continue**, causing inconsistent immediate feedback.
