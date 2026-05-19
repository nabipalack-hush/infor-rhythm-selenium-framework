# Infor Rhythm ERP Selenium Framework

End-to-end automated test suite for **Infor Rhythm** — an enterprise ERP/e-commerce platform. Uses a data-driven approach where test suites are configured entirely via Excel files, making it easy for non-technical stakeholders to control which tests run.

## Tech Stack
| Tool | Purpose |
|------|---------|
| Java | Core language |
| Selenium WebDriver | Browser automation |
| TestNG | Test runner & reporting |
| Apache POI | Excel read/write (data-driven) |
| Maven | Build & dependency management |
| ChromeDriver | Cross-browser execution |

## Modules Covered
- **Guest User** — browse and checkout without account
- **Registered User** — full authenticated user flows
- **Shopping Cart** — add/update/remove items
- **Mini Cart** — cart widget interactions
- **Standard Orders** — order placement and confirmation
- **Dashboard** — admin dashboard validation

## Data-Driven Design
Test execution is controlled by Excel suites in `runmodeConfigurationExcelSuites/`:
```
GustUser.xlsx
RegisteredUser.xlsx
ShoppingCart.xlsx
MiniCart.xlsx
StandardOrders.xlsx
```
Set a test row to `Y` to include it in the run — no code changes needed.

## Running Tests
```bash
mvn clean test
```

## Skills Demonstrated
- Enterprise ERP test automation
- Data-driven testing with Excel (Apache POI)
- Page Object Model architecture
- RunMode configuration pattern
