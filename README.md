# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Brennan Gonnermann

## GitHub Repository URL
Pending publication.

# Commit 1: Initial Commit

## What did you include in this commit?
The original BuggyProgram.java, three supplied JUnit test classes, the Maven configuration, and the README template.

## What was the purpose of this commit?
It recorded a clean baseline before any fixes.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
Both testGrades and testEdges failed.

## What was the issue in the code?
The Exceeds and Meets labels were reversed. Strict greater-than comparisons put scores of 90 and 80 in the wrong categories.

## What change did you make to fix it?
I checked for a score of at least 90 first, then a score of at least 80, and returned Does Not Meet for lower scores.

## How did the tests help guide your fix?
The tests showed the expected labels and pinpointed the inclusive boundaries at 80 and 90.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
testSumEvenNumbers, testOddNumbers, and testEmpty all threw ArrayIndexOutOfBoundsException.

## What was the issue in the code?
The loop tried to read values[values.length], and the sum started at 1.

## What change did you make to fix it?
I changed the loop condition to i < values.length and started the sum at zero.

## How did the tests help guide your fix?
The empty test exposed the invalid index quickly. The odd-only and mixed tests confirmed that the sum starts at zero and includes only even numbers.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
testSumRangeReverseOrder expected 15 for the range from 5 to 1. The method returned 0.

## What was the issue in the code?
The loop started at the first argument, so it never ran when the first argument was larger.

## What change did you make to fix it?
I calculated the lower and upper bounds, summed from the lower bound up to the upper bound, and added the upper bound once at the end.

## How did the tests help guide your fix?
The tests checked reversed, ascending, and single-value ranges. Together they confirmed that both endpoints count.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-
