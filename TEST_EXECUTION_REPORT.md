# Test Execution Report

## 1. Project Information

- **Project Name:** Calculator Application Testing
- **Application URL:** https://dunizb.github.io/sCalc/
- **Testing Type:** Manual Testing
- **Total Test Cases:** 30
- **Testing Status:** Completed

## 2. Test Execution Summary

| Description | Count |
|---|---:|
| Total Test Cases | 30 |
| Passed | 28 |
| Failed | 1 |
| Blocked | 1 |
| Not Executed | 0 |

## 3. Test Execution Results

| Test Case ID | Expected Result | Actual Result | Status |
|---|---|---|---|
| TC_CAL_001 | 8 | 8 | PASS |
| TC_CAL_002 | 30 | 30 | PASS |
| TC_CAL_003 | 15 | 15 | PASS |
| TC_CAL_004 | 6 | 6 | PASS |
| TC_CAL_005 | 3000 | 3000 | PASS |
| TC_CAL_006 | 5 | 5 | PASS |
| TC_CAL_007 | 0 | 0 | PASS |
| TC_CAL_008 | -5 | -5 | PASS |
| TC_CAL_009 | 6 | 6 | PASS |
| TC_CAL_010 | 25 | 25 | PASS |
| TC_CAL_011 | 20 | 20 | PASS |
| TC_CAL_012 | 0 | 0 | PASS |
| TC_CAL_013 | 5 | 5 | PASS |
| TC_CAL_014 | 10000 | 10000 | PASS |
| TC_CAL_015 | 25 | 25 | PASS |
| TC_CAL_016 | 4 | 4 | PASS |
| TC_CAL_017 | 2.5 | 2.5 | PASS |
| TC_CAL_018 | 0 | 0 | PASS |
| TC_CAL_019 | Error message | Infinity | FAIL |
| TC_CAL_020 | 100 | 100 | PASS |
| TC_CAL_021 | 2.5 | 2.5 | PASS |
| TC_CAL_022 | 3.3 | 3.3 | PASS |
| TC_CAL_023 | 3 | 3 | PASS |
| TC_CAL_024 | 2.75 | 2.75 | PASS |
| TC_CAL_025 | 0 | 0 | PASS |
| TC_CAL_026 | 10 | Not Verified | BLOCKED |
| TC_CAL_027 | 0 | 0 | PASS |
| TC_CAL_028 | 123 | 123 | PASS |
| TC_CAL_029 | 15 | 15 | PASS |
| TC_CAL_030 | 0 | 0 | PASS |

## 4. Failed and Blocked Test Cases

### TC_CAL_019 – Division by Zero

- **Test Scenario:** Divide 10 by 0.
- **Expected Result:** Appropriate error message.
- **Actual Result:** Infinity.
- **Status:** FAIL.

### TC_CAL_026 – Negative Number Input (BLOCKED)

- **Test Case ID:** TC_CAL_026

- **Test Scenario:** Multiplication of two negative numbers

- **Test Data:** -5 × -2

- **Expected Result:** Calculator should display 10.

- **Actual Result:** Not Verified – Unable to enter two negative operands independently using the available calculator controls.

- **Status:** BLOCKED

- **Reason:** The calculator interface does not provide a clearly identified sign-change or parentheses control to enter two negative operands independently.

## 5. Testing Conclusion

A total of 30 test cases were executed.

- 28 test cases passed.
- 1 test case failed.
- 1 test case was blocked.

The calculator performed as expected in most tested scenarios.

Division by zero requires further investigation because the calculator displays Infinity.

Testing of multiplication involving two negative numbers was blocked due to input limitations.

Overall Result: Testing Completed with 1 Failed and 1 Blocked Test Case.
