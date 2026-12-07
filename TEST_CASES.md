# Calculator Application – Test Cases

## 1. Test Case Information

| Field | Details |
|---|---|
| Project Name | Calculator Application Testing |
| Module | Basic Calculator |
| Testing Type | Manual Testing |
| Total Test Cases | 30 |
| Test Case Status | Executed – 28 Passed, 1 Failed, 1 Blocked |

## 2. Test Design Techniques

| Test Design Technique | Purpose |
|---|---|
| Positive Testing | Verify valid calculator inputs. |
| Negative Testing | Verify invalid inputs and error handling. |
| Boundary Value Analysis | Verify zero, large numbers and decimal values. |

## 3. Test Cases

### Test Case ID: TC_CAL_001

**Description:** Verify addition of two positive integers.

**Steps:** Enter `2 + 3` → Press `=`

**Expected Result:** `5`

**Actual Result:** 5

**Status:** PASS

---

### Test Case ID: TC_CAL_002

**Description:** Verify addition of two different positive numbers.

**Steps:** Enter `10 + 20` → Press `=`

**Expected Result:** `30`

**Actual Result:** 30

**Status:** PASS

---

### Test Case ID: TC_CAL_003

**Description:** Verify addition with zero.

**Steps:** Enter `15 + 0` → Press `=`

**Expected Result:** `15`

**Actual Result:** 15

**Status:** PASS

---

### Test Case ID: TC_CAL_004

**Description:** Verify addition of decimal numbers.

**Steps:** Enter `2.5 + 3.5` → Press `=`

**Expected Result:** `6`

**Actual Result:** 6

**Status:** PASS

---

### Test Case ID: TC_CAL_005

**Description:** Verify addition of large numbers.

**Steps:** Enter `1000 + 2000` → Press `=`

**Expected Result:** `3000`

**Actual Result:** 3000

**Status:** PASS

---

### Test Case ID: TC_CAL_006

**Description:** Verify subtraction of two positive numbers.

**Steps:** Enter `10 - 5` → Press `=`

**Expected Result:** `5`

**Actual Result:** 5

**Status:** PASS

---

### Test Case ID: TC_CAL_007

**Description:** Verify subtraction resulting in zero.

**Steps:** Enter `10 - 10` → Press `=`

**Expected Result:** `0`

**Actual Result:** 0

**Status:** PASS

---

### Test Case ID: TC_CAL_008

**Description:** Verify subtraction resulting in a negative number.

**Steps:** Enter `5 - 10` → Press `=`

**Expected Result:** `-5`

**Actual Result:** -5

**Status:** PASS

---

### Test Case ID: TC_CAL_009

**Description:** Verify subtraction of decimal numbers.

**Steps:** Enter `8.5 - 2.5` → Press `=`

**Expected Result:** `6`

**Actual Result:** 6

**Status:** PASS

---

### Test Case ID: TC_CAL_010

**Description:** Verify subtraction with zero.

**Steps:** Enter `25 - 0` → Press `=`

**Expected Result:** `25`

**Actual Result:** 25

**Status:** PASS

---

### Test Case ID: TC_CAL_011

**Description:** Verify multiplication of two positive numbers.

**Steps:** Enter `5 × 4` → Press `=`

**Expected Result:** `20`

**Actual Result:** 20

**Status:** PASS

---

### Test Case ID: TC_CAL_012

**Description:** Verify multiplication with zero.

**Steps:** Enter `10 × 0` → Press `=`

**Expected Result:** `0`

**Actual Result:** 0

**Status:** PASS

---

### Test Case ID: TC_CAL_013

**Description:** Verify multiplication of decimal numbers.

**Steps:** Enter `2.5 × 2` → Press `=`

**Expected Result:** `5`

**Actual Result:** 5

**Status:** PASS

---

### Test Case ID: TC_CAL_014

**Description:** Verify multiplication of large numbers.

**Steps:** Enter `100 × 100` → Press `=`

**Expected Result:** `10000`

**Actual Result:** 10000

**Status:** PASS

---

### Test Case ID: TC_CAL_015

