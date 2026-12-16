1. What is composite key ?
2. Index - Primary and others.
3. Outer join vs Inner Join
4. Relationship of jpa vs hibernate
5. JPA - Explain how to implement @ManyToMany, @ManyToOne and @OneToOne annotations.
6. How to use composite key in JPA ?
7. Which object is locked in Synchronized Map ?
8. Which object is locked in Synchronized Map ?

9. 2) Write an SQL Query to return employee Name and Department name where Employee Table have EMpID, Name , dept, salary and Department table have dept_id and dept_name
3) Wrtire an SQL query to return Emp Name and Department name , Also return the Employees who are not assgined to any department yet
4) What is LEFT Outer Join
5) Write a Query to return the department name  , max min and average salary of that department

5 Again in depth question on the DB isolation levels in which scenario to use what. Lots of why
and how

10. Self Join
SQL Question on Self Join
Question : Give first name, last name of employee and their manager whose country is India
SQL : 
SELECT 

    e.first_name, e.last_name,

    m.first_name, m.last_name

FROM

    employees e

        INNER JOIN

    employees m 

	ON m.employee_id = e.manager_id

WHERE e.country = 'India'
https://www.sqltutorial.org/sql-self-join/

10. How can you calculate the average salary of employees grouped by their department while also filtering out departments with less than five employees?
    SELECT department_id, AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id
HAVING COUNT(employee_id) >= 5;

20.


---

# BATCH 8 — Database.md: Composite keys, Indexes, Joins + SQL queries, JPA vs Hibernate + mappings, Isolation levels
Covers: (A) Composite key, and how to use one in JPA (Q1 + Q6), (B) Indexes: primary and others (Q2), (C) Inner vs outer joins, the SQL queries (employee + department, unassigned employees, LEFT OUTER JOIN, min/max/avg per department, self join, `HAVING`) (Q3, Q9, Q10), (D) JPA vs Hibernate and `@ManyToOne` / `@OneToOne` / `@ManyToMany` (Q4, Q5), (E) Database isolation levels, which one for which scenario (Q5 "again").
Still to come in Database.md: Q7/Q8 "which object is locked in a synchronized map" (next batch, with the concurrency questions).
Follow-up answers are included inside each question (section 5).

Reference schema used in the SQL answers:
```sql
CREATE TABLE department (dept_id INT PRIMARY KEY, dept_name VARCHAR(80) NOT NULL);
CREATE TABLE employee (
  emp_id INT PRIMARY KEY, name VARCHAR(100) NOT NULL,
  dept INT NULL REFERENCES department(dept_id),          -- NULL = not yet assigned
  salary NUMERIC(12,2) NOT NULL,
  manager_id INT NULL REFERENCES employee(emp_id),
  country VARCHAR(40)
);
```

---

# QA. Composite Key, and Composite Keys in JPA (Q1 + Q6)

## 1. Production Outage Scenario
**Inventory sync, 03:00.** Two warehouse importers run concurrently after a retry. In the morning, the storefront shows double stock for 9,000 SKUs and sells 2,100 units that do not exist.

- **Metrics:** `inventory` row count jumped from 4.1M to 5.0M overnight. `SELECT sku, warehouse_id, COUNT(*) ... HAVING COUNT(*) > 1` returns 880k duplicates. Oversell complaints and a surge in cancellations.
- **Also seen:** a JPA-based admin tool "updates" an inventory row but creates a new one each time for some records.

## 2. Root Cause & Broken Code
The table has a surrogate key only, so nothing stops two rows for the same `(warehouse_id, sku)`. In the JPA tool, the composite key class has no `equals`/`hashCode`, so Hibernate cannot tell that two key instances are the same row.
```sql
-- BROKEN
CREATE TABLE inventory (
  id BIGSERIAL PRIMARY KEY,
  warehouse_id INT, sku TEXT, qty INT            -- business identity is NOT constrained
);
-- importer: plain INSERT, retried → duplicates
```
```java
// BROKEN: composite key class
@Embeddable
public class InventoryKey implements Serializable {
    private int warehouseId;
    private String sku;
    // no equals/hashCode, not Serializable-safe, mutable without discipline
}
```

## 3. Staff-Level Fix
```sql
CREATE TABLE inventory (
  warehouse_id INT  NOT NULL,
  sku          TEXT NOT NULL,
  qty          INT  NOT NULL CHECK (qty >= 0),
  version      BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (warehouse_id, sku)                -- composite PK = the business identity
);
-- idempotent importer
INSERT INTO inventory (warehouse_id, sku, qty) VALUES (?, ?, ?)
ON CONFLICT (warehouse_id, sku) DO UPDATE SET qty = EXCLUDED.qty, version = inventory.version + 1;
-- MySQL: INSERT ... ON DUPLICATE KEY UPDATE qty = VALUES(qty)
```
Cleaning the duplicates (keep the newest) before adding the constraint:
```sql
DELETE FROM inventory a USING inventory b
WHERE a.warehouse_id = b.warehouse_id AND a.sku = b.sku AND a.ctid < b.ctid;   -- Postgres; use ROW_NUMBER() elsewhere
```
**JPA with `@EmbeddedId`:**
```java
@Embeddable
public record InventoryKey(@Column(name = "warehouse_id") int warehouseId,
                           @Column(name = "sku") String sku) implements Serializable {}
// Java records give a correct equals/hashCode automatically. Hibernate 6 supports records as embeddables.

@Entity @Table(name = "inventory")
public class Inventory {
    @EmbeddedId private InventoryKey id;
    private int qty;
    @Version private long version;
    protected Inventory() {}
    public Inventory(InventoryKey id, int qty) { this.id = id; this.qty = qty; }
}

interface InventoryRepo extends JpaRepository<Inventory, InventoryKey> {
    List<Inventory> findByIdWarehouseId(int warehouseId);                // query by part of the key: note the property path "id.warehouseId"
}
```
**Alternative with `@IdClass`** (key fields live directly on the entity):
```java
public class InventoryId implements Serializable {
    private int warehouseId; private String sku;
    public InventoryId() {}
    @Override public boolean equals(Object o) { return o instanceof InventoryId i && warehouseId == i.warehouseId && Objects.equals(sku, i.sku); }
    @Override public int hashCode() { return Objects.hash(warehouseId, sku); }
}
@Entity @IdClass(InventoryId.class)
public class Inventory2 { @Id int warehouseId; @Id String sku; int qty; }
```
**Child table whose key includes the parent key (`@MapsId`):**
```java
@Embeddable record OrderLineId(UUID orderId, int lineNo) implements Serializable {}

@Entity class OrderLine {
    @EmbeddedId OrderLineId id;
    @MapsId("orderId") @ManyToOne(fetch = LAZY) @JoinColumn(name = "order_id") Order order;   // FK column is also part of the PK
    String sku; int qty;
}
```

