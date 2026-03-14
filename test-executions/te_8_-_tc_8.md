# Test Execution 8

## ID

TE_8

## Test Case ID

TC_8

## Test Case Reference

[Test Case 8 - Navigation State Persistence](../test-cases/tc_8_-_navigation_state_persistence.md)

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

- Clicking back navigation:
  - Email and name fields are cleared.
  - Birthday field value is retained.
- Behavior inconsistent with expected UX (All fields should either persist or all fields should be cleared consistently).

## Status

Fail

Reason:
Partial field persistence causes UX inconsistency.

## Linked Bugs

[Bug Report 5 - Navigation Field Persistence Partial](../bug-reports/br_5_-_navigation_field_persistence_partial.md)

## Comments

Status Fail: UX issue

Observation: Partial field persistence causes inconsistent UX. Email and name fields are cleared while birthday persists. All fields should either persist or clear consistently.
