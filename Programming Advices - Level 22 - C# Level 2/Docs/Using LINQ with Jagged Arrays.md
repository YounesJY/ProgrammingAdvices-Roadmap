# Using LINQ with Jagged Arrays

## 1. Basic Example

```csharp
using System;
using System.Linq;

class LINQJaggedArrayExample
{
    static void Main()
    {
        int[][] jaggedArray = {
            new int[] { 1, 2, 3 },
            new int[] { 4, 5, 6 },
            new int[] { 7, 8, 9, 10 }
        };

        // Flatten the jagged array and sum all elements
        int totalSum = jaggedArray.SelectMany(subArray => subArray).Sum();
        Console.WriteLine("Total Sum: " + totalSum);

        // Find the maximum element in the jagged array
        int maxElement = jaggedArray.SelectMany(subArray => subArray).Max();
        Console.WriteLine("Maximum Element: " + maxElement);

        // Filter arrays having more than 3 elements and select their first element
        var firstElements = jaggedArray.Where(subArray => subArray.Length > 3)
                                       .Select(subArray => subArray.First());
        Console.Write("First Elements of Long Rows: ");
        foreach(var element in firstElements)
        {
            Console.Write(element + " ");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Total Sum: 55
Maximum Element: 10
First Elements of Long Rows: 7 
```

---

## 2. The Core of the Lesson: `Select` vs `SelectMany`

This is **<mark>the most important distinction</mark>** when working with **<mark><u>nested collections</u></mark>** like jagged arrays.

| Method       | What it does                                     | Result Type                                                             |
| ------------ | ------------------------------------------------ | ----------------------------------------------------------------------- |
| `Select`     | Transforms each element.                         | `IEnumerable<IEnumerable<int>>` (**<mark>a sequence of arrays</mark>**) |
| `SelectMany` | Transforms each element AND flattens the result. | `IEnumerable<int>` (**<mark><u>a single flat sequence</u></mark>**)     |

If you used `Select(subArray => subArray)` on a jagged array, you would just get the jagged array back (a collection of collections). **<mark>`SelectMany` iterates through <u>each sub-array</u> and <u>dumps its elements</u> into <u>one continuous stream</u></mark>**.

### How to mentally visualize `SelectMany`

As the pasted comment suggests, you can think of `SelectMany` as "Select + flatten":

1. It runs a `Select` to grab each inner array.
2. It loops through each inner array.
3. It yields the elements one by one into a single flat `IEnumerable<int>`.

*Note: **<mark>Internally</mark>**, **<mark>`SelectMany` uses <u>a deferred iterator</u></mark>** that combines these steps without allocating intermediate arrays, but the "flatten" analogy is perfect for understanding the syntax.*

---

## 3. Line-by-Line Breakdown

### 3.1 Flattening and Aggregating

```csharp
int totalSum = jaggedArray.SelectMany(subArray => subArray).Sum();
```

- `jaggedArray` is `int[][]`.
- `subArray => subArray` is the identity lambda. It takes an `int[]` and returns it.
- `SelectMany` flattens the `int[][]` into an `IEnumerable<int>` containing `1, 2, 3, 4, 5, 6, 7, 8, 9, 10`.
- `Sum()` adds them up to 55.

### 3.2 Filtering Rows (Without Flattening)

```csharp
var firstElements = jaggedArray.Where(subArray => subArray.Length > 3)
                               .Select(subArray => subArray.First());
```

- Here we do **<mark><u>not</u></mark>** use `SelectMany`. We want to keep the rows separate.
- `Where` checks the length of each row. Only the third row (`{ 7, 8, 9, 10 }`) passes.
- `Select` grabs the first element of that row (`7`).

---

## 4. Notes

- **`SelectMany` requires a selector.** Even if you just want to flatten, you must provide the lambda `subArray => subArray` to tell it which property holds the nested collection.
- **Flattening is deferred.** `SelectMany` does not allocate a new flat list. It yields elements one by one as you iterate.
- **Flattening is O(n).** It touches every element exactly once.
- **String manipulation:** You can use `SelectMany` on a `string[]` to get every character in every string: `stringArray.SelectMany(s => s)`.
