# Traceability Matrix - Meetic Full Manual QA Suite

| Test Case ID | Test Case Description | Test Execution ID | Actual Result Summary | Status | Linked Bug(s) | Observation / Notes |
| -------------- | --------------------- | ----------------- | --------------------- | -------- | --------------- | ------------------- |
| [TC_1](../test-cases/tc_1_-_valid_registration_inputs.md) | Valid Registration Inputs | [TE_1](../test-executions/te_1_-_tc_1.md) | Registration flow completed successfully with all valid inputs. | Pass | None | Standard flow. No issues. |
| [TC_2](../test-cases/tc_2_-_birthdate_field_validation.md) | Birthdate Field Validation | [TE_2](../test-executions/te_2_-_tc_2.md) | Reloading page makes button invisible. Typing triggers validation. | Fail | [BR_3](../bug-reports/br_3_-_birthday_button_invisible_on_reload.md) | UX issue: button visibility inconsistent. Observation only. |
| [TC_3](../test-cases/tc_3_-_first_letter_uppercase_validation.md) | First Letter Uppercase Validation | [TE_3](../test-executions/te_3_-_tc_3.md) | Validation deferred until continue clicked. Lowercase accepted while typing. | Fail | [BR_4](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md) | Deferred validation. UX / Functional inconsistency. Observation only. |
| [TC_4](../test-cases/tc_4_-_valid_characters_input.md) | Valid Characters Input | [TE_4](../test-executions/te_4_-_tc_4.md) | Certain sequences (`--`, `''`) trigger errors only after continue clicked. | Fail | [BR_4](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md) | Deferred validation. Inconsistent immediate feedback. Observation only. |
| [TC_5](../test-cases/tc_5_-_invalid_characters_input.md) | Invalid Characters Input | [TE_5](../test-executions/te_5_-_tc_5.md) | Invalid inputs (Emojis, non Latin chars) trigger validation as expected. | Pass | [BR_4](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md) | Correct handling of invalid characters. |
| [TC_6](../test-cases/tc_6_-_invalid_character_position.md) | Invalid Character Position | [TE_6](../test-executions/te_6_-_tc_6.md) | Hyphen / apostrophe positioning validated immediately. Blocked if invalid. | Pass | [BR_4](../bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md) | Correct validation behavior. Deferred lowercase validation documented but not relevant here. |
| [TC_7](../test-cases/tc_7_-_name_length_validation.md) | Name Length Validation | [TE_7](../test-executions/te_7_-_tc_7.md) | Input allows > 20 chars. Triggers overflow UX issue. | Fail | [BR_2](../bug-reports/br_2_-_input_value_overflow.md) | UX issue: input not capped, observation only. |
| [TC_8](../test-cases/tc_8_-_navigation_state_persistence.md) | Navigation State Persistence | [TE_8](../test-executions/te_8_-_tc_8.md) | Partial persistence: email / name cleared, birthday retained. | Fail | [BR_5](../bug-reports/br_5_-_navigation_field_persistence_partial.md) | UX inconsistency. Partial field persistence observed. |

---

## Notes

- All **test executions** are linked to their corresponding **test cases**.  
- **Bug reports** are linked for observed issues.  
- Status `Fail` marks UX / Functional deviations, even if outside strict test case scope.  
- Observations such as **deferred validation** or **partial field persistence** are noted as behavior observations, not fixes.  
- Exploratory tests (`ETP`, `ETR`) informed test case design and bug identification but are not directly mapped here.  
- Test plan ([TP_1](../test-plans/tp_1_-_account_registration.md)) covers account registration. All test cases above fall under this plan.
