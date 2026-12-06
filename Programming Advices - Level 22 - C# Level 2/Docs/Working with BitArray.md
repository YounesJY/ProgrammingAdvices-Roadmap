# Working with BitArray

## 1. Creating a BitArray

```csharp
using System;
using System.Collections;

// 1. Create with a specific size (all initialized to false)
BitArray bits1 = new BitArray(10);

// 2. Create from a boolean array
bool[] initialValues = { true, false, true, true, false };
BitArray bits2 = new BitArray(initialValues);

// 3. Create from a byte array
byte[] byteArray = { 0xAA, 0x55 }; // 10101010, 01010101
BitArray bits3 = new BitArray(byteArray);
```

---

## 2. Basic Operations

| Operation          | Method / Property                                 |
| ------------------ | ------------------------------------------------- |
| Set a specific bit | `bits.Set(index, true);` or `bits[index] = true;` |
| Get a specific bit | `bool val = bits[index];`                         |
| Set all bits       | `bits.SetAll(true);`                              |
| Get length         | `bits.Length` or `bits.Count`                     |

---

## 3. The Truth: `bool` vs `byte` vs `BitArray`

You might wonder why `BitArray` is even necessary when `bool` exists. 

**<mark>The reason is <u>hardware-level</u> memory allocation</mark>**:

- **`bool` (The Data Type):** In C#, `bool` holds `true` or `false`. However, **<mark>computers <u>do not</u> have a physical "boolean" hardware unit</mark>**. The smallest addressable unit of memory in a computer is a **byte** (8 bits). You cannot read or write a single bit directly to RAM. Therefore, a `bool` in .NET takes up **<mark>1 full byte (8 bits)</mark>**. **<mark>It uses <u>1 bit</u> for the `1` or `0`, and the other 7 bits are <u>just padding</u></mark>**.
- **`byte` (The Data Type):** A `byte` also takes up **<mark>1 byte (8 bits)</mark>**. It holds an integer from `0` to `255`.
- **`BitArray`:** It grabs a `byte` (or an `int`) and **<mark><u>packs</u></mark>** 8 (or 32) boolean values into it.

```text
bool[] (8 elements): 
00000001 | 00000000 | 00000001 | 00000000 | ... (8 bytes = 64 bits)

BitArray (8 elements):
01010101 (1 byte = 8 bits)
```

If you need to store 1,000,000 `true/false` flags, using `bool[]` uses ~1 MB of RAM. `BitArray` uses ~125 KB. 

---

## 4. Under the Hood: How `Get` and `Set` Actually Work

**<mark>`BitArray` <u>does not</u> have a direct <u>hardware bit</u></mark>**. It is backed by an **`int[]`** array. Since an `int` is 32 bits, **<mark><u>a single integer</u> holds <u>32 boolean values</u></mark>**. 

When you access a bit, the CLR **<mark><u>does not</u></mark>** just jump to a memory address. It performs **<mark><u>bitwise math</u></mark>** to find the bit inside the integer. 

If you ask for `bits[70]`:

1. **Find the Integer:** `int arrayIndex = 70 / 32;` → `2`. (The bit is inside the 3rd integer in the array).
2. **Find the Bit Position:** `int bitPosition = 70 % 32;` → `6`. (It is the 7th bit of that integer).
3. **Create a Mask:** Shift a `1` to the left by `6` positions. `int mask = 1 << bitPosition;` → `01000000` in binary.
4. **Get:** Use Bitwise AND (`&`) to check if the bit is `1`.
   `bool value = (array[arrayIndex] & mask) != 0;`
5. **Set True:** Use Bitwise OR (`|=`).
   `array[arrayIndex] |= (1 << bitPosition);`
6. **Set False:** Use Bitwise AND with NOT (`&= ~`).
   `array[arrayIndex] &= ~(1 << bitPosition);`

Because division, modulo, and bitwise operations are constant time, `Get` and `Set` are **<mark><u>O(1)</u></mark>**.

---

## 5. The String Conversion Trap (`BitArrayToString`)

The code example provides a helper method to print the BitArray:

```csharp
static string BitArrayToString(BitArray bitArray)
{
    char[] chars = new char[bitArray.Length];
    for (int i = 0; i < bitArray.Length; i++)
        chars[i] = bitArray[i] ? '1' : '0';
    return new string(chars);
}
```

The pasted comment shows an alternative using string concatenation (`result += bitArray[i] ? '1' : '0';`). 

**<mark>Why the `char[]` approach is <u>better</u></mark>:**

- **<mark>Strings are <u>immutable</u>.</mark>** Every time you do `result += ...`, the CLR allocates **<mark>a <u>brand new string</u> on the heap and copies the old one</mark>**. If the BitArray has 1,000,000 bits, you are creating 1,000,000 strings and copying gigabytes of data (O(n²) time complexity).
- **`StringBuilder`** fixes the immutable string issue, but `char[]` is slightly faster because you pre-allocate the exact size and convert it to a string exactly once at the end.

---

## 6. Notes

- **Namespace:** `System.Collections` (non-generic).
- **Index bounds:** `bits[70]` will throw `ArgumentOutOfRangeException` if the `Length` is 70 (since max index is 69). The code checks `index < 0 || index >= _length`.
- **`Count` vs `Length`:** Both return the exact same value for `BitArray`. They are aliases.
- **Memory:** 1 bit per value. For 1 million values, it's ~125 KB instead of ~1 MB.
- **Performance:** `Get`/`Set` are O(1), but slightly slower than a `bool[]` due to the bitwise masking overhead. Use it when memory is the bottleneck, not when CPU speed is. 
