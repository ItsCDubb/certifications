# String Functions

String functions let you inspect and transform text values inside a query. They are useful when preparing names, standardizing text for reports, locating characters, or extracting part of a value.

The examples in this lesson use the `Parks_and_Recreation` database and the `employee_demographics` table.

> These functions change the values returned by the query. They do not modify the stored records. Updating the underlying table requires a separate data-changing statement.

## Combining and formatting text

### CONCAT()

`CONCAT()` combines two or more strings into one value.

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name
FROM employee_demographics;
```

The space between the quotation marks is a literal text value. It separates the first and last names in the result.

### UPPER() and LOWER()

- `UPPER()` converts text to uppercase.
- `LOWER()` converts text to lowercase.

```sql
SELECT
    UPPER(first_name) AS first_name_upper,
    LOWER(last_name) AS last_name_lower,
    gender,
    CONCAT(first_name, ' ', last_name) AS full_name
FROM employee_demographics;
```

This combines calculated expressions with ordinary columns in one SELECT list. Each selected item must be separated by a comma.

The functions affect the query result, not the original values stored in the table.

## Replacing text with REPLACE()

`REPLACE()` searches a string for matching text and replaces every occurrence with the replacement value.

### Syntax

```sql
REPLACE(original_text, text_to_find, replacement_text)
```

For example:

```sql
SELECT REPLACE('database', 'a', '@');
```

Returns:

```text
d@t@b@se
```

### Working with a table

```sql
USE Parks_and_Recreation;

SELECT
    first_name,
    last_name,
    REPLACE(first_name, 'a', '@') AS modified_name
FROM employee_demographics;
```

The calculated column shows the first name with lowercase `a` characters replaced by `@`. The source column remains unchanged.

## Finding text with LOCATE()

`LOCATE()` searches for text inside another string and returns the position of its first occurrence.

### Syntax

```sql
LOCATE(search_text, original_text)
```

For example:

```sql
SELECT LOCATE('a', 'database');
```

The result is `2`, because the first lowercase `a` is the second character.

### Working with a table

```sql
USE Parks_and_Recreation;

SELECT
    first_name,
    last_name,
    LOCATE('a', first_name) AS located_text
FROM employee_demographics;
```

The first argument is the text being searched for. The second argument is the string or column being searched.

Important behavior:

- Positions start at **1**, not 0.
- `LOCATE()` returns the position of the first occurrence.
- If the search text is not found, it returns `0`.

For example:

```sql
SELECT LOCATE('a', 'banana');
```

Returns `2`, because the first occurrence is at position 2.

## Extracting text with SUBSTRING()

`SUBSTRING()` extracts part of a string, beginning at a specified position.

### Syntax

```sql
SUBSTRING(original_text, start_position, length)
```

The length argument is optional in MySQL.

For example:

```sql
SELECT SUBSTRING('Christopher', 1, 5);
```

Returns:

```text
Chris
```

- `'Christopher'` is the original string.
- `1` is the starting position.
- `5` is the maximum number of characters to return.

### Omitting the length argument

If the length is omitted, MySQL returns the text from the starting position through the end of the string.

```sql
SELECT SUBSTRING('Christopher', 1);
```

Returns the full string, `Christopher`.

This is useful when the required number of characters is not known in advance. If the value is shorter than a specified maximum length, MySQL simply returns the characters available; it does not need to pad the result.

### One-based positions versus zero-based indexes

MySQL string functions such as `SUBSTRING()` and `LOCATE()` use positions that begin at 1. Many programming languages use zero-based indexes.

| Character in `Christopher` | MySQL position | Python index |
| --- | ---: | ---: |
| C | 1 | 0 |
| h | 2 | 1 |
| r | 3 | 2 |
| i | 4 | 3 |
| s | 5 | 4 |
| t | 6 | 5 |

For the ordinary character positions shown:

- MySQL position = programming-language index + 1.
- Programming-language index = MySQL position - 1.

The conventions are different; neither should be assumed to apply to every language or function.

## Functions covered so far

| Function | Purpose | Example |
| --- | --- | --- |
| `CONCAT()` | Combines strings | `CONCAT(first_name, ' ', last_name)` |
| `UPPER()` | Converts text to uppercase | `UPPER(first_name)` |
| `LOWER()` | Converts text to lowercase | `LOWER(last_name)` |
| `REPLACE()` | Replaces matching text | `REPLACE(first_name, 'a', '@')` |
| `LOCATE()` | Finds the first position of text | `LOCATE('a', first_name)` |
| `SUBSTRING()` | Extracts text from a starting position | `SUBSTRING(first_name, 1, 3)` |

## Common mistakes and reminders

- Forgetting a comma between expressions in the SELECT list.
- Assuming a string function changes the stored table value.
- Reversing the arguments to `LOCATE()`: the search text comes first, followed by the string being searched.
- Expecting `LOCATE()` to return 0-based positions. Its positions start at 1, and 0 means no match.
- Assuming `SUBSTRING()` always requires a length. In MySQL, omitting it returns the remainder of the string.
- Confusing a SQL string position with a programming-language index.

## Practical exercises and progress

| Exercise | Topic | Status |
| --- | --- | --- |
| 01 — Employee Names | `CONCAT()`, `UPPER()`, and aliases | Completed |
| 02 — Standardizing Employee Names | `UPPER()`, `LOWER()`, and `CONCAT()` | Completed |
| 03 — Finding and Replacing Text | `REPLACE()` and `LOCATE()` | Completed |
| 04 — Extracting Text | `SUBSTRING()` | Introduced; practical exercise pending |

### Exercise 01 — Employee Names

The goal was to produce a full name, include gender, and display the first name in uppercase. The exercise also reinforced that commas separate every selected column or expression.

### Exercise 02 — Standardizing Employee Names

The query used `UPPER()`, `LOWER()`, and `CONCAT()` together. Meaningful aliases such as `first_name_upper`, `last_name_lower`, and `full_name` make calculated output easier to understand.

### Exercise 03 — Finding and Replacing Text

The exercise used `REPLACE()` to replace lowercase `a` characters in `first_name` with `@`, then used `LOCATE()` to find the first position of lowercase `a`.

Both queries were completed successfully. The `LOCATE()` result was given the alias `located_text`.

### Exercise 04 — Extracting Text

The current practice task is to return:

1. `first_name`
2. `last_name`
3. The first three characters of `first_name`, using `SUBSTRING()` and the alias `name_prefix`.

The next step is to complete and review the query against the classroom database.

## Learning status

This document records the functions introduced and the exercises completed so far. The topic remains in progress. Add new functions and examples as they are covered; do not treat the lesson as complete merely because this reference exists.
