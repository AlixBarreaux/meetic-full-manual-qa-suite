# Bug Summary – Meetic Full Manual QA Suite

This document provides an overview of all identified bugs in the Meetic Web Application registration process, linked to their detailed **bug reports** and relevant **test cases**.

| Bug ID | Title | Severity | Priority | Test Case(s) | Status | Notes |
| ------ | ----- | -------- | -------- | ------------ | ------ | ----- |
| [BR_1](./bug-reports/br_1_-_underage_validation_persists.md) | Birthdate validation error persists after correcting invalid date | High | High | [TC_8](./test-cases/tc_8_-_navigation_state_persistence.md) | Open | Possible client side memory persistence issue. Error message persists after restart. |
| [BR_2](./bug-reports/br_2_-_input_value_overflow.md) | Extremely long first name input value entered not capped | Medium | High | [TC_7](./test-cases/tc_7_-_name_length_validation.md) | Open | Input overflow can crash browser tab. Similar behavior may exist on other fields. |
| [BR_3](./bug-reports/br_3_-_birthday_button_invisible_on_reload.md) | Reloading page on birthday step hides "Continuer" button | Minor | Low | [TC_2](./test-cases/tc_2_-_birthdate_field_validation.md) | Open | UX / Functional issue: Button should remain visible but disabled on reload. |
| [BR_4](./bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md) | First letter capitalization validation triggers only after continue button | Minor | Low | [TC_3](./test-cases/tc_3_-_first_letter_uppercase_validation.md) | Open | Inconsistent validation timing. Other rules validated immediately while typing. |
| [BR_5](./bug-reports/br_5_-_navigation_field_persistence_partial.md) | Partial registration field persistence observed using browser back navigation | Medium | High | [TC_8](./test-cases/tc_8_-_navigation_state_persistence.md) | Open | Email and name fields cleared while birthday persists. Behavior should align with product design decision. |

---

## Notes

- **Bug IDs** link to the bug reports.  
- **Test Case IDs** link to the test cases that detect or expose the bug.  
- Status `Open` reflects that no fix has been applied yet. This summary may be updated once bugs are resolved.  
- This summary centralizes all bugs found during exploratory testing, test case execution, and documentation review.  
- This file is intended for quick reference by QA engineers, developers, and stakeholders.