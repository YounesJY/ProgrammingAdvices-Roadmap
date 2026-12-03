# LINQ — Key Concepts Checklist

## 1. Deferred Execution vs Materialization

- **Deferred:** The query does not run when defined. It runs when enumerated (`foreach`, `.ToList()`, `.Count()`).
- **Materialization:** Forcing the query to run immediately and store results in memory (`.ToList()`, `.ToArray()`, `.ToDictionary()`).
- **Why it matters:** Prevents re-execution, controls when the source is read, and determines if you get a snapshot or a live view.

---

## 2. `IEnumerable<T>` vs `IQueryable<T>`

- **`IEnumerable<T>`:** In-memory execution (LINQ-to-Objects). Uses delegates.
- **`IQueryable<T>`:** Remote/translated execution (EF Core). Uses expression trees. Translates to SQL.
- **Boundary Rule:** Once you call `.ToList()` or cast to `IEnumerable<T>`, the rest of the query runs in memory, not in the database.
- *Covered in:* EF Core course.

---

## 3. Expression Trees (`Expression<Func<T>>`)

- **What it is:** A data structure representing code, not executable code.
- **Why it exists:** It allows EF Core to inspect your lambda and translate it into SQL.
- **The limit:** You cannot pass arbitrary C# methods to an `IQueryable` because they cannot be translated to SQL.
- *Covered in:* EF Core course.

---

## 4. Closure and Captured Variables

- **What it is:** When a lambda uses a variable from outside its scope, the compiler creates a hidden class to store that variable.
- **The Trap:** The lambda captures the *variable*, not the value. If you change the variable before enumerating a deferred query, the query uses the new value.

```csharp
int minAge = 18;
var query = people.Where(p => p.Age > minAge);
minAge = 20;
// query now filters by 20, not 18
```

---

## 5. Streaming vs. Non-Streaming (Buffering) Operators

- **Streaming (Lazy):** Yields elements one by one (`Where`, `Select`, `Take`). Works on infinite sequences.
- **Non-Streaming (Buffering):** Must read the entire source before yielding the first result (`OrderBy`, `Reverse`, `GroupBy`). Will hang or crash on infinite sequences.

---

## 6. How `yield return` Works (Iterators)

- **What it is:** A language feature where the compiler generates a state machine class implementing `IEnumerator<T>`.
- **Why it matters:** It is the mechanism that makes LINQ "lazy" without allocating huge lists in memory.
- *Covered in:* Interface implementation lessons in Level 22.

---

## 7. Multiple Enumeration (The N+1 Danger)

- **What it is:** Because queries are recipes, enumerating the same query twice executes it twice.

```csharp
var query = db.Users.Where(u => u.IsActive);
var count = query.Count(); // SQL Query 1
var list = query.ToList(); // SQL Query 2
```

- **The fix:** Materialize once (`.ToList()`) and reuse the materialized result.
- *Covered in:* EF Core course.

---

📌 **Summary**

| Concept                              | Where covered         |
| ------------------------------------ | --------------------- |
| Deferred Execution / Materialization | Level 22 (Done)       |
| Closure / Captured Variables         | Level 22 (Self-study) |
| Streaming vs Buffering               | Level 22 (Self-study) |
| `yield return` Iterators             | Level 22 (Interfaces) |
| `IEnumerable` vs `IQueryable`        | EF Core               |
| Expression Trees                     | EF Core               |
| Multiple Enumeration / N+1           | EF Core               |
