# Creating and Adding Items to ObservableCollection

## 1. Basic Example

```csharp
using System;
using System.Collections.ObjectModel;

class Program
{
    static void Main()
    {
        // Creating an ObservableCollection of strings
        ObservableCollection<string> names = new ObservableCollection<string>();

        // Adding items to the collection
        names.Add("Alice");
        names.Add("Bob");
        names.Add("James");
        names.Add("Jack");

        // Displaying items
        foreach (string name in names)
            Console.WriteLine(name);
        
        Console.ReadKey();
    }
}
```

**Output**

```
Alice
Bob
James
Jack
```

---

## 2. Notes

- **Usage in Console Apps:** **<mark>In a <u>pure Console application</u></mark>** (like the one above), `ObservableCollection<T>` **<mark><u>behaves exactly</u> like a</mark>** `List<T>`. **<mark>The notification features are <u>completely ignored</u> because <u>there is no UI attached to listen to them</u></mark>**.
- **Collection Initializers:** You can initialize it exactly like a `List<T>`:

  ```csharp
  ObservableCollection<string> names = new ObservableCollection<string> { "Alice", "Bob" };
  ```
- **Binding (The Real Use Case):** The moment you bind this collection to a UI control (e.g., `listBox.ItemsSource = names;`), every `names.Add(...)` call **<mark>will <u>instantly trigger</u> a UI update</mark>** via the `CollectionChanged` event.
- **Standard Methods:** It supports all the usual list operations: `Remove`, `RemoveAt`, `Insert`, `Clear`, and `Count`.


