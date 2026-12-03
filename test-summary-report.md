# Test Summary Report: SauceDemo

Prepared by: Syed Mohammad Noman
Date: 2026-12-03
Environment: Google Chrome (desktop)

## 1. Overview
I tested the demo online store SauceDemo by hand. I covered login, logout, products, cart, checkout and the special demo users.

## 2. Results
| | Count |
|---|---|
| Total test cases | 35 |
| Passed | 31 |
| Failed | 4 |
| Blocked or not run | 0 |

## 3. Results by module
| Module | Total | Passed | Failed |
|---|---|---|---|
| Login | 9 | 9 | 0 |
| Logout | 2 | 2 | 0 |
| Products | 6 | 6 | 0 |
| Cart | 6 | 6 | 0 |
| Checkout | 7 | 7 | 0 |
| Special users | 4 | 0 | 4 |
| Usability | 1 | 1 | 0 |

## 4. Bugs found
| Bug ID | Title | Severity | Status |
|---|---|---|---|
| [BUG-001](bug-reports/BUG-001.md) | All products show the same wrong image for problem_user | Minor | Open |
| [BUG-002](bug-reports/BUG-002.md) | Add to cart and Remove do not work properly for problem_user | Major | Open |
| [BUG-003](bug-reports/BUG-003.md) | First Name gets cleared when typing in Last Name for problem_user | Major | Open |
| [BUG-004](bug-reports/BUG-004.md) | Login takes about 5 seconds for performance_glitch_user | Minor | Open |

## 5. What I noticed
- Everything I tested with `standard_user` worked well. This includes login, sorting, cart and checkout, and the order total was correct.
- All four failures came from `problem_user` and `performance_glitch_user`. These demo accounts are made to show faulty behaviour, so I expected problems here.
- The two most serious problems are BUG-002 and BUG-003. If they happened to a real customer, the customer could not add products properly or fill in the checkout form.

## 6. Conclusion
The main shopping flow is stable for a normal user. The bugs I found are all tied to the special demo accounts. If I had more time, I would test more values in the checkout fields (very long text, special characters) and try other browsers.
