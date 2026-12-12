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

A total of **128 manual test cases** were documented and executed. One bug was found in the first run. After it was fixed, all test cases were executed again.

| Metric | First Run | After Retest |
|---|---:|---:|
| Total Test Cases | 128 | 128 |
| Executed | 128 | 128 |
| Passed | 127 | **128** |
| Failed | 1 | **0** |
| Not Executed | 0 | 0 |
| Execution Rate | 100% | 100% |
| Pass Rate | 99.22% | **100%** |
| Fail Rate | 0.78% | **0%** |

**Overall Result:** The first run found 1 bug (127 of 128 passed). The bug was fixed, and after the retest **all 128 test cases passed, giving a 100% pass rate**.

---

## 3. Bug Reporting & Key Findings

The testing process recorded **1 failed test case**, documented separately in the Bug Report with its screenshots in the Bug Evidence folder.

| Bug ID | Area | Reported Finding | Status |
|---|---|---|---|
| BUG_001 | Shop Filters & Sorting | The "Clear filters" button does not remove the chosen sorting, and there is no clear option when only a sort is chosen | ✅ Fixed |

---

## 4. Retesting

After the development team fixed BUG_001, all 128 test cases were executed again to confirm the fix and make sure nothing else broke. The results are in the Retest folder, the screenshots are in the Retest Evidence folder, and the summary is in the Retest Report (PDF).

| Bug ID | Test Case | First Run | Retest |
|---|---|---|---|
| BUG_001 | TC_031 | Fail | Pass |

**Retest Result:** The bug is fixed. The "Clear filters" button now removes all filters, including the chosen sorting. **128 out of 128 test cases passed (100%)**, with no open bugs.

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
| Retest-Report | Retest Report (PDF) | Retest summary: the fixed bug, first run vs retest results, and the 100% final pass rate |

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
- PDF – Final testing report and retest report

---

## 7. Conclusion

Manual testing was completed with **128 executed test cases** and a **100% execution rate**.

The first run found **1 bug** in the "Clear filters" button on the Shop page (99.22% pass rate). The bug was reported, **fixed by the development team, and confirmed in the retest**. The final result is **128 of 128 test cases passed: a 100% pass rate with no open bugs**. All findings and results are documented in the attached testing deliverables.

---

### Tested By

**Ali Mohamed Abdelsalam**

Junior Software Tester | CS & AI Student – Helwan University

[LinkedIn](https://www.linkedin.com/in/ali-mohamed-abdelsalam/) | [GitHub](https://github.com/Ali-Mohamed-Abdelsalam)

*December 2026*
