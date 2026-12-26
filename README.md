<<<<<<< HEAD
SauceDemo Functional Testing Project
Scripted functional testing of the SauceDemo e-commerce application, covering requirement analysis, test design, execution, defect reporting and traceability.
Overview
This project tests the main workflows of SauceDemo, a practice e-commerce site: login, product catalog, cart, checkout and navigation. It follows the Software Testing Life Cycle (STLC) from requirements through to the execution summary.
Contents of the Workbook
The file SauceDemo_Test_Cases.xlsx has seven sheets:
• Requirements: 13 requirements (REQ-001 to REQ-013) across Login, Product Catalog, Cart, Checkout, Navigation, Security, Compatibility and Usability.
• Test Data: user personas (standard, locked out, problem, performance glitch, error and visual users), product prices and checkout inputs.
• Product Data: the baseline for the 6 products, with price, 8% tax and total.
• Test Cases: 37 test cases (TC_001 to TC_037) with steps, expected and actual results, priority, status and execution date.
• RTM: the Requirement Traceability Matrix linking each requirement to its test cases and pass rate.
• Execution Summary: overall metrics, module-wise breakdown and bug severity breakdown.
• Bugs: 7 defects (BUG-001 to BUG-007) with steps to reproduce, severity, priority and status.
Scope
In scope: valid and invalid login, product display and sorting, add and remove cart items, checkout validation, tax calculation, order completion, sidebar menu, logout, direct URL access, and error message readability.
Not yet covered: cross-browser and mobile testing (TC_034 is Not Run).
Test Approach
1.  Analyze requirements and set priorities.
2.  Design test cases and prepare test data.
3.  Map test cases to requirements in the RTM.
4.  Execute tests manually in Chrome on Windows 11.
5.  Log defects with steps, expected result and actual result.
6.  Summarize results and metrics.
Environment
• Application: SauceDemo web application
• Browser: Chrome on Windows 11
• Approach: manual, scripted test cases
• Test period: 14 to 16 December 2026
Results
• Total test cases: 37
• Executed: 36
• Passed: 29
• Failed: 7
• Not Run: 1
• Execution pass rate: 80.6%
• Defects found: 7, all open
Defects Found
• BUG-001 (High): all product images show the same broken thumbnail for problem_user.
• BUG-002 (Medium): cart icon and prices are misaligned for visual_user.
• BUG-003 (Medium): the sort dropdown does not reorder items for problem_user.
• BUG-004 (High): the Remove button does nothing on the inventory page for problem_user.
• BUG-005 (Critical): the Last Name field rejects input and throws a TypeError for error_user.
• BUG-006 (Critical): the Finish button does not complete the order for error_user.
• BUG-007 (Medium): checkout can be started with an empty cart.
Known Issues in the Workbook
• The Open Bugs formula in the Execution Summary stops at row 7, so it shows 6 instead of 7.
• The Medium severity counts in the Execution Summary are typed in, not calculated.
• TC_033 has a missing URL in its steps.
How to Use
1.  Open the workbook and start with the Requirements sheet.
2.  Check the Test Cases sheet for steps and expected results.
3.  Use the RTM to see which requirement each test covers.
4.  Review the Bugs sheet and the Execution Summary for results.
Key Learnings
Testing the same flows with different user types showed that a feature working for one user does not mean it works for all. The RTM made coverage gaps easy to see.
Author
Raviteja Bole (LinkedIn)
=======
# SauceDemo-Functional-Testing
>>>>>>> 2ac9a28850f8ccd62003ec0983166dcafe601c8d
