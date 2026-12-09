# Iterators, foreach, and yield — Under the Hood

## 1. `foreach` is Not Built Into the CLR

`for` loops are **<mark>a basic language construct</mark>**. **<mark>`foreach` is <u>different</u></mark>**: it is **<mark><u>syntactic sugar</u></mark>** that the C# compiler expands into a `try/finally` block using the `IEnumerable` / `IEnumerator` contract.

**<mark>The <u>CLR</u> <u>has no idea</u> what `foreach` is</mark>**. The compiler compiles it away.

---

## 2. What the Compiler Generates

When you write:

```csharp
foreach (var item in source)
{
    // body
}
```

The compiler generates something **<mark>conceptually equivalent to</mark>**:

```csharp
IEnumerator<T> enumerator = source.GetEnumerator();
try
{
    while (enumerator.MoveNext())
    {
        T item = enumerator.Current;
        // body
    }
}
finally
{
    if (enumerator is IDisposable disposable)
        disposable.Dispose();
}
```

### Why the `try/finally`?

The enumerator may hold **<mark>unmanaged resources</mark>** (a database reader, a file handle, a network stream). If an exception is thrown inside the `foreach` body, the `finally` block ensures `Dispose()` **<mark>is <u>still called</u></mark>**. 

**<mark>Important detail</mark>:** The `foreach` does **<mark><u>not</u></mark>** swallow the exception. It calls `Dispose()`, and then the exception **<mark><u>propagates up</u></mark>** the call stack as normal. **<mark>The `finally` block <u>only guarantees cleanup</u>, not error suppression</mark>**.

---

## 3. `for` vs `foreach` on Arrays

**<mark>A <u>common misconception</u></mark>** is that `foreach` is slower on arrays because of enumerator overhead. This is **<mark><u>false</u> for arrays</mark>**.

The C# compiler **<mark>is <u>smart enough</u></mark>** to detect when `foreach` is applied to an array. Instead of generating `IEnumerator` calls, it generates a plain `for` loop over the array's index:

> The C# compiler looks at the type (`int[]`) and knows exactly how it is laid out in memory. Instead of using an `IEnumerator`, the compiler rewrites the loop into a raw, index-based `for` loop
>
> There is **<mark><u>zero overhead</u></mark>**. No objects are allocated, no interfaces are called. It is **<mark><u>pure memory access</u></mark>**.

```csharp
// You write:
foreach (var x in myArray) { ... }

// Compiler generates (effectively):
for (int i = 0; i < myArray.Length; i++)
{
    var x = myArray[i];
    // body
}
```

**<mark>No</mark>** enumerator object is allocated. **<mark>No</mark>** interface calls. **<mark>No</mark>** boxing. The performance is identical to writing the `for` loop yourself.

For `List<T>`, the compiler uses **<mark><u>the struct enumerator</u></mark>** (`List<T>.Enumerator`) **<mark><u>directly</u></mark>**, with **<mark><u>no boxing</u></mark>**, because the `foreach` statement **<mark>uses a <u>duck-typed pattern</u></mark>** (it calls `GetEnumerator()` and uses the returned struct if it has the right members, bypassing `IEnumerator<T>` entirely).

