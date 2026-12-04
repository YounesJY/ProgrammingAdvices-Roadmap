# Working with ArrayList

## 1. Basic Example

```csharp
using System;
using System.Collections;

class Program
{
    static void Main(string[] args)
    {
        ArrayList list = new ArrayList();
        list.Add(10);
        list.Add(20);
        list.Add(30);

        Console.WriteLine("Elements in ArrayList:");
        foreach (var item in list)
            Console.WriteLine(item);

        list.Remove(20); // Removing an element
        Console.WriteLine("After removing an element:");
        foreach (var item in list)
            Console.WriteLine(item);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Elements in ArrayList:
10
20
30
After removing an element:
10
30
```

---

## 2. Core Methods

| Method                | Description                                                     |
| --------------------- | --------------------------------------------------------------- |
| `Add(item)`           | Appends to the end.                                             |
| `Insert(index, item)` | Inserts at a specific index (shifts subsequent elements).       |
| `Remove(item)`        | Removes the first occurrence of a specific value.               |
| `RemoveAt(index)`     | Removes the element at a specific index.                        |
| `Sort()`              | Sorts the elements (requires all elements to be comparable).    |
| `BinarySearch(item)`  | Searches for an element (requires the list to be sorted first). |

---

## 3. Heterogeneous Collections (Mixing Types)

**<mark>Because `ArrayList` stores everything <u>as `object`</u>, you can <u></u> in the same list</mark>**:

```csharp
using System;
using System.Collections;mix types

class Program
{
    static void Main(string[] args)
    {
        ArrayList list = new ArrayList();
        list.Add(10);       // int
        list.Add("Hello");  // string
        list.Add(true);     // bool

        Console.WriteLine("Total elements in ArrayList: " + list.Count);

        Console.WriteLine("Content of ArrayList using index:");
        for (int i = 0; i < list.Count; i++)
        {
            Console.WriteLine("Index " + i + ": " + list[i]);
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Total elements in ArrayList: 3
Content of ArrayList using index:
Index 0: 10
Index 1: Hello
Index 2: True
```

---

## 4. The Sorting Trap

If you call `list.Sort()` on a **<mark><u>heterogeneous</u></mark>** `ArrayList` (like the example above), it **<mark><u>will throw</u></mark>** an `InvalidOperationException` at runtime. The default comparer cannot compare an `int` to a `string` or a `bool`. This is **<mark>one of the many reasons</mark>** `ArrayList` is dangerous compared to `List<T>`, where the compiler prevents mixing types in the first place.


