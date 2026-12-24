# Retrieving Hidden Data Through SQL Injection

## 1. Introduction

Web applications sometimes hide certain database records from normal users.

For example, an online shopping website may display only products from a selected category.

If the application contains SQL Injection, an attacker may manipulate the query to retrieve hidden records.

## 2. Normal SQL Query

Example:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

This query displays only products from the Gifts category that are marked as released.

## 3. Understanding the Vulnerability

If user input is not handled safely, an attacker may modify the query's conditions.

Example payload:

```sql
' OR 1=1--
```

The condition `1=1` is always true. Depending on how the application builds its query, this can cause additional records to appear.

## 4. Practical Learning

While studying SQL Injection in PortSwigger Web Security Academy, I learned how an attacker can manipulate application input to change database query behaviour.

The main objective is to understand how hidden records can become accessible through vulnerable SQL queries.

## 5. Security Impact

- Exposure of unreleased products.
- Access to restricted database records.
- Leakage of sensitive information.
- Unauthorized access to application data.

## 6. Prevention

- Use parameterized queries.
- Apply proper access controls.
- Avoid unsafe SQL query concatenation.
- Follow the principle of least privilege.

## 7. What I Learned

SQL Injection can allow users to retrieve database records that the application was not intended to display.

**Topic:** Web Security  
**Category:** SQL Injection