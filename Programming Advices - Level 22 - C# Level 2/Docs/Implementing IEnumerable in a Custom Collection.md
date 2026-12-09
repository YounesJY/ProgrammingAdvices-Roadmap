# Implementing IEnumerable in a Custom Collection

## 1. Basic Example

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

namespace CustomCollectionExample
{
    public class CustomCollection<T> : IEnumerable<T>
    {
        private List<T> items = new List<T>();

        public IEnumerator<T> GetEnumerator()
        {
            for (int i = 0; i < items.Count; i++)
            {
                yield return items[i];
            }
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }

        public void Add(T item)
        {
            items.Add(item);
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var myCollection = new CustomCollection<int>();
            myCollection.Add(1);
            myCollection.Add(2);
            myCollection.Add(3);

            foreach (var item in myCollection)
            {
                Console.WriteLine(item);
            }
            
            Console.ReadKey();
        }
    }
}
```

**Output**

```
1
2
3
```

---

## 2. The Two `GetEnumerator` Methods (Explicit Interface Implementation)

The class implements **<mark><u>two</u></mark>** `GetEnumerator` methods. This is **<mark><u>required</u></mark>** because `IEnumerable<T>` inherits from the non-generic `IEnumerable`. **<mark><u>Both</u> define a `GetEnumerator` method</mark>**, **<mark>but with different return types</mark>**.

```csharp
// 1. The generic version (public)
public IEnumerator<T> GetEnumerator() { ... }

