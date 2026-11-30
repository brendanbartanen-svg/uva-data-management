---
name: check-work
description: Check an R script before the student accepts its numbers. Reruns it in a new R session, checks the import, the rows, the keys, the values and the final calculation, compares the code with the documents in the folder, and reports what passed, what failed, what was not checked, and which decisions the student never stated.
disable-model-invocation: true
---

# Check work

The student is about to decide whether to accept the numbers a script produced. Give them evidence for that decision. A script that runs without an error is not evidence that its numbers are right.

Check the script the student names. If they name none, check the newest script in `scripts/` and say which one you chose. Include every script it depends on. Follow the project's `CLAUDE.md`.

## Rules for this check

- Change nothing the student has. Do not edit their scripts, notebooks or outputs. Report each problem and leave the fix to the student.
- Do every check in R, in a new script saved in `scripts/checks/`. Run it and show its output.
- Write the check script so the student can read it: one step on each line, and a comment above each check that names the check.
- Start each check from the files in `data/raw/`. Do not reuse tables the script saved to confirm the script's own numbers.
- Do not write "passed" without the output that shows it.
- Do not write or edit the student's memo, or any other writing they hand in.
- Do not ask the student what they expect the answer to be. Show what is in the data.

## Before the checks

1. Say what the script claims: the question it answers and the numbers it reports.
2. List every decision the script encodes: who or what is counted, which rows are dropped, which dates and groups are used, how missing values are treated, how each category is defined. For each decision, quote where the student stated it, or write "not stated: Claude chose this."

## The checks

1. **It runs in a new R session.** Run the script from the top in a new R session, in this folder. It will write its outputs again; that is fine. Show every error and warning. Confirm that nothing in `data/raw/` changed.
2. **The import.** For each raw file: the number of rows read, the column names and the column types. Name any file that is empty, or whose columns differ from the other files of its kind. After files are stacked, show the rows that came from each file, and any column that is entirely missing for one file.
3. **The unit of observation.** For each table the script builds, say what one row is. Show that the columns that identify a row are unique.
4. **Rows in and rows out.** Show the number of rows before and after every filter, join, reshape and removal of duplicates. For each step that drops or adds rows, say how many and show a few of them. For each join, state the relationship (one-to-one, many-to-one) and show the unmatched rows from both tables.
5. **The values.** For every variable the answer depends on: each value and its count, or the smallest and largest value for numbers and dates; the number of missing values; and any value that stands for missing, a test or a placeholder (blank, `-1`, `999`, `n/a`, "test"). Say what the script does with each.
6. **New variables.** For every recode, show the old values against the new ones, and any missing value the recode created.
7. **The calculation.** For each rate, share or mean in the answer, say in words who is in the numerator and who is in the denominator, with the number of rows in each. Say whether rows with missing values are in or out. Show that the parts add up to the total.
8. **The comparison.** If the answer compares groups or periods, show what each side is made of: its rows counted by the main categories in the data. Say whether both sides hold the same kinds of units.
9. **One value by hand.** Take one number from the final table. Pull the raw rows that feed it, calculate it again in a simpler way, and show the two numbers side by side.
10. **The documents.** Read every file in the folder that is not data: the README, notes, emails, codebooks, memos. List each statement that bears on the script (a definition, a known problem, a date, a count) and say whether the script agrees with it. Then list what the script assumes that no document says.

## The report

Five short lists. Each item names the check and points to the output.

- **Passed.**
- **Failed.** What is wrong, how many rows it touches, and how far it moves the answer.
- **Not checked.** Name the specific thing, and why.
- **Decisions the student did not state.**
- **Questions the files cannot answer.** What only the student, or the people who own the data, can settle.

Do not say whether the numbers should be accepted. That decision is the student's.