## 4. Concepts & Internals
- **Composite key:** a primary key made of two or more columns whose **combination** is unique (each column alone may repeat). Typical for join tables, line items `(order_id, line_no)`, and per-scope data `(tenant_id, id)`.
- **Natural vs surrogate:** a natural/composite key encodes the business identity and enforces it for free; a surrogate (`BIGINT`/UUID) is a technical key that is short and stable. Many teams use a surrogate PK **plus** a `UNIQUE` constraint on the natural key.
- **Index consequences:** the PK index is on `(warehouse_id, sku)`, so lookups on `warehouse_id` alone use it (leftmost prefix), but lookups on `sku` alone do not (they need a separate index).
- **JPA rules:** the key class must be `Serializable`, have a public/protected no-arg constructor (records are handled), and implement `equals`/`hashCode`, because the persistence context uses the id as a map key (`em.find`, first-level cache, `merge` identity). Without them, `em.find(Inventory.class, new InventoryKey(1,"A"))` can return a second, distinct instance and `merge` of a detached object may `INSERT` instead of `UPDATE`.

Example: row `(1, 'A')` exists. `INSERT (1,'A')` again → unique violation (or the upsert path). `INSERT (1,'B')` and `(2,'A')` succeed, because the *combination* differs.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** wide keys make every secondary index bigger (in InnoDB, secondary indexes store the PK), and foreign keys referencing a composite PK carry all the columns. JPA composite-key code is more verbose, and Spring Data derived queries need nested property paths (`findByIdSku`).

**Q: Composite PK vs surrogate PK + unique constraint: which do you choose, and why?**
| | Composite natural PK | Surrogate PK + `UNIQUE (natural cols)` |
|---|---|---|
| Child FK size | Wide (all key columns repeated) | Narrow (one column) |
| Identity enforced | Yes | Yes (via the unique constraint) |
| Business key changes | Painful (cascading updates) | Easy (update one column) |
| Join/ORM ergonomics | Verbose | Simple (`findById`) |
| Pure link tables | **Best** (`PRIMARY KEY (a_id, b_id)`, no extra column) | Wasteful |
Rule: use a composite PK for pure association tables and immutable natural identities; use a surrogate PK plus a unique constraint for entities that other tables reference heavily or whose business key may change. Never skip the uniqueness constraint.

**Q: `@EmbeddedId` vs `@IdClass`: when do you use each?**
`@EmbeddedId` groups the key into one embeddable object (clean for `findById`, and reusable in the child through `@MapsId`), but queries must go through `id.field`. `@IdClass` leaves the key fields as ordinary fields on the entity (JPQL reads naturally as `i.sku`), and the key class is only a shell that must **mirror** the field names and types. Prefer `@EmbeddedId` for new code, and use `@IdClass` when you need to query individual key fields directly or when mapping a legacy schema.
```java
// JPQL difference
"select i from Inventory i where i.id.sku = :sku"      // @EmbeddedId
"select i from Inventory2 i where i.sku = :sku"        // @IdClass
```

---

# QB. Indexes: Primary and Others (Q2)

## 1. Production Outage Scenario
**Login service, Tuesday 09:00 peak.** The `users` table reaches 80M rows. Login p99 goes from 40ms to 9s, and the DB CPU stays at 100%.

- **Metrics:** `pg_stat_statements` shows `SELECT ... FROM users WHERE LOWER(email) = $1` as 94% of total time; the plan is `Seq Scan on users`. An index on `email` exists. Meanwhile, the write path for `orders` is slow because the table has 19 indexes.
- **Impact:** a login outage that autoscaling cannot fix: the bottleneck is the DB.

## 2. Root Cause & Broken Code
The query wraps the column in a function (`LOWER(email)`), so a plain B-tree on `email` cannot be used (the planner would need an index on the *expression*). Separately, the team added an index for every slow query and never removed any.
```sql
-- BROKEN
CREATE INDEX ix_users_email ON users (email);
SELECT id, password_hash FROM users WHERE LOWER(email) = LOWER(:email);        -- seq scan
SELECT * FROM orders WHERE customer_id = :c AND status = 'OPEN' ORDER BY created_at DESC LIMIT 20;
CREATE INDEX ix_a ON orders (customer_id);  CREATE INDEX ix_b ON orders (status);   -- two weak indexes instead of one good one
```

