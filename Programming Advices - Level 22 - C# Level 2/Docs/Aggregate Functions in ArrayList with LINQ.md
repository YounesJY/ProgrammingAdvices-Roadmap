# Aggregate Functions in ArrayList with LINQ

## 1. Basic Example

```csharp
using System;
using System.Collections;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        ArrayList arrayList = new ArrayList { 10, 5, 20, 15, 30 };

        var minValue = arrayList.Cast<int>().Min();
        var maxValue = arrayList.Cast<int>().Max();
        var Sum = arrayList.Cast<int>().Sum();
        var Average = arrayList.Cast<int>().Average();
        var Count = arrayList.Cast<int>().Count();

        Console.WriteLine("\nArrayList Items: ");
        for (int i = 0; i < arrayList.Count; i++) 
        {
            Console.Write(arrayList[i].ToString()  + " ");
        }
        
        Console.WriteLine("\n\nMinimum value in the ArrayList: " + minValue);
        Console.WriteLine("Maximum value in the ArrayList: " + maxValue);
        Console.WriteLine("Sum values in the ArrayList: " + Sum);
        Console.WriteLine("Average values in the ArrayList: " + Average);
        Console.WriteLine("Count Items in the ArrayList: " + Count);

        arrayList.Sort();
        Console.WriteLine("\nArrayList Items After Sorting: ");
        for (int i = 0; i < arrayList.Count; i++)
        {
            Console.Write(arrayList[i].ToString() + " ");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
ArrayList Items: 
10 5 20 15 30 

Minimum value in the ArrayList: 5
Maximum value in the ArrayList: 30
Sum values in the ArrayList: 80
Average values in the ArrayList: 16
Count Items in the ArrayList: 5

ArrayList Items After Sorting: 
5 10 15 20 30 
```

---

## 2. The `Cast<int>()` Requirement

Just like filtering, aggregate functions (`Min`, `Max`, `Sum`, `Average`) **<mark>are LINQ extension methods that <u>only work</u> on `IEnumerable<T>`</mark>**. 

Because `ArrayList` **<mark>is <u>non-generic</u></mark>**, you **<mark><u>must call</u></mark>** `.Cast<int>()` first to convert the untyped objects into a typed sequence. Without the cast, the compiler **<mark><u>will not know</u></mark>** how to add or compare the elements.

---

## 3. The Sorting Trap (Heterogeneous Data)

The pasted comment points out **<mark>a <u>critical rule</u></mark>**: **<mark>If the `ArrayList` contains <u>mixed types</u> (heterogeneous), `Sort()` <u>will throw</u> an exception.</mark>**

```csharp
ArrayList mixed = new ArrayList { 10, "Hello", true };
mixed.Sort(); // Throws InvalidOperationException
```

Why? `ArrayList.Sort()` **<mark>uses <u>the default comparer</u></mark>**, which tries to compare the first element (`10`) with the second (`"Hello"`). **<mark>It <u>fails</u> because it <u>does not know</u> <u>how to compare</u> an `int` to a `string`</mark>**.

The same applies to LINQ aggregates. `mixed.Cast<int>()` would throw an `InvalidCastException` when it hits `"Hello"`. **<mark>To process heterogeneous data <u>safely</u></mark>**, **<mark><u>use</u> `OfType<int>()`</mark>** to filter out the mismatched types first.

---

## 4. Notes

- **`Count()` vs `Count`:** `arrayList.Count` is a property (O(1)). `arrayList.Cast<int>().Count()` is a LINQ method (O(1) for `ArrayList` because it checks `ICollection`). Both work, but the property is more direct.
- **`Average()` returns `double`:** Even though the inputs are `int`, `Average()` returns a `double`. In the output, 80 / 5 = 16, which is printed as `16` (no decimal) because it divides evenly, but the type is `double`.
- **Deferred execution:** These aggregates are *immediate*. They execute the iteration over the `ArrayList` the moment they are called (unlike `Where`).