// 2. The non-generic version (explicit)
IEnumerator IEnumerable.GetEnumerator() { return GetEnumerator(); }
```

The non-generic version is implemented **<mark>explicitly</mark>** — it has **<mark><u>no access modifier</u></mark>** and is **<mark><u>only visible</u> when the object is <u>cast</u> to `IEnumerable`</mark>**. 

This is called **<mark><u>Explicit Interface Implementation</u></mark>**. It is used when two interfaces **<mark><u>share</u> a member name but <u>have different</u> return types</mark>**. The explicit implementation simply **<mark><u>delegates</u> to the generic version</mark>**, so there is no duplicated logic.

**<mark><u>Why</u> is the non-generic one needed?</mark>** For **<mark><u>backward compatibility</u></mark>** with legacy .NET 1.0 APIs that expect `IEnumerable`.

---

## 3. How `yield return` Works

The `GetEnumerator()` method contains a `yield return` statement. This tells the compiler to generate **<mark>a <u>hidden</u> <u>state machine class</u></mark>** that **<mark><u>implements</u> `IEnumerator<T>`</mark>** behind the scenes.

### What the Compiler Generates

When you write `yield return`, the compiler **<mark><u>writes</u></mark>** the `MoveNext()`, `Current`, `Reset()`, and `Dispose()` methods for you. **<mark>You <u>never</u> have to <u>manually</u> track the current index</mark>**, the current value, or the end condition.

### How it Behaves at Runtime

- **<mark>The method is paused</mark>.** When the `yield return items[i]` executes, the method returns `items[i]` to the caller and **<mark><u>pauses</u></mark>**. **<mark>It <u>does not</u> finish</mark>**.
- **<mark>The method resumes</mark>.** The next time the caller asks for the next item (via `MoveNext()`), the method **<mark>resumes <u>exactly</u> where it <u>left off</u></mark>** (the next iteration of the `for` loop).
- **<mark>The method ends</mark>.** When the loop finishes, the state machine sets the end state. The next `MoveNext()` returns `false`.

### Visualizing the Book/Bookmark

As a pasted comment perfectly describes:

- **`IEnumerable<T>`** = The **book**. It holds the data and can give you a bookmark.
- **`IEnumerator<T>`** = The **bookmark**. **<mark>It <u>remembers</u> <u>where</u> you are</mark>**, moves to the next page, and tells you what page you're on.
- **`yield return`** = The **printer**. It hands you one page at a time and pauses, waiting for you to ask for the next one.

---

## 4. `yield return` vs `return`

| Feature             | `return`                                                        | `yield return`                                                                |
| ------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Execution**       | **<mark><u>Ends</u> the method <u>immediately</u></mark>**.     | **<mark>Pauses</mark>** the method, **<mark>can <u>resume</u> later</mark>**. |
| **Memory**          | Allocates **<mark><u>the whole</u> result set at once</mark>**. | **<mark>Allocates <u>one item</u> at a time</mark>**.                         |
| **Large data**      | **<mark><u>Can cause</u> `OutOfMemoryException`.</mark>**       | **<mark><u>Handles</u> infinite/massive sequences fine</mark>**.              |
| **Execution Model** | **<mark><u>Immediate</u>.</mark>**                              | **<mark><u>Deferred</u> (lazy)</mark>**.                                      |

### The Memory Difference (The Real Reason `yield` Exists)

If you have 1,000,000 records:

- **`return list`**: You must build a `List<T>` with 1,000,000 items in memory before returning it. That takes ~8MB (for value types) or much more (for reference types).
- **`yield return`**: You hand back one record at a time. The memory usage **<mark>stays constant</mark>**, **<mark><u>no matter</u> how big the collection is</mark>**. The data flows as a stream.

---

## 5. When to Write Your Own `IEnumerator` (Instead of `yield`)

**<mark>`yield return` is <u>the default</u> for <u>99%</u> of custom collections</mark>**. However, there are cases where you should manually implement the `IEnumerator` interface:

1. **<mark>Resource Management</mark>:** If you are iterating over a database connection or a file, you need a `Dispose()` method to close the resource when the loop finishes.
2. **<mark>Complex Traversal</mark>:** Traversing a tree or a graph (like a depth-first search) is difficult to express with a simple `for` loop and `yield`. A manual state machine gives you fine control.
3. **<mark>Custom `MoveNext()` Logic</mark>:** If you need precise control over the current index, skipping elements, or buffering data, manual implementation is better.

---

## 6. The `_version` Safety Check (Why Modifying During a Loop Throws)

If you write a manual `IEnumerator` (without `yield`), **<mark>you should implement <u>a safety check</u></mark>** to prevent the user from **<mark><u>modifying</u> the collection <u>while looping</u></mark>** over it.

Most .NET collections (like `List<T>`) **<mark>maintain <u>a private integer field</u> called `_version`</mark>**.

1. When `GetEnumerator()` is called, the enumerator **<mark><u>captures</u> the current value</mark>** of `_version` (e.g., `_version = 5`).
2. **<mark><u>Every time</u> `MoveNext()` is called</mark>**, the enumerator checks: *"Is the collection's `_version` still 5?"*
3. If the user calls `Add()` or `Remove()` **<mark>during the loop</mark>**, the list increments `_version` to `6`.
4. The next `MoveNext()` sees `5 != 6` and **<mark><u>immediately throws</u></mark>** `InvalidOperationException`.

This is a **<mark><u>fail-fast</u></mark>** mechanism. Without it, **<mark>the cursor <u>might skip elements</u> or <u>read garbage memory</u></mark>**. **<mark>Java has <u>the exact same mechanism</u></mark>** (tracking `modCount` and throwing `ConcurrentModificationException`).

---

## 7. Notes

- **Alt + Enter in Visual Studio:** A pasted comment mentions that if you type `: IEnumerable<T>` after your class name, you can press `Alt + Enter` on the interface name, and Visual Studio will automatically generate all the required method stubs.
- **Collection Initializers:** Because your custom class implements `IEnumerable` and has an `Add` method, you can use **<mark>collection initializer syntax</mark>**: `var c = new CustomCollection<int> { 1, 2, 3 };`.
- **`yield break`:** You can use `yield break;` inside the iterator **<mark>to stop the loop early</mark>** (equivalent to `return` inside a `yield` method).
- **`using` block:** The `foreach` loop **<mark>automatically calls `Dispose()`</mark>** on the `IEnumerator` when it finishes, **<mark><u>even</u> if an exception is thrown</mark>**. This is how database connections **<mark><u>get closed properly</u></mark>**.

Here is the section to append to the "What is IEnumerable Interface?" MD:

---

## 8. Separation of Concerns: Why `IEnumerable` and `IEnumerator` are Separate

**<mark><u>The split</u></mark>** between `IEnumerable<T>` and `IEnumerator<T>` is **<mark>a <u>direct application</u></mark>** of the **<mark>Single Responsibility Principle (SRP)</mark>** and **<mark>Separation of Concerns</mark>**.

Instead of building **<mark><u>one giant</u> object that <u>does everything</u></mark>**, C# splits the responsibilities into two distinct roles:

1. **`IEnumerable<T>` (<mark>The Collection</mark>):** Responsible only for storing and managing the data.
2. **`IEnumerator<T>` (<mark>The Iterator</mark>):** Responsible only for tracking the current position during a loop.

### Why is this separation critical?

If the collection itself tracked the loop position (meaning the `List<T>` held the `currentIndex`), it would cause several major architectural problems:

**<mark>1. Multiple Simultaneous Loops</mark>**
If a collection held its own cursor, you could not iterate over the same collection twice at the same time. A nested loop would break the outer loop because they would share the same cursor. 
Because `GetEnumerator()` returns a *new, independent* `IEnumerator` every time it is called, you can have multiple loops iterating over the same collection simultaneously without interfering with each other.

**<mark>2. State Pollution</mark>**
A collection's job is to hold data. It should not be burdened with tracking the temporary state of a `foreach` loop. Keeping the loop state inside the enumerator keeps the collection clean.

**<mark>3. The Book and the Bookmark Analogy</mark>**

- **`IEnumerable<T>`** is the **Book**. It holds the pages (the data) and knows nothing about where you are reading.
- **`IEnumerator<T>`** is the **Bookmark**. It remembers exactly which page you are on.

You can have 50 people reading the same book at the same time, each with their own bookmark. If the book had only one built-in bookmark, only one person could read it at a time. 

By separating the data from the traversal state, C# allows collections to remain pure data structures while iteration remains a lightweight, disposable operation.
