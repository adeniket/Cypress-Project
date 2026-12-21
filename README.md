# Cypress Banking & Login Automation (POM)

End-to-end UI test automation project built with **Cypress 14**, **JavaScript**, the **Page Object Model (POM)**, and externalized **JSON fixtures** covering authentication flows and an ATM simulator workflow.

---

## Test Architecture

```text
Cypress-Project/
├── .github/workflows/cypress.yml   # Automated CI execution via GitHub Actions
├── cypress.config.js               # Cypress configuration
├── package.json                    # Scripts: npm test / npm run test:open
└── cypress/
    ├── e2e/
    │   ├── spec.cy.js              # Positive & negative login scenarios
    │   └── ATMSimulator.cy.js      # ATM Simulator launch & workflow tests
    ├── support/
    │   ├── page/loginPage.js       # Page Object Model for login interactions
    │   ├── commands.js             # Custom Cypress commands
    │   └── e2e.js
    └── fixtures/
        ├── ElementLocator.json     # Centralized element selectors
        └── loginData.json          # Valid and invalid test credentials
```

---

## Positive & Negative Test Scenarios

| Spec File | Positive Scenarios | Negative Scenarios |
| :--- | :--- | :--- |
| `spec.cy.js` | `Verify user login successfully` — authenticates with valid fixture credentials via `loginPage.js`. | `Verify user cannot login using invalid credentials` — asserts login rejection with invalid credentials. |
| `ATMSimulator.cy.js` | `Launch ATM Simulator` — navigates to and validates the ATM Simulator application. | — |

---

## Running Tests Locally

```bash
npm ci
npm test              # Headless Cypress execution
npm run test:open     # Interactive Cypress Test Runner
```

---

## Automated Execution & Artifacts

- **CI Pipeline:** `.github/workflows/cypress.yml` runs on every `push` and `pull_request` to `main`/`master` on `ubuntu-latest`.
- **Artifacts:** Captures and uploads failure screenshots (`cypress/screenshots/`) and test videos (`cypress/videos/`) automatically on CI runs.
