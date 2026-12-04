# Filtering ArrayList with LINQ

## 1. The Problem: `ArrayList` is Non-Generic

`ArrayList` stores everything as `object`. LINQ extension methods (like `.Where()`, `.Select()`) **<mark>are <u>defined on `IEnumerable<T>`</u>, <u>not</u> on the non-generic `IEnumerable`</mark>**. 

If you try to use LINQ directly on an `ArrayList`, the compiler will resolve to the non-generic `Enumerable.Cast` or **<mark><u>fail</u> to type-check the lambda</mark>**.

To use LINQ, **<mark>you <u>must</u> first convert the `ArrayList` into a <u>strongly typed</u> `IEnumerable<T>`</mark>**.

---

## 2. Cast vs OfType

There are two LINQ extension methods **<mark><u>designed</u> to bridge the non-generic to generic gap</mark>**: `Cast<T>()` and `OfType<T>()`.

### 2.1 `Cast<T>()`

Attempts to cast **<mark><u>every element</u></mark>** in the collection to `T`. If an element **<mark><u>is not</u></mark>** of type `T`, it **<mark>throws</mark>** an `InvalidCastException` during enumeration.

```csharp
var evenNumbers = arrayList.Cast<int>().Where(num => num % 2 == 0);
```

If `arrayList` contains `"Hello"` (a string), the `Cast<int>()` will throw when it reaches that element.

### 2.2 `OfType<T>()`

**<mark><u>Filters</u> the collection</mark>**, returning *only* the elements that are of type `T`. It **<mark><u>silently skips</u></mark>** elements that are not compatible. **<mark>It <u>never throws</u></mark>**.

```csharp
ArrayList mixedList = new ArrayList { 1, "two", 3, "four", 5 };
var numbersOnly = mixedList.OfType<int>(); 
// Result: 1, 3, 5
```

---

## 3. Full Example (Filtering)

```csharp
using System;
using System.Collections;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        ArrayList arrayList = new ArrayList { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

        // Cast to int, then filter
        var evenNumbers = arrayList.Cast<int>().Where(num => num % 2 == 0);

        Console.WriteLine("All even numbers:");
        foreach (var num in evenNumbers)
        {
            Console.WriteLine(num);
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
All even numbers:
2
4
6
8
10
```

---

## 4. Deferred Execution: The Trap

Because `Cast` and `Where` are LINQ methods, they are **<mark><u>deferred</u></mark>**. **<mark>They <u>do not</u> execute when the query is assigned</mark>**. They execute when the `foreach` loop starts.

If you enumerate `evenNumbers` twice, **<mark>the `ArrayList` is <u>traversed</u> and the type cast is <u>executed twice</u></mark>**.

```csharp
var evenNumbers = arrayList.Cast<int>().Where(num => num % 2 == 0);

foreach (var n in evenNumbers) { } // Runs query 1
foreach (var n in evenNumbers) { } // Runs query 2
```

To fix this and evaluate the query once, **<mark><u>materialize it</u></mark>**:

```csharp
var evenNumbers = arrayList.Cast<int>().Where(num => num % 2 == 0).ToList();
```

Now it is a `List<int>` containing `2, 4, 6, 8, 10`. Subsequent loops iterate the list, not the `ArrayList`.

---

📌 **Summary**

| Question                                    | Answer                                                                                        |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Why can't LINQ run directly on `ArrayList`? | LINQ operates on `IEnumerable<T>`, but `ArrayList` only implements non-generic `IEnumerable`. |
| How to fix it?                              | Use `.Cast<T>()` or `.OfType<T>()`.                                                           |
| `Cast<T>()` behavior?                       | Casts all elements; throws `InvalidCastException` if any element is the wrong type.           |
| `OfType<T>()` behavior?                     | Filters out elements of the wrong type; never throws.                                         |
| Is LINQ on `ArrayList` deferred?            | Yes. Use `.ToList()` if you need to execute the query once.                                   |
