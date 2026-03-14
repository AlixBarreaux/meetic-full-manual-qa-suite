# Test Approach

This project applies a structured manual QA approach to test the **Meetic Web App registration flow**.

The objective was to simulate a realistic QA workflow by combining exploratory testing with formal test documentation and defect reporting.

## Testing Methodology

The testing process followed several stages:

1. **Test Planning**

    A test plan was created to define the scope of testing, identify the registration module as the primary target, and outline the main validation and usability areas to investigate.

2. **Exploratory Testing**

    Exploratory testing sessions were performed first to understand the behavior of the registration flow and identify potential risk areas.

    These sessions helped uncover early defects and informed the design of more structured test cases.

3. **Test Case Design**

    Based on observations from exploratory testing, formal test cases were created to verify:

    - Valid registration inputs
    - Input validation rules
    - Character restrictions
    - Name length boundaries
    - Form navigation behavior
    - State persistence when navigating through the registration steps

4. **Test Execution**

    Each test case was executed and documented through dedicated execution reports, capturing the observed system behavior and test results.

5. **Defect Reporting**

    Defects discovered during testing were documented using structured bug reports including:

    - Reproduction steps
    - Expected and actual results
    - Environment information
    - Reproducibility
    - Video evidence

6. **Traceability**

    A traceability matrix was maintained to map relationships between:

    - Test cases
    - Test executions
    - Identified defects

    This ensures visibility between testing activities and discovered issues.

## Outcome

The testing process identified **5 reproducible defects** affecting validation logic, UI behavior, and form state persistence within the registration flow.

The documentation produced in this project reflects common QA practices used in professional testing environments.
