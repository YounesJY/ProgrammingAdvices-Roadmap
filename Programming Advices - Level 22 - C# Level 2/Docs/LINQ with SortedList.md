# LINQ with SortedList

## 1. Overview

`SortedList<TKey, TValue>` **<mark>implements</mark>** `IEnumerable<KeyValuePair<TKey, TValue>>`. Just like `Dictionary` and `List`, **<mark>you can query it using LINQ</mark>**. 

When you run a LINQ query on a `SortedList`, the query iterates through the collection in its **<mark><u>natural sorted order</u></mark>** (by key). 

---

## 2. LINQ Syntaxes (Method vs Query)

**<mark>C# supports <u>two syntaxes</u> for writing LINQ queries</mark>**. They compile to the exact same Intermediate Language (IL) code under the hood.

### 2.1 Method Syntax (Fluent)

This is what you have been using so far. **<mark>It relies on <u>extension methods</u> and <u>method chaining</u></mark>**.

```csharp
var results = sortedList.Where(kvp => kvp.Key > 1);
```

### 2.2 Query Expression Syntax

**<mark>This <u>looks like</u> SQL</mark>**. The C# compiler **<mark><u>translates</u> this syntax into the Method Syntax calls</mark>** during compilation.

```csharp
var results = from kvp in sortedList
              where kvp.Key > 1
              select kvp;
```

---

## 3. Deep Dive: Query Expression Syntax (The SQL-like syntax)

Since you haven't seen this before, here is the minimum you need to know.

### 3.1 What is it?

It is **<mark>syntactic sugar</mark>** introduced in C# 3.0 to make complex queries (**<mark>especially <u>joins and groupings</u></mark>**) easier to read **<mark>for people <u>with SQL backgrounds</u></mark>**. 

### 3.2 How does it map to Method Syntax?

The compiler translates the keywords into method calls:

- `from x in collection` → Defines **<mark>the range variable</mark>** (`x`) and **<mark>the data source</mark>**.
- `where condition` → Translates to `.Where(x => condition)`
- `select result` → Translates to `.Select(x => result)`
- `orderby` → Translates to `.OrderBy()`
  - > Here is the brief reminder:
    >
    > **Without `.Select()`:**
    > You get back **<mark>the original element type</mark>**. For a dictionary or `SortedList`, the elements are `KeyValuePair<TKey, TValue>`.
    >
    > **With `.Select()`:**
    > You shape (project) the output into **<mark>a new type</mark>**. You choose exactly which properties to return (e.g., `Select(kvp => new { kvp.Key, kvp.Value })`) or create a completely different type (e.g., `Select(kvp => kvp.Value)`).
    >
    > **Why it matters:**
    > 1. **EF Core / SQL:** `.Select()` controls the `SELECT` clause in the database. Projecting only the fields you need reduces data transferred over the network.
    > 2. **API Shaping:** It changes the element type flowing through the rest of the LINQ chain.

The example above compiles exactly to:

```csharp
var results = sortedList.Where(kvp => kvp.Key > 1).Select(kvp => kvp);
```

### 3.3 What problems does it solve?

It makes **<mark>complex queries</mark>** **<mark><u>much more readable</u></mark>**. When you start doing joins (`join ... in ... on ... equals ...`) or grouping (`group ... by ... into ...`), query syntax **<mark>looks <u>much cleaner</u> than heavily nested method chains</mark>**. 

### 3.4 Why not just use it everywhere?

1. **<mark>Not all operators are supported.</mark>** Standard LINQ methods like `Take()`, `Skip()`, `Distinct()`, `FirstOrDefault()`, `ToHashSet()` do not have query syntax keywords. You have to mix syntaxes or stick to method syntax.
2. **<mark>Method syntax is more universal.</mark>** Almost all .NET developers default to method syntax because it is consistent and covers 100% of LINQ operations.
3. **<mark>It's just a translation.</mark>** It does not do anything method syntax cannot do.

---

## 4. Full Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main()
    {
        SortedList<int, string> sortedList = new SortedList<int, string>()
        {
            { 1, "One" },
            { 3, "Three" },
            { 2, "Two" },
            { 4, "Four" }
        };

        // 1. Query Expression Syntax
        var queryExpressionSyntax = from kvp in sortedList
                                    where kvp.Key > 1
                                    select kvp;

        Console.WriteLine("Query Expression Syntax Results:");
        foreach (var item in queryExpressionSyntax)
        {
            Console.WriteLine($"{item.Key}: {item.Value}");
        }

        // 2. Method Syntax
        var methodSyntax = sortedList.Where(kvp => kvp.Key > 1);

        Console.WriteLine("\nMethod Syntax Results:");
        foreach (var item in methodSyntax)
        {
            Console.WriteLine($"{item.Key}: {item.Value}");
        }

        // 3. Filtering by a dynamic variable
        int specificValue = 2;
        var filteredByKey = sortedList.Where(kvp => kvp.Key > specificValue);

        Console.WriteLine($"\nEntries with keys greater than {specificValue}:");
        foreach (var item in filteredByKey)
        {
            Console.WriteLine($"{item.Key}: {item.Value}");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Query Expression Syntax Results:
2: Two
3: Three
4: Four

Method Syntax Results:
2: Two
3: Three
4: Four

Entries with keys greater than 2:
3: Three
4: Four
```

Notice that because `SortedList` maintains order, the results are yielded in sorted order (`2, 3, 4`), not insertion order.
