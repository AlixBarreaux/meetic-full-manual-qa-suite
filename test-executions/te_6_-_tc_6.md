# Test Execution 6

## ID

TE_6

## Test Case ID

TC_6

## Test Case Reference

[Test Case 6 - Invalid Character Position](../test-cases/tc_6_-_invalid_character_position.md)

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

- Immediate errors appear for inputs starting with these 2 characters strings: `-A`, `'A`, `--`, or `''`

- User cannot proceed until a valid name starting with an uppercase letter is entered.

## Status

Pass

Reason:
Validation for hyphen / apostrophe positioning works as expected.

## Linked Bugs

[Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md)

## Comments

- The test case's validation focus on hyphen/apostrophe positioning works correctly.

- Deferred lowercase validation and emoji counting are extra quirks, documented but not relevant to test case 7.

- Scenario inspired by exploratory testing idea involving extremely long text strings.

- Entering sequences like `--` or `''` triggers [Bug Report 4 - First Letter Uppercase Inconsistent Timing](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md).
This is a known bug and outside the scope of this test case but referenced here to clear out confusion.
