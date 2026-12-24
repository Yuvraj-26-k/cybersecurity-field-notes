# Finding Columns with Useful Data Types

## 1. Introduction

After identifying the number of columns in a UNION attack, the next step is to find which columns can accept specific data types.

For example, some columns may accept numbers while others accept text.

## 2. Why Is This Important?

A UNION attack requires corresponding columns to have compatible data types.

If we try to place text in a column that only accepts an incompatible data type, the database may return an error.

## 3. Testing with NULL

Suppose the original query contains three columns.

We can test them using:

```sql
' UNION SELECT NULL,NULL,NULL--
```

## 4. Testing Which Column Accepts Text

Replace one NULL value at a time with a text string.

Example:

```sql
' UNION SELECT 'test',NULL,NULL--
```

```sql
' UNION SELECT NULL,'test',NULL--
```

```sql
' UNION SELECT NULL,NULL,'test'--
```

Observe the application response.

If the word `test` appears, that column can accept text.

## 5. My Practical Lab Result

During my PortSwigger Web Security Academy practice:

- I identified three columns.
- I tested the columns using NULL values.
- I replaced individual NULL values with text.
- I found that the second column accepted text.
- I confirmed this using a marker string in the response.

## 6. Security Impact

Identifying text-compatible columns helps an attacker retrieve information from other database tables through a UNION attack.

## 7. Prevention

- Use parameterized SQL queries.
- Avoid directly inserting user input into SQL statements.
- Restrict database permissions.
- Validate and handle application input securely.

## 8. What I Learned

Finding columns with useful data types is an important step in a UNION attack. It helps determine where retrieved information can be displayed.

**Platform:** PortSwigger Web Security Academy  
**Topic:** Web Security  
**Category:** SQL Injection