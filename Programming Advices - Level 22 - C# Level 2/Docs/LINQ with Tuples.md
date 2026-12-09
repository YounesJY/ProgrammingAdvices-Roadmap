# LINQ with Tuples

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class LINQTuplesExample
{
    static void Main()
    {
        // List of tuples representing ID, Name, and Age
        List<(int Id, string Name, int Age)> people = new List<(int, string, int)>
        {
            (1, "Alice", 30),
            (2, "Bob", 25),
            (3, "Charlie", 35),
            (4, "Diana", 28)
        };

        // Filter people with age above 30
        var filteredPeople = people.Where(p => p.Age > 30);

        foreach (var person in filteredPeople)
        {
            Console.WriteLine($"Name: {person.Name}, Age: {person.Age}");
        }

        // Find average age
        double averageAge = people.Average(p => p.Age);
        Console.WriteLine("Average Age: " + averageAge);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Name: Charlie, Age: 35
Average Age: 29.5
```

---

## 2. How LINQ Interacts with Tuples

A tuple is a value type (`struct`), not a collection. **<mark>But when you put tuples <u>into a collection</u> (like `List<T>`), LINQ treats the tuple as <u>a single element</u></mark>**.

- **The collection:** `List<(int Id, string Name, int Age)>` is an `IEnumerable<ValueTuple<int, string, int>>`.
- **The lambda:** `p => p.Age` accesses the `Age` property of the current tuple.
- **The projection:** `.Select(p => p.Name)` extracts just the string from each tuple.

Because the tuple is a value type, iterating over a `List<(int, string)>` **<mark>does not</mark>** create a new heap object per element. **<mark>It is <u>cache-friendly and fast</u></mark>**.

---

## 3. Deconstruction in Lambdas

C# 7+ allows you **<mark>to deconstruct tuples</mark>** directly in LINQ lambdas or loops.

```csharp
// Instead of: people.Where(p => p.Age > 30)
// You can't easily deconstruct inside Where because it needs a boolean.

// But you can deconstruct in a Select:
var namesAndAges = people.Select(p => $"{p.Name} is {p.Age}");
```

Inside a `foreach`, **<mark>deconstruction is common</mark>**:

```csharp
foreach (var (id, name, age) in people)
{
    Console.WriteLine($"{id}: {name} ({age})");
}
```

---

## 4. Notes

- **Tuples are not `IEnumerable`.** You **<mark>cannot call `.Where()` directly</mark>** on a single tuple. You can only call LINQ on a *collection* of tuples.
- **Named tuples are erased at runtime.** The names (`Id`, `Name`, `Age`) **<mark>exist <u>only</u> at compile time</mark>**. At runtime, they are `Item1`, `Item2`, `Item3`. If you pass the tuple to a method that takes `(int, string, int)` without names, it still works.
- **Deferred execution.** `Where` is lazy. `Average` is immediate.
- **Grouping and sorting.** You can use `GroupBy(p => p.Age)` or `OrderBy(p => p.Name)` on a `List<(...)>` just like on any other class. The tuple behaves as the element type.
- **When to use tuples vs. classes in LINQ.** If the data represents **<mark>a real domain entity</mark>** (a `Person` with behavior and validation), use a class. If it is just **<mark>a temporary projection or a quick bundle</mark>** of values inside a query, a tuple is appropriate.


