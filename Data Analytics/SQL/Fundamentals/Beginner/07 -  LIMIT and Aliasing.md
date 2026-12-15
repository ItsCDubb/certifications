# LIMIT and Aliasing

Two useful SQL features make query results easier to work with:

- **LIMIT** controls how many rows a query returns.
- An **alias** gives a column, expression, or table a temporary name within a query.

They solve different problems, but they are often used together.

## LIMIT: control the number of rows returned

A query without a row limit can return every row that matches its conditions.

~~~sql
SELECT *
FROM employee_demographics;
~~~

If you only want to inspect five records, use LIMIT:

~~~sql
SELECT *
FROM employee_demographics
LIMIT 5;
~~~

This tells MySQL to return no more than five rows from the query result.

### LIMIT does not choose which records are most important

A common misunderstanding is to assume that LIMIT 5 means "give me the five newest" or "the five highest." It does not. It limits the number of rows, but without an ORDER BY clause, the order is not guaranteed.

If you want the five oldest employees, sort first and then limit the result:

~~~sql
SELECT *
FROM employee_demographics
ORDER BY age DESC
LIMIT 5;
~~~

The query asks MySQL to sort the records by age, highest first, and return the first five rows from that sorted result.

**The distinction:**

- ORDER BY determines the order.
- LIMIT determines how many rows to return.

If multiple records tie on the sort column and you need a repeatable order, add another column to break the tie. For example:

~~~sql
SELECT *
FROM employee_demographics
ORDER BY age DESC, first_name ASC
LIMIT 5;
~~~

### LIMIT with an offset

MySQL also lets you skip rows before returning the requested number.

~~~sql
SELECT *
FROM employee_demographics
ORDER BY age DESC
LIMIT 5 OFFSET 5;
~~~

This sorts the records, skips the first five, and returns the next five. It is useful when displaying results in pages.

MySQL also supports the comma form:

~~~sql
LIMIT 5, 5;
~~~

In this form, the first number is the offset and the second is the row count. The LIMIT 5 OFFSET 5 form is often easier to read because the purpose of each number is explicit.

## Aliasing: give a result a clearer name

An alias is an alternate name used within a query. It does not rename the actual column in the database.

For example:

~~~sql
SELECT
    first_name AS employee_name,
    age AS employee_age
FROM employee_demographics;
~~~

The table still has columns named first_name and age. The query result displays them using the aliases employee_name and employee_age.

Think of an alias as a label for the result, not a change to the source table.

### Aliasing calculated values

Aliases are especially useful for aggregate calculations and expressions.

Without aliases:

~~~sql
SELECT
    gender,
    AVG(age),
    COUNT(*)
FROM employee_demographics
GROUP BY gender;
~~~

The output headings are based on the expressions. Give those results meaningful names:

~~~sql
SELECT
    gender,
    AVG(age) AS average_age,
    COUNT(*) AS employee_count
FROM employee_demographics
GROUP BY gender;
~~~

Now the result communicates what each value represents.

### The AS keyword is optional

In MySQL, you can write a column alias with or without AS:

~~~sql
SELECT age AS employee_age
FROM employee_demographics;
~~~

~~~sql
SELECT age employee_age
FROM employee_demographics;
~~~

Both are valid. Using AS makes the alias more obvious to readers, so it is a useful convention for learning and maintaining queries.

## Table aliases

Aliases can also be assigned to tables. This becomes especially useful when a query uses more than one table.

~~~sql
SELECT
    demographics.first_name,
    demographics.age
FROM employee_demographics AS demographics;
~~~

Here, demographics is an alias for the table employee_demographics. Within this query, the alias can be used to refer to that table.

A shorter alias is also common:

~~~sql
SELECT
    ed.first_name,
    ed.age
FROM employee_demographics AS ed;
~~~

Table aliases become particularly valuable with joins, which combine related data from multiple tables.

## Using LIMIT and aliases together

The two concepts can be combined in one query:

~~~sql
SELECT
    first_name AS employee_name,
    age AS employee_age
FROM employee_demographics
ORDER BY employee_age DESC
LIMIT 5;
~~~

Read it in stages:

1. Read records from employee_demographics.
2. Return the employee name and age.
3. Label those output columns employee_name and employee_age.
4. Sort by the aliased age column, highest first.
5. Return only the first five rows.

The alias makes the output and the sort expression easier to read. The limit keeps the result to five rows.

## Where can a SELECT alias be used?

In MySQL, a column alias can be referenced in clauses such as ORDER BY, GROUP BY, and HAVING. It cannot be used in WHERE at the same query level.

For example, this works:

~~~sql
SELECT
    first_name,
    age AS employee_age
FROM employee_demographics
ORDER BY employee_age DESC;
~~~

But this does not work as intended:

~~~sql
SELECT
    first_name,
    age AS employee_age
FROM employee_demographics
WHERE employee_age > 30;
~~~

Why? The WHERE clause is evaluated before the SELECT list creates the output alias. At the point where WHERE is processed, employee_age is not available as an alias.

Use the original column name in WHERE:

~~~sql
SELECT
    first_name,
    age AS employee_age
FROM employee_demographics
WHERE age > 30;
~~~

This is a useful connection to the logical query-processing order covered in the HAVING vs. WHERE lesson.

## LIMIT vs. Aliasing

| Feature | What it does | What it affects |
| --- | --- | --- |
| LIMIT | Restricts the number of returned rows | Number of rows |
| Column alias | Gives a selected column or expression another name | Output column label |
| Table alias | Gives a table another name within the query | How the query refers to the table |
| ORDER BY | Sorts the query result | Row order |

## Common mistakes

- Assuming LIMIT 5 returns the five highest or newest records without using ORDER BY.
- Forgetting that row order is not guaranteed unless it is specified.
- Thinking an alias renames the original database column. It only labels the query result.
- Trying to use a SELECT alias in WHERE at the same query level.
- Reversing the numbers in MySQL's comma-style limit: LIMIT offset, row_count.
- Using aliases that are unclear or that make a query harder to understand.

## Key takeaways

- LIMIT controls how many rows MySQL returns.
- Use ORDER BY with LIMIT when you need a particular set of top or bottom results.
- An alias gives a column, expression, or table a temporary name within a query.
- Aliases improve readability, especially for calculated columns and multi-table queries.
- In MySQL, a SELECT alias can be used in ORDER BY, GROUP BY, and HAVING, but not in WHERE at the same query level.

**A useful way to remember it:** ORDER BY decides which rows come first, LIMIT decides how many to return, and aliases make the query's names easier to understand.
