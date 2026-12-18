# SQL

This section documents SQL concepts, practical exercises, and queries developed while learning data analytics.

The goal is to understand what a query does and why it works—not simply to collect examples that can be copied later.

## Structure

- **Fundamentals/Beginner/** — Core SQL concepts and syntax.
- **Fundamentals/Intermediate/** — More advanced querying techniques as they are covered.
- **Exercises/** — Hands-on work using practice databases and datasets.
- **Notes/** — Supporting notes about tools and workflows, where useful.

## Current learning environment

- **Database:** MySQL 8.0.46
- **Runtime:** Podman (rootless), using the existing `alex-mysql` classroom container
- **SQL client:** DBeaver Community Edition
- **Practice database:** `Parks_and_Recreation`
- **Practice tables:** `employee_demographics`, `employee_salary`, and `parks_departments`

## Learning approach

Notes should explain concepts in plain language, include working examples, and identify common mistakes. Where a concept is easier to understand visually, examples should show the input data and the resulting output. Tool-specific behaviour (such as how DBeaver executes a statement) should be distinguished from SQL language behaviour.

Queries created during exercises should be saved separately so they can be reviewed, rerun, and improved.

## Fundamentals — Beginner

1. [SQL Statements and Syntax](Fundamentals/Beginner/01%20-%20SQL%20Statements%20and%20Syntax.md)
2. [Databases and Tables](Fundamentals/Beginner/02%20-%20Databases%20and%20Tables.md)
3. [SELECT and FROM](Fundamentals/Beginner/03%20-%20SELECT%20and%20FROM.md)
4. [WHERE](Fundamentals/Beginner/04%20-%20WHERE.md)
5. [GROUP BY and ORDER BY](Fundamentals/Beginner/05%20-%20GROUP%20BY%20and%20ORDER%20BY.md)
6. [HAVING vs. WHERE](Fundamentals/Beginner/06%20-%20HAVING%20vs%20WHERE%20.md)
7. [LIMIT and Aliasing](Fundamentals/Beginner/07%20-%20%20LIMIT%20and%20Aliasing.md)

## Fundamentals — Intermediate

1. [SQL JOINs](Fundamentals/Intermediate/01%20-%20JOINs.md) — combining related rows from tables.
2. [SQL UNIONs](Fundamentals/Intermediate/02%20-%20UNIONs.md) — combining the result sets of multiple SELECT statements.

**JOINs vs. UNIONs:** JOINs combine columns from related rows side by side; UNIONs append compatible result rows vertically into one result set. See the individual lessons for examples and requirements.

## Exercises

- [Parks and Recreation](Exercises/Parks%20and%20Recreation/README.md)
