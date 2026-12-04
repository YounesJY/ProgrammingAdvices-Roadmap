# Introduction to ObservableCollection

## 1. Overview

`ObservableCollection<T>` is **<mark>a <u>generic collection</u></mark>** in the `System.Collections.ObjectModel` namespace. It behaves like a normal `List<T>`, but **<mark>with a <u>critical addition</u></mark>**: **<mark>it <u>automatically notifies</u> <u>listeners</u> when the collection <u>changes</u>.</mark>**

It is **<mark>the standard collection</mark>** type **<mark>used in <u>UI data-binding</u></mark>** (WPF, MAUI, WinUI, Avalonia).

---

## 2. Key Concepts

- **Generic:** It holds any type `T`.
- **Implements `INotifyCollectionChanged`:** **<mark>Fires an event</mark>** (`CollectionChanged`) whenever items are added, removed, replaced, or the whole list is cleared.
- **Implements `INotifyPropertyChanged`:** **<mark>Fires property change events</mark>** (specifically for the `Count` and `Item[]` indexer properties).
- **Data Binding:** When bound to a UI control (like a `ListBox` or `DataGrid`), the UI listens to these events. If you add an item in code, **<mark>the UI <u>updates automatically</u></mark>**. You **<mark><u>do not have</u></mark>** to manually refresh the control.

---

## 3. The Limit: It Only Watches the Collection

**<mark>This is the most common <u>trap</u></mark>**. `ObservableCollection<T>` only notifies the UI when the **<mark>collection <u>itself</u> changes</mark>** (e.g., an item is added or removed). 

It does **<mark><u>not</u></mark>** notify the UI if a property **<mark><u>inside</u></mark>** one of the items changes.

```csharp
// 1. Collection change -> UI updates
myCollection.Add(new Person { Name = "Alice" }); 

// 2. Property change -> UI does NOT update
myCollection[0].Name = "Bob"; 
```

To make property changes update the UI, the item class itself (`Person` in this example) **<mark><u>must implement</u></mark>** `INotifyPropertyChanged`.

---

## 4. Notes

- **Namespace:** `System.Collections.ObjectModel`.
- **Base Class:** It inherits from `Collection<T>`, which means it provides all the standard list methods (`Add`, `Remove`, `Clear`, `Insert`).
- **Not Thread-Safe:** Like `List<T>`, it **<mark>is <u>not thread-safe</u></mark>**. WPF requires that you update an `ObservableCollection` **<mark><u>only</u> from <u>the UI thread</u></mark>**. (If you update it from **<mark>a <u>background thread</u></mark>**, you get a `NotSupportedException`).
- **Overhead:** Raising events on every `Add` or `Remove` **<mark>has a <u>performance cost</u></mark>**. If you are adding 10,000 items at once, it will fire 10,000 events. **<mark>Use a <u>batch approach</u></mark>** or a different collection if massive updates are needed.


