# SortedDictionary vs SortedList

## 1. The Core Differences

**<mark><u>Both</u> store key-value pairs sorted by key</mark>**. The choice **<mark><u>depends entirely</u> on <u>the underlying data structure</u></mark>**.

| Feature                  | `SortedList<TKey, TValue>`                                   | `SortedDictionary<TKey, TValue>`                                  |
| ------------------------ | ------------------------------------------------------------ | ----------------------------------------------------------------- |
| **Internal Structure**   | **<mark>2 parallel <u>arrays</u></mark>**                    | **<mark>Red-Black <u>Tree</u></mark>** (Balanced Binary Tree)     |
| **Insertion / Deletion** | **<mark>O(n)</mark>** (**<mark><u>shifts</u> array</mark>**) | **<mark>O(log n)</mark>** (**<mark><u>rewires</u> nodes</mark>**) |
| **Lookup by Key**        | O(log n) (Binary Search)                                     | O(log n) (Tree Search)                                            |
| **Access by Index**      | **O(1)**                                                     | **<mark><u>Not supported</u></mark>**                             |
| **Memory Usage**         | Lower (contiguous arrays)                                    | **<mark><u>Higher</u></mark>** (pointers per node)                |

---

## 2. The "Massive Data" Confusion

The course text and the pasted comments have conflicting claims about which is better for massive data. 

**The correct rule:**

- **<mark>`SortedDictionary` is <u>better</u> for <u>frequent insertions/deletions</u></mark>**, regardless of data size, because it is O(log n) vs O(n).
- **<mark>`SortedList` is <u>better</u> when <u>the data is populated once</u> and <u>then read heavily</u></mark>**, because it uses less memory and allows O(1) index access.
- **The Only Exception for `SortedList` with massive data:** If the massive dataset is *already perfectly sorted* before insertion, `SortedList` becomes much faster because it just appends to the end (O(1) per item) without shifting.

The course text says "SortedList provides efficient indexed access... with O(log n) complexity". **<mark>That is <u>a typo</u> in the source</mark>**. Index access in `SortedList` is O(1) (it is just an array), while finding a key is O(log n).

---

## 3. Access Types (Index vs Key)

As the pasted comments summarize:

- **Index-based Access (O(1)):** `Array`, `List<T>`, `SortedList<TKey, TValue>` (via `.Keys[i]` or `.Values[i]`).
- **Key-based Access:** `Dictionary`, `SortedList`, `SortedDictionary`.

If you need to say "give me the 5th employee in the company by alphabetical order of their name", **<mark>`SortedList` <u>can do</u> that instantly</mark>**. **<mark>`SortedDictionary` <u>cannot</u></mark>**.

---

## 4. Summary

| Scenario                                          | Best Choice        |
| ------------------------------------------------- | ------------------ |
| Frequent adds/removes                             | `SortedDictionary` |
| Read-only data, memory constrained                | `SortedList`       |
| Need to access by integer index                   | `SortedList`       |
| Need to insert massive amounts of pre-sorted data | `SortedList`       |

---

**Correction Note:** The source text incorrectly states `SortedList` indexed access is O(log n). It is O(1). It also suggests `SortedList` is better for "relatively small collection size" with frequent inserts. That is wrong; even for small sizes, `SortedDictionary` is algorithmically faster for inserts. `SortedList` is only better when memory is the primary constraint.
