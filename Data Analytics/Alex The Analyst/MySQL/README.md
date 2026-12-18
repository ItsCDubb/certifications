# MySQL

This section contains SQL concept notes and practical exercises developed while learning data analytics through Alex The Analyst's coursework.

The goal is to understand what a query does and why it works—not simply to collect examples that can be copied later.

## Learning environment

- **Database system:** MySQL 8.0.46
- **Runtime:** Podman (rootless), using the existing `alex-mysql` classroom container
- **SQL client:** DBeaver Community Edition
- **Practice database:** `Parks_and_Recreation`
- **Practice tables:** `employee_demographics`, `employee_salary`, and `parks_departments`

See the [Data Analytics context](../../Context-Data-Analytics.md) for startup, connection, and recovery instructions.

## Learning structure

- **Fundamentals/Beginner/** — core SQL statements, query structure, filtering, grouping, sorting, and aliases.
- **Fundamentals/Intermediate/** — JOINs, UNIONs, string manipulation, and other topics introduced after the beginner foundations.
- **Exercises/** — hands-on work using practice databases and datasets.

## Fundamentals — Beginner

1. [SQL Statements and Syntax](Fundamentals/Beginner/01%20-%20SQL%20Statements%20and%20Syntax.md)
2. [Databases and Tables](Fundamentals/Beginner/02%20-%20Databases%20and%20Tables.md)
3. [SELECT and FROM](Fundamentals/Beginner/03%20-%20SELECT%20and%20FROM.md)
4. [WHERE](Fundamentals/Beginner/04%20-%20WHERE.md)
5. [GROUP BY and ORDER BY](Fundamentals/Beginner/05%20-%20GROUP%20BY%20and%20ORDER%20BY.md)
6. [HAVING vs. WHERE](Fundamentals/Beginner/06%20-%20HAVING%20vs%20WHERE.md)
7. [LIMIT and Aliasing](Fundamentals/Beginner/07%20-%20LIMIT%20and%20Aliasing.md)

## Fundamentals — Intermediate

1. [JOINs](Fundamentals/Intermediate/01%20-%20JOINs.md) — combine related rows from tables.
2. [UNIONs](Fundamentals/Intermediate/02%20-%20UNIONs.md) — append compatible SELECT result sets.
3. [String Functions](Fundamentals/Intermediate/03%20-%20String%20Functions.md) — transform, search, and extract text.

JOINs and UNIONs solve different problems: JOINs combine related columns side by side; UNIONs append rows from separate query results.

## Exercises

- [Parks and Recreation](Exercises/Parks%20and%20Recreation/README.md) — classroom database and saved SQL queries.

## Documentation approach

- Explain concepts in plain language.
- Include runnable MySQL examples where appropriate.
- Explain the purpose of important clauses and function arguments.
- Show sample input and output when it helps explain behavior.
- Distinguish illustrative data from verified classroom results.
- Record common mistakes, questions, and the reasoning behind corrections.
- Track whether a topic has been covered, practiced, or independently demonstrated.
- Do not mark a topic complete merely because a reference document exists.
