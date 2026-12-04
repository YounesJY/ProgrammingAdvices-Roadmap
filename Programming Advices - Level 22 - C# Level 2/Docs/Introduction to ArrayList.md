# Introduction to ArrayList

## 1. Overview

`ArrayList` is **<mark>a <u>legacy</u>, <u>non-generic</u> <u>dynamic array</u> in the `System.Collections` namespace</mark>**. It was **<mark>the standard resizeable collection <u>before</u> generics were introduced</mark>** in .NET 2.0.

---

## 2. Key Characteristics

- **Dynamic Sizing:** It grows automatically as elements are added.
- **No Automatic Shrinking:** If you remove elements, the internal array capacity does *not* shrink. You **<mark><u>must call</u></mark>** `TrimToSize()` to reclaim memory.
- **Heterogeneous:** **<mark>It stores elements as `object`</mark>**, meaning you can mix different data types in the same list.
- **Boxing / Unboxing:** Because it uses `object`, every value type (like `int`, `double`, `bool`) **<mark>gets <u>boxed</u> when added and <u>unboxed</u> when retrieved</mark>**. This causes a performance penalty and memory overhead.

---

## 3. Why You Should Not Use It

**<mark>Microsoft's official documentation <u>explicitly recommends against</u> using `ArrayList` in new development</mark>**. 

| Aspect             | `ArrayList`                                  | `List<T>` (The Alternative)            |
| ------------------ | -------------------------------------------- | -------------------------------------- |
| **Type Safety**    | None (stores `object`)                       | **<mark><u>Strongly typed</u></mark>** |
| **Boxing**         | **<mark><u>Yes</u></mark>**, for value types | No                                     |
| **Performance**    | Slower (due to boxing)                       | **<mark><u>Faster</u></mark>**         |
| **Heterogeneous?** | **<mark><u>Yes</u></mark>**                  | No (unless `List<object>`)             |

If you need a heterogeneous collection today, **<mark>Microsoft <u>recommends</u> `List<object>` instead of `ArrayList`</mark>**. For homogeneous collections, use `List<T>`.

---

## 4. Summary

📌 **Summary**

| Question                      | Answer                      |
| ----------------------------- | --------------------------- |
| Namespace                     | `System.Collections`        |
| Type                          | Non-generic                 |
| Does it box/unbox?            | Yes, for all value types    |
| Does it shrink automatically? | No (use `TrimToSize()`)     |
| Should I use it in new code?  | No                          |
| Modern alternative            | `List<T>` or `List<object>` |
