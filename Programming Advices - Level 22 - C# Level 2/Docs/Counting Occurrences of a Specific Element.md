# Counting Occurrences of a Specific Element

## 1. Basic Example

```csharp
using System;
using System.Collections;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        ArrayList arrayList = new ArrayList { 1, 2, 3, 2, 4, 2, 5 };
        int targetNumber = 2;

        var count = arrayList.Cast<int>().Count(num => num == targetNumber);
        Console.WriteLine($"Number of occurrences of {targetNumber} in the ArrayList: {count}");
        
        Console.ReadKey();
    }
}
```

**Output**

```
Number of occurrences of 2 in the ArrayList: 3
```

---

## 2. How It Works

The `Count()` LINQ operator **<mark>has <u>two overloads</u></mark>**:

1. `Count()` — Returns the total number of elements in the sequence.
2. `Count(predicate)` — Returns the number of elements that satisfy the condition.

This example uses the second overload:

- `arrayList.Cast<int>()` **<mark>converts</mark>** the untyped `ArrayList` into `IEnumerable<int>`.
- `.Count(num => num == targetNumber)` **<mark>iterates</mark>** the sequence and increments a counter every time `num` equals `2`.

---

## 3. Notes

- **Immediate Execution:** **<mark><u>Unlike</u></mark>** `Where` or `Select`, `Count()` is an aggregate function. It executes immediately when called, iterating the entire collection once.
- **Time Complexity:** O(n). It must check every element in the list to accurately count all occurrences.
- **The `ArrayList` alternative:** For `List<T>` or arrays, **<mark>you <u>skip</u> `Cast<int>()`</mark>** and just write `.Count(x => x == target)`.
- **If you just want a boolean (does it exist?):** Use `.Any(x => x == target)` instead. **<mark>It <u>short-circuits</u> as soon as it finds <u>the first match</u></mark>**, making it O(1) in the best case, whereas `Count` always traverses the whole list.