## 3. Staff-Level Fix
```sql
-- 1) Index the expression the query actually uses (or normalize on write and query the plain column)
CREATE UNIQUE INDEX CONCURRENTLY ux_users_email_lower ON users (LOWER(email));   -- CONCURRENTLY: no long write lock (Postgres)

-- 2) One composite index shaped for the query: equality columns first, then the sort column
CREATE INDEX CONCURRENTLY ix_orders_cust_status_created ON orders (customer_id, status, created_at DESC);

-- 3) Covering index: the query is answered from the index alone (index-only scan)
CREATE INDEX CONCURRENTLY ix_orders_cover ON orders (customer_id, created_at DESC) INCLUDE (status, total);

-- 4) Partial index: tiny index for a hot subset
CREATE INDEX CONCURRENTLY ix_orders_open ON orders (customer_id, created_at) WHERE status = 'OPEN';

-- 5) Remove dead weight (Postgres): indexes never used
SELECT relname, indexrelname, idx_scan, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_stat_user_indexes WHERE idx_scan = 0 ORDER BY pg_relation_size(indexrelid) DESC;
DROP INDEX CONCURRENTLY ix_a;
```
Verify with the plan and the real numbers:
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT id FROM users WHERE LOWER(email) = 'a@b.com';
--  Index Scan using ux_users_email_lower ... (actual time=0.04..0.05 rows=1)  Buffers: shared hit=4
```
For MySQL the equivalents: `CREATE INDEX ... ((LOWER(email)))` (functional index 8.0.13+), `ALGORITHM=INPLACE, LOCK=NONE` for online DDL, `EXPLAIN ANALYZE`, invisible indexes (`ALTER INDEX ... INVISIBLE`) to test the removal of an index safely.

## 4. Concepts & Internals
- **B+tree:** the default index. A balanced, sorted tree with wide nodes (often 3–4 levels for hundreds of millions of rows), so a lookup is O(log n) with about 3–4 page reads. Leaves are linked, so range scans and `ORDER BY` are efficient.
- **Primary index:** enforces uniqueness and NOT NULL. In **InnoDB (MySQL)** the table *is* the primary key B+tree (**clustered index**): rows are stored in PK order, and secondary indexes store the PK value as the row pointer (so a wide PK bloats every secondary index, and a random UUID PK causes page splits and fragmentation; prefer time-ordered ids such as UUIDv7/ULID). In **PostgreSQL** the table is a heap, and the PK is an ordinary unique B-tree pointing to the heap tuple (`ctid`).
- **Secondary (non-clustered) indexes:** any additional index, which costs space and **write amplification** (every INSERT/UPDATE/DELETE maintains all indexes).
- **Composite index and the leftmost-prefix rule:** an index on `(a, b, c)` serves filters on `a`, `a,b`, `a,b,c` and ordering by them, but not `b` alone. Column order: equality columns first, then range/sort columns last (columns after a range predicate cannot be used to seek).
- **Selectivity/cardinality:** an index pays off when it narrows the rows to a small fraction; an index on a boolean or low-cardinality status alone is usually ignored, because a sequential scan is cheaper.
- **Other types:** hash (equality only), GIN (arrays, JSONB, full text), GiST/SP-GiST (geometry, ranges), BRIN (huge append-only tables ordered by time, tiny size), full-text, and bitmap indexes (Oracle).
- **Covering index / index-only scan:** all needed columns are in the index, so the heap is never touched.

Example: `orders(customer_id, status, created_at)` and `WHERE customer_id=7 AND status='OPEN' ORDER BY created_at DESC LIMIT 20`: the tree seeks to `(7,'OPEN')`, reads the first 20 entries in reverse order, and stops. No sort, no scan.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** each index slows writes and uses disk and cache; `CREATE INDEX CONCURRENTLY` takes longer, needs two table scans, and can leave an `INVALID` index on failure. Over-indexing is as harmful as under-indexing. Index design must follow the real query mix, and change with it.

**Q: Order the columns for `WHERE status = ? AND created_at > ? ORDER BY created_at` and for a query that filters on `a = ? AND b > ? AND c = ?`.**
For the first: `(status, created_at)`. Equality on `status` locates the contiguous slice, and `created_at` within it is already sorted, so both the range filter and the `ORDER BY` use the index. `(created_at, status)` would range-scan *all* statuses and filter the rest. For the second: `(a, c, b)`, with the equality columns `a, c` before the range column `b`; with `(a, b, c)` the predicate on `c` can only be applied as a filter after seeking on `a, b`.
```sql
CREATE INDEX ix_ev ON events (status, created_at);
EXPLAIN SELECT * FROM events WHERE status = 'NEW' AND created_at > now() - interval '1 day' ORDER BY created_at;
-- Index Scan using ix_ev (no Sort node in the plan)
```

**Q: The index exists but the planner ignores it. How do you find out why?**
Checklist, in order: (1) `EXPLAIN (ANALYZE, BUFFERS)` to see the real plan; (2) **function or cast on the column** (`LOWER(col)`, `col::text`, `DATE(ts)`, implicit type mismatch like comparing a `varchar` column to a number) → use an expression index or fix the type; (3) **leading wildcard** `LIKE '%abc'` → use `pg_trgm` GIN or a reversed index; (4) **low selectivity**, where the planner correctly prefers a seq scan; (5) **stale statistics** → `ANALYZE` (or `ALTER TABLE ... SET STATISTICS`); (6) `OR` conditions across different columns → rewrite with `UNION ALL` or use bitmap OR; (7) wrong column order; (8) a small table, where a seq scan is cheaper; (9) the index is `INVALID` after a failed concurrent build.
```sql
SELECT indexrelid::regclass, indisvalid FROM pg_index WHERE NOT indisvalid;   -- find invalid indexes
SET enable_seqscan = off; EXPLAIN SELECT ...;                                   -- diagnostic only: can the index be used at all?
```

---

# QC. Joins and the SQL Questions (Q3, Q9, Q10)

## 1. Production Outage Scenario
**Payroll run, 1st of the month, 06:00.** Finance finds that 412 employees (all joined this month, not yet assigned to a department) were **not paid**. A "department cost" dashboard also silently omits an empty department, and the manager-hierarchy report is missing the CEO.

- **Alerts:** none from monitoring: the query ran fast and returned *successfully*, just with missing rows. Detected by employees raising tickets.
- **Impact:** missed salaries, an emergency off-cycle payment, and a trust incident.

## 2. Root Cause & Broken Code
`INNER JOIN` returns only rows that match on **both** sides. Employees with `dept IS NULL` (and managers with `manager_id IS NULL`) disappear. A second, subtler bug: putting a filter on the right table in the `WHERE` clause turns a `LEFT JOIN` back into an inner join.
```sql
-- BROKEN: silently drops employees with no department
SELECT e.name, d.dept_name
FROM employee e JOIN department d ON d.dept_id = e.dept;

