# Responding to Changes in ObservableCollection

## 1. Basic Example

```csharp
using System;
using System.Collections.ObjectModel;
using System.Collections.Specialized;

class Program
{
    static void Main(string[] args)
    {
        ObservableCollection<string> Items = new ObservableCollection<string>();
        
        // Subscribe to the event
        Items.CollectionChanged += Items_CollectionChanged;

        // Modifying the collection
        Items.Add("Item 1");
        Items.Add("Item 2");
        Items.Add("Item 3");

        Items.RemoveAt(1);
        Items.Insert(0, "New Item");
        Items[1] = "Replaced Item"; 
        Items.Move(0, 2); 

        // Printing the Final Collection
        Console.WriteLine("\nFinal Collection:");
        foreach (var item in Items)
        {
            Console.WriteLine(item);
        }
        
        Console.ReadKey();
    }

    static void Items_CollectionChanged(object sender, NotifyCollectionChangedEventArgs e)
    {
        Console.WriteLine("\nCollection Changed:");

        switch (e.Action)
        {
            case NotifyCollectionChangedAction.Add:
                Console.WriteLine("Added:");
                foreach (var newItem in e.NewItems)
                    Console.WriteLine("- " + newItem);
                break;

            case NotifyCollectionChangedAction.Remove:
                Console.WriteLine("Removed:");
                foreach (var oldItem in e.OldItems)
                    Console.WriteLine("- " + oldItem);
                break;

            case NotifyCollectionChangedAction.Replace:
                Console.WriteLine("Replaced:");
                foreach (var oldItem in e.OldItems)
                    Console.WriteLine("- " + oldItem);
                Console.WriteLine("With:");
                foreach (var newItem in e.NewItems)
                    Console.WriteLine("- " + newItem);
                break;

            case NotifyCollectionChangedAction.Move:
                Console.WriteLine("Moved:");
                Console.WriteLine($"- From index {e.OldStartingIndex} to index {e.NewStartingIndex}");
                break;
        }
    }
}
```

---

## 2. How the Event Works

`ObservableCollection<T>` implements `INotifyCollectionChanged`. **<mark><u>Every</u> mutation method</mark>** (`Add`, `Remove`, `Clear`, `Insert`, `Move`, or index assignment) **<mark><u>triggers</u> the `CollectionChanged` event</mark>**.

**<mark>The event handler</mark>** receives a `NotifyCollectionChangedEventArgs` object containing:

- **`Action`**: What happened (`Add`, `Remove`, `Replace`, `Move`, `Reset`).
- **`NewItems` / `OldItems`**: The items affected.
- **`NewStartingIndex` / `OldStartingIndex`**: Where it happened.

This is **<mark><u>how</u> UI frameworks</mark>** (WPF, MAUI) know to redraw specific rows in a `ListBox` or `DataGrid` **<mark><u>without redrawing</u> the whole control</mark>**.

---

## 3. The Object Mutation Trap

The pasted comment highlights the most common bug with `ObservableCollection`:

**<mark>If you change a property <u>inside</u> an object, the collection <u>does not</u> fire an event.</mark>**

```csharp
ObservableCollection<Student> students = new ObservableCollection<Student>();
students.Add(new Student { Age = 20 });

// This does NOT trigger CollectionChanged
students[0].Age = 30; 
```

Why? **<mark>Because the collection <u>didn't change</u></mark>** — the same object is still at index 0. **<mark>The object mutated <u>itself</u></mark>**, but the collection is unaware.

**The Fix:** The `Student` class **<mark><u>must implement</u></mark>** `INotifyPropertyChanged`, and **<mark>fire</mark>** the `PropertyChanged` event inside the setter of `Age`. The UI will bind to the `PropertyChanged` event, while the collection binds to `CollectionChanged`.

---

## 4. Performance

- **List-based:** Under the hood, it is just a `List<T>` with an event attached.
- **Overhead:** Firing events on every `Add`/`Remove` **<mark>has a <u>cost</u></mark>**. 
- **Bulk operations:** Adding 10,000 items one by one will fire 10,000 events, which can freeze a UI. If you are loading massive amounts of data, create a normal `List<T>`, and then create the `ObservableCollection<T>` from that list in one go (or use a custom batch update approach).
- **Not Thread-Safe:** **<mark>You <u>cannot</u> modify it from a <u>background thread</u> if a UI is bound to it</mark>** (WPF will throw an exception). **<mark>You <u>must dispatch back to the UI thread</mark>**.</u>


