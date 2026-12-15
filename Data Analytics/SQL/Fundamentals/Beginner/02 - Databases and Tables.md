# Databases and Tables

## The basic structure

A database is an organized container for related data objects. In a relational database such as MySQL, tables are commonly used to store the actual records.

A useful way to picture the structure is:

```text
MySQL server
└── Database
    ├── Table
    │   ├── Column
    │   └── Row
    └── Table
```

- **Database:** A named collection of related database objects.
- **Table:** A structured collection of records.
- **Column:** A named field describing one kind of information.
- **Row:** One record in a table.

For example, an employee table might contain columns for an employee's first name, last name, and age. Each row would represent one employee record.

## Selecting a default database with USE

In MySQL, the `USE` statement selects which database is the default for subsequent statements on the current connection.

`USE` is supported by MySQL, but it is not part of standard SQL. It is a database-system-specific statement, so commands and methods for selecting a database can differ between database management systems.

DBeaver does not interpret `USE` itself. DBeaver is the SQL client that sends the statement to the connected database server; the MySQL server processes it and changes the default database for that connection.

```sql
USE Parks_and_Recreation;
```

This tells MySQL to use the `Parks_and_Recreation` database by default.

The statement does not display the database's tables or return table rows. It changes the context in which later statements are interpreted.

The selected database applies to the current connection. A different connection may have a different default database.

## Referring to a table by its database and table names

You do not have to run `USE` first if you specify the database name directly in the query.

```sql
SELECT *
FROM Parks_and_Recreation.employee_demographics;
```

The general form is:

```text
database_name.table_name
```

This is called a qualified table name. It tells MySQL exactly which database contains the table.

Compare the two approaches:

**Choose a default database first:**

```sql
USE Parks_and_Recreation;

SELECT *
FROM employee_demographics;
```

**Specify the database in the query:**

```sql
SELECT *
FROM Parks_and_Recreation.employee_demographics;
```

Both approaches can retrieve data from the same table.

## Why this matters in DBeaver

DBeaver displays database connections and their database objects in its navigation panel. The navigation panel is a view of the server's available objects; it is separate from the SQL statements you write in the editor.

If a connection is established but a database or its tables are not visible in the navigator, that is a DBeaver navigation or metadata-display issue to investigate. It does not, by itself, change the meaning of a SQL query.

## Common mistakes

- Treating a database and a table as if they were the same thing.
- Assuming `USE database_name;` returns data.
- Forgetting to include the database name when no default database has been selected.
- Assuming the default database selected in one connection automatically applies to every other connection.

## Key takeaways

- A database contains tables and other database objects.
- A table contains rows and columns.
- `USE database_name;` sets the default database for the current connection.
- `database_name.table_name` identifies a table without relying on the default database.
