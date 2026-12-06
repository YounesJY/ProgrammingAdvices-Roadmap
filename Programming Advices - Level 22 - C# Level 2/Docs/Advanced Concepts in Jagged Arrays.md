# Advanced Concepts in Jagged Arrays

## 1. Basic Example

```csharp
using System;

class AdvancedJaggedArrayExample
{
    static void Main()
    {
        // Initialize the jagged array with 3 rows
        int[][] matrix = new int[3][];

        // Populate each row with arrays of varying sizes
        matrix[0] = new int[] { 1, 2, 3 };
        matrix[1] = new int[] { 4, 5 };
        matrix[2] = new int[] { 6, 7, 8, 9 };

        // Display the matrix
        for (int row = 0; row < matrix.Length; row++)
        {
            Console.Write("Row " + row + ": ");
            for (int col = 0; col < matrix[row].Length; col++)
            {
                Console.Write(matrix[row][col] + " ");
            }
            Console.WriteLine();
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Row 0: 1 2 3 
Row 1: 4 5 
Row 2: 6 7 8 9 
```

---

## 2. The `NullReferenceException` Trap

**Source Code Error:** The original lesson code has a bug. It calls `Console.ReadKey();` inside the `row` loop. This means the program will pause and wait for a key press after printing *each row*. The `Console.WriteLine()` is missing entirely to move to the next line. The corrected version is in the example above.

**<mark>The real trap with jagged arrays</mark>:** The outer array is created with `new int[3][]`. **<mark>This creates <u>an array</u> of <u>3 `null` references</u></mark>**. If you try to access `matrix[0][0]` before initializing `matrix[0]`, **<mark>you get a `NullReferenceException`</mark>**.

```csharp
int[][] matrix = new int[3][];
// matrix[0] is null. matrix[1] is null. matrix[2] is null.

matrix[0][0] = 5; // Throws NullReferenceException

// You must initialize the row first:
matrix[0] = new int[3]; 
matrix[0][0] = 5; // Now it works
```

---

## 3. Real-World Use Cases

Because jagged arrays are essentially arrays of references, they are perfect for representing **<mark><u>graph-like</u></mark>** or **<mark><u>hierarchical</u></mark>** data where the number of sub-elements varies.

- **<mark>Graph Adjacency Lists</mark>:** For a graph with `N` nodes, `int[][] graph = new int[N][]` where `graph[i]` holds the list of node `i`'s neighbors. Nodes have different numbers of neighbors, so a rectangular 2D array would waste memory.
- **<mark>Pascal's Triangle</mark>:** Each row has one more element than the previous row.
- **<mark>File Systems</mark>:** An array of directories, where each directory contains an array of sub-items.

---

## 4. Memory Efficiency vs Multidimensional

The source text claims jagged arrays can be more memory-efficient. This is **<mark>true <u>only</u> for irregular data</mark>**.

If you have a 100x100 grid, a jagged array requires 100 array objects + 100 pointers to them + 100 inner arrays. A multidimensional array requires exactly one object (one contiguous block of 10,000 ints). For regular data, `int[,]` is smaller and faster due to cache locality.

Use jagged arrays *only* when the rows genuinely have **<mark>different lengths</mark>**.

---

## 5. Notes

- **Access:** `matrix[row][col]` — two separate memory lookups (pointer to row, then element in row).
- **Length checks:** Use `matrix.Length` for the row count, and `matrix[i].Length` for the column count of row `i`.
- **Always initialize rows:** `new int[3][]` creates 3 null pointers, not 3 empty arrays.
- **LINQ works on jagged arrays:** But because it's `IEnumerable<int[]>`, you need to flatten it with `.SelectMany()` if you want to treat it as one sequence of numbers.
