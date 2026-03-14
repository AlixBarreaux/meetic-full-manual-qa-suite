# Test Case 1

## ID

TC_1

## Description

Verify that the registration flow accepts valid user input and allows the user to complete the registration process from homepage to account creation.

## Preconditions

- User is not logged in.
- User is on the homepage.

## Test Steps

1. Fill the initial form:
    - Select field "A qui vous intéressez-vous":
    Select option `Je suis une femme et je cherche un homme`

    - Age range fields: Keep default values from `35` to `50`

    - City field: Type `paris` and select `Paris, Île de France` from dropdown

2. Click button "Voir les célibataires" to proceed to registration steps.

3. Birthday Step: Enter `01/01/1995` and click "Continuer"

4. Name step: Enter `Celia` and click "Continuer"

5. Email step: Enter `celiaqatestexample1995@outlook.com` and click "Continuer"

6. Password step: Enter `Celia1995` and click "Continuer"

7. Invites and Offers step: Click "Accepter". (Primary button)

8. Finish Registration step: Check the first two required checkboxes:
    - "Je certifie avoir plus de 18 ans et accepter les Conditions générales. Consultez notre Politique de confidentialité, notre Politique en matière de cookies et nos Conditions relatives à la visibilité des profils pour savoir comment nous traitons vos données."

    - "Je consens au traitement de mes données sensibles et à l'utilisation de Filtres de messages sécurisés par Meetic à des fins de prestation de services."

    And the third checkbox (Promotional emails) which is optional:

    "Je souhaite recevoir par e-mail des offres promotionnelles relatives à des produits ou services fournis par des partenaires de Meetic SAS. Nos partenaires. Vous pouvez vous désinscrire à tout moment dans vos paramètres."

9. Click "Créer mon compte gratuit" to finish registration.

## Test Data

- Gender preference: `Je suis une femme et je cherche un homme`
- Age range from: `35`
- Age range to: `50`
- City (Typed by user): `paris`
- City (Autocompletion suggestion): `Paris, Île de France`
- Birthdate: `01/01/1995`
- Name: `Celia`
- Email: `celiaqatestexample1995@outlook.com`
- Password: `Celia1995`

## Expected Result

- Each step accepts the input and allows progression to the next step.

- Required checkboxes are validated correctly, optional promotional checkbox does not block progression before it's checked.

- No validation errors are triggered when all inputs are valid.

- The system creates the account successfully after the final step.

## Post Condition

User is successfully registered and account is created.

## Notes

Covers the happy path only, does not test invalid inputs or edge cases.

## Project Name

Meetic Web App

## Module Name

User Registration

## Reference Documents

[Exploratory Test Plan 1  - Registration Exploration](../exploratory-test-plans/etp_1_-_registration_exploration.md)

## Created By

Alix Barreaux

## Date of Creation

2026/03/12

## Reviewed By

N/A

## Date of Review

N/A
