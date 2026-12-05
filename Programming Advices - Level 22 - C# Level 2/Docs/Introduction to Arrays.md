# Introduction to Arrays

## 1. Definition

An array is a fixed-size, sequential collection of elements of the same type. It stores its elements **<mark><u>contiguously</u> in memory</mark>**, which is why index access is O(1).

C# arrays are **<mark><u>zero-based</u></mark>**: the first element is at index `0`.

---

## 2. Declaring and Initializing

```csharp
using System;

class ArraysIntroduction
{
    static void Main()
    {
        // Declare, size fixed at 5, all elements default to 0
        int[] numbers = new int[5];

        // Declare and initialize in one step
        string[] names = { "Alice", "Bob", "Charlie" };

        foreach (string name in names)
            Console.WriteLine(name);

        Console.ReadKey();
    }
}
```

**Output**

```
Alice
Bob
Charlie
```

---

## 3. Notes

- **Fixed size.** Once created with `new int[5]`, the array is always 5 elements. **<mark>It <u>cannot</u> grow or shrink</mark>**. For a resizeable array, use `List<T>`.
- **Default values.** `new int[5]` fills the array with `0`. `new string[5]` fills it with `null`. `new bool[5]` fills with `false`.
- **Declaration forms.** `int[] a = new int[5];`, `int[] b = new int[] { 1, 2, 3 };`, `int[] c = { 1, 2, 3 };`, `int[] d = [1, 2, 3];` (**<mark>C# 12 <u>collection expression</u></mark>**) — all valid, all create an array.
- **Length property.** `numbers.Length` returns the number of elements. There is no `Count` property on arrays.
- **Out-of-range.** `names[5]` throws `IndexOutOfRangeException`.


