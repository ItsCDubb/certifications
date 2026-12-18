# SQL Statements and Syntax

## What is a SQL statement?

A SQL statement is an instruction sent to a database. It tells the database what action to perform, such as selecting data or changing database objects.

A statement can contain several parts, but those parts must be arranged in a valid order.

For example:

```sql
SELECT first_name
FROM employee_demographics;
```

This is one SQL statement. It asks the database to return the `first_name` column from the `employee_demographics` table.

## The semicolon

A semicolon (`;`) marks the end of a SQL statement.

It does not mean "start a new line." Line breaks and indentation make SQL easier for people to read, but the semicolon is what marks the statement boundary.

These are two separate statements:

```sql
USE Parks_and_Recreation;

SELECT first_name
FROM employee_demographics;
```

The first statement selects the default database for the current connection. The second retrieves data.

### Why semicolon placement matters

This is valid:

```sql
SELECT first_name
FROM employee_demographics;
```

This is not valid as the intended query:

```sql
SELECT first_name;
FROM employee_demographics;
```

The semicolon ends the SELECT statement immediately after `first_name`. The database then encounters `FROM employee_demographics` as a separate, incomplete statement.

**Key point:** Keep the semicolon at the end of the complete SQL statement, not in the middle of it.

## Multiple statements in one script

A SQL editor can contain more than one statement. Each statement is ended with its own semicolon.

```sql
USE Parks_and_Recreation;

SELECT *
FROM employee_demographics;
```

This script contains two statements. The database processes them separately and in order when the entire script is executed.

## SQL keywords and formatting

Keywords such as `SELECT`, `FROM`, and `USE` are commonly written in uppercase. SQL keywords are not generally case-sensitive in MySQL, but consistent capitalization makes queries easier to scan.

For example, these are equivalent in MySQL:

```sql
SELECT first_name
FROM employee_demographics;
```

```sql
select first_name
from employee_demographics;
```

A common formatting convention is to put major clauses on separate lines.

## SQL syntax versus DBeaver behaviour

SQL defines the statements and their syntax. DBeaver is the application used to write and send those statements to the database.

In DBeaver, **Ctrl+Enter** executes the statement at the cursor (or the selected SQL, depending on the selection). If the cursor is inside a `USE` statement, DBeaver executes that statement; it does not produce a table of rows because `USE` does not retrieve data.

To see query results, execute the `SELECT` statement.

DBeaver also provides a script-execution command for running multiple statements in the editor. The exact menu or shortcut can depend on the active keymap and version.

## Common mistakes

- Forgetting the semicolon at the end of a statement.
- Placing a semicolon before the statement is complete.
- Assuming a line break ends a statement.
- Expecting every SQL statement to return rows.
- Confusing the editor's execution behaviour with SQL syntax.

## Key takeaways

- A SQL statement is a complete instruction to the database.
- A semicolon marks the end of a statement.
- A line break is for readability; it does not end a statement.
- A script can contain multiple statements.
- DBeaver sends statements to MySQL; it is not itself the SQL language.
