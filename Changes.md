# Composite Index Investigation

## Step 1 — Initial Query Analysis

We executed the following query:

```sql
SELECT *
FROM orders
WHERE customer_id = 451
AND status = 'completed';
```

### Observation:

Using `EXPLAIN ANALYZE`, PostgreSQL initially performed a **Sequential Scan** when no proper index existed.

### What is happening?

A Sequential Scan means PostgreSQL is scanning the **entire table row by row**, which becomes very slow as data grows.

---

## Step 2 — Incorrect Index Creation

We created the following composite index:

```sql
CREATE INDEX idx_wrong ON orders(status, customer_id);
```

### Observation:

PostgreSQL used the index partially, but performance improvement was limited.

### Why this is a problem:

The query filters first by `customer_id`, but the index starts with `status`.

This violates the **Left-Most Prefix Rule**, meaning:

- PostgreSQL cannot efficiently use the index starting from `customer_id`
- It results in less optimal index usage

---

## Step 3 — Understanding the Issue

### Left-Most Prefix Rule:

In a composite index, PostgreSQL can only efficiently use the index **starting from the first column**.

For example:

Index:

```sql
(status, customer_id)
```

Efficient queries:

```sql
WHERE status = 'completed'
```

Not efficient:

```sql
WHERE customer_id = 451
```

Because the first column (`status`) is skipped.

---

## Step 4 — Correct Index Creation

We fixed the index by creating:

```sql
CREATE INDEX idx_correct ON orders(customer_id, status);
```

### Observation:

After running `EXPLAIN ANALYZE`, PostgreSQL used a **Bitmap Index Scan**, significantly improving performance.

Execution time dropped drastically.

---

## Step 5 — Why This Works

### What changed:

- The index now starts with `customer_id`, which matches the query filter
- PostgreSQL can quickly narrow down rows using the first column
- Then apply the second filter (`status`)

### Result:

- Efficient index usage
- Faster query execution
- Reduced data scanning

## Final Optimization Summary

## The corrected composite index (customer_id, status) ensures that PostgreSQL can efficiently filter records using the left-most prefix rule. This significantly improves query performance compared to the incorrect index ordering.

## Final Conclusion

- Indexes are not just about _having them_, but about **ordering them correctly**
- Incorrect column order leads to poor performance
- The **Left-Most Prefix Rule** is critical when designing composite indexes
- Matching index order with query filter order significantly improves performance

---
