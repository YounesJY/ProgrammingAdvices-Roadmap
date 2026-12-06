# Advanced LINQ Operations on Arrays — Joining and Projection

## 1. Basic Example

```csharp
using System;
using System.Linq;

class AdvancedLINQJoiningAndProjection
{
    static void Main()
    {
        var employees = new[]
        {
            new { Id = 1, Name = "Alice", DepartmentId = 2 },
            new { Id = 2, Name = "Bob", DepartmentId = 1 }
        };
        var departments = new[]
        {
            new { Id = 1, Name = "Human Resources" },
            new { Id = 2, Name = "Development" }
        };


        var employeeDetails = employees.Join(departments,
                                             e => e.DepartmentId,
                                             d => d.Id,
                                             (e, d) => new { e.Name, Department = d.Name });

        foreach (var detail in employeeDetails)
            Console.WriteLine($"Employee: {detail.Name}, Department: {detail.Department}");
        
        Console.ReadKey();
    }
}
```

**Output**

```
Employee: Alice, Department: Development
Employee: Bob, Department: Human Resources
```

---

## 2. The `Join` Method Signature

`Join` takes four arguments:

```csharp
employees.Join(
    departments,                  // 1. The inner sequence (table) to join with
    e => e.DepartmentId,          // 2. Outer key selector (from employees)
    d => d.Id,                    // 3. Inner key selector (from departments)
    (e, d) => new { ... }         // 4. Result selector (projection)
);
```

**<mark><u>The fourth argument</u> is a `Func<TOuter, TInner, TResult>`</mark>**. It receives **<mark><u>one matching pair</u></mark>** (`e` and `d`) and returns a new object that combines fields from both. This is where **<mark>projection</mark>** happens.

---

## 3. Query Syntax Equivalent

**<mark>The exact same query using <u>query syntax</u></mark>**:

```csharp
var employeeDetails = from e in employees join d in departments
                          on e.DepartmentId equals d.Id
                      select 
                          new { e.Name, Department = d.Name };
```

**<mark>The compiler <u>translates</u> this to <u>the method syntax</u> above</mark>**. **<mark>The only difference is <u>readability</u></mark>**.

---

## 4. Join Type: Inner Join Only

`Join` performs an **<mark><u>INNER JOIN</u></mark>**. **<mark>It returns <u>only</u> the elements that have <u>a match</u> <u>in both arrays</u></mark>**.

- If an employee has a `DepartmentId` that does not exist in `departments`, the employee is dropped from the result.
- If a department has no employees, it is dropped from the result.

**<mark>There is <u>no built-in</u> `LeftJoin` or `RightJoin` in LINQ</mark>**. To do a left join, you use `GroupJoin` + `SelectMany` + `DefaultIfEmpty`. (That is beyond this lesson, **<mark>but <u>worth knowing</u></mark>**.)

---

## 5. Projection

`(e, d) => new { e.Name, Department = d.Name }` creates **<mark>an <u>anonymous type</u></mark>**. This is projection: **<mark>shaping the result to <u>exactly the fields you need</u></mark>**.

The result object has two properties:

