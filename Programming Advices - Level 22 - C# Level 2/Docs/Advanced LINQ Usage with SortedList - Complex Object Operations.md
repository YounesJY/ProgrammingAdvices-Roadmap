# Advanced LINQ Usage with SortedList: Complex Object Operations

## 1. The Employee Class

```csharp
public class Employee
{
    public string Name { get; set; }
    public string Department { get; set; }
    public decimal Salary { get; set; }

    public Employee(string name, string department, decimal salary)
    {
        Name = name;
        Department = department;
        Salary = salary;
    }
}
```

---

## 2. Basic Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class Program
{
    public static void Main()
    {
        SortedList<int, Employee> employees = new SortedList<int, Employee>()
        {
            { 1, new Employee("Alice", "HR", 50000) },
            { 2, new Employee("Bob", "IT", 70000) },
            { 3, new Employee("Charlie", "HR", 52000) },
            { 4, new Employee("Daisy", "IT", 80000) },
            { 5, new Employee("Ethan", "Marketing", 45000) }
        };

        var query = employees
            .Where(e => e.Value.Department == "IT")
            .OrderByDescending(e => e.Value.Salary)
            .Select(e => e.Value.Name);

        Console.WriteLine("IT Department Employees sorted by Salary (Descending):");
        foreach (var name in query)
            Console.WriteLine(name);
        
        Console.ReadKey();
    }
}
```

**Output**

```
IT Department Employees sorted by Salary (Descending):
Daisy
Bob
```

---

## 3. How the Pipeline Works

The query is **<mark>a <u>single pipeline</u> of three operators</mark>**. Each one transforms the data before passing it to the next:

1. **`.Where(e => e.Value.Department == "IT")`**
   Filters the `SortedList`. The `e` parameter is a `KeyValuePair<int, Employee>`. It checks the `Department` property of the `Employee` object (`e.Value`). Only Bob and Daisy pass.
   *Result element type:* `KeyValuePair<int, Employee>`

2. **`.OrderByDescending(e => e.Value.Salary)`**
   Sorts the filtered elements by the `Salary` property. Daisy (80,000) comes before Bob (70,000).
   *Result element type:* `IOrderedEnumerable<KeyValuePair<int, Employee>>`

3. **`.Select(e => e.Value.Name)`**
   Projects each `KeyValuePair` into just the employee's name string.
   *Result element type:* `IEnumerable<string>`

**<mark>Without the `.Select()` step</mark>**, the `foreach` loop would yield `KeyValuePair` objects, and you would have to access `item.Value.Name` to print the name. `.Select` **<mark><u>shapes the output</u> into exactly what you need</mark>**.

---

## 4. Notes

- **`e.Value` is the Employee.** Because the source is a `SortedList<int, Employee>`, each element `e` is a `KeyValuePair<int, Employee>`. `e.Key` is the ID, `e.Value` is the Employee object.
- **Sorting by a non-key property.** `SortedList` sorts by key (ID) by default. The `OrderByDescending` operator re-sorts by salary **<mark>without affecting the underlying list</mark>**.
- **Deferred execution.** **<mark>The entire query is <u>lazy</u></mark>**. Nothing runs until the `foreach`.
- **The original list is unchanged.** LINQ creates a new sequence; `employees` remains sorted by ID.


