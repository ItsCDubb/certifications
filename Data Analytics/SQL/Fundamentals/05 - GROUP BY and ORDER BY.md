# GROUP BY and ORDER BY

This document covers two SQL clauses used when working with query results:

- `GROUP BY` groups rows that share a value so aggregate calculations can be performed for each group.
- `ORDER BY` sorts the rows returned by a query.

They are often used together, but they do different jobs.

## GROUP BY

Use `GROUP BY` when you want to summarize records by a category or shared value.

### Basic syntax

```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

For example, to calculate the average age for each gender:

```sql
USE Parks_and_Recreation;

SELECT gender, AVG(age)
FROM employee_demographics
GROUP BY gender;
```

This returns one result row for each gender value found in the data, along with the average age for that group.

The grouping column does not have to appear in the `SELECT` list, but including it is usually useful because it identifies which group each result represents.

For example:

```sql
SELECT AVG(age)
FROM employee_demographics
GROUP BY gender;
```

This still calculates a separate average for each gender group, but it does not display the gender labels. The averages are therefore harder to interpret.

### Aggregate functions

Aggregate functions calculate a value from the rows in a group.

| Function      | Purpose                                   |
| ------------- | ----------------------------------------- |
| `COUNT(*)`    | Counts the rows in the group              |
| `AVG(column)` | Calculates the average of non-NULL values |
| `MAX(column)` | Returns the highest value                 |
| `MIN(column)` | Returns the lowest value                  |
| `SUM(column)` | Adds the values together                  |

For example:

```sql
SELECT
    gender,
    COUNT(*) AS employee_count,
    AVG(age) AS average_age,
    MAX(age) AS oldest_age,
    MIN(age) AS youngest_age
FROM employee_demographics
GROUP BY gender;
```

This returns one row per gender group and shows:

- `employee_count`: how many records are in the group.
- `average_age`: the average age in the group.
- `oldest_age`: the highest age in the group.
- `youngest_age`: the lowest age in the group.

**Important:** `MAX(age)` returns the highest age, not the name of the person who has that age. Finding the person's name requires a query that also retrieves the corresponding employee record.

### GROUP BY and SELECT

When using `GROUP BY`, selected columns generally need to either:

- Appear in the `GROUP BY` clause, or
- Be used inside an aggregate function.

For example, this query is invalid with MySQL's `ONLY_FULL_GROUP_BY` mode enabled:

```sql
SELECT first_name, AVG(age)
FROM employee_demographics
GROUP BY gender;
```

The query groups employees by gender, but asks MySQL to return one `first_name` for each group. A group can contain many first names, so MySQL cannot choose one unambiguously.

A suitable query for average age by gender is:

```sql
SELECT gender, AVG(age)
FROM employee_demographics
GROUP BY gender;
```

## ORDER BY

Use `ORDER BY` to sort the rows returned by a query.

### Basic syntax

```sql
SELECT column_name
FROM table_name
ORDER BY column_name;
```

For example, to sort employee records by gender:

```sql
SELECT gender, first_name, age
FROM employee_demographics
ORDER BY gender;
```

### ASC and DESC

Two ordering directions are available:

- `ASC`: ascending order. This is the default if no direction is specified.
- `DESC`: descending order.

You can sort by more than one column. MySQL sorts by the first column, then uses the next column to sort rows that tie on the first.

For example:

```sql
SELECT gender, first_name, age
FROM employee_demographics
ORDER BY gender ASC, age DESC;
```

This sorts employees by gender in ascending order, then sorts employees within each gender group by age from highest to lowest.

### ORDER BY with GROUP BY

You can use both clauses in the same query. First, `GROUP BY` forms the groups and aggregate calculations are made. Then, `ORDER BY` sorts the resulting rows.

```sql
SELECT
    gender,
    AVG(age) AS average_age,
    MAX(age) AS oldest_age
FROM employee_demographics
GROUP BY gender
ORDER BY average_age DESC;
```

This calculates the average and maximum age for each gender, then sorts the group results by average age from highest to lowest.

If you want to sort individual employees, select individual employee columns and use `ORDER BY` without grouping them:

```sql
SELECT gender, first_name, age
FROM employee_demographics
ORDER BY gender, age DESC;
```

This returns individual employee records. It does not combine them into summary rows.

## Ordering by SELECT-list position

MySQL also allows an `ORDER BY` clause to refer to the position of an expression in the `SELECT` list.

For example:

```sql
SELECT gender, AVG(age), MAX(age)
FROM employee_demographics
GROUP BY gender
ORDER BY 2 DESC;
```

The positions in this query are:

1. `gender`
2. `AVG(age)`
3. `MAX(age)`

So `ORDER BY 2 DESC` sorts by the average age, highest first.

Positional ordering is valid, but it can be harder to read and maintain. If the order of expressions in the `SELECT` list changes, the meaning of the position can change too. A column name, expression, or alias is generally clearer.

For example:

```sql
ORDER BY AVG(age) DESC;
```

or, when an alias is defined:

```sql
ORDER BY average_age DESC;
```

Only positions that correspond to expressions in the `SELECT` list are valid. In the example above, positions 4 and 5 would not be valid because only three expressions are selected.

## GROUP BY vs. ORDER BY

| Clause     | What it does                                                        |
| ---------- | ------------------------------------------------------------------- |
| `GROUP BY` | Combines rows with matching group values for aggregate calculations |
| `ORDER BY` | Sorts the rows returned by the query                                |

A useful way to remember the difference:

- `GROUP BY` answers: **How should the records be grouped for analysis?**
- `ORDER BY` answers: **In what order should the results be displayed?**

## Common mistakes

- Writing `SORT BY` instead of `ORDER BY` in a standard MySQL query.
- Expecting `GROUP BY gender` to display the gender column automatically. It groups by gender, but `SELECT` determines which columns are displayed.
- Selecting a non-aggregated column that is not grouped, which can produce an `ONLY_FULL_GROUP_BY` error.
- Assuming `MAX(age)` or `MIN(age)` returns a person's name. These functions return a value from the specified column.
- Using a numeric position in `ORDER BY` without checking which expression occupies that position in the `SELECT` list.

## Key takeaway

`GROUP BY` helps summarize data by categories. Aggregate functions calculate measurements for each group. `ORDER BY` sorts the resulting rows so the output is easier to read and compare.