- `Name` (from the employee)
- `Department` (renamed from the department's `Name`)

---

## 6. Notes

- **No execution yet.** `Join` is **<mark><u>deferred</u></mark>**. It runs on `foreach`.

- **O(n + m) complexity.** `Join` builds **<mark>a <u>lookup table</u></mark>** from the inner sequence (`departments`) and then loops the outer sequence (`employees`), matching each against the lookup. **<mark><u>Faster</u> than a nested loop</mark>**.

- **Ordering.** The result order matches the outer sequence's order (employees order). Add `.OrderBy()` if you need a specific order.

- **Composite keys.** If the join key is made of multiple fields, **<mark>use an anonymous type on <u>both sides</u></mark>**: `e => new { e.FirstName, e.LastName }`.

  - > When you join two collections, the key you join on doesn't have to be a single property (like an `Id`). It can be a combination of multiple properties (**<mark>a "composite key"</mark>**).
    >
    > For example, imagine you have a `Person` and a `Department`, but they are only uniquely identified by the combination of a `CompanyId` and a `DepartmentId`. 
    >
    > To join on multiple fields, you wrap them in an anonymous type (`new { ... }`). **<mark>Both sides of the join <u>must return</u> the exact same anonymous type structure</mark>** so the compiler knows they match.
    >
    > Here is what it looks like in code:
    >
    > ```csharp
    > var query = employees.Join(departments,
    >     // 1. Outer key: combining CompanyId AND DeptId into one object
    >     e => new { e.CompanyId, e.DepartmentId }, 
    >     
    >     // 2. Inner key: combining CompanyId AND DeptId into one object
    >     d => new { d.CompanyId, d.Id },           
    >     
    >     // 3. Result
    >     (e, d) => new { e.Name, d.DepartmentName }
    > );
    > ```
    >
    > **Why both sides?**
    > Because LINQ compares the keys using `Equals`. The only way to compare two separate values (CompanyId and DepartmentId) at the same time is to put them inside a container (the anonymous object) and compare the containers. 
    >
    > The compiler enforces that `e => new { e.CompanyId, e.DepartmentId }` has the exact same property names and types as `d => new { d.CompanyId, d.Id }` (the names of the properties on the right side of the `=` determine the match).

---

# Advanced LINQ Operations on Arrays — Filtering and Aggregation

## 1. Basic Example

```csharp
using System;
using System.Linq;

class AdvancedLINQFilteringAndAggregation
{
    static void Main()
    {
        int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
        var evenNumbers = numbers.Where(n => n % 2 == 0);
        int sumOfEvenNumbers = evenNumbers.Sum();

        Console.WriteLine("Even Numbers:");
        foreach (var num in evenNumbers)
            Console.Write(num + " ");

        Console.WriteLine($"Sum of Even Numbers: {sumOfEvenNumbers}");      
        Console.ReadKey();
    }
}
```

**Output**

```
Even Numbers:
2 4 6 8 10 
Sum of Even Numbers: 30
```

---

## 2. The Execution Trap

Here is what the code above actually does:

1. `numbers.Where(n => n % 2 == 0)` creates **<mark>a <u>lazy iterator</u></mark>**. **<mark><u>Nothing runs</u></mark>**.
2. `evenNumbers.Sum()` **<mark><u>immediately</u> enumerates the iterator</mark>**. The array is scanned once, the even numbers are filtered, and 30 is returned.
3. `foreach (var num in evenNumbers)` enumerates the iterator **<mark><u>again</u></mark>**. The array is scanned a second time (since it wasn't materialized).

The `Where` predicate runs across the entire array **<mark><u>twice</u></mark>**. The `foreach` is a second, independent pass. Nothing was cached by `Sum()`.

### The Fix: Materialize

```csharp
var evenNumbers = numbers.Where(n => n % 2 == 0).ToList();
int sumOfEvenNumbers = evenNumbers.Sum();
foreach (var num in evenNumbers) { ... }
```

**<mark>Now the filter runs <u>once</u></mark>**, and `Sum` and `foreach` both operate **<mark>on the <u>materialized list</u></mark>**. **<mark>Two enumerations, <u>one</u> filter pass</mark>**.

---

## 3. Notes

- **`Where` is deferred.** `Sum` and `foreach` are the two immediate operations that **<mark><u>drain</u> the pipeline</mark>**.
- **`Sum()` is immediate.** It runs the query and returns a single `int`. It **<mark><u>does not</u></mark>** cache anything for later.
- **No query reuse without materialization.** **<mark>Enumerating <u>a deferred query</u> twice runs the pipeline <u>twice</u></mark>**.
- **Aggregation operators are immediate.** `Sum`, `Count`, `Min`, `Max`, `Average` **<mark>all execute <u>on call</u></mark>**. Everything else (`Where`, `Select`, `OrderBy`, `Join`) is **<mark><u>deferred</u></mark>**.

---

## 4. The Pasted Comment Thread (Data Structures Table)

One of the pasted comments debates the time complexity of lists and arrays. The correction is worth keeping:

- **Linked list: add/remove at the end is O(1)** because `LinkedList<T>` stores a reference to the tail node. Add/remove at the head is also O(1) because it stores a reference to the head. Middle operations require O(n) to find the position.
- **Array: search is O(n), not O(1).** Access by index is O(1), but finding a value in an unsorted array requires a linear scan. Sorting changes the cost of search but that is a different operation.
