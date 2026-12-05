# Advanced LINQ Operations on Arrays

## 1. Basic Example

```csharp
using System;
using System.Linq;

class AdvancedLINQOperations
{
    static void Main()
    {
        var people = new[]
        {
            new { Name = "Alice", Age = 30 },
            new { Name = "Bob", Age = 25 },
            new { Name = "Charlie", Age = 35 },
            new { Name = "Diana", Age = 30 },
            new { Name = "Ethan", Age = 25 }
        };

        var groupedByAge = people.GroupBy(p => p.Age)
                                 .Select(group => new
                                 {
                                     Age = group.Key,
                                     People = group.OrderBy(p => p.Name)
                                 });

        foreach (var group in groupedByAge)
        {
            Console.WriteLine($"Age Group: {group.Age}");
            foreach (var person in group.People)
            {
                Console.WriteLine($" - {person.Name}");
            }
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Age Group: 25
 - Bob
 - Ethan
Age Group: 30
 - Alice
 - Diana
Age Group: 35
 - Charlie
```

---

## 2. How `GroupBy` Works Internally

The pasted comment provides **<mark>a <u>very detailed explanation</u></mark>** of what happens under the hood. Here is the breakdown:

1. **The Delegate:** `GroupBy` takes a `Func<TSource, TKey>` **<mark>delegate</mark>**. **<mark>The lambda</mark>** `p => p.Age` is compiled into a function that takes a `Person` and returns an `int`.
2. **Internal Iteration:** Inside `GroupBy`, LINQ loops through the entire array and calls `Invoke()` on that delegate for every element.
3. **Key Assignment:** The return value of your lambda becomes the `Key` for that element. All elements that return the same `Key` (e.g., `30`) **<mark>are placed into <u>the same</u> `IGrouping`</mark>**.
4. **The Result:** `GroupBy` returns **<mark>a <u>sequence</u> of `IGrouping<TKey, TSource>`</mark>**. Each group has a `.Key` property and **<mark>is <u>itself</u> an `IEnumerable<TSource>`</mark>** (the elements in that group).

---

## 3. The Pipeline Step-by-Step

**Step 1:** `GroupBy(p => p.Age)` produces three groups:

- Key `25` → `{ Bob, Ethan }`
- Key `30` → `{ Alice, Diana }`
- Key `35` → `{ Charlie }`

**Step 2:** `.Select(group => new { ... })` projects each group into an anonymous object.

- `Age = group.Key` stores the age.
- `People = group.OrderBy(p => p.Name)` sorts the elements *inside* the group alphabetically and stores the resulting `IOrderedEnumerable` in the `People` property.

**Step 3:** The `foreach` loops. The outer loop iterates the anonymous objects. The inner loop iterates the sorted `People` collection inside each object.

---

## 4. Notes

- **Anonymous types.** The source array **<mark>uses `new { Name = "Alice", Age = 30 }` <u>instead</u> of a defined class</mark>**. **<mark>The compiler generates <u>a hidden class</u> with <u>read-only properties</u></mark>**. The array is `IEnumerable<AnonymousType>`.
- **Deferred execution.** Both `GroupBy` and `Select` **<mark>are <u>deferred</u></mark>**. Nothing runs until the outer `foreach`.
- **`group.Key` type.** **<mark>The type of `Key` is <u>whatever the lambda returns</u></mark>**. Here it is `int` (Age). If the lambda returned a `string`, `Key` would be `string`.
- **Stability.** `GroupBy` **<mark><u>preserves</u> the original order</mark>** of elements *within* each group. Since the original array had Bob before Ethan and Alice before Diana, that order is maintained before the `OrderBy` re-sorts by name.

---

# LINQ with Arrays (Example 1)

## 1. Basic Example

```csharp
using System;
using System.Linq;

class LINQWithArraysExample
{
    static void Main()
    {
        int[] numbers = { 1, 2, 3, 4, 5 };

        var evenSquares = numbers.Where(n => n % 2 == 0)
                                 .Select(n => n * n);

        Console.WriteLine("Squares of even numbers:");
        foreach (var num in evenSquares)
        {
            Console.WriteLine(num);
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Squares of even numbers:
4
16
```

---

## 2. The Pipeline

1. **`Where(n => n % 2 == 0)`** filters the array. Result: `{ 2, 4 }`.
2. **`Select(n => n * n)`** transforms each remaining element. Result: `{ 4, 16 }`.

**<mark><u>Both operators</u> are <u>deferred</u></mark>**. Nothing runs until the `foreach`.

---

## 3. Notes

- **Arrays are `IEnumerable<T>`.** **<mark><u>Every</u> LINQ operator <u>works on arrays</u> <u>without conversion</u></mark>**. No `.ToList()` or `.Cast<int>()` needed (unlike `ArrayList`).

- **The result is not an array.** `evenSquares` is an `IEnumerable<int>`. If you need an array, call `.ToArray()`:

  ```csharp
  int[] result = numbers.Where(n => n % 2 == 0).Select(n => n * n).ToArray();
  ```

- **Method syntax vs query syntax.** **<mark>The same query in <u>query syntax</u></mark>**:

  ```csharp
  var evenSquares = from n in numbers
                    where n % 2 == 0
                    select n * n;
  ```

  Both compile to the same IL.
