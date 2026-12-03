# Advanced LINQ Usage with SortedList: Grouping Elements

## 1. Basic Example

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
            { 1, "Apple" },
            { 2, "Banana" },
            { 3, "Cherry" },
            { 4, "Date" },
            { 5, "Grape" },
            { 6, "Fig" },
            { 7, "Elderberry" }
        };

        Console.WriteLine("Grouping fruits by the length of their names:");
        var groups = sortedList.GroupBy(kvp => kvp.Value.Length);
        
        foreach (var group in groups)
        {
            Console.WriteLine($"Name Length {group.Key}: {string.Join(", ", group.Select(kvp => kvp.Value))}");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Grouping fruits by the length of their names:
Name Length 5: Apple, Grape
Name Length 6: Banana, Cherry
Name Length 4: Date
Name Length 3: Fig
Name Length 10: Elderberry
```

---

## 2. How the Grouping Works

`GroupBy(kvp => kvp.Value.Length)` processes the `SortedList` as follows:

1. Iterates through the `KeyValuePair<int, string>` elements in their sorted order (by integer key).
2. Evaluates the key selector (`.Value.Length`) for each element.
3. Creates a new `IGrouping<int, KeyValuePair<int, string>>` for each unique length.
4. `group.Key` is the integer length.
5. `group` is an `IEnumerable<KeyValuePair<int, string>>` containing the original key-value pairs.

The `string.Join` inside the `foreach` uses `.Select(kvp => kvp.Value)` to extract just the fruit names from each `KeyValuePair` before joining them into a string.

---

## 3. Notes

- **Order is preserved.** The outer loop over `groups` yields groups in the order their keys were first encountered. The inner elements of each group retain the `SortedList` order (sorted by the original integer keys).
- **Deferred execution.** `GroupBy` **<mark>is <u>deferred</u></mark>**. It does not run until the `foreach` loop starts.
- **Element type.** The result is not a `SortedList` or `Dictionary`. It is `IEnumerable<IGrouping<int, KeyValuePair<int, string>>>`.
- **Why `.Select` inside `string.Join`?** Without it, `string.Join` would call `ToString()` on `KeyValuePair`, printing `[1, Apple]`. `.Select(kvp => kvp.Value)` projects just the string names.
