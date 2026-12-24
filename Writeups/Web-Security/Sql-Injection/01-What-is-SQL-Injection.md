# What Is SQL Injection (SQLi)?

## 1. Introduction

SQL Injection (SQLi) is a web security vulnerability that allows an attacker to interfere with the SQL queries made by an application to its database.

It happens when an application uses user input in an SQL query without properly handling that input.

## 2. How Does It Work?

Imagine a website has a login form.

The application uses this SQL query:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = '12345';
```

If user input is directly added to the query without proper protection, an attacker may change how the SQL query works.

## 3. Example Payload

```sql
' OR '1'='1'--
```

This payload attempts to change the original query's condition.

- `'` can break out of a quoted string.
- `OR '1'='1'` adds a condition that is always true.
- `--` comments out the remaining SQL query in databases that support this syntax.

The actual result depends on the application's query construction and database.

## 4. Types of SQL Injection

1. **In-band SQLi:** The attacker receives results through the same communication channel.
2. **Blind SQLi:** The attacker identifies vulnerabilities through changes in application behaviour.
3. **Out-of-band SQLi:** Data is retrieved through a different communication channel.

## 5. Possible Impact

- Unauthorized access to information.
- Reading sensitive database records.
- Bypassing authentication.
- Modifying or deleting database data.

## 6. Prevention

- Use parameterized queries (prepared statements).
- Validate user input.
- Apply least-privilege permissions to database accounts.
- Avoid displaying detailed database errors to users.

## 7. What I Learned

SQL Injection occurs when user input is incorrectly handled in SQL queries. Parameterized queries are one of the most effective ways to prevent this vulnerability.

**Topic:** Web Security  
**Category:** SQL Injection