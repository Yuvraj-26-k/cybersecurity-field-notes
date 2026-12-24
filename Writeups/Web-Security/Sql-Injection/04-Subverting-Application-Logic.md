# Subverting Application Logic Through SQL Injection

## 1. Introduction

Subverting application logic means changing how an application behaves by manipulating its SQL query.

An attacker may exploit SQL Injection to bypass security checks or change the result of a database operation.

## 2. Example: Login Bypass

Consider this SQL query:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = 'password123';
```

The application checks whether the username and password match.

An unsafe query may be vulnerable to this payload:

```sql
' OR '1'='1'--
```

This can change the query's logic and potentially bypass authentication.

## 3. Why Does It Work?

- `OR` adds another condition.
- `1=1` is always true.
- `--` comments out the remaining query in supported SQL syntax.

The result depends on how the application constructs the query.

## 4. Security Impact

- Authentication bypass.
- Unauthorized account access.
- Access to restricted functionality.
- Compromise of application data.

## 5. Prevention

- Use prepared statements and parameterized queries.
- Never build SQL queries through unsafe string concatenation.
- Implement secure authentication.
- Apply proper access controls.

## 6. What I Learned

SQL Injection can do more than expose database records. It can also change application logic and potentially bypass important security checks.

**Topic:** Web Security  
**Category:** SQL Injection