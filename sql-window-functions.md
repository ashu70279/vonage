# SQL Window Functions — Short Prep Guide

---

## What is a Window Function?

A **window function** (also called *analytic function*) operates on a **set of rows related to the current row**, without collapsing them like `GROUP BY` does. It lets you keep all rows visible while computing aggregates or rankings across them.

**Syntax:**
```sql
function_name() OVER (
  [PARTITION BY column]
  [ORDER BY column [ASC|DESC]]
)
```

---

## The `OVER` Clause

| Clause | Purpose |
|---|---|
| `OVER ()` | One window = all rows in result set |
| `OVER (PARTITION BY dept)` | One window per unique value in `dept` |
| `OVER (PARTITION BY dept ORDER BY salary DESC)` | Windowed + sorted |

---

## 1. Aggregate as Window Function

```sql
-- Max salary in each dept alongside every employee row
SELECT e.*,
  MAX(salary) OVER (PARTITION BY department_name) AS dept_max_salary
FROM employee e;
```

> Without `PARTITION BY`, `MAX()` applies to all rows globally.

---

## 2. `ROW_NUMBER()`

Assigns a **unique sequential integer** to every row. Duplicates get different numbers.

```sql
SELECT e.*,
  ROW_NUMBER() OVER (PARTITION BY department_name ORDER BY employee_id) AS rn
FROM employee e;
```

**Use case — first 2 employees hired per dept:**
```sql
SELECT * FROM (
  SELECT e.*,
    ROW_NUMBER() OVER (PARTITION BY department_name ORDER BY employee_id) AS rn
  FROM employee e
) x
WHERE x.rn < 3;
```

---

## 3. `RANK()`

Assigns rank based on `ORDER BY`. **Ties get the same rank**, but the **next rank is skipped**.

```sql
-- Rank employees by salary desc within each dept
SELECT e.*,
  RANK() OVER (PARTITION BY department_name ORDER BY salary DESC) AS rnk
FROM employee e;
```

Example output for Admin (salaries: 5000, 4000, 4000, 2000):

| Salary | RANK |
|--------|------|
| 5000   | 1    |
| 4000   | 2    |
| 4000   | 2    |
| 2000   | **4** ← skipped 3 |

**Use case — top 3 earners per dept:**
```sql
SELECT * FROM (
  SELECT e.*,
    RANK() OVER (PARTITION BY department_name ORDER BY salary DESC) AS rnk
  FROM employee e
) x
WHERE x.rnk < 4;
```

---

## 4. `DENSE_RANK()`

Same as `RANK()` but **does NOT skip** ranks after ties.

```sql
SELECT e.*,
  DENSE_RANK() OVER (PARTITION BY department_name ORDER BY salary DESC) AS drnk
FROM employee e;
```

| Salary | RANK | DENSE_RANK |
|--------|------|------------|
| 5000   | 1    | 1          |
| 4000   | 2    | 2          |
| 4000   | 2    | 2          |
| 2000   | **4** | **3** ← no gap |

---

## ROW_NUMBER vs RANK vs DENSE_RANK (Summary)

| Function | Duplicates | Skips Rank? |
|---|---|---|
| `ROW_NUMBER()` | Always unique | N/A |
| `RANK()` | Same rank for ties | Yes |
| `DENSE_RANK()` | Same rank for ties | No |

---

## 5. `LAG()`

Returns the value from a **previous row** within the window.

```sql
LAG(column, offset, default) OVER (PARTITION BY ... ORDER BY ...)
```

```sql
SELECT e.*,
  LAG(salary, 1, 0) OVER (PARTITION BY department_name ORDER BY employee_id) AS prev_salary
FROM employee e;
```

- `offset = 1` → 1 row back (default)
- `default = 0` → returned when no previous row exists (otherwise `NULL`)

---

## 6. `LEAD()`

Returns the value from a **following row** within the window.

```sql
SELECT e.*,
  LEAD(salary) OVER (PARTITION BY department_name ORDER BY employee_id) AS next_salary
FROM employee e;
```

---

## LAG Use Case — Compare Salary vs Previous Employee

```sql
SELECT e.*,
  CASE
    WHEN e.salary > LAG(salary) OVER (PARTITION BY department_name ORDER BY employee_id)
      THEN 'Higher than previous employee'
    WHEN e.salary < LAG(salary) OVER (PARTITION BY department_name ORDER BY employee_id)
      THEN 'Lower than previous employee'
    ELSE 'Same as previous employee'
  END AS salary_range
FROM employee e;
```

---

## Quick Interview Cheat Sheet

| Function | What it does |
|---|---|
| `ROW_NUMBER()` | Unique row number, no gaps, no ties |
| `RANK()` | Ties share rank, next rank skipped |
| `DENSE_RANK()` | Ties share rank, no skipping |
| `LAG(col, n, default)` | Value from n rows **before** current |
| `LEAD(col, n, default)` | Value from n rows **after** current |
| `MAX/MIN/SUM/AVG/COUNT` + `OVER()` | Aggregate without collapsing rows |

**Classic interview problems solved with window functions:**
- Top N records per group → `RANK()` or `DENSE_RANK()` + subquery
- First/last N joined employees per dept → `ROW_NUMBER()` + subquery
- Compare current row with previous/next → `LAG()` / `LEAD()`
- Show dept-level aggregate alongside each row → `MAX() OVER (PARTITION BY ...)`
