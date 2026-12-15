# SELECT and FROM

## What do SELECT and FROM do?

`SELECT` and `FROM` are two of the central clauses in a SQL query.

- `SELECT` identifies the columns or expressions you want returned.
- `FROM` identifies the table (or other data source) from which the data is read.

A basic query looks like this:

```sql
SELECT first_name
FROM employee_demographics;
```

Read it in plain English:

"Return the first_name column from the employee_demographics table."

## Selecting every column with *

An asterisk (`*`) means all columns in the selected table.

```sql
SELECT *
FROM employee_demographics;
```

This is useful when first exploring a table because it lets you inspect the available data.

When you know which fields you need, selecting specific columns is often clearer:

```sql
SELECT first_name, last_name
FROM employee_demographics;
```

The comma separates the requested column names.

## Selecting more than one column

List each column after `SELECT`, separated by commas:

```sql
SELECT first_name, last_name, age
FROM employee_demographics;
```

The order of the column names in the SELECT clause determines the order in which those columns appear in the result.

## The table name in FROM

The table named after `FROM` must be available in the database context being used.

If `Parks_and_Recreation` is already the default database for the connection:

```sql
SELECT *
FROM employee_demographics;
```

If it is not the default database, qualify the table name:

```sql
SELECT *
FROM Parks_and_Recreation.employee_demographics;
```

## A query is a request, not a change to the table

A basic SELECT query reads data and returns a result set. It does not modify the rows stored in the table.

This distinction matters: viewing data with SELECT is different from statements that insert, update, or delete records.

## Common mistakes

- Misspelling a column or table name.
- Using a table name that is not in the selected database.
- Forgetting commas between column names.
- Putting a semicolon before the FROM clause.
- Assuming `SELECT *` means every table in the database. It means every column in the table named in FROM.

## Key takeaways

- `SELECT` specifies what data to return.
- `FROM` specifies where to read that data from.
- `*` selects all columns from the named table.
- Multiple columns are separated by commas.
- A basic SELECT query reads data; it does not alter the source table.
