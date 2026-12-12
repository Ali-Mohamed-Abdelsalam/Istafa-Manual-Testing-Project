# Istafa – Manual Testing Project

### Project Overview

This repository documents the manual QA testing performed on **Istafa**, a bilingual (English / Arabic) e-commerce website for luxury perfumes, with an owner dashboard for managing the store.

The project focused on evaluating the website's core functionality and user experience through structured test case design, manual execution, and bug reporting.

**Project Details**

| Information | Details |
|---|---|
| Website | [Istafa](https://istafa.com.co/) |
| Developed By | [Deviora Studio](https://deviorastudio.com/) |
| Tested By | Ali Mohamed Abdelsalam |
| Testing Type | Manual Testing |
| Date | December 2026 |

---

## 1. Testing Scope

The testing process covered the main website modules and user interactions to validate their functionality against expected behavior.

| Testing Area | Coverage |
|---|---|
| Navigation & Language | Header, footer and page links, WhatsApp links, 404 page, and the English / Arabic switch |
| Shop & Products | Search, filters, sorting, Quick view, sizes, prices, notes pyramid, sold out products, and "Notify me" |
| Bag & Checkout | Bag totals, checkout form validation, cash on delivery, and discount codes |
| Order Tracking | Tracking with valid and invalid order details |
| Customer Account | Registration, sign in, password reset, orders, addresses, favourites, and profile |
| Reviews & Contact | Product reviews and the contact form |
| Owner Dashboard | Products, orders, offers, customers, reviews, shipping, settings, team, analytics, and activity log |

---

## 2. Test Execution Summary

A total of **128 manual test cases** were documented and executed.

| Metric | Result |
|---|---:|
| Total Test Cases | 128 |
| Executed | 128 |
| Passed | 127 |
| Failed | 1 |
| Not Executed | 0 |
| Execution Rate | 100% |
| Pass Rate | 99.22% |
| Fail Rate | 0.78% |

**Overall Result:** 127 out of 128 test cases passed, while 1 case recorded a failure requiring further attention.

---

## 3. Bug Reporting & Key Findings

The testing process recorded **1 failed test case**, documented separately in the Bug Report with its screenshots in the Bug Evidence folder.

| Area | Failed Cases | Reported Finding |
|---|---:|---|
| Shop Filters & Sorting | 1 | The "Clear filters" button does not remove the chosen sorting, and there is no clear option when only a sort is chosen |

---

## 4. Retesting

After the reported bug was fixed, the test cases were executed again and documented in the Retest folder, with screenshots in the Retest Evidence folder.

| Bug ID | Test Case | First Run | Retest |
|---|---|---|---|
| BUG_001 | TC_031 | Fail | Pass |

**Retest Result:** 128 out of 128 test cases passed. The "Clear filters" button now removes all filters, including the chosen sorting.

---

## 5. Project Deliverables

The repository contains the following testing documents:

| Folder | Document | Description |
|---|---|---|
| Test-Cases | Test Cases (Excel) | Documented test scenarios, expected results, and execution status |
| Bug-Reports | Bug Report (Excel) | Reported failures, reproduction details, and testing observations |
| Bug-Evidence | Screenshots | Screenshots of the reported bug |
| Final-Report | Final QA Report (PDF) | Project overview, testing metrics, key findings, and final conclusion |
| Retest | Retest Test Cases (Excel) | Test cases executed again after the reported bug was fixed |
| Retest-Evidence | Screenshots | Screenshots of the retested case after the fix |

These documents provide a complete record of the manual testing activities performed during the project.

---

## 6. Testing Techniques & Tools

**Testing Techniques**
- Functional Testing
- UI Testing
- Input Validation Testing
- Positive & Negative Testing
- Test Case Design & Execution
- Bug Reporting
- Retesting

**Tools Used**
- Microsoft Excel – Test case management and bug documentation
- PDF – Final testing report

---

## 7. Conclusion

Manual testing was completed with **128 executed test cases**, achieving a **99.22% pass rate** and a **100% execution rate**.

The only recorded finding was in the "Clear filters" button on the Shop page. After the fix, the retest passed and all **128 test cases passed (100%)**. All recorded findings and execution results are documented in the attached testing deliverables.

---

### Tested By

**Ali Mohamed Abdelsalam**

Junior Software Tester | CS & AI Student – Helwan University

[LinkedIn](https://www.linkedin.com/in/ali-mohamed-abdelsalam/) | [GitHub](https://github.com/Ali-Mohamed-Abdelsalam)

*December 2026*
