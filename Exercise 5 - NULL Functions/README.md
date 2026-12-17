# Exercise 5: Advanced SQL – NULL Functions

## About this exercise
This exercise was about handling missing data. In real datasets, many fields are empty (`NULL`), and these can cause problems in calculations, counts and reports. I practised replacing `NULL` values with sensible defaults, finding them, and counting them.

I did it by hand on paper. For each of the 20 questions I wrote the query myself and drew the table I expected as the result, without running anything on a database. The questions used a range of small tables, such as employees, orders, students, products and bank accounts, so I had to look at which columns contained `NULL` values before choosing how to handle each one.

## What I practised
- Replacing `NULL` values with a default using `IFNULL()`, `ISNULL()` and `COALESCE()`
- Finding rows where a value is missing
- Counting rows with missing values
- Using `COALESCE()` to pick the first available value from several columns
- Using a calculation with a default value, such as working out a final price when a discount is missing
- Setting default text for missing values, such as "Unknown" or "Not Assigned"
- Matching my output columns to the expected column names

## My approach
1. I read each table first and noted which columns contained `NULL` values.
2. I decided which function suited the question and what the default value should be.
3. I wrote the query and worked out the result row by row.
4. I drew the output table with the exact column names listed for each question.
5. I scanned my completed work into a single PDF and uploaded it to GitHub.

## What I learned
- `NULL` doesn't mean zero or an empty text. It means the value is missing, so it needs special handling.
- `COALESCE()` is the most flexible of the three functions, because it accepts several values and returns the first one that isn't `NULL`.
- Replacing `NULL` with a default makes calculations work properly, for example when an empty discount would otherwise break a price calculation.
- The right default depends on the column. A missing number is often `0`, while missing text is better shown as a label like "Unknown".
- Counting missing values needs a different approach from replacing them.

## What's in this folder
- The exercise sheet (PDF) with the instructions, tables and questions
- My answer sheet with the queries I wrote and the output tables I drew
