# SQL Injection: UNION Attacks

## 1. Introduction

A UNION attack is a SQL Injection technique used to retrieve data from other database tables by combining the results of multiple SQL queries.

The SQL `UNION` operator combines the results of two or more SELECT statements.

## 2. Basic UNION Syntax

```sql
SELECT column1, column2 FROM table1
UNION
SELECT column1, column2 FROM table2;
```

## 3. Important Requirements

For a UNION attack to work:

1. Both SELECT statements must return the same number of columns.
2. Corresponding columns must have compatible data types.

## 4. Practical Testing

In PortSwigger Web Security Academy, I learned to:

- Identify the number of columns.
- Find which columns accept text.
- Use UNION SELECT to combine query results.
- Retrieve information from the database.

Example:

```sql
' UNION SELECT NULL,NULL,NULL--
```

This is an example for testing a query with three columns. The actual number depends on the target query.

## 5. Finding a Text-Compatible Column

Example:

```sql
' UNION SELECT NULL,'test',NULL--
```

If the word `test` appears in the application response, the second column can accept text.

## 6. Security Impact

- Unauthorized database information disclosure.
- Exposure of sensitive records.
- Access to information from other database tables.

## 7. Prevention

- Use parameterized queries.
- Avoid unsafe SQL query construction.
- Restrict database permissions.
- Handle user input securely.

## 8. What I Learned

UNION attacks allow an attacker to combine query results and potentially retrieve information from other database tables through SQL Injection.

**Platform:** PortSwigger Web Security Academy  
**Topic:** Web Security  
**Category:** SQL Injection