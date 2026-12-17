# Exercise 3: CASE Statements

## About this exercise
This exercise introduced the `CASE` expression, which is SQL's way of sorting rows into labelled categories. Instead of just returning the data as it is, I used it to classify rows, for example turning a numeric value into a tier, a grade or a status.

I did it by hand on paper again. For each question I wrote the query myself and then drew the output table I expected, without running anything on a database. The questions used a different small table each time, so I had to work out the rules for each one before writing the query.

## What I practised
- Writing `CASE` expressions inside a `SELECT`
- Combining `CASE` with comparison operators, `BETWEEN`, `AND` and `OR`
- Classifying rows into practical categories such as price tiers, letter grades, delivery performance and stock status
- Using a calculation inside a query, such as working out a percentage before classifying it
- Naming the new column with `AS`
- Predicting a query's output before running it

## My approach
1. I read each table and the classification rules carefully before writing anything.
2. I wrote the conditions in order, checking that the categories didn't overlap and that no value was left out.
3. I worked out the label for each row, then drew the output table.
4. I used `AS` to give the `CASE` column the exact name listed for each question.

## What I learned
- The order of the conditions in a `CASE` matters, because SQL uses the first one that matches.
- `ELSE` catches every row that doesn't meet an earlier condition, so it works well as a default label.
- `CASE` can use more than one column at once, such as department and salary together.
- Boundary values like 30, 60 or 100 are easy to get wrong, so I checked each one against the rules.

## What's in this folder
- The exercise sheet (PDF) with the instructions, datasets and questions
- My answer sheet with the queries I wrote and the output tables I drew


