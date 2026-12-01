# Garbage Collection (GC) in .NET

## 1. Core Concepts

**Managed Object:** An object whose lifetime in memory (**<mark>on the managed heap</mark>**) is controlled by the CLR and the Garbage Collector. 

**Garbage Collection (GC):** The process of **<mark>automatically reclaiming memory</mark>** that is **<mark>no longer in use</mark>** by the application. It manages the *managed heap*, but **<mark>does not <u>inherently</u></mark>** manage *unmanaged resources* (like database connections, network sockets, files, or printer handles).

**Memory Reclamation:** Marking previously **<mark>used memory as available again</mark>** **<mark><u>within</u></mark>** the application's process scope.

---

## 2. References and Eligibility

Setting a reference to `null` does **<mark><u>not</u></mark>** immediately reclaim memory.

```csharp
myObject = null;
```

This line **<mark>only means</mark>** the object is now **<mark><u>eligible</u></mark>** for collection. The actual **<mark>memory reclamation <u>depends on runtime decisions</u> made by the GC</mark>**, based on system memory pressure and internal heuristics. You **<mark><u>cannot predict exactly</u></mark>** when the GC will run.

---

## 3. Unmanaged Resources and `IDisposable`

Because the GC **<mark><u>only</u> knows about <u>managed memory</u></mark>**, it **<mark><u>cannot free</u> unmanaged resources</mark>** (like open file handles or DB connections) directly. 

- **<mark><u>Do not</u> rely on the GC</mark>** (or a destructor/finalizer) to release unmanaged resources.
- **<mark><u>Use</u> the `IDisposable` pattern</mark>** (the `using` statement) to **<mark><u>explicitly</u></mark>** release unmanaged resources deterministically.

```csharp
using (var connection = new SqlConnection(connectionString))
{
    // Use connection
} // Dispose() is called automatically here, freeing the unmanaged resource immediately.
```

---

## 4. Rules of Thumb

- **<mark>Execution is <u>unpredictable</u></mark>:** GC runs automatically, but you cannot predict exactly *when* it will execute.
- **<mark><u>Never force</u> collection</mark>:** Do not call `GC.Collect()`. The CLR **<mark><u>has much more information</u></mark>** about the heap state than your app does. Forcing collection **<mark><u>can cause temporary pauses</u></mark>** (freezes) and **<mark>severely degrade performance</mark>**.
- **<mark>Managed vs Unmanaged</mark>:** The GC manages the memory of the object itself, but **<mark><u>you must</u></mark>** manage the external resources the object holds.

---

## 5. Generations

### 5.1 Does the GC scan the entire heap every time?

**<mark><u>No</u></mark>**. If it scanned the entire heap of an enterprise app every time, **<mark>performance would be <u>terrible</u></mark>**. To optimize, .NET divides the managed heap into **<mark><u>Generations</u></mark>**. This reduces the cost of GC.

### 5.2 The Generations

| Generation | Description                                                                                                                                                                            |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Gen 0**  | The **<mark>default generation</mark>** for new objects. It is the **<mark>most frequently</mark>** collected. The **<mark>CLR <u>expects</u> these to be <u>short-lived</u></mark>**. |
| **Gen 1**  | Objects that **<mark><u>survived</u> a Gen 0 collection are <u>promoted here</u></mark>**. It acts as a buffer between short-lived and long-lived objects.                             |
| **Gen 2**  | **<mark><u>Long-lived</u> objects</mark>**. GC **<mark><u>rarely</u> visits this generation</mark>** unless there is **<mark><u>heavy memory pressure</u></mark>**.                    |

### 5.3 Large Object Heap (LOH)

**<mark><u>Massive</u> objects</mark>** (usually arrays over 85,000 bytes) **<mark>go to the <u>LOH</u></mark>**. They **<mark><u>do not follow</u></mark>** the traditional Gen 0 → Gen 1 → Gen 2 promotion path because the **<mark><u>cost</u> of moving massive objects</mark>** around in memory is too high. 

---

## 6. Destructor vs Finalizer vs `IDisposable`

| Concept                    | What it is                                                                                                                           | When to use                                                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Destructor / Finalizer** | **<mark>A method</mark>** written with `~ClassName()` in C#. It is **<mark>called by the GC</mark>** before the object is reclaimed. | **<mark><u>Only</u> as a safety net for<u> unmanaged resources</u></mark>**. It runs on a separate thread and **<mark>adds overhead</mark>**. |
| **`IDisposable`**          | An interface with a `Dispose()` method.                                                                                              | **<mark>The <u>standard way</u> to release unmanaged resources</mark>** (files, connections, streams) deterministically.                      |
| **`using` statement**      | Syntactic sugar that **<mark><u>guarantees</u> `Dispose()` is called</mark>**, **<mark><u>even if</u></mark>** an exception occurs.  | Whenever **<mark>working with an `IDisposable` object</mark>**.                                                                               |

(Note: In C#, what other languages call a "destructor", **<mark>the C# specification</mark>** calls a "*<mark>**finalizer**</mark>*" and writes it with a tilde: `~MyClass()`.)

---

## Summary

📌 **Key Takeaways**

| Question                                 | Answer                                                              |
| ---------------------------------------- | ------------------------------------------------------------------- |
| Who manages memory?                      | The CLR via the Garbage Collector                                   |
| Does `null` free memory instantly?       | No, it only makes the object eligible for collection                |
| Does GC handle files/DB connections?     | No, use `IDisposable` and `using`                                   |
| Should I call `GC.Collect()`?            | Never. Let the CLR manage it.                                       |
| Why generations?                         | To avoid scanning the entire heap every time, improving performance |
| Default generation for new objects?      | Gen 0                                                               |
| What happens to surviving Gen 0 objects? | Promoted to Gen 1, then Gen 2                                       |
| Where do huge objects go?                | Large Object Heap (LOH)                                             |



# Orginal notes

---

GB
new anyType = Managed Object lifetime in memory (managed heap) by the CLR and  the GB

GC reclaims memory # GC release external resources to be freed for the OS (not ncessarly)

Memory reclamation = marked memory as suable again withing the app/process scope

reference = null; deapn't mean memory reclamtion immediatly

reference = null means this objects's memory elligible to be collected by the GC

Memory reclamation depends on Runtime decesions based on the conditions (need of memory ...)

GC manages the managed Heap, but no umanaged resources (DB conections, net sockets, files, printers...)

using + IDisposable

- GC runs Automaiqult by the CLR, the runtime monitors the resources and watcheds he system load/pressur and how much memory beaing used

- Execution time is impredictable

- DONT rely on GB to release Unmanaged resources via Dispose, not teh DisCtor

- Never Force the Runtime/GC to GC.collect(), this isn't recommendaded at all, the reason is that The CLR has more info about the heap memory state more than the app does, forcing GC can lead to temporary dimsis of some parts of the app and so the performence might hit

==============

GC Generation

==============

-> Does the GC scan the entire unsued objects in memory ?

- if that was the case in Enterprise apps, perfomace will be bad

- that's WHY .NET is using that conpcet of generations

- Heap memory is devided into multple generations to reduce the cost og GC

- the default Gen later for any objects is GEN 0 (most frequent) where the CLR excpect from GC to free this generation after a few time

- The object that are still being referenced will be upgraded/Moved to Gen 1

- GC visits usauly Gen 0 object due to the short lifespan, Gen1  & gen2 might bee visited on memory overloads

- the LOH category objects deon't follow this traditional Gen0,1...., the reaso is the cost of moving these masive objects between these areas/generations

- diff between DisCtor, finilizer and IDisposable ?

---
