# Using SetEquals with HashSet

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        HashSet<int> set1 = new HashSet<int> { 1, 2, 3 };
        HashSet<int> set2 = new HashSet<int> { 1, 2, 3 };
        HashSet<int> set3 = new HashSet<int> { 3, 4, 5 };

        Console.WriteLine("set1 equals set2: " + set1.SetEquals(set2));
        Console.WriteLine("set1 equals set3: " + set1.SetEquals(set3));
        
        Console.ReadKey();
    }
}
```

**Output**

```
set1 equals set2: True
set1 equals set3: False
```

`SetEquals` returns `true` if two sets **<mark>contain <u>the exact same elements</u></mark>**.

---

## 2. The Two Golden Rules of `SetEquals`

As the comments highlight, there are **<mark>two major things `SetEquals` ignores</mark>**: **<mark><u>order</u></mark>** and **<mark><u>duplicates</u></mark>**.

### 2.1 Order is Irrelevant

`HashSet<T>` does not care about order. **<mark>It <u>does not</u> use indices</mark>**. `SetEquals` returns `true` regardless of the sequence in which the elements were added.

```csharp
HashSet<string> setA = new HashSet<string>() { "ds", "dd", "gg" };
HashSet<string> setB = new HashSet<string>() { "ds", "gg", "dd" };

// Output: True
Console.WriteLine(setA.SetEquals(setB)); 
```

### 2.2 Duplicates Do Not Exist

The pasted comments debate whether `SetEquals` "ignores" duplicates. The reality is simpler: **<mark>a `HashSet` <u>never</u> stores duplicates in the first place.</mark>** 

When you write this code:

```csharp
var hashSet1 = new HashSet<int>() { 1, 2, 3, 4, 4, 4, 4 };
var hashSet2 = new HashSet<int>() { 1, 2, 3, 4 };

Console.WriteLine(hashSet1.SetEquals(hashSet2)); // True
```

The duplicates are eliminated the moment the first set is initialized. `hashSet1` instantly becomes `{ 1, 2, 3, 4 }`. Therefore, the two sets are exactly identical, and `SetEquals` returns `true`.

### 2.3 The `False` Example

One comment showed an example returning `False` and asked why:

```csharp
HashSet<int> set1 = new HashSet<int> { 1, 2, 3 };
HashSet<int> set2 = new HashSet<int> { 1, 2, 3, 4, 6, 7 };
```

This returns `False` because the sets contain a different number of unique elements. `SetEquals` requires both sets to have the exact same elements. If one set is missing an element or has an extra element, it fails.

---

## 3. How `SetEquals` Works Internally

A common comment notes that `SetEquals` loops through the second set and checks `set1.Contains(item)`. **<mark>This is <u>conceptually correct</u></mark>**. 

The actual algorithm **<mark>does two things</mark>** to ensure both sets are equal:

1. It checks if the two sets **<mark>have <u>the same</u> `Count`</mark>** (number of elements). If they don't, it immediately returns `false`.
2. It iterates through one set, calling `Contains()` on the other set for every element. If any element is missing, it returns `false`.

Because `HashSet.Contains` is O(1), the entire `SetEquals` operation runs in **O(n)** time, where *n* is the number of elements in the set.

---

📌 **Summary**

| Question                             | Answer                                                          |
| ------------------------------------ | --------------------------------------------------------------- |
| What does `SetEquals` do?            | Checks if two sets contain the exact same unique elements       |
| Does it care about order?            | No                                                              |
| Does it care about duplicates?       | No, because a `HashSet` eliminates duplicates on initialization |
| What if sets have different lengths? | Returns `false` immediately                                     |
| Time complexity                      | O(n)                                                            |
| What does it return?                 | `bool` (true if identical sets)                                 |

---
