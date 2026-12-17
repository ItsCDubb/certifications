# UNIONs

## What UNION does

A `UNION` combines the result sets from two or more `SELECT` statements into one result set. It places the rows from one query underneath the rows from the next query.

Think of it as stacking compatible result sets vertically.

A UNION is useful when information comes from separate queries but should be presented as one list—for example, combining names from two different customer groups or collecting records from separate tables with a compatible structure.

## UNION vs. JOIN

These clauses combine data in different ways:

- **JOIN** combines columns from related rows, placing information from multiple tables side by side.
- **UNION** combines rows from separate SELECT results, placing one result set underneath another.

A JOIN is about matching related records. A UNION is about appending compatible records.

## Basic syntax

```sql
SELECT column_a, column_b
FROM first_table

UNION

SELECT column_a, column_b
FROM second_table;
```

Each SELECT is a separate query. The UNION combines their results.

## Requirements for UNION

The SELECT statements must meet these requirements:

1. Each SELECT must return the same number of columns.
2. The columns must appear in the same order.
3. Corresponding columns must have compatible data types.

The column names in the combined result are taken from the first SELECT. The column names in the second SELECT do not rename the output columns.

The source tables do not need to have identical column names. What matters is that the selected values line up in a compatible way.

## UNION removes duplicate rows

By default, `UNION` removes duplicate result rows.

For example, imagine these two query results:

**First SELECT**

| first_name | department |
| --- | --- |
| Leslie | Parks |
| Ron | Administration |

**Second SELECT**

| first_name | department |
| --- | --- |
| Ron | Administration |
| April | Parks |

Combining them with `UNION` produces:

| first_name | department |
| --- | --- |
| Leslie | Parks |
| Ron | Administration |
| April | Parks |

The duplicate Ron row appears only once because UNION removes duplicate rows from the combined result.

The example data is illustrative.

## UNION ALL keeps duplicates

Use `UNION ALL` when every row should be retained, including duplicates.

```sql
SELECT first_name, department
FROM first_group

UNION ALL

SELECT first_name, department
FROM second_group;
```

Using the illustrative results above, `UNION ALL` returns four rows. Ron appears twice because UNION ALL does not remove duplicates.

Because it does not perform duplicate elimination, UNION ALL is generally more efficient when duplicates are acceptable or meaningful.

## Ordering a UNION result

Use one `ORDER BY` at the end to sort the combined result:

```sql
SELECT first_name, department
FROM first_group

UNION

SELECT first_name, department
FROM second_group

ORDER BY first_name;
```

This sorts the final combined result by `first_name`. The ORDER BY applies to the UNION result, not separately to each SELECT.

## Filtering each SELECT

Each SELECT can have its own WHERE clause:

```sql
SELECT first_name, department
FROM employees
WHERE department = 'Parks'

UNION

SELECT first_name, department
FROM former_employees
WHERE department = 'Parks'

ORDER BY first_name;
```

Each WHERE filters its own source query before the result sets are combined.

## Common mistakes

| Mistake | Why it causes a problem |
| --- | --- |
| Returning a different number of columns | UNION requires the same number of selected columns in each query. |
| Selecting columns in a different order | Values may be combined under the wrong output headings. |
| Combining incompatible data types | Corresponding columns need compatible types. |
| Expecting UNION to preserve duplicates | UNION removes duplicate rows; use UNION ALL when duplicates must remain. |
| Putting ORDER BY between the SELECT statements | Sort the combined result with ORDER BY at the end. |
| Thinking UNION works like JOIN | UNION appends rows; JOIN combines columns from related rows. |

## Quick comparison

| Clause | What it does | Duplicate behavior |
| --- | --- | --- |
| `UNION` | Appends result rows from multiple SELECT statements | Removes duplicate rows |
| `UNION ALL` | Appends result rows from multiple SELECT statements | Keeps duplicate rows |
| `JOIN` | Combines columns from related rows across tables | Depends on the join condition and matching rows |

## Key takeaway

**UNION stacks compatible query results. JOIN combines related records side by side.**

Choose UNION when separate SELECT statements produce the same kind of information and you want one combined list. Choose JOIN when you need to bring related information together from different tables.

## Learning status

This document establishes the core behavior and syntax of UNION and UNION ALL. Add the specific examples, questions, and practice queries from the Alex The Analyst lesson as they are worked through. Do not treat the topic as fully mastered just because the reference notes are present.
