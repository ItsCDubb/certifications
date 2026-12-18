# HAVING vs. WHERE

Both `WHERE` and `HAVING` filter data, but they filter at different stages of a query.

- `WHERE` filters individual rows before they are grouped.
- `HAVING` filters groups after `GROUP BY` has formed them and aggregate calculations have been made.

The distinction matters when you want to filter records first and then summarize the remaining data, or when you want to filter the summaries themselves.

## WHERE filters individual rows

Imagine the `employee_demographics` table contains these example records:

| Gender | Age |
| ------ | --- |
| Female | 25  |
| Female | 35  |
| Female | 45  |
| Male   | 30  |
| Male   | 40  |
| Male   | 50  |

To calculate the average age for each gender, but only include employees older than 30:

```sql
SELECT
    gender,
    AVG(age) AS average_age
FROM employee_demographics
WHERE age > 30
GROUP BY gender;
```

The `WHERE` condition is applied to individual rows first. The records for ages 25 and 30 are excluded before the remaining rows are grouped.

The remaining example records are:

| Gender | Age |
| ------ | --: |
| Female |  35 |
| Female |  45 |
| Male   |  40 |
| Male   |  50 |

MySQL then groups those rows by gender and calculates the average:

| Gender | Average age |
| ------ | ----------: |
| Female |          40 |
| Male   |          45 |

The important point: `WHERE age > 30` does not filter the average. It filters which employee records are allowed to contribute to the average.

## HAVING filters groups

Now consider a query that calculates the average age for each gender and keeps only groups whose average age is at least 40:

```sql
SELECT
    gender,
    AVG(age) AS average_age
FROM employee_demographics
GROUP BY gender
HAVING AVG(age) >= 40;
```

This time, all example records are grouped first:

| Gender | Average age |
| ------ | ----------: |
| Female |          35 |
| Male   |          40 |

Then `HAVING AVG(age) >= 40` filters the grouped results. Only the Male group remains.

The condition is applied to the aggregate result for each group, not to each employee's age.

## Using WHERE and HAVING together

The two clauses can be used in the same query:

```sql
SELECT
    gender,
    COUNT(*) AS employee_count,
    AVG(age) AS average_age
FROM employee_demographics
WHERE age > 30
GROUP BY gender
HAVING COUNT(*) >= 2;
```

Read the query in stages:

1. `WHERE age > 30` — exclude individual records where age is 30 or less.
2. `GROUP BY gender` — group the remaining records by gender.
3. `COUNT(*)` and `AVG(age)` — calculate the count and average for each group.
4. `HAVING COUNT(*) >= 2` — keep only groups with at least two remaining records.

Using the example data, both groups remain because each has two qualifying records.

You can also filter groups by an aggregate calculation:

```sql
HAVING AVG(age) > 42
```

With the filtered example records, that condition keeps the Male group, whose average age is 45.

## Why WHERE cannot replace HAVING

This does not work in MySQL:

```sql
SELECT
    gender,
    AVG(age) AS average_age
FROM employee_demographics
WHERE AVG(age) > 40
GROUP BY gender;
```

The problem is that `WHERE` filters individual rows before the groups and their aggregate values are calculated. At that stage, there is no per-group average for `WHERE` to test.

Use `HAVING` when the condition depends on an aggregate calculation:

```sql
HAVING AVG(age) > 40
```

## WHERE vs. HAVING

| Clause   | Filters         | Typical conditions               |
| -------- | --------------- | -------------------------------- |
| `WHERE`  | Individual rows | `age > 30`, `gender = 'Female'`  |
| `HAVING` | Groups          | `AVG(age) > 40`, `COUNT(*) >= 2` |

## Simplified logical query order

A useful way to understand the difference is to look at the logical order in which the main query clauses are evaluated:

1. `FROM` — identify the source table or tables.
2. `WHERE` — filter individual rows.
3. `GROUP BY` — form groups from the remaining rows.
4. Aggregate calculations — calculate values such as `COUNT`, `AVG`, `MIN`, and `MAX` for each group.
5. `HAVING` — filter groups using group-level conditions.
6. `SELECT` — determine the expressions returned.
7. `ORDER BY` — sort the result.

This is a simplified logical processing order that helps explain query behavior. It is not a promise that MySQL physically executes every operation in exactly this sequence; the optimizer can choose an execution plan.

## Common mistakes

- Using `WHERE` to filter an aggregate such as `AVG(age)`.
- Using `HAVING` when the condition is really about individual rows and could be applied earlier with `WHERE`.
- Assuming `WHERE age > 30` means the average age must be greater than 30. It only means that rows with age 30 or less are excluded before the average is calculated.
- Forgetting that a query can use both clauses for different purposes.

## Key takeaway

- **WHERE** decides which individual records are included in the analysis.
- **HAVING** decides which grouped results are kept after aggregation.

A practical way to remember it:

**WHERE filters the data going into the groups. HAVING filters the groups produced by the analysis.**
