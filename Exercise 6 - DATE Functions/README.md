# Exercise 6: SQL Date Functions

## About this exercise
This exercise was about working with dates in SQL. Dates show up in almost every real dataset, so I practised pulling information out of them, such as the day name, month or year, and doing calculations with them, such as working out how many days have passed or adding days to a date.

There were 20 questions plus a bonus challenge, and each one used its own small table with a real business scenario, such as orders, subscriptions, bookings and customer purchases. The bonus brought several ideas together to group customers by how recently they last bought something.

## What I practised
- Extracting parts of a date, such as the day name, month name, month number, year and day of the month
- Getting today's date with `CURRENT_DATE()`
- Converting text into a proper date with `TO_DATE`
- Formatting a date as text with `TO_CHAR`
- Calculating the difference between two dates with `DATEDIFF`
- Adding days to a date with `DATEADD`
- Finding the first and last day of a month with `DATE_TRUNC` and `LAST_DAY`
- Filtering rows by year, month or the age of a date
- Combining date functions with `CASE`, for example to classify weekdays and weekends, or to segment customers
- Naming the result columns with `AS`

## My approach
1. I read each table and the task carefully before writing anything.
2. I picked the date function that matched the task.
3. I checked the syntax for the SQL platform I was using, because date functions and argument order differ between platforms.
4. I wrote the query and checked that the output columns matched the names listed for each question.

## What I learned
- Date function names and syntax vary between platforms such as MySQL, PostgreSQL, BigQuery, Snowflake and Databricks, so it's important to check which one I'm using.
- `CURRENT_DATE()` makes a query depend on today's date, so the same query can give different results on different days.
- Dates stored as text have to be converted before they can be used in date calculations.
- Date functions can be used inside `WHERE`, not just `SELECT`, which makes filtering by year, month or age much easier.
- `CASE` and date functions work well together for grouping customers by how recently they were active.

## What's in this folder
- The exercise sheet (PDF) with the instructions, tables and questions
- My answer sheet with the queries I wrote
