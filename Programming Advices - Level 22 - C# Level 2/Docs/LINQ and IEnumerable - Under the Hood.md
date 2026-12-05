# LINQ & IEnumerable — Under the Hood

## 1. The Core Relationship

LINQ does not work on `IEnumerable<T>` by coincidence. It is an architectural decision. 

`IEnumerable<T>` is a contract that means one thing: **"I can be enumerated (looped over)."** It has exactly one method:

```csharp
IEnumerator<T> GetEnumerator();
```

Every LINQ method is built on top of this single method. That is why LINQ works on arrays, `List<T>`, `HashSet<T>`, EF Core queries, and custom collections: they all implement `IEnumerable<T>`.

---

## 2. Extension Methods, Not Interface Methods

`IEnumerable<T>` was introduced in .NET 1.0. LINQ was added in .NET 3.5.

Microsoft could not add `Where()` and `Select()` directly to the `IEnumerable<T>` interface without breaking every existing implementation. Instead, they created a static class called `System.Linq.Enumerable` containing hundreds of **extension methods**.

```csharp
public static IEnumerable<T> Where<T>(this IEnumerable<T> source, Func<T, bool> predicate)
```

The `this` keyword allows you to write `myList.Where(...)`, which the compiler translates to `Enumerable.Where(myList, ...)`.

---

## 3. Deferred Execution (The Magic of `yield`)

A LINQ method does not return a new collection. It returns a **compiler-generated iterator object**.

When you write:

```csharp
var evens = numbers.Where(n => n % 2 == 0);
```

You are not creating a filtered list. You are creating a hidden class (e.g., `WhereArrayIterator<int>`) that implements `IEnumerable<T>`. Its `MoveNext()` method contains the actual loop. Nothing runs until you call `MoveNext()` (via `foreach`, `.ToList()`, `.Count()`, etc.).

This chained approach is why you can stack 5 LINQ methods and allocate only 5 tiny wrapper objects — no data is copied until enumeration.

---

## 4. `IEnumerable<T>` vs. `IQueryable<T>` (The Great Divide)

`IQueryable<T>` inherits from `IEnumerable<T>`. This is the biggest source of confusion in LINQ.

| Feature                      | `IEnumerable<T>`            | `IQueryable<T>`                   |
| ---------------------------- | --------------------------- | --------------------------------- |
| **Execution**                | In-memory (LINQ-to-Objects) | Remote (EF Core, LINQ-to-SQL)     |
| **Delegates**                | `Func<T>` (compiled code)   | `Expression<Func<T>>` (data tree) |
| **Translation**              | No translation needed       | Translated to SQL                 |
| **`Where()` implementation** | `Enumerable.Where`          | `Queryable.Where`                 |

Both use the same syntax. The compiler silently chooses the implementation based on the variable's type:

- If the source is `IEnumerable<T>`, it calls `Enumerable.Where`.
- If the source is `IQueryable<T>`, it calls `Queryable.Where`.

`Queryable.Where` does not run your lambda. It reads the lambda's **expression tree** and builds a SQL string from it.

---

## 5. `foreach` Duck Typing

`foreach` does not actually require `IEnumerable<T>`.

The C# compiler uses **structural typing** (duck typing). If your class has a public `GetEnumerator()` method that returns an object with a `MoveNext()` method and a `Current` property, `foreach` will work. This is how `List<T>` avoids boxing its enumerator.

```csharp
// List<T>.Enumerator is a struct, not a class.
// foreach uses it directly — no interface, no boxing.
foreach (var item in list) { }
```

If you cast the list to `IEnumerable<T>`, `foreach` uses the interface and boxes the struct enumerator. This is the performance difference between iterating a `List<T>` and iterating an `IEnumerable<T>`.

---

## 6. The Mental Model

- **`IEnumerable<T>`** = the pipe (contract).
- **LINQ** = the water flowing through the pipe (extension methods).
- **Deferred execution** = the water only flows when you open the tap (`foreach`).
- **`yield return`** = the pump that pushes the water element by element.
- **Extension methods** = the connection that lets LINQ attach to any pipe.

---

📌 **Reminder:** Review this after finishing Level 22.
