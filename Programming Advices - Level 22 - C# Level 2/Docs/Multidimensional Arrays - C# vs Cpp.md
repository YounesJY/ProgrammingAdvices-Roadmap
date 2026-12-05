# Multidimensional Arrays (C# vs C++)

## 1. The C# Syntax

```csharp
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };

for (int i = 0; i < matrix.GetLength(0); i++)
{
    for (int j = 0; j < matrix.GetLength(1); j++)
        Console.Write(matrix[i, j] + " ");
    Console.WriteLine();
}
```

**Output**

```
1 2 3 
4 5 6 
```

---

## 2. The C++ vs C# Difference (The Important Part)

This is where C# diverges from C++.

### In C++:

`int matrix[2][3]` is **<mark>syntactically an <u>array of arrays</u></mark>**. It is laid out contiguously in memory, **<mark>but <u>the type system</u> treats it as two separate `int[3]` blocks</mark>**. `matrix[0]` is a pointer to the first row.

### In C#:

`int[,]` is a **<mark>true <u>rectangular</u> 2D array</mark>**. **<mark>It is <u>a single contiguous block</u> of memory managed by the CLR</mark>**. **<mark>It <u>is not</u> an array of arrays</mark>**. **<mark>You <u>cannot do</u> `matrix[0]` to get a row</mark>**. You must use `matrix[0, 0]` to access an element.

C# also has `int[][]`, which is a **<mark><u>jagged array</u></mark>** (array of arrays). **<mark>This is <u>the C++ style</u></mark>**.

---



| Feature              | `int[,]` (Multidimensional)                                           | `int[][]` (Jagged)                       |
| -------------------- | --------------------------------------------------------------------- | ---------------------------------------- |
| **Memory Layout**    | One contiguous block                                                  | Array of references to separate arrays   |
| **Row Access**       | `matrix[i, j]`                                                        | `matrix[i][j]`                           |
| **Row Length**       | **<mark>Fixed</mark>** (**<mark>all rows <u>same length</u></mark>**) | **<mark><u>Can vary per row</u></mark>** |
| **`GetLength(dim)`** | **<mark><u>Yes</u></mark>**                                           | No (use `.Length` on each sub-array)     |
| **CLR Optimization** | **<mark><u>Better</u></mark>** (single allocation)                    | Worse (multiple allocations)             |

---

## 3. `GetLength` vs `Length`

**<mark>`int[,]` <u>does not</u> have a simple `Length` property</mark>** that tells you the total count in a meaningful way for iteration. Instead, use:

- `matrix.GetLength(0)` — Number of rows (dimension 0).
- `matrix.GetLength(1)` — Number of columns (dimension 1).
- `matrix.Length` — Total number of elements (rows × columns).

For a jagged array (`int[][]`), you use `matrix.Length` for the number of rows, and `matrix[i].Length` for the number of elements in row `i`.

---

## 4. Notes

- **Fixed dimensions.** `int[,]` **<mark>cannot</mark>** have rows of different lengths. If you need a triangle or ragged grid, use `int[][]` (jagged array).
- **Zero-based indexing.** `matrix[0, 0]` is the top-left element.
- **Initialization syntax.** `int[,] m = new int[2, 3];` creates a 2×3 grid filled with `0`.
- **Interop.** A `int[,]` is contiguous in memory. If you pass it to native code via P/Invoke, it **<mark>maps cleanly to a C-style 2D array</mark>**. A `int[][]` **<mark><u>does not</u></mark>** — it is an array of pointers.

---

## 5. Passing Rows to Functions (Jagged vs. Multidimensional)

If you are iterating with a `for` loop and **<mark><u>need to pass</u> the current row to a function</mark>**, the array type dictates whether it compiles.

### 5.1 Jagged Array (`int[][]`) — Success

`matrix[i]` returns the inner `int[]` object. You can pass it directly.

```csharp
int[][] jagged = new int[3][];
jagged[0] = new int[] { 1, 2, 3 };

for (int i = 0; i < jagged.Length; i++)
{
    ProcessRow(jagged[i]); 
}

static void ProcessRow(int[] row) { /* ... */ }
```

### 5.2 Multidimensional Array (`int[,]`) — Fails

**<mark>`matrix[i]` is <u>invalid syntax</u></mark>**. **<mark>A row in a multidimensional array <u>is not</u> an <u>independent object</u></mark>**; it is just a calculated offset inside the single contiguous memory block. You cannot pass it as an `int[]`.

```csharp
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };

for (int i = 0; i < matrix.GetLength(0); i++)
{
    // ProcessRow(matrix[i]); // Compiler error
}
```

### 5.3 The Fix

If your function strictly requires an `int[]`, **<mark>you must <u>allocate a new array</u> and <u>copy the row manually</u></mark>**:

```csharp
for (int i = 0; i < matrix.GetLength(0); i++)
{
    int[] row = new int[matrix.GetLength(1)];
    for (int j = 0; j < matrix.GetLength(1); j++)
    {
        row[j] = matrix[i, j];
    }
    ProcessRow(row);
}
```

Alternatively, **<mark>change `ProcessRow` to accept the <u>whole matrix and the row index</u></mark>**, and let the function handle the iteration.


