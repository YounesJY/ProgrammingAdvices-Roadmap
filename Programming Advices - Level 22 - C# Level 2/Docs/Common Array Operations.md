# Common Array Operations

## 1. Basic Example

```csharp
using System;

class CommonArrayOperations
{
    static void Main()
    {
        int[] numbers = { 1, 2, 3, 4, 5 };

        // Modifying an element
        numbers[0] = 10;

        // Iterating with a for loop
        for (int i = 0; i < numbers.Length; i++)
            Console.WriteLine("Element at index " + i + ": " + numbers[i]);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Element at index 0: 10
Element at index 1: 2
Element at index 2: 3
Element at index 3: 4
Element at index 4: 5
```

---

## 2. Operations Covered

| Operation              | Syntax                                 | Complexity |
| ---------------------- | -------------------------------------- | ---------- |
| Access by index        | `numbers[i]`                           | O(1)       |
| Modify by index        | `numbers[i] = value`                   | O(1)       |
| Iterate with `for`     | `for (int i = 0; i < arr.Length; i++)` | O(n)       |
| Iterate with `foreach` | `foreach (var x in arr)`               | O(n)       |
| Get length             | `arr.Length`                           | O(1)       |

**Note:** `arr.Length` is a property on `System.Array`, **<mark><u>not</u> a method</mark>**. **<mark>It <u>is not</u> `Count`</mark>** — that is the `List<T>` name. Arrays use `Length`.

---

## 3. `for` vs `foreach`

```csharp
// for — you have the index
for (int i = 0; i < numbers.Length; i++)
    Console.WriteLine(numbers[i]);

// foreach — you have the value, no index
foreach (int number in numbers)
    Console.WriteLine(number);
```

Use `for` when you need the index (e.g., to modify `numbers[i]`). Use `foreach` when you only read values — it is more concise and cannot accidentally go out of bounds.

---

## 4. Notes

- **Arrays are mutable.** `numbers[0] = 10` changes the array in place.
- **`Length` is fixed.** It does not change after the array is created. There is no `Add` or `Remove`.
- **`Array.Resize`** exists but does not actually resize — it allocates a new array and copies. See the "Copying Arrays" lesson.
- **`foreach` on an array uses no enumerator allocation.** The compiler generates a direct `for` loop over the array's memory. Zero overhead.

---

# Advanced Array Operations

## 1. Basic Example

```csharp
using System;

class AdvancedArrayOperations
{
    static void Main()
    {
        int[] numbers = { 5, 3, 1, 4, 2 };

        // Sorting
        Array.Sort(numbers);

        Console.WriteLine("Sorted array:");
        foreach (int number in numbers)
            Console.WriteLine(number);

        // Searching
        int index = Array.IndexOf(numbers, 4);
        Console.WriteLine("\nIndex of 4: " + index);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Sorted array:
1
2
3
4
5

Index of 4: 3
```

---

## 2. Operations Covered

| Operation     | Method                             | Complexity                           |
| ------------- | ---------------------------------- | ------------------------------------ |
| Sort          | `Array.Sort(arr)`                  | O(n log n)                           |
| Reverse       | `Array.Reverse(arr)`               | O(n)                                 |
| Linear search | `Array.IndexOf(arr, value)`        | O(n)                                 |
| Binary search | `Array.BinarySearch(arr, value)`   | O(log n) — **requires sorted array** |
| Copy          | `Array.Copy(source, dest, length)` | O(n)                                 |
| Clear         | `Array.Clear(arr, index, length)`  | O(n)                                 |

---

## 3. `Array.Sort` Mutates the Array

`Array.Sort(numbers)` sorts the array **<mark><u>in place</u></mark>**. It does not return a new array. After the call, `numbers` is reordered.

```csharp
int[] numbers = { 5, 3, 1, 4, 2 };
Array.Sort(numbers);
// numbers is now { 1, 2, 3, 4, 5 }
```

**<mark>`Array.Sort` <u>is not</u> stable</mark>** — equal elements may not retain their original order.

---

## 4. `Array.IndexOf` vs `Array.BinarySearch`

| Method               | Requires sorted? | Complexity | Returns                                           |
| -------------------- | ---------------- | ---------- | ------------------------------------------------- |
| `Array.IndexOf`      | No               | O(n)       | Index of first match, or `-1` if not found        |
| `Array.BinarySearch` | **Yes**          | O(log n)   | Index of match, or a negative number if not found |

`BinarySearch` on an unsorted array returns an unpredictable (wrong) result. Always sort first.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
int i1 = Array.IndexOf(numbers, 4);        // 3 — linear scan
int i2 = Array.BinarySearch(numbers, 4);   // 3 — binary search
```

`BinarySearch` returning a negative number does **not** always mean `-1`. It returns the bitwise complement of the insertion point. To detect a miss:

```csharp
int result = Array.BinarySearch(numbers, 7);
if (result < 0) Console.WriteLine("Not found");
```

---

## 5. Notes

- **<mark>`Array.Sort` uses introsort.</mark>** Quicksort + heapsort + insertion sort. O(n log n) average and worst case.
- **<mark>`Array.Sort` on a heterogeneous array throws.</mark>** If the array is `object[]` and contains mixed types, the comparer cannot compare them.
- **<mark>`Array.Reverse` does not sort descending.</mark>** It reverses the current order. To sort descending: `Array.Sort(arr); Array.Reverse(arr);` — same pattern you saw with `List<T>`.
- **`Array.Clear`** sets a range of elements to their default value (`0`, `null`, `false`). **<mark>It <u>does not</u> shrink the array</mark>**.
- **The `Array` class** (capital A) is the base class for all arrays. Methods like `Array.Sort`, `Array.IndexOf`, `Array.Copy` live there as static methods.
