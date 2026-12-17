# Exercise 4: UNION & UNION ALL

## About this exercise
This exercise was about combining the results of two queries into one list. It introduced `UNION` and `UNION ALL`, and the key difference between them: one removes duplicate rows and the other keeps every row.

Unlike the earlier exercises, this one was done in a SQL environment instead of on paper. Each question gave me a pair of tables from a fictional bank's dataset, such as branch accounts, transactions, staff and payments. I had to decide which operator fit the situation and write the query. The exercise also had three written bonus questions that tested my understanding of when to use each operator.

## What I practised
- Combining two result sets with `UNION`
- Keeping every row, including duplicates, with `UNION ALL`
- Choosing the right operator for the situation, such as a unique list versus a full record
- Making sure both queries return the same number of columns
- Matching column data types between the two queries
- Using aliases in the first query to set the output column names
- Explaining in writing why one operator is a better choice than the other

## My approach
1. I read both tables and the task carefully before writing anything.
2. I asked myself whether the task needed only unique records or every single row, and picked the operator based on that.
3. I wrote the query and ran it.
4. I checked the results: for `UNION`, the row count should match the distinct rows across both tables, and for `UNION ALL`, it should equal the combined row count of both tables.
5. I checked that the output columns matched the names and order listed for each question.

## What I learned
- `UNION` and `UNION ALL` do the same job. The only difference is how they handle duplicates.
- `UNION` is the right choice for unique lists, while `UNION ALL` suits logs, ledgers and anything where every row matters.
- `UNION ALL` is faster because it skips the step of removing duplicates.
- Both queries must have the same number of columns with compatible data types, otherwise the query fails.
- The column names in the result come from the first `SELECT`.

## What's in this folder
- The exercise sheet (PDF) with the instructions, tables and questions
- My SQL file with the queries I wrote as well as my answers to the bonus questions

