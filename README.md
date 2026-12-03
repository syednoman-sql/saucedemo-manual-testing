# SauceDemo Manual Testing

I tested the demo online store [SauceDemo](https://www.saucedemo.com) by hand. I wrote the test cases, ran them one by one, and reported the problems I found. I did this project to practice manual software testing.

## What I tested
- Login and logout, with valid, wrong and locked-out users
- Product list, sorting and product details
- Cart: adding, removing and viewing products
- Checkout: required fields, order total and order completion
- The special demo users `problem_user` and `performance_glitch_user`

## Results
- Test cases written: **35**
- Passed: **31**
- Failed: **4**
- Bugs reported: **4**

All four failed cases came from the special demo users, which are made to behave badly. The normal flow with `standard_user` (login, products, cart, checkout) worked as expected.

## What is in this repo
| File or folder | What it is |
|---|---|
| [`test-plan.md`](test-plan.md) | What I planned to test and how |
| [`test-cases.csv`](test-cases.csv) | All 35 test cases with steps, expected result, actual result and status |
| [`bug-reports/`](bug-reports/) | One file for each bug I found |
| [`screenshots/`](screenshots/) | Screenshots for the bugs |
| [`test-summary-report.md`](test-summary-report.md) | Final numbers and my conclusion |

## Bugs found
| ID | Title | Severity |
|---|---|---|
| [BUG-001](bug-reports/BUG-001.md) | All products show the same wrong image for problem_user | Minor |
| [BUG-002](bug-reports/BUG-002.md) | Add to cart and Remove do not work properly for problem_user | Major |
| [BUG-003](bug-reports/BUG-003.md) | First Name gets cleared when typing in Last Name for problem_user | Major |
| [BUG-004](bug-reports/BUG-004.md) | Login takes about 5 seconds for performance_glitch_user | Minor |

## Test case format
`ID | Module | Title | Priority | Precondition | Steps | Expected Result | Actual Result | Status`

## How I tested
I used Google Chrome on a desktop. I wrote the test cases in a spreadsheet, followed each step by hand, and noted what really happened. For every failed case I wrote a bug report, and I added a screenshot where it made sense.

## Tools
Google Chrome, Google Sheets, Git and GitHub

## Author
Syed Mohammad Noman
