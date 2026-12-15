# Parks and Recreation

## Overview

This is the practice database currently being used for hands-on SQL learning.

The exercises are intended to reinforce SQL concepts by writing and running queries against a real relational database rather than only reading examples.

## Environment

- **Database system:** MySQL
- **SQL client:** DBeaver Community Edition
- **Database:** `Parks_and_Recreation`

## Current work

The initial work has focused on connecting to the MySQL database, locating its tables in DBeaver, and running basic SELECT queries.

A table used in the current exercises is:

- `employee_demographics`

Example query:

```sql
SELECT *
FROM Parks_and_Recreation.employee_demographics;
```

This returns all columns from the `employee_demographics` table in the `Parks_and_Recreation` database.

## Query files

Save reusable or completed SQL scripts in the [Queries](Queries/) directory.

Each saved query should make it clear what it is intended to demonstrate. As the exercises progress, notes can be added here to record the questions explored, concepts practiced, and any important observations.

## Learning notes

Concept explanations belong in [SQL Fundamentals](../../Fundamentals/), while this folder records practical work with the sample database.

The aim is to preserve both the query and the reasoning behind it, including mistakes that reveal something useful about SQL syntax or database behaviour.
