# JOINs

## What JOINs do

A JOIN combines rows from two tables based on a relationship between their columns. The `ON` clause defines the condition MySQL uses to match rows.

For the examples in this lesson, the classroom database is `Parks_and_Recreation`, and the tables being used are `employee_demographics` and `employee_salary`.

## INNER JOIN

An `INNER JOIN` returns only rows where the join condition finds a match in both tables.

```sql
USE Parks_and_Recreation;

SELECT *
FROM employee_demographics
INNER JOIN employee_salary
    ON employee_demographics.employee_id = employee_salary.employee_id;
```

Read the query in pieces:
- `FROM employee_demographics` identifies the first table.
- `INNER JOIN employee_salary` brings in the second table.
- `ON` defines how the rows are related.
- The employee IDs must match for a row to appear in the result.

If an employee ID exists in only one of the two tables, that unmatched row is not returned by an INNER JOIN.

## LEFT JOIN

A `LEFT JOIN` keeps every row from the table written immediately after `FROM` (the left table). Matching information from the right table is included when available.

If no matching row exists on the right, the left-side row still appears and the right-side columns contain `NULL`.

```sql
SELECT *
FROM employee_demographics
LEFT JOIN employee_salary
    ON employee_demographics.employee_id = employee_salary.employee_id;
```

In this query, `employee_demographics` is the left table, so its rows are preserved.

## RIGHT JOIN

A `RIGHT JOIN` keeps every row from the table named after `RIGHT JOIN` (the right table). Matching information from the left table is included when available.

If no matching row exists on the left, the right-side row still appears and the left-side columns contain `NULL`.

```sql
SELECT *
FROM employee_demographics
RIGHT JOIN employee_salary
    ON employee_demographics.employee_id = employee_salary.employee_id;
```

In this query, `employee_salary` is the right table, so its rows are preserved.

## SELF JOIN

A SELF JOIN joins a table to another reference of that same table. Aliases give each reference a separate name so the query can use them for different roles.

For example, a table that contains both employee IDs and manager IDs could be joined to itself to associate employees with their managers:

```sql
SELECT
    employee.first_name AS employee,
    manager.first_name AS manager
FROM employee_demographics AS employee
LEFT JOIN employee_demographics AS manager
    ON employee.manager_id = manager.employee_id;
```

This is a conceptual example. It assumes the table has a `manager_id` column; that column has not been verified in the Parks and Recreation classroom schema.

## Quick comparison

| JOIN type | Which rows are preserved? |
| --- | --- |
| `INNER JOIN` | Only rows with a match in both tables |
| `LEFT JOIN` | Every row from the left table, plus matches from the right |
| `RIGHT JOIN` | Every row from the right table, plus matches from the left |
| `SELF JOIN` | A table is joined to another reference of itself; the chosen JOIN type determines row preservation |

## Important details

- The `ON` clause defines the matching relationship.
- LEFT and RIGHT describe table position in the query, not importance.
- `NULL` in an outer JOIN result indicates that no matching row supplied values for that side.
- A JOIN does not automatically mean every row from both tables will appear. The JOIN type determines which rows are retained.
- The sample tables and rows used while learning are illustrative unless explicitly checked against the live classroom database.

## Syntax reminder: terminate statements

A semicolon ends a SQL statement. When selecting a database and then running a query, terminate the `USE` statement:

```sql
USE Parks_and_Recreation;

SELECT *
FROM employee_demographics
INNER JOIN employee_salary
    ON employee_demographics.employee_id = employee_salary.employee_id;
```

Without the semicolon, MySQL can interpret the following `SELECT` as part of the `USE` statement and return error 1064.

## Learning status

These four JOIN types have been introduced and their basic row-preservation behavior explained. This document records the concepts covered so far; further examples and practice should be added as they are completed.
