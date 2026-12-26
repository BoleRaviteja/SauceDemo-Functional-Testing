# SauceDemo Functional Testing Project

Scripted Functional Testing | Manual Testing | STLC | Defect Reporting | RTM

Scripted functional testing of the [SauceDemo](https://www.saucedemo.com/) e-commerce application, covering requirement analysis, test design, test execution, defect reporting, and requirement traceability.

## 1. Project Overview

This project validates the main workflows of the SauceDemo practice e-commerce application, including login, product catalog, shopping cart, checkout, and navigation.

The project follows the Software Testing Life Cycle (STLC), from requirement analysis through test execution and result reporting.

## 2. Contents of the Workbook

The Excel workbook `SauceDemo Test Cases (1).xlsx` contains seven worksheets:

| Sheet | Description |
|---|---|
| Requirements | 13 requirements (REQ-001 to REQ-013) covering major application modules. |
| Test Data | User personas, product prices, and checkout inputs. |
| Product Data | Baseline data for six products, including price, 8% tax, and total. |
| Test Cases | 37 functional test cases (TC_001 to TC_037), including steps, expected results, actual results, priority, status, and execution date. |
| RTM | Requirement Traceability Matrix linking requirements to test cases and pass rates. |
| Execution Summary | Overall execution metrics, module-wise breakdown, and defect severity breakdown. |
| Bugs | Seven defects (BUG-001 to BUG-007), including reproduction steps, severity, priority, and status. |

## 3. Testing Scope

### In Scope
- Valid and invalid login
- Product display and sorting
- Adding and removing products from the cart
- Checkout validation
- Tax calculation
- Order completion
- Sidebar navigation and logout
- Direct URL access
- Error message readability


## 4. Test Approach

1. Analyze requirements and assign priorities.
2. Design functional test cases and prepare test data.
3. Map test cases to requirements using the RTM.
4. Execute test cases manually using Chrome on Windows 11.
5. Report defects with reproduction steps, expected results, and actual results.
6. Prepare execution summaries and testing metrics.

## 5. Test Environment

| Parameter | Details |
|---|---|
| Application | SauceDemo |
| Application URL | https://www.saucedemo.com/ |
| Browser | Google Chrome |
| Operating System | Windows 11 |
| Testing Type | Manual Functional Testing |
| Test Approach | Scripted Test Cases |
| Test Period | 14–16 December 2026 |

## 6. Test Execution Results

| Metric | Result |
|---|---:|
| Total Test Cases | 37 |
| Executed | 36 |
| Passed | 29 |
| Failed | 7 |
| Not Run | 1 |
| Execution Pass Rate | 80.6% |
| Defects Identified | 7 |
| Open Defects | 7 |

Execution Pass Rate: (Passed Test Cases / Executed Test Cases) × 100

29 / 36 × 100 = 80.6%

## 7. Defects Identified

| Bug ID | Severity | Description |
|---|---|---|
| BUG-001 | High | Product images display the same broken thumbnail for problem_user. |
| BUG-002 | Medium | Cart icon and prices are misaligned for visual_user. |
| BUG-003 | Medium | Product sorting does not work correctly for problem_user. |
| BUG-004 | High | Remove button does not function on the inventory page for problem_user. |
| BUG-005 | Critical | Last Name field rejects input and throws a TypeError for error_user. |
| BUG-006 | Critical | Finish button does not complete the order for error_user. |
| BUG-007 | Medium | Checkout can be initiated with an empty cart. |

**Defect Status:** All seven defects are currently recorded as Open in the workbook.

## 8. Known Issues in the Workbook

- The Open Bugs formula in the Execution Summary stops at row 7, displaying 6 instead of 7.
- Medium severity counts in the Execution Summary are manually entered rather than formula-driven.
- TC_033 has a missing URL in its test steps.

## 9. How to Use This Project

1. Download and open the Excel workbook.
2. Start with the Requirements sheet to understand the testing scope.
3. Review the Test Cases sheet for test steps and expected results.
4. Refer to the RTM to understand requirement-to-test-case coverage.
5. Review the Bugs sheet for defect details.
6. Check the Execution Summary for overall testing results.

## 10. Key Learnings

- Testing different user personas helps identify user-specific application defects.
- A feature working correctly for one user does not guarantee it works for every user.
- Requirement Traceability Matrix (RTM) helps identify test coverage gaps.
- Structured defect reporting improves communication and issue tracking.
- Execution metrics provide visibility into application quality.
- Testing different application workflows helps identify functional issues before release.

## 11. Author

Raviteja Bole

- LinkedIn: [Raviteja Bole](https://www.linkedin.com/in/raviteja-bole/)
- GitHub: [SauceDemo Functional Testing Project](https://github.com/BoleRaviteja/SauceDemo-Functional-Testing)

---

This project was created to demonstrate practical functional testing, test documentation, defect reporting, and software testing life cycle (STLC) skills.