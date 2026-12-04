# Introduction to SortedSet

## 1. Overview

`SortedSet<T>` is a collection in the `System.Collections.Generic` namespace that stores **<mark>unique</mark>** elements in **<mark>sorted order</mark>**. 

Internally, it is implemented using a **<mark><u>Red-Black Tree</u></mark>** (a self-balancing binary search tree). This guarantees that all core operations (Insert, Delete, Search) run in **<mark>O(log n)</mark>** time.

---

## 2. Key Characteristics

- **Unique Elements:** Automatically **<mark>eliminates duplicates</mark>** (like `HashSet`).
- **Sorted Order:** Automatically **<mark>keeps elements sorted</mark>** (like `SortedList`).
- **No Indexing:** Unlike `SortedList`, you cannot access elements by integer index (e.g., `set[0]` is illegal) because **<mark>it is <u>tree-based</u></mark>**, not array-based.
- **Range Queries:** Because it is a sorted tree, it provides highly efficient range operations like `GetViewBetween(lower, upper)`.

---

## 3. Performance: SortedSet vs SortedList vs HashSet

This is where `SortedSet` shines. It solves the performance bottleneck of `SortedList` when doing frequent insertions and deletions.

| Operation              | `HashSet<T>`                | `SortedSet<T>`                  | `SortedList<TKey, TValue>` |
| ---------------------- | --------------------------- | ------------------------------- | -------------------------- |
| **Lookup / Search**    | O(1) average                | **O(log n)**                    | O(log n)                   |
| **Insertion**          | O(1) average                | **O(log n)**                    | **O(n)** (array shifting)  |
| **Deletion**           | O(1) average                | **O(log n)**                    | **O(n)** (array shifting)  |
| **Index Access**       | No                          | No                              | **Yes** (O(1))             |
| **Internal Structure** | **<mark>Hash Table</mark>** | **<mark>Red-Black Tree</mark>** | **<mark>2 Arrays</mark>**  |

### 3.1 Why `SortedSet` is better than `SortedList` for dynamic data

If you are **<mark><u>constantly</u> <u>adding and removing</u> items</mark>**, `SortedList` is terrible because it uses arrays. Every time you insert in the middle, **<mark>it <u>has to shift all subsequent elements</u> (O(n))</mark>**. 

`SortedSet` uses a Red-Black tree. Inserting or deleting an element **<mark>just means <u>rewiring</u> a few node pointers and <u>re-balancing</u> the tree</mark>** (O(log n)). **<mark>It <u>never shifts</u> arrays</mark>**.

### 3.2 Why `HashSet` is better for pure speed

If you don't care about sorting, `HashSet` is **<mark>always faster</mark>**. O(1) is better than O(log n). Use `SortedSet` **<mark><u>only</u></mark>** when you *must* have **<mark>the data sorted</mark>**.

---

## 4. The Mental Model

A **<mark>common way</mark>** to remember the difference between these three collections:

- `List<T>` → Just a list.
- `HashSet<T>` → A list with **<mark>Unique</mark>** elements.
- `SortedSet<T>` → A list with **<mark>Unique</mark>** elements **+ <mark>Sorted</mark>**.

---

## 5. When to Use Which?

- **Use `HashSet<T>`** when you **<mark><u>need maximum speed</u> for lookups</mark>** and **<mark><u>don't care</u> about order</mark>**.
- **Use `SortedList<TKey, TValue>`** when you **<mark>need to map keys to values</mark>**, **<mark>want to <u>access elements by index</u></mark>**, and **<mark><u>rarely</u></mark>** insert/delete (mostly read-only).
- **Use `SortedSet<T>`** when you **<mark>need <u>unique elements sorted</u></mark>**, and you are doing constant insertions and deletions (e.g., maintaining a high-score leaderboard).

---

📌 **Summary**

| Feature                  | `SortedSet<T>`                                |
| ------------------------ | --------------------------------------------- |
| Namespace                | `System.Collections.Generic`                  |
| Allows Duplicates?       | No                                            |
| Maintains Order?         | Yes                                           |
| Supports Indexing?       | No                                            |
| Internal Data Structure  | Red-Black Tree                                |
| Search / Insert / Delete | O(log n)                                      |
| Best Use Case            | Sorted unique data with frequent adds/removes |

---

**Correction Note:** One of the pasted comments claimed `SortedList` lookup is practically faster than `SortedSet` ("عمليا حسب الشات فإن ال SortedList يتفوق بنسبة قليلة"). Both are O(log n), but the commenter is referring to the fact that an array (SortedList) is **<mark>more CPU cache-friendly than a tree with pointers</mark>** (SortedSet). This is true at a micro-optimization level, **<mark><u>but</u> it is not a strong enough reason</mark>** to choose `SortedList` unless you are benchmarking.