-- BROKEN: LEFT JOIN neutralized by the WHERE filter on the right table
SELECT e.name, d.dept_name
FROM employee e LEFT JOIN department d ON d.dept_id = e.dept
WHERE d.dept_name <> 'Contractors';          -- NULL <> 'Contractors' is UNKNOWN → unassigned employees filtered out again
```

## 3. Staff-Level Fix (the queries from the file, done correctly)
**Q9.2: employee name and department name (only those with a department):**
```sql
SELECT e.name, d.dept_name
FROM employee e
INNER JOIN department d ON d.dept_id = e.dept;
```
**Q9.3 / Q9.4: also return employees not yet assigned (LEFT OUTER JOIN):**
```sql
SELECT e.name, COALESCE(d.dept_name, 'UNASSIGNED') AS dept_name
FROM employee e
LEFT OUTER JOIN department d ON d.dept_id = e.dept;
```
**Filter on the right table without losing the left rows: put the condition in `ON`, or handle NULL explicitly:**
```sql
SELECT e.name, d.dept_name
FROM employee e
LEFT JOIN department d ON d.dept_id = e.dept AND d.dept_name <> 'Contractors';
-- or: WHERE d.dept_name IS NULL OR d.dept_name <> 'Contractors'
```
**Q9.5: department name with max, min and average salary (include empty departments):**
```sql
SELECT d.dept_name,
       MAX(e.salary)            AS max_salary,
       MIN(e.salary)            AS min_salary,
       ROUND(AVG(e.salary), 2)  AS avg_salary,
       COUNT(e.emp_id)          AS headcount           -- COUNT(col) ignores NULLs, so empty departments show 0
FROM department d
LEFT JOIN employee e ON e.dept = d.dept_id
GROUP BY d.dept_id, d.dept_name
ORDER BY d.dept_name;
```
**Q10: average salary per department, excluding departments with fewer than five employees (`HAVING`, from the file):**
```sql
SELECT dept AS department_id, AVG(salary) AS average_salary
FROM employee
GROUP BY dept
HAVING COUNT(emp_id) >= 5;
-- WHERE filters rows BEFORE grouping; HAVING filters groups AFTER aggregation.
-- Note: employees with dept IS NULL form their own NULL group: exclude with WHERE dept IS NOT NULL if unwanted.
```
**Q10: self join: employee and their manager, for employees whose country is India (the file's query, hardened):**
```sql
SELECT e.name AS employee, m.name AS manager
FROM employee e
LEFT JOIN employee m ON m.emp_id = e.manager_id     -- LEFT: keeps employees with no manager (the CEO/top of the tree)
WHERE e.country = 'India';
```
The query in the file uses `INNER JOIN`, which drops anyone whose `manager_id` is `NULL`. State this trade-off in the interview: use `INNER` only if you really want "only employees that have a manager".

Guardrail: a data-quality check that fails the payroll job if the row counts disagree.
```sql
SELECT (SELECT COUNT(*) FROM employee WHERE active) AS expected,
       (SELECT COUNT(*) FROM payroll_run_lines WHERE run_id = :run) AS actual;   -- abort if expected <> actual
```

## 4. Concepts & Internals
| Join | Returns | Typical use |
|---|---|---|
| `INNER JOIN` | Only rows matching in both tables | Required relationships |
| `LEFT [OUTER] JOIN` | All left rows + matching right rows (NULLs where none) | "Include rows even if no related row" |
| `RIGHT [OUTER] JOIN` | Mirror of LEFT | Rare: rewrite as LEFT |
| `FULL [OUTER] JOIN` | All rows from both, matched where possible | Reconciliation, diffing two datasets |
| `CROSS JOIN` | Cartesian product (m × n) | Generating combinations (calendar × product) |
| Self join | A table joined to itself via aliases | Hierarchies (employee → manager), comparisons within a table |
Venn example: Employees = {A (dept 1), B (dept 2), C (NULL)}; Departments = {1, 2, 3}. INNER → A, B. LEFT (employee→department) → A, B, C(NULL dept). RIGHT → A, B, dept 3 with NULL employee. FULL → A, B, C, dept 3.

**Join algorithms:** *nested loop* (best with an index on the inner side and few outer rows), *hash join* (builds a hash table from the smaller input, great for large unsorted equi-joins), *merge join* (both inputs sorted on the key). The optimizer chooses based on statistics. SQL's logical order: `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`, which is why `WHERE` on the right table of a LEFT JOIN changes the result.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** a LEFT JOIN may prevent some join reordering and produce NULLs that downstream code must handle (`COALESCE`, null-safe mapping). `FULL JOIN` is not supported in MySQL (emulate with `UNION` of LEFT and RIGHT). Aggregating after a one-to-many join multiplies rows (double-counting), so aggregate in a subquery first.

**Q: Find employees who earn more than their manager, and the second-highest salary in each department.**
```sql
-- earn more than their manager (self join)
SELECT e.name, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employee e
JOIN employee m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;

-- 2nd highest salary per department (window function; DENSE_RANK handles ties)
SELECT dept, name, salary
FROM (
  SELECT dept, name, salary, DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
  FROM employee WHERE dept IS NOT NULL
) t
WHERE rnk = 2;
```
Without window functions: `SELECT MAX(salary) FROM employee e2 WHERE e2.dept = e.dept AND e2.salary < (SELECT MAX(salary) FROM employee e3 WHERE e3.dept = e.dept)` (a correlated subquery, slower).

**Q: Find employees with no department using `NOT IN`, `NOT EXISTS`, and an anti-join. Which is safe, and why?**
```sql
-- departments with NO employees
SELECT d.dept_name FROM department d
WHERE NOT EXISTS (SELECT 1 FROM employee e WHERE e.dept = d.dept_id);          -- safe, NULL-proof, uses an anti-join

SELECT d.dept_name FROM department d
LEFT JOIN employee e ON e.dept = d.dept_id
WHERE e.emp_id IS NULL;                                                           -- equivalent anti-join form

SELECT d.dept_name FROM department d
WHERE d.dept_id NOT IN (SELECT dept FROM employee);                              -- DANGEROUS
```
The `NOT IN` version returns **zero rows** if the subquery contains even one `NULL` (`x NOT IN (1, NULL)` evaluates to UNKNOWN for every `x`). Employees with `dept IS NULL` are exactly this case. Use `NOT EXISTS`, or add `WHERE dept IS NOT NULL` to the subquery.

---

# QD. JPA vs Hibernate, and `@ManyToOne` / `@OneToOne` / `@ManyToMany` (Q4, Q5)

## 1. Production Outage Scenario
**Product catalog admin, 11:20.** An editor removes **one** tag from a product. The request takes 40 seconds, and the DB shows lock waits.

- **Metrics:** Hibernate SQL log shows `delete from product_tag where product_id=?` followed by **5,000 inserts**; later, a "delete product" action also deleted the shared `Category` rows, breaking 3,000 other products (FK violations, then missing-category 500s).
- **Also:** the product list endpoint issues 1 + 200 queries (N+1) and times out under load.
- **Impact:** admin tool unusable, catalog data loss, and DB contention that slowed the storefront.

## 2. Root Cause & Broken Code
- `@ManyToMany` with a `List` and no ordering column behaves as a *bag*: Hibernate cannot identify a single row to remove, so it **deletes all rows for the owner and re-inserts the survivors**.
- `CascadeType.ALL` (including `REMOVE`) on a **shared** association deletes entities other owners still reference.
- Default `@ManyToOne`/`@OneToOne` fetch is EAGER, which fuels N+1.
```java
// BROKEN
@Entity class Product {
    @Id @GeneratedValue Long id;
    @ManyToMany(cascade = CascadeType.ALL)                 // REMOVE cascades into shared Tags
    @JoinTable(name = "product_tag")
    List<Tag> tags = new ArrayList<>();                    // bag: delete-all/re-insert on change

