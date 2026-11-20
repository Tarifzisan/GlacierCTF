# Flagchecker – GlacierCTF Writeup

**Category:** Reverse Engineering  
**Difficulty:** Beginner  
**Author:** LosFuzzys  
**Challenge:** Flagchecker  
**Flag:** `gctf{cf776a78f2488869cebfefd87a3e6a9fd582b9e556d0779216c5bb5b45ea4a70}`

## 1. Challenge Overview

The challenge provides an archive containing two files:

- `challenge` – The ELF executable.
- `sha256sum` – The checksum file.

Our goal is to reverse-engineer the binary and recover the original flag.

## 2. Initial Reconnaissance

First, I checked the binary type and its basic properties.

```bash
file challenge
```

The output showed that it is an x86-64 ELF executable, dynamically linked, not stripped, and contains debug information.

Next, I inspected its sections:

```bash
readelf -S challenge
```

Two sections immediately caught my attention:

- `.text` – Only `0x3f6` bytes.
- `.rodata` – Approximately `0x14e466` bytes.

The executable contains very little code but a surprisingly large amount of read-only data.

This suggested that the program might rely on a large lookup table rather than complex validation logic.

## 3. Analyzing the Main Function

I used `objdump` to disassemble the executable:

```bash
objdump -d -M intel challenge
```

The `main` function starts at address `0x401186`.

After examining the assembly, I reconstructed the approximate C logic.

```c
int in[256] = {0};
uint32_t acc;

puts("Enter flag: ");
fgets(buf, 255, stdin);

// Encode input using XOR 0x12
for (i = 0; i < 256; i++) {
    if (buf[i] == '\n') {
        in[i] = 0;
        break;
    }

    in[i] = (int8_t)(buf[i] ^ 0x12);
}

// Check against 1337 table rows
for (r = 0; r <= 0x538; r++) {
    acc = 0;

    for (j = 0; j < 256; j++) {
        if (in[j] == 0)
            break;

        acc ^= T[r * 256 + j] ^ in[j];
    }

    if (acc == 0)
        break;
}

puts(acc == 0
    ? "The flag is valid!"
    : "this flag is unfortunately invalid :(");
```

The important observations were:

1. Every input character is XORed with `0x12`.
2. The program checks the encoded input against 1337 rows.
3. Each row contains 256 32-bit integers.
4. Validation relies on a single XOR accumulator.

## 4. Understanding the Weak Validation

The most interesting part is the validation condition:

```c
acc ^= T[r * 256 + j] ^ in[j];
```

For a given row, the final accumulator becomes:

\[
acc = \bigoplus_{j=0}^{n-1}(T[r][j]\oplus in[j])
\]

For the accumulator to become zero:

\[
\bigoplus T[r][j] = \bigoplus in[j]
\]

This is only an XOR checksum, not a character-by-character comparison.

Therefore, the checker does not properly verify the input string.

For example:
- Permutations of the same characters can produce the same XOR result.
- Different strings can produce the same checksum.
- Even an empty input can pass because the accumulator remains zero.

I also tested `test`, which unexpectedly printed:

```text
The flag is valid!
```

This confirmed that the validation mechanism was weak.

So instead of trying random inputs, I decided to inspect the lookup table directly.

## 5. Extracting the Lookup Table

The table starts at virtual address `0x402020`.

Since `.rodata` is mapped at virtual address `0x402000` and begins at file offset `0x2000`, the table's file offset is:

```text
0x2020
```

I used Python to extract and decode all 1337 rows.

```python
import struct

d = open('challenge', 'rb').read()

T = struct.unpack(
    '<%dI' % (0x539 * 256),
    d[0x2020:0x2020 + 0x539 * 256 * 4]
)

rows = []

for r in range(0x539):
    s = ''

    for j in range(256):
        v = T[r * 256 + j]

        if v == 0:
            break

        s += chr((v ^ 0x12) & 0xff)

    rows.append(s)

for i, row in enumerate(rows):
    print(f"[{i}] {row}")
```

The decoding operation is straightforward:

```python
decoded = value ^ 0x12
```

The first entries of row 0 were:

```text
0x74 0x7e 0x75 0x69
```

After XORing each value with `0x12`, I obtained:

```text
0x66 0x6c 0x67 0x7b
```

Which translates to:

```text
flg{
```

This confirmed that the lookup table contained encoded flag-like strings.

## 6. Finding the Real Flag

After decoding all 1337 rows, I noticed that the entries had different prefixes.

The prefix distribution was:

| Prefix | Number of Rows |
|:---|---:|
| `sec{` | 363 |
| `los{` | 328 |
| `ctf{` | 327 |
| `flg{` | 318 |
| `gctf` | **1** |

There was another interesting observation:

- 1336 rows contained 69 characters.
- Only one row contained 70 characters.

That unique entry was located at **row 706**.

It was:

```text
gctf{cf776a78f2488869cebfefd87a3e6a9fd582b9e556d0779216c5bb5b45ea4a70}
```

The `gctf{...}` prefix matches the expected GlacierCTF flag format, making this the real flag among the decoys.

## 7. Flag Verification

Finally, I tested the recovered flag against the executable:

```bash
echo 'gctf{cf776a78f2488869cebfefd87a3e6a9fd582b9e556d0779216c5bb5b45ea4a70}' | ./challenge
```

Output:

```text
Enter flag:
The flag is valid!
```

The recovered flag was successfully accepted.

## 8. Final Flag

```text
gctf{cf776a78f2488869cebfefd87a3e6a9fd582b9e556d0779216c5bb5b45ea4a70}
```

## 9. Key Takeaways

- A very small `.text` section combined with a huge `.rodata` section can indicate a data-driven validation mechanism.
- XOR-based checksums are not reliable ways to validate complete strings.
- Static analysis can reveal much more than simply executing a binary.
- Identifying file offsets and extracting embedded data can be an effective reverse-engineering technique.
- A simple single-byte XOR operation can expose large amounts of hidden plaintext.

**Challenge completed!**
