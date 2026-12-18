# Parks and Recreation

## Overview

This is the practice database used for hands-on SQL learning.

The exercises reinforce SQL concepts by writing and running queries against a relational database rather than only reading examples.

## Environment

- **Database system:** MySQL 8.0.46
- **Runtime:** Podman (rootless), using the existing `alex-mysql` container
- **SQL client:** DBeaver Community Edition
- **Database:** `Parks_and_Recreation`

The container startup and connection instructions are maintained in [Data Analytics context](../../../../Context-Data-Analytics.md).

## Tables used

The classroom work has used these tables:

- `employee_demographics`
- `employee_salary`
- `parks_departments`

Verify the live schema before relying on a column or example. A column used in a conceptual example is not necessarily present in the classroom database.

## Current practice

SQL exercises have covered:

- Selecting columns and filtering rows.
- Grouping and aggregating records.
- Sorting and limiting results.
- Joining related tables.
- Combining SELECT result sets with UNION.
- Formatting, replacing, locating, and extracting text with string functions.

The current String Functions practice is working with `SUBSTRING()`.

## Query files

Save reusable or completed SQL scripts in the [Queries](Queries/) directory.

Each saved query should make its purpose clear. Where useful, include a short SQL comment explaining the question the query is intended to answer.

## Learning notes

Concept explanations belong in the [MySQL Fundamentals](../../Fundamentals/README.md) section.

This folder records practical work with the sample database. Preserve both the query and the reasoning behind it, including mistakes that reveal something useful about SQL syntax or database behavior.