    @ManyToOne(cascade = CascadeType.ALL)                  // deleting a product deletes the shared category
    Category category;                                     // EAGER by default → N+1
}
```

## 3. Staff-Level Fix
```java
@Entity @Table(name = "product")
class Product {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    @Version long version;

    // MANY-TO-ONE: the owning side holds the FK. Always LAZY. Cascade nothing: categories are shared.
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "category_id", nullable = false)
    Category category;

    // MANY-TO-MANY with a Set (targeted deletes). PERSIST/MERGE only; never REMOVE on shared data.
    @ManyToMany(cascade = { CascadeType.PERSIST, CascadeType.MERGE })
    @JoinTable(name = "product_tag",
        joinColumns = @JoinColumn(name = "product_id"), inverseJoinColumns = @JoinColumn(name = "tag_id"))
    @BatchSize(size = 50)
    Set<Tag> tags = new HashSet<>();

    // helper methods keep both sides in sync
    void addTag(Tag t)    { tags.add(t);    t.getProducts().add(this); }
    void removeTag(Tag t) { tags.remove(t); t.getProducts().remove(this); }

    // ONE-TO-ONE sharing the primary key: no extra FK, no lazy-loading trick needed on the child side
    @OneToOne(mappedBy = "product", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    ProductDetail detail;
}

@Entity class ProductDetail {
    @Id Long id;                                           // same value as product.id
    @OneToOne(fetch = FetchType.LAZY) @MapsId @JoinColumn(name = "id") Product product;
    @Lob String longDescription;
}

