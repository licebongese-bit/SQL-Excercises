# Exercise 1: SELECT & Filtering

## About this exercise
This was my first SQL exercise, and it covered the basics of reading data from a table: choosing which columns to return and filtering which rows to keep.

I did it by hand on paper. For each question I wrote the query myself and then drew the output table I expected, without running anything on a database. Working it out this way helped me understand how SQL behaves before relying on a tool to check it.

## What I practised
- Selecting all columns, or only the ones I need
- Removing duplicate values
- Sorting results in ascending and descending order
- Limiting the number of rows returned
- Filtering rows with conditions, and combining them with `AND`, `OR`, `NOT` and `IN`
- Predicting a query's output before running it

## My approach
1. I read the table carefully before writing anything.
2. I wrote each query clause by clause, in the order SQL expects: `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`.
3. I worked out the result row by row, then drew the output table.
4. I used the exact column names listed for each question.

## What I learned
- The order of clauses in a query matters.
- `DISTINCT` is useful for finding the unique values in a column.
- `ORDER BY` combined with `LIMIT` is how to get a "top N" result.
- `IN` is a cleaner way to match several values than chaining `OR` conditions.

## What's in this folder
- The exercise sheet (PDF) with the instructions, dataset and questions
- My answer sheet with the queries I wrote and the output tables I drew
