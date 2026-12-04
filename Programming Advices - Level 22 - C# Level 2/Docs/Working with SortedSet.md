# Working with SortedSet

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        SortedSet<int> sortedSet = new SortedSet<int>();

        // Adding elements
        sortedSet.Add(5);
        sortedSet.Add(2);
        sortedSet.Add(8);
        sortedSet.Add(3);

        Console.WriteLine("SortedSet elements:");
        foreach (int element in sortedSet)
            Console.WriteLine(element);

        // Check existence
        int target = 3;
        if (sortedSet.Contains(target))
            Console.WriteLine($"Element {target} exists in the SortedSet.");

        // Remove
        sortedSet.Remove(2);

        Console.WriteLine("SortedSet elements after removal:");
        foreach (int element in sortedSet)
            Console.WriteLine(element);
        
        Console.ReadKey();
    }
}
```

**Output**

```
SortedSet elements:
2
3
5
8
Element 3 exists in the SortedSet.
SortedSet elements after removal:
3
5
8
```

Note that the elements are **<mark>printed in sorted order</mark>** (2, 3, 5, 8), **<mark>regardless of insertion order</mark>**. `Remove` deletes the element and **<mark><u>maintains</u> the tree structure</mark>**.

---

## 2. `IComparable` Requirement for Custom Objects

`SortedSet<T>` sorts its elements using `Comparer<T>.Default`. 

For primitive types (`int`, `string`, `DateTime`), this **<mark>works out of the box</mark>** because they implement `IComparable<T>`. 

For custom objects, **<mark>if you <u>do not</u> provide <u>a comparer</u></mark>**, the object **<mark><u>must</u></mark>** implement `IComparable<T>`. **<mark><u>Otherwise</u></mark>**, calling `Add` **<mark>will throw</mark>** an `InvalidOperationException` at runtime.

```csharp
public class Person : IComparable<Person>
{
    public string Name { get; set; }
    public int Age { get; set; }

    public int CompareTo(Person? other)
    {
        if (other is null) return 1;
        return Age.CompareTo(other.Age); // Sort by age
    }
}
```

If you cannot or do not want to modify the class, **<mark><u>pass</u></mark>** an `IComparer<T>` to the `SortedSet` constructor instead:

```csharp
var set = new SortedSet<Person>(Comparer<Person>.Create((a, b) => a.Age.CompareTo(b.Age)));
```

---

## 3. Performance Truth: `HashSet` vs `SortedSet`

There was a debate in the comments about whether `SortedSet` is "faster" than `HashSet` due to worst-case guarantees. Here is the exact breakdown.

| Collection         | Best/Average Case | Worst Case   | Guarantee                                                |
| ------------------ | ----------------- | ------------ | -------------------------------------------------------- |
| **`HashSet<T>`**   | **O(1)**          | O(n)         | **<mark>None</mark>** (depends on hash function)         |
| **`SortedSet<T>`** | O(log n)          | **O(log n)** | **<mark><u>Always</u> O(log n)</mark>** (Red-Black Tree) |

- **`HashSet` <mark>is <u>faster in almost every practical scenario</u></mark>.** O(1) beats O(log n).
- **`SortedSet` <mark>has <u>a better worst-case guarantee</u></mark>.** If an attacker (or a terrible hash function) **<mark><u>forces</u> every element into <u>the same bucket</u></mark>**, `HashSet` degrades to O(n), **<mark>effectively becoming <u>a linked list</u></mark>**. `SortedSet`'s Red-Black tree **<mark>is <u>always balanced</u></mark>**, **<mark>so it <u>never degrades</u></mark>**.
- **In C# specifically:** `HashSet` uses a randomized string hashing algorithm internally **<mark>to defend against <u>hash-flooding attacks</u></mark>**, making the O(n) worst case practically impossible for strings.

**Conclusion:** Use `SortedSet` because you need the data sorted. **<mark><u>Do not</u></mark>** use it because it has a "safer" worst-case, unless you are dealing with a specific denial-of-service threat model.