@Entity class Tag {
    @Id @GeneratedValue Long id; String name;
    @ManyToMany(mappedBy = "tags") Set<Product> products = new HashSet<>();   // inverse (non-owning) side
    // equals/hashCode on a business key (name) so Set semantics work
}
```
**ONE-TO-MANY / MANY-TO-ONE bidirectional (aggregate owning its children):**
```java
@Entity class Order {
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)   // children owned by the order
    List<OrderLine> lines = new ArrayList<>();
    void addLine(OrderLine l) { lines.add(l); l.setOrder(this); }
}
@Entity class OrderLine { @ManyToOne(fetch = LAZY, optional = false) @JoinColumn(name = "order_id") Order order; }
```
**When the link has its own data (`added_at`, `added_by`), model the join table as an entity** instead of `@ManyToMany`:
```java
@Entity class ProductTag {
    @EmbeddedId ProductTagId id;
    @MapsId("productId") @ManyToOne(fetch = LAZY) Product product;
    @MapsId("tagId")     @ManyToOne(fetch = LAZY) Tag tag;
    Instant addedAt; String addedBy;
}
```
**Kill N+1 for the list endpoint:**
```java
@Query("select p from Product p join fetch p.category where p.id in :ids")        // one query for the toMany-free graph
List<Product> withCategory(@Param("ids") List<Long> ids);
```
```yaml
spring.jpa.properties.hibernate.default_batch_fetch_size: 50      # tags load in batches: 1 + N becomes 1 + N/50
spring.jpa.open-in-view: false
logging.level.org.hibernate.SQL: debug
```
Test the SQL count so regressions fail the build:
```java
@Test void listDoesNotNPlusOne() {
    SQLStatementCountValidator.reset();
    service.list(PageRequest.of(0, 50));
    SQLStatementCountValidator.assertSelectCount(2);               // datasource-proxy / hypersistence-utils
}
```

## 4. Concepts & Internals
**JPA vs Hibernate (Q4):** **JPA** (Jakarta Persistence) is a **specification**: annotations (`@Entity`, `@Id`), the `EntityManager` API and JPQL. It contains no implementation. **Hibernate** is the most popular **implementation** (alternatives: EclipseLink, OpenJPA) and adds extras beyond the spec (`@BatchSize`, `@Formula`, `@NaturalId`, the `Session`/`StatelessSession` API, second-level cache integration, HQL extras, soft-delete annotations). **Spring Data JPA** is a further layer on top of JPA (repositories, derived queries, paging) and uses Hibernate underneath by default. Relationship: `Spring Data JPA → JPA (API) → Hibernate (provider) → JDBC → database`.

**Relationship basics:**
| Annotation | Relationship | Owning side / FK | Default fetch |
|---|---|---|---|
| `@ManyToOne` | many children → one parent | This side holds the FK column | EAGER (set LAZY) |
| `@OneToMany` | one parent → many children | Usually `mappedBy` (inverse side) | LAZY |
| `@OneToOne` | one-to-one | Side with `@JoinColumn` (or `@MapsId`) | EAGER (set LAZY) |
| `@ManyToMany` | many ↔ many via a join table | Side with `@JoinTable` | LAZY |
- The **owning side** is the one whose state is written to the DB. Updating only the inverse side (`mappedBy`) does nothing, so keep both sides in sync with helper methods.
- **Cascade** propagates operations (`PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`). **`orphanRemoval`** deletes children removed from the collection. Only cascade `REMOVE` from an aggregate root to the parts it **owns**.
- **Persistence context (first-level cache):** managed entities are tracked; changes are detected at flush (**dirty checking**) and written as SQL. **Entity states:** transient → managed → detached → removed.
- **Lazy loading** works through proxies, which need an open session (see `LazyInitializationException`; fix with `join fetch`, `@EntityGraph`, DTO projections, not `open-in-view`).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** bidirectional mappings need synchronization helpers and careful `equals`/`hashCode`/`toString` (avoid recursion). Lazy everywhere shifts the burden to explicit fetching strategies. `Set` requires a correct `equals`/`hashCode`. An ORM hides SQL, so you must read the generated SQL, and use native queries/`JdbcTemplate` for heavy reporting.

**Q: How do you write `equals`/`hashCode` for entities, given that the ID is null before persist?**
Do not use a generated ID naively: the hash code changes after `persist`, which breaks `HashSet` membership. Options: a **natural/business key** (an immutable unique field, such as `sku`), or the generated ID with a **constant** `hashCode` and an `equals` that treats `null` IDs as not-equal. Do not include lazy collections or relationships (it triggers loading and recursion).
```java
@Entity class Product {
    @NaturalId @Column(nullable = false, updatable = false) String sku;
    @Override public boolean equals(Object o) { return o instanceof Product p && Objects.equals(sku, p.sku); }
    @Override public int hashCode() { return Objects.hashCode(sku); }
}
// Alternative with a generated id (Vlad Mihalcea's pattern)
@Override public boolean equals(Object o) { return this == o || (o instanceof Product p && id != null && id.equals(p.id)); }
@Override public int hashCode() { return getClass().hashCode(); }       // constant: stable across persist
```
Also compare with `Hibernate.getClass(o)` (or `instanceof`) so lazy proxies compare correctly.

**Q: Why is the inverse side of a `@OneToOne` always loaded eagerly even with `LAZY`, and how do you fix it?**
On the inverse side (`mappedBy`), Hibernate cannot know whether a related row exists without querying, so it cannot create a "null or proxy" decision. It must hit the DB, and loading the parent therefore triggers an extra query per parent (hidden N+1). Fixes: (1) share the primary key with `@MapsId` and fetch the child by id only when needed, (2) make the relationship **unidirectional from the child** (`ProductDetail → Product`) and query `ProductDetail` explicitly, (3) use bytecode enhancement with lazy association support, or (4) model it as `@OneToMany` internally (an expensive workaround), or embed the child columns in the parent (`@Embeddable`) if it is always loaded anyway.
```java
Optional<ProductDetail> detail = detailRepo.findById(productId);       // explicit query: the id is shared (@MapsId)
```

---

# QE. Database Isolation Levels: In-depth, and Which to Use When (Q5 "again")

## 1. Production Outage Scenario
**Wallet service, salary day, 10:03.** Customers can withdraw more money than they have. 1,900 accounts end with a negative balance totaling ₹41 lakh.

- **Metrics:** no errors. `transaction rollback rate` is at 0%, and p99 is great. Ledger audit finds pairs of withdrawals committed within the same 5 ms, each seeing the old balance.
- **Another symptom the same week:** a "minimum of two doctors on call" style rule in the roster service is violated: two staff each go off-call simultaneously (write skew).

## 2. Root Cause & Broken Code
Read-modify-write under the default `READ COMMITTED` isolation: both transactions read balance 100, both decide a withdrawal of 80 is allowed, and both write (a **lost update**).
```java
// BROKEN
@Transactional                                              // default isolation (READ COMMITTED in Postgres/Oracle/SQL Server)
public void withdraw(long accountId, BigDecimal amt) {
    Account a = repo.findById(accountId).orElseThrow();     // T1 reads 100, T2 reads 100
    if (a.getBalance().compareTo(amt) < 0) throw new InsufficientFunds();
    a.setBalance(a.getBalance().subtract(amt));              // T1 writes 20, T2 writes 20 (should be -60)
}
```

## 3. Staff-Level Fix
Pick the **cheapest mechanism that gives the needed guarantee**, in this order:
```java
// 1) Best: make the check-and-write ONE atomic statement (works at READ COMMITTED)
int rows = jdbc.update("""
    UPDATE account SET balance = balance - ?, updated_at = now()
    WHERE id = ? AND balance >= ?""", amt, accountId, amt);
if (rows == 0) throw new InsufficientFundsException(accountId);

// 2) Pessimistic lock the row you will change
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Account a where a.id = :id")
Account lockById(@Param("id") long id);                      // SELECT ... FOR UPDATE: T2 waits for T1 to commit

// 3) Optimistic: @Version on the entity; a conflicting update fails and you retry
@Entity class Account { @Id Long id; BigDecimal balance; @Version long version; }
// UPDATE account SET balance=?, version=version+1 WHERE id=? AND version=?   → 0 rows → ObjectOptimisticLockingFailureException

// 4) For multi-row invariants (write skew): SERIALIZABLE + retry
@Retryable(retryFor = { CannotSerializeTransactionException.class, DeadlockLoserDataAccessException.class },
           maxAttempts = 4, backoff = @Backoff(delay = 20, multiplier = 2, random = true))
