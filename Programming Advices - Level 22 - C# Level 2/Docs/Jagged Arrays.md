# Jagged Arrays

## 1. Definition

A **<mark>Jagged Array</mark>** in C# is an **<mark>array of arrays</mark>**. 

Unlike a multidimensional array (`int[,]`), which is **<mark><u>a single contiguous block</u> of memory</mark>** forming a perfect rectangle or grid, **<mark>a jagged array (`int[][]`) is <u>a one-dimensional array</u> where <u>each element</u> is <u>a reference to another one-dimensional array</u></mark>**. 

Because each row is a separate array object, **<mark><u>each row</u> can have <u>a different length</u></mark>**.

---

## 2. The Memory Layout (The Key Difference)

The pasted images perfectly illustrate the structural difference:

* **Two-Dimensional Array (`int[,]`):** The CLR allocates **<mark><u>one large contiguous</u> block of memory</mark>**. A 3x3 grid is exactly 9 integers. The address of any element is **<mark><u>calculated mathematically</u></mark>** (`base + (row * cols + col) * sizeof(int)`).

* **Jagged Array (`int[][]`):** The CLR allocates **<mark><u>an outer array</u> of 3 references (pointers)</mark>**. Then, it allocates **<mark><u>3 separate independent</u> arrays on the heap</mark>**. **<mark>The outer array <u>holds the memory addresses</u> of those inner arrays</mark>**.

  <img title="" src="https://uploads.teachablecdn.com/attachments/1Jysv5xoQ1KaZKCcOboZ_Jagged+array.png" alt="" width="370" />

This is why a jagged array is **<mark><u>not</u></mark>** a multidimensional array. It is a single-dimensional array where the element type happens to be an array.

---

## 3. Declaring and Initializing

You use two sets of square brackets `[][]`.

```csharp
// 1. Declare the outer array (3 rows)
int[][] jaggedArray = new int[3][];

// 2. Initialize each row independently
jaggedArray[0] = new int[] { 1, 3, 5, 7, 9 }; // 5 columns
jaggedArray[1] = new int[] { 0, 2, 4 };       // 3 columns
jaggedArray[2] = new int[] { 11, 22 };        // 2 columns
```

You can also initialize it inline:

```csharp
var jaggedArray = new int[][] 
{
    new int[] { 1, 3, 5, 7, 9 },
    new int[] { 0, 2, 4 },
    new int[] { 11, 22 }
};
```

---

## 4. Accessing Elements and Iterating

You access elements using two indices: `jaggedArray[row][column]`.

```csharp
jaggedArray[0][2] = 15; // Sets the 3rd element in the 1st row to 15
```

Because the rows have different lengths, **<mark>you <u>must check</u> `jaggedArray[i].Length` in the inner loop</mark>**:

```csharp
for (int i = 0; i < jaggedArray.Length; i++)
{
    for (int j = 0; j < jaggedArray[i].Length; j++)
    {
        Console.Write(jaggedArray[i][j] + " ");
    }
    Console.WriteLine();
}
```

A cleaner way to print it using `foreach` and `string.Join`:

```csharp
foreach (var row in jaggedArray)
{
    Console.WriteLine(string.Join(" ", row));
}
```

---

## 5. Jagged Array vs Multidimensional Array

| Feature         | Jagged Array (`int[][]`)                   | Multidimensional (`int[,]`)      |
| --------------- | ------------------------------------------ | -------------------------------- |
| **Structure**   | Array of independent arrays                | Single contiguous block          |
| **Row Length**  | Can vary                                   | Must be a perfect rectangle      |
| **Syntax**      | `arr[i][j]`                                | `arr[i, j]`                      |
| **Memory**      | Outer array holds pointers to inner arrays | One large allocation             |
| **Performance** | Slightly slower (pointer indirection)      | Faster (direct math calculation) |

### The String Array "Trick"

Since a `string` is essentially a sequence of `char`, you can think of `string[]` as a jagged array of characters (`char[][]`). It **<mark>is not</mark>** literally implemented that way, but conceptually the memory layout is identical (an array of references to sequences).

---

📌 **Summary**

| Question                       | Answer                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------- |
| What is a jagged array?        | An array of arrays (`int[][]`)                                                    |
| Can rows have different sizes? | Yes                                                                               |
| Is it contiguous in memory?    | No, each inner array is allocated separately                                      |
| How to iterate?                | Nested loops using `.Length` on the outer and inner arrays                        |
| When to use it?                | When data is irregular (e.g., rows represent different lengths of student scores) |
| When to avoid it?              | When you need a perfect grid (use `int[,]` for better cache locality)             |
