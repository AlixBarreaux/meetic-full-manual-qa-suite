# Exploratory Test Plan 1

## ID

ETP_1

## Objective

Explore account registration on Meetic for unexpected behavior.

## Project

Meetic (Web App)

## Scope

Registration flow and associated frontend input fields.

## Test Ideas

- Play with all elements up to account validation.
- Use special international characters, emojis, or unusual characters.
- Try extremely long text strings.
- Leave fields empty and see what happens.
- Resize browser window to test responsiveness.
- Refresh the page (soft and hard) and use back/forward buttons to check persistence.
- Manipulate DOM with developer tools.
- Open multiple tabs to see if conflicting states appear.
- Keep and delete browsing data such as local storage during the process.

## Expected Outcome

- Account registration handles all edge cases gracefully
- UI doesn't break
- Validation works correctly, unexpected inputs are handled.

## Time Box

60 minutes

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

[Test Plan 1 - Account Registration](../test-plans/tp_1_-_account_registration.md)

## Tester

Alix Barreaux

## Date

2026/03/10
