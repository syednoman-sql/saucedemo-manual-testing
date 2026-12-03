# Test Plan: SauceDemo

## 1. About this document
This is the plan for the manual testing I did on SauceDemo, a public demo online store. I did it as a practice project.

## 2. What I am testing
- Name: Swag Labs (SauceDemo)
- URL: https://www.saucedemo.com
- Type: Web application

## 3. Scope
**In scope**
- Login and logout
- Product list, sorting and product details
- Cart (add, remove, view)
- Checkout (information, overview and finishing the order)
- The special demo users `problem_user` and `performance_glitch_user`

**Out of scope**
- Automation testing
- Load and security testing
- Mobile app testing

## 4. Types of testing
- Functional testing
- Negative testing (wrong or empty input)
- Field validation checks
- A basic usability check (resizing the browser window)

## 5. Test environment
| Item | Details |
|---|---|
| Browser | Google Chrome (desktop) |
| Test users | standard_user, locked_out_user, problem_user, performance_glitch_user |
| Password | The shared password shown on the login page |

## 6. How I tested
1. Look at the application and list its features.
2. Write test cases for every feature, both positive and negative.
3. Run each test case and write down the actual result.
4. Mark the case Pass or Fail.
5. Take a screenshot and write a bug report for every failed case.
6. Write a short summary report at the end.

## 7. When testing is done
Testing is done when all 35 test cases are run, every failure has a bug report, and the summary report is written.

## 8. Bug severity
| Severity | Meaning |
|---|---|
| Critical | The app cannot be used or an order cannot be placed |
| Major | An important feature does not work correctly |
| Minor | A small problem, the user can still continue |
| Trivial | Looks or wording problem only |

## 9. What I deliver
Test plan, test cases, bug reports and a test summary report.
