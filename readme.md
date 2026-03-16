# Meetic Full Manual QA Suite

![Meetic Full Manual QA Suite](assets/meetic_full_manual_qa_suite.svg)

Independent manual QA testing suite focused on the **Meetic web application registration flow.**

The goal of this project is to demonstrate a **structured manual QA workflow** by performing systematic testing and producing clear, professional QA documentation usable by developers and product teams.

## Scope

Tested module:

- User registration flow

Areas covered:

- Happy path registration
- Input validation
- Character validation
- Boundary conditions
- Browser navigation behavior
- UX / UI consistency

## Test Environment

Testing performed on:

- Browser: Brave (Chromium-based)
- Platform: Desktop
- OS: Linux Mint 21.3
- Screen Resolution: 1920×1080

Detailed specs can be found in other documents.

## Testing Process

The testing workflow followed a structured QA process:

1. Test planning
2. Exploratory testing
3. Test case design
4. Test execution
5. Bug reporting with reproduction steps and evidence
6. Traceability between test cases, executions, and defects

## Testing Approach

A detailed explanation of the testing methodology used in this project is available here:

[Testing Approach](./test_approach.md)

## QA Artifacts

[Test Plans](./test-plans/)

Exploratory Testing:

- [Exploratory Test Plan](./exploratory-test-plans/)
- [Exploratory Test Report](./exploratory-test-reports/)

[Test Cases](./test-cases/)

[Test Executions](./test-executions/)

[Bug Reports](./bug-reports/)

[Evidence (Videos)](./assets/videos/)

[Traceability Matrix](./matrices/)

[Bug Summary](./bug_summary.md)

## Key Findings

Testing identified **5 reproducible issues**, including:

- Input validation inconsistencies ([BR_4](./bug-reports/br_4_-_first_letter_uppercase_inconsistent_timing.md))
- Input length overflow behavior ([BR_2](./bug-reports/br_2_-_input_value_overflow.md))
- Button visibility issue after page reload ([BR_3](./bug-reports/br_3_-_birthday_button_invisible_on_reload.md))
- Underage validation persistence ([BR_1](./bug-reports/br_1_-_underage_validation_persists.md))
- Partial form state persistence when navigating backwards ([BR_5](./bug-reports/br_5_-_navigation_field_persistence_partial.md))

Detailed reproduction steps, environment information, and video evidence are available in the **[Bug Reports](./bug-reports/)** directory.

## Defect Demonstration

Demo of a reproducible defect discovered during testing (validation logic issue):

<video controls width="700">
    <source
        src="./assets/br_1_-_underage_validation_persists_-_shortened.mp4"
        type="video/mp4"
    >
</video>

The defect occurs when a valid birthdate is entered but the system incorrectly displays an "underage" validation error.

## Purpose of the Project

This project demonstrates the ability to:

- Perform **structured manual QA testing**
- Produce **clear and professional QA documentation**
- Identify and report **reproducible defects**
- Maintain **traceability between tests and bugs**

The workflow mirrors **documentation and defect reporting practices commonly used in professional QA environments.**
