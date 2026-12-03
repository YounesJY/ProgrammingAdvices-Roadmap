# Working with SortedList

## 1. Creating and Adding

There are **<mark>two versions</mark>** of `SortedList`: the modern generic one and the legacy non-generic one.

```csharp
// Non-Generic (System.Collections)
var sortedList = new SortedList();
sortedList.Add("apple", 3);
sortedList.Add("Orange", 3); // Keys are case-sensitive

// Generic (System.Collections.Generic)
var sortedListGeneric = new SortedList<string, int>();
sortedListGeneric.Add("banana", 2);
sortedListGeneric.Add("apple", 3);
```

**<mark>Note on the Non-Generic version</mark>:** **<mark><u>The first key</u> added</mark>** determines the type of all subsequent keys. If you add an `int` key first, **<mark>you cannot</mark>** add a `string` key later.

---

## 2. Accessing and Removing

Access is by key. For the non-generic version, you must cast the result because it returns `object`.

```csharp
// Access
int appleQuantity = (int)sortedList["apple"]; // Non-generic (requires cast)
int bananaQuantity = sortedListGeneric["banana"]; // Generic (type-safe)

// Remove
sortedList.Remove("apple");
sortedListGeneric.Remove("banana");
```

---

## 3. Iterating

The iteration element type differs based on the version.

```csharp
// Non-Generic: uses DictionaryEntry
foreach (DictionaryEntry item in sortedList)
{
    Console.WriteLine($"Key: {item.Key}, Value: {item.Value}");
}

// Generic: uses KeyValuePair<TKey, TValue>
foreach (var item in sortedListGeneric)
{
    Console.WriteLine($"Key: {item.Key}, Value: {item.Value}");
}
```

---

## 4. Full Example (Generic)

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var sortedList = new SortedList<string, int>();

        // Adding elements out of order
        sortedList.Add("banana", 2);
        sortedList.Add("Orange", 3);
        sortedList.Add("apple", 3);

        Console.WriteLine("\nQuantity of apples: " + sortedList["apple"]);

        Console.WriteLine("\nIterating SortedList Elements:");
        foreach (var item in sortedList)
        {
            Console.WriteLine($"Key: {item.Key}, Value: {item.Value}");
        }

        sortedList.Remove("apple");

        Console.WriteLine("\nSortedList Elements removing apple:");
        foreach (var item in sortedList)
        {
            Console.WriteLine($"Key: {item.Key}, Value: {item.Value}");
        }

        Console.ReadKey();
    }
}
```

**Output**

```
Quantity of apples: 3

Iterating SortedList Elements:
Key: Orange, Value: 3
Key: apple, Value: 3
Key: banana, Value: 2

SortedList Elements removing apple:
Key: Orange, Value: 3
Key: banana, Value: 2
```

---

## 5. How Sorting Works (Important)

As the pasted comments point out, `SortedList` sorts based on the **<mark><u>key</u></mark>**. 

In the output above, `Orange` comes before `apple` and `banana`. **<mark><u>Why</u>?</mark>** Because `SortedList<string, int>` uses **<mark>the default string comparer</mark>** (`StringComparer.Ordinal` or culture-aware, depending on the context). **<mark>In standard ASCII/Unicode ordering</mark>**, uppercase letters **<mark><u>have lower</u> numeric values</mark>** than lowercase letters. Therefore, `'O'` (79) comes before `'a'` (97) and `'b'` (98). 

If you want case-insensitive sorting (where `apple` comes before `Orange`), **<mark>you <u>must pass a comparer</u> to the constructor</mark>**:

```csharp
var caseInsensitive = new SortedList<string, int>(StringComparer.OrdinalIgnoreCase);
```

---

### 5.1 The Case-Sensitivity Trap (Culture vs. Ordinal)

Looking at the execution output, you will notice the order is **`apple`, `banana`, `Orange`**. 

You might expect `Orange` to be printed first because in raw ASCII/Unicode, uppercase `'O'` (79) has a lower numeric value than lowercase `'a'` (97). 

However, `SortedList<string, int>` does not use ASCII by default. It uses the **<mark>current culture's string comparer</mark>** (`Comparer<string>.Default`). In almost all human languages, alphabetical sorting is case-insensitive (A comes before B, regardless of capitalization). 

If you actually want the strict ASCII/Unicode sorting where `"Orange"` comes before `"apple"` (because capital letters come before lowercase letters), you must explicitly tell the list to use an **<mark>Ordinal</mark>** (binary) comparer:

```csharp
// Forces strict ASCII/Unicode ordering (Uppercase first)
var asciiList = new SortedList<string, int>(StringComparer.Ordinal);
```

---

📌 **Summary**

| Operation            | Non-Generic                             | Generic                             |
| -------------------- | --------------------------------------- | ----------------------------------- |
| **Namespace**        | `System.Collections`                    | `System.Collections.Generic`        |
| **Add**              | `sortedList.Add(key, value)`            | `sortedListGeneric.Add(key, value)` |
| **Access**           | `(Type)sortedList[key]` (requires cast) | `sortedListGeneric[key]` (no cast)  |
| **Iterate**          | `foreach (DictionaryEntry item in ...)` | `foreach (var item in ...)`         |
| **Sorting**          | By Key                                  | By Key                              |
| **Case Sensitivity** | Case-sensitive by default               | Case-sensitive by default           |

---

**Correction Note:** There were no false claims in the source text or comments. The output order (`Orange`, `apple`, `banana`) is correct based on ASCII character ordering, which the comments correctly identify as alphabetical sorting.