@Transactional(isolation = Isolation.SERIALIZABLE)
public void goOffCall(long doctorId) {
    long onCall = shifts.countOnCall(shiftId);               // the invariant spans MANY rows
    if (onCall <= 2) throw new RuleViolation();
    shifts.setOffCall(doctorId);
}
```
The `@Retryable` proxy must sit **outside** the `@Transactional` proxy (see the AOP ordering in `spring` Q22), so that each attempt starts a new transaction.

For the roster invariant there is also a constraint-based option that avoids SERIALIZABLE: lock a single "parent" row (`SELECT ... FOR UPDATE` on the shift row) so that concurrent changes to the same shift serialize.

## 4. Concepts & Internals
**Anomalies:**
| Anomaly | What happens |
|---|---|
| Dirty read | Read another transaction's **uncommitted** data |
| Non-repeatable read | Read the same row twice and get different values (another tx committed an update) |
| Phantom read | Re-run a range query and new rows appear/disappear |
| Lost update | Two read-modify-write transactions overwrite each other |
| Write skew | Two transactions read overlapping data, write **different** rows, and together break an invariant |

**Levels (SQL standard) and what they prevent:**
| Level | Dirty read | Non-repeatable | Phantom | Typical use |
|---|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible | Almost never (rough analytics) |
| **READ COMMITTED** | prevented | possible | possible | OLTP default (Postgres, Oracle, SQL Server); each *statement* sees data committed before it started |
| **REPEATABLE READ** | prevented | prevented | standard allows; **prevented by snapshot** in Postgres/InnoDB | Consistent reports, multi-statement reads within one transaction. InnoDB default |
| **SERIALIZABLE** | prevented | prevented | prevented | Multi-row invariants, financial rules; needs retries |

**Real engines differ from the standard:**
- **MVCC (Postgres, InnoDB, Oracle):** writers do not block readers. Each transaction sees a **snapshot**; old row versions are kept until no snapshot needs them (vacuum/purge).
- **PostgreSQL:** `REPEATABLE READ` is **snapshot isolation** (one snapshot per transaction; concurrent updates to the same row fail with `could not serialize access due to concurrent update`, SQLSTATE `40001`). `SERIALIZABLE` is **SSI** (Serializable Snapshot Isolation): it tracks read/write dependencies and aborts a transaction that would create a cycle. It is optimistic: it can abort but never blocks readers.
- **MySQL/InnoDB:** default `REPEATABLE READ`, which uses a snapshot for plain reads but **gap/next-key locks** for locking reads (`FOR UPDATE`, updates) to prevent phantoms. A plain `SELECT` sees the snapshot while `UPDATE` sees the latest committed data (a source of confusing behavior). `SERIALIZABLE` turns plain reads into shared-lock reads (`LOCK IN SHARE MODE`).
- **SQL Server:** `READ COMMITTED` by default uses locks unless `READ_COMMITTED_SNAPSHOT` is enabled; `SNAPSHOT` is separate.

**Choosing:** READ COMMITTED + atomic statements or row locks for most OLTP; REPEATABLE READ for consistent multi-query reads (reports, export); SERIALIZABLE when a rule spans multiple rows and cannot be expressed as a constraint, with retries; and always keep transactions **short**.

Spring: `@Transactional(isolation = Isolation.REPEATABLE_READ, readOnly = true, timeout = 5)`. The isolation applies when the transaction **begins** (participating in an outer transaction ignores the inner setting).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** higher isolation increases blocking (lock-based engines) or aborts (MVCC engines), so you need retry logic, idempotent operations, and short transactions. SERIALIZABLE under high contention can collapse throughput because of retries. Long transactions bloat MVCC (Postgres vacuum cannot reclaim, InnoDB history list grows).

**Q: Postgres `REPEATABLE READ` vs MySQL `REPEATABLE READ`: same name, different behavior. Explain.**
- **Postgres RR:** a single snapshot at the first statement. A concurrent update of a row you also try to update → **error 40001, and you must retry** (so no silent lost update). Phantoms are not visible (snapshot), but **write skew is possible**.
- **MySQL RR:** plain `SELECT` uses the transaction's snapshot, but `UPDATE`/`SELECT ... FOR UPDATE` operate on the **latest committed** version (current read) and take next-key locks, so a lost update is not raised as an error, it silently reads newer data in the write (you can end up with a view that mixes the snapshot and the latest data). Gap locks block inserts into ranges, which causes **deadlocks and lock waits** that do not exist in Postgres.
```sql
-- MySQL: T1 and T2 at REPEATABLE READ
T1: SELECT balance FROM account WHERE id=1;            -- 100 (snapshot)
T2: UPDATE account SET balance=50 WHERE id=1; COMMIT;
T1: SELECT balance FROM account WHERE id=1;            -- still 100 (snapshot)
T1: UPDATE account SET balance = balance - 10 WHERE id=1;  -- works on the CURRENT value: 40, not 90
-- Postgres RR: that last UPDATE would fail with 40001 and the app retries.
```

**Q: What is the right retry strategy for serialization failures and deadlocks, and how do you avoid deadlocks to begin with?**
Retry the **whole transaction** (not just the statement) on SQLSTATE `40001` (serialization failure) and `40P01` (Postgres deadlock) / MySQL error 1213, with a bounded number of attempts, exponential backoff and jitter, and make the work **idempotent**. To reduce deadlocks: access rows in a **consistent global order**, keep transactions short, avoid user interaction inside transactions, take locks with `SELECT ... FOR UPDATE` early in a fixed order, and use `NOWAIT`/`SKIP LOCKED` for queues.
```java
@Transactional
public void transfer(long a, long b, BigDecimal amt) {
    long first = Math.min(a, b), second = Math.max(a, b);                 // lock ordering prevents A→B / B→A deadlock
    Account x = repo.lockById(first), y = repo.lockById(second);
    Account from = x.getId() == a ? x : y, to = x == from ? y : x;
    from.debit(amt); to.credit(amt);
}
```
```sql
-- worker queue without contention
SELECT id FROM job WHERE status='NEW' ORDER BY id LIMIT 10 FOR UPDATE SKIP LOCKED;
```
Metrics to alert on: deadlocks per minute (`pg_stat_database.deadlocks`), serialization failures, lock wait time, and transaction age.

---

**Batch 8 done (Database.md Q1–Q6 and the SQL queries).** Say "continue" for Batch 9: the synchronized-map locking question (Q7/Q8, with `Collections.synchronizedMap` vs `ConcurrentHashMap` internals), then `NoSql.md` (CAP theorem, NoSQL read-slowness troubleshooting, sync vs async communication, project architecture/K8s/monitoring) and the `Caching` question (access-token caching and refresh policy).


---

# BATCH 9 (part 1) — Database.md Q7/Q8: Which object is locked in a Synchronized Map?
Follow-up answers are included inside the question (section 5).

# Q7/Q8. Which Object Is Locked in a Synchronized Map?

## 1. Production Outage Scenario
**Session-registry service, 20:30 peak.** CPU is at 100% on 32-core pods but throughput is flat at 4,000 rps and p99 climbs from 30ms to 6s.

- **Metrics:** `jstack` shows 480 threads `BLOCKED` on the *same* monitor: `waiting to lock <0x00000007c0123456> (a java.util.Collections$SynchronizedMap)`. Adding pods barely helps. A metrics-reporter thread also logs `ConcurrentModificationException` every few minutes.
- **Worse:** two requests for the same user each created a "new session token" (two different tokens were issued).

## 2. Root Cause & Broken Code
`Collections.synchronizedMap(m)` makes **every** method take the **same single lock**, so all reads and writes serialize. Iteration and check-then-act sequences are **not** atomic even though each method call is.
```java
// BROKEN
private final Map<String, Session> sessions = Collections.synchronizedMap(new HashMap<>());

