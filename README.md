# Brightlearn EXERCISE 01 · Exercise 06

# EXERCISE 01 · SQL FOUNDATIONS
This excercise is a beginner-friendly SQL practice that is  built around a single sample dataset called an employees table with 5 records across columns like department, salary, hire_date, and city.
It presents 10 questions that ask you to retrieve, sort, and filter data from that table ,we are writing the SQL query , then by working out what the query would return, without running any code.
The exercise is a handwritten, pen-and-paper worksheet (PDF), covering:

SELECT (all columns and specific columns)
DISTINCT
ORDER BY (ascending and descending)
LIMIT
WHERE, combined with AND, OR, NOT, and IN

# SQL-exercise-02_Aggregate-functions-and-operators


##  Project Overview
This repository contains questions and table answers demonstrating the use of **SQL Aggregate Functions** and **Logical Operators** for data summarisation and filtering.
The goal of this exercise was to develop a deeper understanding of how to summarise and analyse data using SQL with - Grouping data
- Filtering aggregated results
- Applying logical conditions to queries

The exercise includes 15 practical questions across multiple datasets:
-students
-courses
-enrollments
-salaries
-projects

##  Aggregate Functions  that are Covered in the exercise include:
- `COUNT()` – Counts rows or non-null values
- `SUM()` – Calculates total values
- `AVG()` – Computes average values
- `MIN()` – Finds the smallest value
- `MAX()` – Finds the largest value
- HAVING

  ##  Operators Covered
Logical and comparison operators used:
- `AND`,
- `=`, `<>`, 
- `BETWEEN`

 ## Learning Outcomes
After completing this exercise i am able to:
-Understand how to summarise data using aggregate functions
-Apply logical operators to filter results effectively
-Combine grouping and filtering for advanced queries


# SQL-EXERCISE-03-CASE-Statement
Case statement sql questions
Project Overview
This repository contains questions and table answers demonstrating the use of SQL CASE expression — SQL's way of classifying rows into labelled buckets. The goal of this exercise was to develop a deeper understanding of how to summarise and analyse data using SQL with - case statement.

The exercise includes 10 practical questions across multiple datasets: 
-Products, 
-Orders,
-employees,
-students,
-deliveries,
-tickets,
-attendance,
-product_inventory,
-Classes,
-Payments

 CASE statement is used with comparison operators such as :
 -BETWEEN,
 -AND, 
 -OR 
 -AS to alias the CASE statement has been used

 # SQL-EXERCISE-04  Union and Union All exercise
This SQL exercise is focused on mastering the use of UNION and UNION ALL through real-world banking scenarios.
 
 ## Overview

This project contains solutions for the  UNION & UNION ALL Exercise, which uses a single fictional African retail bank called NexBank to demonstrate how to combine result sets from multiple tables.

The exercise covers:
- Using UNION to combine datasets while removing duplicates.
- Using UNION ALL to combine datasets while keeping all records.
- Understanding when to use each operator.

## Learning Objectives
From completing this exercise, i am now able to:

- Understand the difference between UNION and UNION ALL.
- Combine data from multiple tables correctly.
- Eliminate duplicate records when required.

  ### UNION
SELECT column1, column2
FROM table_bank_a
UNION
SELECT column1, column2
FROM table_bank_b;

-Removes duplicate rows
-Returns a distinct result set
-Useful for unique lists and consolidated reports

 ### UNION ALL
SELECT column1, column2
FROM table_bank_a
UNION ALL
SELECT column1, column2
FROM table_bank_b;

- Keeps all rows
- Includes duplicates
-Faster because no duplicate removal is performed
-Useful for transaction logs, audits, and historical reporting
  
When using UNION or UNION ALL:
-Both queries must return the same number of columns.
-Corresponding columns must have compatible data types.

 ### Excercise Structure
Part 1: UNION (Questions 1–5)
Practice creating unique combined datasets:

Q1 -Branch Accounts 
Q2-Products
Q3-Banking Staff
Q4-Branch Cities
Q5-Targets

Part 2: UNION ALL (Questions 6–10)
Practice combining complete datasets with all records retained:
Q6-Transaction
Q7-Loan Application
Q8-Complaints
Q9-Payments
Q10-Entries


 ### Running Queries 
The SQL solutions was executed on:
Databricks
