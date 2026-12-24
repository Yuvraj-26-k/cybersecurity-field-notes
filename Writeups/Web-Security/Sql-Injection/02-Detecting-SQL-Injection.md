# Detecting SQL Injection Vulnerabilities

## 1. Introduction

SQL Injection can be detected by sending specially crafted input to application parameters and observing how the application responds.

## 2. Testing Techniques

### A. Single Quote Test

Payload:

```sql
'
```

A database error or unexpected response may indicate that user input is being included in an SQL query.

### B. Boolean-Based Testing

Try these inputs:

```sql
' OR '1'='1'--
```

```sql
' OR '1'='2'--
```

Compare the responses.

- If the responses are different, the input may be affecting the SQL query.
- Further testing is needed to confirm SQL Injection.

### C. Comment Testing

SQL comments can sometimes be used to ignore the remaining part of a query.

Examples:

```sql
--
```

```sql
#
```

Comment syntax depends on the database.

## 3. Practical Testing

During web security testing:

1. Identify input fields and URL parameters.
2. Send a normal request and observe the response.
3. Test special characters such as `'`.
4. Compare responses using controlled inputs.
5. Investigate database errors or unexpected behaviour.

## 4. Important Note

A single database error does not always prove SQL Injection. Confirm the vulnerability through repeatable tests.

## 5. Prevention

- Use parameterized queries.
- Avoid directly concatenating user input into SQL statements.
- Handle database errors securely.
- Validate input as an additional security layer.

## 6. What I Learned

SQL Injection detection involves testing application inputs and comparing responses to identify whether user input changes database query behaviour.

**Topic:** Web Security  
**Category:** SQL Injection