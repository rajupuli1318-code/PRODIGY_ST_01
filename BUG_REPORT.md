# Bug Report

## Project Information

- **Project Name:** Calculator Application
- **Application URL:** https://dunizb.github.io/sCalc/
- **Testing Type:** Manual Testing
- **Total Confirmed Bugs:** 1

---

## Bug ID: BUG_CAL_001

**Bug Title:** Calculator displays Infinity when dividing by zero

- **Related Test Case:** TC_CAL_019
- **Module:** Division
- **Severity:** Medium
- **Priority:** High
- **Status:** Open

### Preconditions

Calculator application is open.

### Steps to Reproduce

1. Enter 10.
2. Click the division (÷) button.
3. Enter 0.
4. Click the equals (=) button.

### Expected Result

The calculator should display an appropriate error message when dividing by zero.

### Actual Result

The calculator displays Infinity.

### Bug Description

When the user divides a number by zero, the calculator displays Infinity instead of an appropriate error message.

### Test Evidence

- Test Case ID: TC_CAL_019
- Expected Result: Error message
- Actual Result: Infinity
- Test Status: FAIL

---

## Bug Summary

One confirmed defect was identified during manual testing.

The division-by-zero functionality requires investigation and correction.

**Overall Status:** 1 Open Bug.
