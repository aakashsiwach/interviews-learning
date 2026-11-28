# SQL Interview Questions

## 1. Find the second-highest employee salary

The exact query depends on whether “second highest” means the second distinct salary or the second employee row after sorting.

### Approach A: LIMIT and OFFSET (second distinct salary)

```sql
SELECT DISTINCT salary
FROM employees
WHERE salary IS NOT NULL
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

### Approach B: MAX() with a subquery

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (
  SELECT MAX(salary)
  FROM employees
);
```

### Approach C: DENSE_RANK() window function

```sql
SELECT salary
FROM (
  SELECT salary,
         DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
  FROM employees
  WHERE salary IS NOT NULL
) ranked
WHERE salary_rank = 2;
```

All three return the second-highest **distinct** salary. If the question asks for employee details, select employee columns in the ranked subquery and return all rows whose dense rank is 2.

## 2. Prevent SQL injection with a parameterized query

Example with Node.js and PostgreSQL:

```js
const result = await pool.query(
  "SELECT id, name FROM employees WHERE email = $1",
  [email]
);
```

The SQL structure is fixed; the input is passed separately as a parameter.