> If you loop over a `List<T>`, the compiler sees that `List<T>` has a `GetEnumerator()` method that returns a **struct** (`List<T>.Enumerator`), not a class. Because `foreach` uses "duck typing" (it doesn't strictly require the `IEnumerable` interface, just the right method names), the compiler uses that struct directly. No boxing.
>
> Now look at this:
>
> ```csharp
> IEnumerable<int> sequence = new List<int> { 1, 2, 3 };
> foreach (var x in sequence) { ... }
> ```
>
> The compiler only knows the variable `sequence` as an `IEnumerable<int>`. It does not know the underlying object is a `List<int>`.
> When it calls `sequence.GetEnumerator()`, it is calling the **<mark><u>interface method</u></mark>**, which is defined to return `IEnumerator<T>` (a reference type/interface).
>
> Because `List<T>.Enumerator` is a **struct** (value type), the CLR must **<mark><u>box</u></mark>** it to fit it into the interface reference.
>
> This means that every time you start a `foreach` loop over an `IEnumerable<T>`, the CLR allocates a small object on the heap just to hold the cursor.

---

## 4. `yield return`: What It Really Does

### 4.1 What It Returns

A method using `yield return` **<mark><u>does not</u> return a <u>single value</u></mark>**. It returns an `IEnumerable<T>` — a **<mark><u>recipe</u></mark>** for producing values **<mark><u>lazily</u></mark>**.

> `yield` is the modern way to build an iterator. It **<mark><u>signals</u></mark>** to the compiler: *"This method is a state machine. Don't return all values at once; pause and resume."**

```csharp
public IEnumerable<int> GetNumbers()
{
    yield return 1;
    yield return 2;
    yield return 3;
}
```

When you call `GetNumbers()`, **<mark><u>nothing runs</u></mark>**. You get an `IEnumerable<int>` wrapper object. **<mark><u>Only</u></mark>** when you start enumerating (via `foreach`, `.ToList()`, `.Count()`, etc.) does the method body begin executing, **<mark><u>one</u> `yield return` at a time</mark>**.

### 4.2 The State Machine

Before C# 2.0, **<mark>you <u>had to write</u> the `IEnumerator` class <u>manually</u></mark>**. For a simple method with 3 yields, you had to create a class with:

- An `int state` field (to track which yield you're on).
- A `Current` property.
- A `MoveNext()` method containing a `switch` statement over `state`.
- Logic to enter and exit correctly on each call.

**<mark>The `yield` keyword <u>replaces all of that</u></mark>**. When the compiler sees `yield return`, it **<mark>generates <u>the entire state machine class</u> for you</mark>**. The generated class:

- Implements `IEnumerator<T>` (and `IDisposable`).
- Tracks the position inside the method body as a hidden integer field.
- Resumes execution exactly after the last `yield return` when `MoveNext()` is called again.

This is why `yield` is often described as "pausing" the method — it is not truly pausing; it is **<mark>stopping at a specific state</mark>** and re-entering that state on the next call.

### 4.3 Where `yield` Can Be Used

`yield` is **<mark><u>allowed only</u></mark>** inside a method, operator, or property accessor that returns `IEnumerable<T>`, `IEnumerable`, `IEnumerator<T>`, or `IEnumerator`.

```csharp
// Valid: inside a method
public IEnumerable<int> Method() { yield return 1; }

// Valid: inside a property getter
public IEnumerable<int> Numbers 
{
    get { yield return 1; }
}

// Valid: inside an operator
public static IEnumerable<int> operator +(MyClass a, MyClass b)
{
    yield return 1;
}

// Invalid: inside a normal void method
public void NotAllowed() { yield return 1; } // Error
```

---

## 5. Eager vs Lazy (The Memory Difference)

### 5.1 The Eager Approach (`return list`)

```csharp
public List<int> GetNumbers()
{
    var list = new List<int>();
    for (int i = 0; i < 1_000_000; i++)
    {
        list.Add(i);
    }
    return list;
}
```

**<mark><u>The entire</u></mark>** 1,000,000-element list is allocated on the heap before the caller sees anything. Memory cost: 4 MB (for `int`). Time cost: full loop runs before the first value is consumed.

### 5.2 The Lazy Approach (`yield return`)

```csharp
public IEnumerable<int> GetNumbers()
{
    for (int i = 0; i < 1_000_000; i++)
    {
        yield return i;
    }
}
```

**<mark><u>No</u> list is allocated</mark>**. **<mark><u>Each element</u> is produced <u>on demand</u></mark>**. The caller receives `0`, processes it, then asks for the next one. Memory cost: O(1) — **<mark><u>just</u> the state machine object</mark>**. The loop runs only as far as the consumer asks.

**<mark>This is <u>the foundation</u> of <u>Deferred Execution</u>.</mark>** All LINQ methods that return `IEnumerable<T>` use `yield return` **<mark><u>internally</u></mark>**.

---

## 6. Notes

- **`foreach` on `IEnumerable<T>` <mark><u>boxes the enumerator</u></mark>.** If the source is typed as `IEnumerable<T>` (not a concrete type), `GetEnumerator()` returns an interface reference, and **<mark>the struct enumerator is <u>boxed</u></mark>**. **<mark>This is the case where `foreach` has a <u>real overhead</u></mark>**.
- **`foreach` on `List<T>` does not box.** The compiler uses the struct enumerator directly.
- **`Dispose()` is called on the enumerator.** This is why `foreach` can **<mark><u>safely iterate</u></mark>** over database readers and file streams.
- **`yield break` stops iteration early.** It is the iterator equivalent of `return`.
- **`yield` is <mark>a <u>compiler feature</u></mark>, not a runtime feature.** The CLR **<mark><u>knows nothing</u></mark>** about `yield`. The C# compiler translates it into a generated class that implements `IEnumerable` / `IEnumerator`.
- **You cannot use `yield` in a `try` block with a `catch` clause.** It is allowed inside a `try` with `finally`, but not `catch`. This is because the state machine **<mark><u>cannot resume</u></mark>** into a `catch` block.

---
