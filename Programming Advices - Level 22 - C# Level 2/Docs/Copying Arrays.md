# Copying Arrays

## 1. Basic Example

```csharp
using System;

class ArrayCopyingExample
{
    static void Main()
    {
        int[] original = { 1, 2, 3, 4, 5 };

        int[] copy = new int[5];
        Array.Copy(original, copy, original.Length);

        Console.WriteLine("Copied Array:");
        foreach (int element in copy)
        {
            Console.WriteLine(element);
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Copied Array:
1
2
3
4
5
```

---

## 2. The Different Ways to Copy

C# provides several ways to copy an array, and they do **<mark><u>not</u></mark>** behave the same.

| Method                                               | Copies                                     | Type                                                                      |
| ---------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| `Array.Copy(src, dest, length)`                      | Elements from `src` into existing `dest`   | Deep for value types, **<mark><u>shallow</u> for reference types</mark>** |
| `Array.Copy(src, srcIndex, dest, destIndex, length)` | A range of elements into an existing array | Same                                                                      |
| `src.Clone()`                                        | Full copy of the array                     | Deep for value types, **<mark><u>shallow</u> for reference types</mark>** |
| `(T[])src.Clone()`                                   | Same as `Clone()` but cast                 | Same                                                                      |
| `src.ToArray()` (LINQ)                               | Same as `Clone()` internally               | Same                                                                      |
| `= ` (assignment)                                    | **<mark><u>Only the reference</u></mark>** | Not a copy                                                                |

---

## 3. Assignment is NOT a Copy

```csharp
int[] original = { 1, 2, 3 };
int[] alias = original;    // alias is NOT a new array
alias[0] = 99;             // original[0] is also 99
```

**<mark><u>Both</u> variables <u>point to the same array</u> object on <u>the heap</u></mark>**. Modifying one modifies the other. To copy, you must call `Array.Copy`, `Clone`, or `ToArray`.

---

## 4. Shallow Copy (Reference Types)

The source lesson notes that `Array.Copy` is a **<mark>shallow copy</mark>**. This distinction matters when the array contains **<mark>reference-type elements</mark>**.

```csharp
Person[] people = { new Person { Name = "Alice" } };
Person[] copy = new Person[1];
Array.Copy(people, copy, 1);
```

Now `copy[0]` and `people[0]` point to the same `Person` object. The array structure is duplicated, **<mark>but the objects inside are <u>shared</u></mark>**.

```csharp
copy[0].Name = "Bob";
Console.WriteLine(people[0].Name); // "Bob"
```

**<mark>There is <u>no built-in</u> "deep copy" in C#</mark>**. For reference types, you must manually create new objects for each element (via a copy constructor, `ICloneable`, or serialization).

---

## 5. `Clone()` vs `Array.Copy`

```csharp
int[] original = { 1, 2, 3 };

int[] clone = (int[])original.Clone();
int[] copy = new int[3];
Array.Copy(original, copy, 3);
```

Both produce independent arrays of the correct size for value types. The differences:

- **`Clone()` returns `object`.** **<mark>You <u>must cast</u> it</mark>**.
- **`Clone()` allocates the destination array for you.** `Array.Copy` requires you to allocate the destination first.
- **`Clone()` copies the whole array.** <mark>`Array.Copy` can copy a range</mark>.

---

## 6. `Array.Copy` Range Overload

```csharp
Array.Copy(source, sourceIndex, destination, destinationIndex, length);
```

```csharp
int[] source = { 10, 20, 30, 40, 50 };
int[] dest = new int[5];

// Copy 2 elements starting at index 1 from source into dest starting at index 2
Array.Copy(source, 1, dest, 2, 2);

// dest: { 0, 0, 20, 30, 0 }
```

The source and destination can overlap. `Array.Copy` handles overlap correctly (it behaves like `memmove`, not `memcpy`).

---

## 7. Notes

- **Array type must match.** `Array.Copy` throws `ArrayTypeMismatchException` if the types are incompatible (e.g., copying from `int[]` to `string[]`).
- **Length overflow.** If `length` exceeds the source or destination, it throws `ArgumentException`.
- **`Array.Copy` for value types is a true value copy.** The elements are duplicated.
- **`Array.Copy` for reference types is a shallow copy.** The array slots are duplicated, but the objects referenced remain shared.
- **The fastest copy for primitive arrays** is `Buffer.BlockCopy` (works on bytes) or `Span<T>.CopyTo`. For everyday code, `Array.Copy` is fine.
