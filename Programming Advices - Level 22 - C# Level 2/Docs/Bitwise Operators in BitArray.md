# Bitwise Operators in BitArray

## 1. The Bitwise Operators

C# provides **<mark><u>four</u> bitwise operators</mark>** that work on individual bits.

| Operator | Name        | Rule                                                  | Example (A=1010, B=1100) |
| -------- | ----------- | ----------------------------------------------------- | ------------------------ |
| `&`      | Bitwise AND | `1` if both bits are `1`                              | `1000`                   |
| `\|`     | Bitwise OR  | `1` if at least one bit is `1`                        | `1110`                   |
| `^`      | Bitwise XOR | `1` if the bits are **<mark><u>different</u></mark>** | `0110`                   |
| `~`      | Bitwise NOT | Toggles every bit (`1` → `0`, `0` → `1`)              | `~1010 = 0101`           |

**<mark>Why <u>XOR</u> is called "<u>Exclusive OR</u>"</mark>:** 
Normal OR is *inclusive* — it returns `1` if either operand is `1` (or both). XOR is *exclusive* — it returns `1` only if exactly one operand is `1`. **<mark>It <u>excludes</u> the case where <u>both</u> are the same</mark>**.

---

## 2. The `BitArray` Methods

**<mark>`BitArray` <u>does not</u> use the C# operators (`&`, `|`, `^`, `~`) directly</mark>**. Instead, it provides **<mark>instance methods</mark>** that **<mark><u>mutate</u></mark>** the calling BitArray in place.

```csharp
BitArray result = new BitArray(bits1);
result.And(bits2);   // Mutates result (result = result & bits2)
result.Or(bits2);    // Mutates result (result = result | bits2)
result.Xor(bits2);   // Mutates result (result = result ^ bits2)
result.Not();        // Mutates result (result = ~result)
```

All four methods return `void`. They modify the `BitArray` they are called on. This is why the example clones `bits1` first (`new BitArray(bits1)`) before calling `.And(bits2)`, otherwise it would destroy the original `bits1`.

---

## 3. Full Example

```csharp
using System;
using System.Collections;

class Program
{
    static void Main(string[] args)
    {
        BitArray bits1 = new BitArray(new bool[] { true, false, true, false }); // 1010
        BitArray bits2 = new BitArray(new bool[] { true, true, true, false });  // 1110

        // AND
        BitArray resultAnd = new BitArray(bits1);
        resultAnd.And(bits2);
        Console.WriteLine("AND: " + BitArrayToString(resultAnd)); // 1010

        // OR
        BitArray resultOr = new BitArray(bits1);
        resultOr.Or(bits2);
        Console.WriteLine("OR:  " + BitArrayToString(resultOr));  // 1110

        // XOR
        BitArray resultXor = new BitArray(bits1);
        resultXor.Xor(bits2);
        Console.WriteLine("XOR: " + BitArrayToString(resultXor)); // 0100

        // NOT
        BitArray resultNot = new BitArray(bits1);
        resultNot.Not();
        Console.WriteLine("NOT: " + BitArrayToString(resultNot)); // 0101

        Console.ReadKey();
    }

    static string BitArrayToString(BitArray bitArray)
    {
        char[] chars = new char[bitArray.Length];
        for (int i = 0; i < bitArray.Length; i++)
        {
            chars[i] = bitArray[i] ? '1' : '0';
        }
        return new string(chars);
    }
}
```

**Output**

```
AND: 1010
OR:  1110
XOR: 0100
NOT: 0101
```

---

## 4. Real-World Use Case: Permission Flags

The pasted comments mention **<mark><u>the most common real-world application</u></mark>** of bitwise math: **<mark><u>permissions</u> and <u>flags</u></mark>**.

Instead of storing a massive `BitArray` in your database, you can use a single integer. **<mark><u>Each bit</u> position represents a <u>specific permission</u></mark>**.

```csharp
[Flags]
public enum Permissions
{
    None    = 0,          // 0000
    Read    = 1 << 0,     // 0001
    Write   = 1 << 1,     // 0010
    Delete  = 1 << 2,     // 0100
    Admin   = 1 << 3      // 1000
}
```

**<mark>You can <u>combine permissions</u> using bitwise OR (`|`)</mark>**, **<mark><u>check them</u> using bitwise AND (`&`)</mark>**, or use the built-in `Enum.HasFlag()` method:

```csharp
var userPermissions = Permissions.Read | Permissions.Write; // 0011

bool canWrite = userPermissions.HasFlag(Permissions.Write); // true
bool canDelete = userPermissions.HasFlag(Permissions.Delete); // false
```

This uses the exact same bitwise logic as `BitArray`, but stored inside a single 32-bit `int` (since an enum is backed by an integer). It is incredibly memory-efficient and is how operating systems and databases manage permissions.