Session getOrCreate(String userId) {
    if (!sessions.containsKey(userId)) {                 // call 1: locks, unlocks
        sessions.put(userId, createSlow(userId));        // call 2: another thread slipped in between → two sessions
    }
    return sessions.get(userId);
}

void report() {
    for (Map.Entry<String, Session> e : sessions.entrySet()) {   // iteration NOT protected → ConcurrentModificationException
        metrics.record(e.getValue());
    }
}
```

## 3. Staff-Level Fix
```java
private final ConcurrentMap<String, Session> sessions = new ConcurrentHashMap<>();

Session getOrCreate(String userId) {
    return sessions.computeIfAbsent(userId, this::createFast);       // atomic per key; createFast must be quick and side-effect-light
}

void touch(String userId) { sessions.computeIfPresent(userId, (k, s) -> s.touched(clock.instant())); }

void report() {
    sessions.forEach(1_000, (k, s) -> metrics.record(s));            // weakly consistent traversal: never throws CME
}

private final LongAdder activeCount = new LongAdder();               // contention-free counter instead of map.size() polling
```
If you must stay with a synchronized map, the correct usage is to hold the **map's own lock** around compound actions:
```java
synchronized (sessions) {                                            // the wrapper object IS the lock
    if (!sessions.containsKey(userId)) sessions.put(userId, create(userId));
    for (var e : sessions.entrySet()) { ... }
}
```
For a bounded, expiring cache, use Caffeine instead of a hand-rolled map (see `Caching`).

## 4. Concepts & Internals
**The answer to "which object is locked":**
- `Collections.synchronizedMap(map)` returns a `SynchronizedMap` wrapper whose methods are `synchronized (mutex) { return m.get(key); }`, where `mutex` is **the wrapper instance itself** (`this`) by default. The lock is on the **wrapper**, not on the underlying `HashMap`, and **not per key or per entry**. Anyone with a direct reference to the underlying map bypasses the lock entirely.
- `Hashtable`: every method is `synchronized`, so the lock is the **`Hashtable` instance** (`this`). Same all-or-nothing contention.
- `HashMap`: no locking.
- `ConcurrentHashMap` (Java 8+): reads are **lock-free** (volatile reads). An insert into an **empty bin** uses a **CAS**. An insert into a non-empty bin does `synchronized (firstNodeOfThatBin)`, so the lock is the **head node of one hash bucket**, and only writers hitting the same bucket contend. Resizing is cooperative across threads. (Java 7 used 16 lock "segments".)

Example: 480 threads call `get/put` on a `SynchronizedMap`: one holds the single lock and 479 wait. On a `ConcurrentHashMap` with 16,384 bins, writers to different bins proceed in parallel, and the readers never wait.

**What each approach guarantees:**
| | `synchronizedMap` | `ConcurrentHashMap` |
|---|---|---|
| Single method atomic | Yes | Yes |
| Compound ops (`putIfAbsent`, `compute`, `merge`) | Only if you lock manually | Built-in and atomic per key |
| Iteration | Fail-fast (CME) unless you hold the lock | **Weakly consistent** (never CME; may or may not show concurrent updates) |
| Nulls | Allowed (HashMap) | **Not allowed** (null key or value → NPE), so `get` returning `null` always means "absent" |
| `size()` | Exact (under the lock) | An estimate under concurrent updates (`mappingCount()`) |

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `ConcurrentHashMap` offers per-key atomicity only, not multi-key transactions. Weakly-consistent iteration and `size()` are approximate. More memory per entry than `HashMap`. It does not bound size or evict.

**Q: What are the dangers of `computeIfAbsent` with a slow or recursive loader?**
The remapping function runs **while holding the bin's lock**. A slow function (a DB or HTTP call) blocks every other writer to that bin (and any `compute*` on keys that share it), producing the same contention you were escaping. A function that modifies the **same map** can deadlock or throw `IllegalStateException: Recursive update` (Java 9+). Fix: compute outside the map and publish with `putIfAbsent`, or cache the *future*, so the slow work happens outside the lock and concurrent callers share one load.
```java
ConcurrentMap<String, CompletableFuture<Session>> inflight = new ConcurrentHashMap<>();

CompletableFuture<Session> get(String userId) {
    return inflight.computeIfAbsent(userId, k ->                          // lock held only to create the future (fast)
        CompletableFuture.supplyAsync(() -> loadSlow(k), ioPool)
            .whenComplete((s, ex) -> { if (ex != null) inflight.remove(k); }));   // don't cache failures
}
```
A Caffeine `LoadingCache` does this (single-flight per key, bounded, with expiry), so prefer it for caches.

**Q: Can `ConcurrentHashMap` give you an atomic update across two keys (for example, a transfer between two entries)?**
No. Per-key atomicity cannot compose into a multi-key atomic operation. Options: (1) put both values into **one** entry (an immutable holder object swapped with `compute`), (2) use a **single writer** thread (a queue/actor) for those keys, (3) use ordered lock striping (lock both keys in a fixed order), or (4) move the invariant to a database transaction.
```java
// lock striping with ordered acquisition
private final ReentrantLock[] stripes = IntStream.range(0, 64).mapToObj(i -> new ReentrantLock()).toArray(ReentrantLock[]::new);
private ReentrantLock lockFor(String k) { return stripes[(k.hashCode() & 0x7fffffff) % stripes.length]; }

void transfer(String a, String b, long amt) {
    ReentrantLock l1 = lockFor(a), l2 = lockFor(b);
    ReentrantLock first = System.identityHashCode(l1) <= System.identityHashCode(l2) ? l1 : l2;
    ReentrantLock second = first == l1 ? l2 : l1;
    first.lock();
    try { if (second != first) second.lock();
          try { balances.merge(a, -amt, Long::sum); balances.merge(b, amt, Long::sum); }
          finally { if (second != first) second.unlock(); } }
    finally { first.unlock(); }
}
```
Note for Java 21 virtual threads: blocking while inside a `synchronized` block **pins** the carrier thread (fixed in JDK 24), so prefer `ReentrantLock` around I/O, and keep `synchronized` regions short and CPU-only.

---
