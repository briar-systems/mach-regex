[regex](../README.md) / [compile](README.md) / **utf8**

# regex.compile.utf8

code point ranges as utf-8 byte sequences

a range of code points is split until each piece encodes as one sequence of
byte ranges, one range per position: at the boundaries where the encoded
length changes, where continuation bytes would not all be covered, and
around the surrogates, which utf-8 never encodes. the pieces come out in
code point order, which is also the byte order of their encodings. this is
the split regex-syntax's Utf8Sequences makes.

Source: [`src/compile/utf8.mach`](../../../src/compile/utf8.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Seq`](#seq) | `rec` | a sequence of byte ranges, one per encoded byte |

| On `Seq` | |
| :--- | :--- |
| [`sequences`](#sequences) | append the sequences of a code point range, in order |

| Functions | |
| :--- | :--- |
| [`encode`](#encode) | encode a code point into out, which holds 4 bytes, giving its length |

---

## Seq

```mach
pub rec Seq {
    len: u32;
    lo:  [4]u8;
    hi:  [4]u8;
}
```

a sequence of byte ranges, one per encoded byte

| Field | Type | |
| :--- | :--- | :--- |
| `len` | `u32` | how many bytes, 1 to 4 |
| `lo` | `[4]u8` | the first byte at each position |
| `hi` | `[4]u8` | the last byte at each position |

### sequences

```mach
pub fun sequences(lo: u32, hi: u32, out: *Vector[Seq]) bool
```

append the sequences of a code point range, in order

| Parameter | |
| :--- | :--- |
| `lo` | the first code point |
| `hi` | the last code point |
| `out` | where the sequences go |
| **returns** | false when the allocator refuses |

## Functions

### encode

```mach
pub fun encode(cp: u32, out: *u8) u32
```

encode a code point into out, which holds 4 bytes, giving its length

| Parameter | |
| :--- | :--- |
| `cp` | a code point, not a surrogate |
| `out` | the first of 4 bytes to write |
| **returns** | how many bytes it takes |

