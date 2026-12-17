# Exercise 2: Aggregate Functions & Operators

## About this exercise
This exercise built on Exercise 1. Beyond selecting and filtering, I learned how to summarise data: counting rows, adding up values, finding averages, and grouping results by category.

I did it by hand on paper again. For each question I wrote the query myself and then drew the output table I expected, without running anything on a database. This time the questions covered several different tables, so I had to read each one carefully before deciding how to approach the query.

## What I practised
- Using the aggregate functions `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`
- Grouping results with `GROUP BY`
- Filtering groups with `HAVING`
- Using operators such as `DISTINCT`, `BETWEEN`, `IN`, `NOT`, `AND` and `OR`
- Sorting and limiting results with `ORDER BY` and `LIMIT`
- Renaming result columns with `AS`
- Predicting a query's output before running it

## My approach
1. I read each table carefully before writing anything.
2. I wrote each query clause by clause, working out which rows to filter first and which groups to filter afterwards.
3. I worked out the result row by row, then drew the output table.
4. I used `AS` to give result columns the exact names listed for each question.

## What I learned
- `WHERE` filters rows before they are grouped, while `HAVING` filters the groups afterwards.
- Aggregate functions don't have a column name of their own, so aliases with `AS` are needed to name the results.
- `GROUP BY` is what lets an aggregate work per category instead of across the whole table.
- Calculations such as adding two columns together can be done directly inside a query.

## What's in this folder
- The exercise sheet (PDF) with the instructions, datasets and questions
- My answer sheet with the queries I wrote and the output tables I drew

