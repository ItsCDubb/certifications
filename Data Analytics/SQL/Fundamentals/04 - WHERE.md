# WHERE

The `WHERE` clause filters rows based on conditions. It tells SQL which records should be included in the query results.

## Basic syntax

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

For example:

```sql
USE Parks_and_Recreation;

SELECT *
FROM employee_demographics
WHERE age = 44;
```

This returns all columns for employees whose `age` value is 44.

## Comparison operators

Comparison operators compare values and determine whether a condition is true.

| Operator | Meaning                  | Example     |
| -------- | ------------------------ | ----------- |
| `=`      | Equal to                 | `age = 44`  |
| `!=`     | Not equal to             | `age != 44` |
| `>`      | Greater than             | `age > 30`  |
| `<`      | Less than                | `age < 30`  |
| `>=`     | Greater than or equal to | `age >= 30` |
| `<=`     | Less than or equal to    | `age <= 30` |

These are called **comparison operators**. They are not ternary operators.

## Numbers and text

The value you compare against should be written according to the data type and comparison being used.

For a numeric column such as `age`, write the number without quotation marks:

```sql
WHERE age = 44
```

For a text column, put the text in quotation marks:

```sql
WHERE first_name = 'Chris'
```

The quotation marks tell SQL that `Chris` is a text value rather than a column name or another SQL expression.

## Logical operators

Logical operators let you combine or change conditions.

- `AND` — every condition joined by AND must be true.
- `OR` — at least one condition joined by OR must be true.
- `NOT` — reverses a condition.

Examples:

```sql
-- Both conditions must be true
WHERE age > 30 AND gender = 'Male'

-- At least one condition must be true
WHERE age < 25 OR age > 60

-- Excludes records matching the condition
WHERE NOT gender = 'Male'
```

## LIKE and pattern matching

`LIKE` checks whether a text value matches a pattern. It is useful when you know part of the value you are looking for, rather than the complete value.

The pattern is written as a text string in quotation marks.

Two common wildcard characters are:

| Wildcard | Meaning                 |
| -------- | ----------------------- |
| `%`      | Zero or more characters |
| `_`      | Exactly one character   |

For example:

```sql
-- Values that begin with 1989
WHERE birth_date LIKE '1989%'

-- Names with 'an' followed by exactly one character
WHERE first_name LIKE 'An_'
```

In `'1989%'`, the pattern means: start with the characters `1989`, followed by zero or more characters.

## Filtering dates

A date can be compared using a date range. For example, to find records with a birth date in 1989:

```sql
WHERE birth_date >= '1989-01-01'
  AND birth_date < '1990-01-01'
```

This includes dates from the beginning of 1989 up to, but not including, the beginning of 1990. Using a range is generally clearer and more appropriate for filtering a date column than using `LIKE`.

## Key distinction

- **Comparison operators** compare values, such as whether an age equals 44.
- **Logical operators** combine or reverse conditions.
- **LIKE** matches a text pattern using wildcards.

The `WHERE` clause answers the question: **Which rows should be returned?**