**Description:** Verify multiplication by one.

**Steps:** Enter `25 × 1` → Press `=`

**Expected Result:** `25`

**Actual Result:** 25

**Status:** PASS

---

### Test Case ID: TC_CAL_016

**Description:** Verify division of two positive numbers.

**Steps:** Enter `20 ÷ 5` → Press `=`

**Expected Result:** `4`

**Actual Result:** 4

**Status:** PASS

---

### Test Case ID: TC_CAL_017

**Description:** Verify division resulting in a decimal number.

**Steps:** Enter `10 ÷ 4` → Press `=`

**Expected Result:** `2.5`

**Actual Result:** 2.5

**Status:** PASS

---

### Test Case ID: TC_CAL_018

**Description:** Verify division with zero as dividend.

**Steps:** Enter `0 ÷ 5` → Press `=`

**Expected Result:** `0`

**Actual Result:** 0

**Status:** PASS

---

### Test Case ID: TC_CAL_019

**Description:** Verify division by zero.

**Steps:** Enter `10 ÷ 0` → Press `=`

**Expected Result:** Calculator should display an appropriate error message or handle division by zero safely.

**Actual Result:** Infinity

**Status:** FAIL

---

### Test Case ID: TC_CAL_020

**Description:** Verify division of large numbers.

**Steps:** Enter `1000 ÷ 10` → Press `=`

**Expected Result:** `100`

**Actual Result:** 100

**Status:** PASS

---

### Test Case ID: TC_CAL_021

**Description:** Verify calculation with decimal addition.

**Steps:** Enter `1.2 + 1.3` → Press `=`

**Expected Result:** `2.5`

**Actual Result:** 2.5

**Status:** PASS

---

### Test Case ID: TC_CAL_022

**Description:** Verify calculation with decimal subtraction.

**Steps:** Enter `5.5 - 2.2` → Press `=`

**Expected Result:** `3.3`

**Actual Result:** 3.3

**Status:** PASS

---

### Test Case ID: TC_CAL_023

**Description:** Verify calculation with decimal multiplication.

**Steps:** Enter `1.5 × 2` → Press `=`

**Expected Result:** `3`

**Actual Result:** 3

**Status:** PASS

---

### Test Case ID: TC_CAL_024

**Description:** Verify calculation with decimal division.

**Steps:** Enter `5.5 ÷ 2` → Press `=`

**Expected Result:** `2.75`

**Actual Result:** 2.75

**Status:** PASS

---

### Test Case ID: TC_CAL_025

**Description:** Verify addition of zero and zero.

**Steps:** Enter `0 + 0` → Press `=`

**Expected Result:** `0`

**Actual Result:** 0

**Status:** PASS

---

### Test Case ID: TC_CAL_026

**Description:** Verify multiplication of two negative numbers.

**Steps:** Enter `-5 × -2` → Press `=`

**Expected Result:** `10`

**Actual Result:** Not Verified – unable to enter two negative operands independently

**Status:** BLOCKED

---

### Test Case ID: TC_CAL_027

**Description:** Verify Clear (C) button functionality.

**Steps:** Enter `123` → Press `C`

**Expected Result:** Calculator display should be cleared.

**Actual Result:** Display reset to 0

**Status:** PASS

---

### Test Case ID: TC_CAL_028

**Description:** Verify Backspace button functionality.

**Steps:** Enter `1234` → Press Backspace once.

**Expected Result:** The display should show `123`.

**Actual Result:** Last digit removed; display showed 123

**Status:** PASS

---

### Test Case ID: TC_CAL_029

**Description:** Verify repeated addition calculation.

**Steps:** Enter `5 + 5` → Press `=` → Press `+` → Enter `5` → Press `=`

**Expected Result:** `15`

**Actual Result:** 15

**Status:** PASS

---

### Test Case ID: TC_CAL_030

**Description:** Verify calculator handles empty input.

**Steps:** Clear the calculator → Press `=`

**Expected Result:** Calculator should not crash or display an incorrect result.

**Actual Result:** 0

**Status:** PASS
