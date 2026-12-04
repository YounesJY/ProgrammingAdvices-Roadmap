# Working with SortedDictionary

## 1. Basic Example

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // Creating a SortedDictionary with string keys and integer values
        SortedDictionary<string, int> sortedDict = new SortedDictionary<string, int>();

        // Adding elements
        sortedDict.Add("apple", 10);
        sortedDict.Add("banana", 20);
        sortedDict.Add("orange", 15);

        Console.WriteLine("Contents of the SortedDictionary:");
        foreach (var kvp in sortedDict)
        {
            Console.WriteLine($"Key: {kvp.Key}, Value: {kvp.Value}");
        }

        // Accessing by key
        Console.WriteLine("\nAccessing values by key:");
        Console.WriteLine($"Value of 'apple': {sortedDict["apple"]}");
        Console.WriteLine($"Value of 'orange': {sortedDict["orange"]}");

        // Checking existence
        Console.WriteLine("\nChecking if a key exists:");
        Console.WriteLine($"Contains 'banana': {sortedDict.ContainsKey("banana")}");
        Console.WriteLine($"Contains 'grape': {sortedDict.ContainsKey("grape")}");

        // Removing
        sortedDict.Remove("banana");

        Console.WriteLine("\nContents after removal:");
        foreach (var kvp in sortedDict)
        {
            Console.WriteLine($"Key: {kvp.Key}, Value: {kvp.Value}");
        }
        
        Console.ReadKey();
    }
}
```

**Output**

```
Contents of the SortedDictionary:
Key: apple, Value: 10
Key: banana, Value: 20
Key: orange, Value: 15

Accessing values by key:
Value of 'apple': 10
Value of 'orange': 15

Checking if a key exists:
Contains 'banana': True
Contains 'grape': False

Contents after removal:
Key: apple, Value: 10
Key: orange, Value: 15
```

---

## 2. Notes

- **<mark>Tree-based</mark>.** It uses a Red-Black Tree. Insert, remove, and lookup are O(log n).
- **<mark>No index access</mark>.** `sortedDict[0]` does not exist. You access by key or iterate.
- **<mark>Sorted by key</mark>.** Unlike `Dictionary`, iteration is always in key order.
- **<mark>Missing key throws</mark>.** `sortedDict["grape"]` throws `KeyNotFoundException`. **<mark>Use `TryGetValue` for <u>safe access</u></mark>**. This matches `Dictionary`, not `Hashtable`.
- **<mark>Null keys rejected</mark>.** `Add(null, ...)` throws `ArgumentNullException`. `SortedDictionary` **<mark>requires keys <u>to be comparable</u></mark>**, and `null` cannot be compared.


