# What is BitArray?

## 1. Definition

`System.Collections.BitArray` is **<mark>a specialized collection</mark>** that stores **<mark>a sequence of <u>boolean values</u></mark>** (`true` / `false`), but unlike a standard `bool[]`, it packs them tightly into bits.

- A standard `bool` in .NET takes **<mark>1 byte (<u>8 bits</u>)</mark>** of memory.
- A `BitArray` stores each boolean value in **<mark><u>1 bit</u></mark>**.

---

## 2. The Memory Efficiency (The Whole Point)

Because it packs 8 boolean values into **<mark>a <u>single byte</u></mark>**, **<mark>it consumes <u>8 times less memory</u> than a `bool[]`</mark>**.

| Collection | Memory for 1,000,000 values |
| ---------- | --------------------------- |
| `bool[]`   | ~1 MB (1 byte per value)    |
| `BitArray` | ~125 KB (1 bit per value)   |

**<mark>Under the hood</mark>**, **<mark>`BitArray` is <u>backed</u> by an `int[]`</mark>**. Since an `int` is 32 bits, a single `int` inside the `BitArray` **<mark>can hold <u>32</u> boolean values</mark>**.

---

## 3. When to Use It

- **<mark>Permissions and Flags</mark>:** Storing a massive list of user permissions or feature flags where memory is tight.
- **<mark>Algorithm Optimization</mark>:** Algorithms like the Sieve of Eratosthenes (finding prime numbers), visited-state tracking in graph traversal, or bitmap algorithms.
- **<mark>Binary Data</mark>:** Working with binary data streams, encoding, or decoding.

---

## 4. BitArray vs bool[]

| Feature              | `bool[]`                                               | `BitArray`                                                                      |
| -------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **Memory per item**  | 1 byte (8 bits)                                        | **<mark>1 bit</mark>**                                                          |
| **Memory footprint** | High                                                   | **<mark>Very Low</mark>**                                                       |
| **Performance**      | **<mark><u>Faster</u> for direct array access</mark>** | **<mark>Slightly slower</mark>** due to **<mark><u>bitwise masking</u></mark>** |
| **Type**             | **<mark><u>Native array</u></mark>**                   | **<mark>Class</mark>** in `System.Collections`                                  |

**Performance vs Memory:** `bool[]` is slightly faster because reading/writing a whole byte is faster than masking and shifting bits. However, if you are memory-constrained or dealing with millions of values, `BitArray` wins by a landslide.

---

## 5. Notes

- **Namespace:** `System.Collections` (It is a non-generic collection, so it works with **<mark>boolean values <u>only</u></mark>**).
- **Indexing:** You access it just like an array (`bitArray[0]`), **<mark>but <u>internally</u> it uses <u>bitwise shifting</u></mark>** (`&` and `|`) to read/write the specific bit inside the underlying `int`.
- **Fixed Size?** No, `BitArray` **<mark>can grow <u>dynamically</u></mark>** like `List<T>` (it automatically resizes the underlying `int[]` when needed).


