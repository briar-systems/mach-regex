[regex](../README.md) / [unicode](README.md) / **lookup**

# regex.unicode.lookup

lookups over the generated unicode tables: class names and case folding

Source: [`src/unicode/lookup.mach`](../../../src/unicode/lookup.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Range`](#range) | `rec` | an inclusive range of code points |
| [`Table`](#table) | `rec` | a borrowed view of a static range table, sorted and non-overlapping |

| On `Table` | |
| :--- | :--- |
| [`class`](#class) | the table of a class name as RE2 accepts it: a general category, a script or Any |

| Functions | |
| :--- | :--- |
| [`simple_fold`](#simple_fold) | the next code point in cp's simple case folding orbit, as go's unicode.SimpleFold |

---

## Range

```mach
pub rec Range {
    lo: u32;
    hi: u32;
}
```

an inclusive range of code points

| Field | Type | |
| :--- | :--- | :--- |
| `lo` | `u32` | first code point |
| `hi` | `u32` | last code point, at least lo |

## Table

```mach
pub rec Table {
    ranges: *Range;
    len:    usize;
}
```

a borrowed view of a static range table, sorted and non-overlapping

| Field | Type | |
| :--- | :--- | :--- |
| `ranges` | `*Range` | the first range |
| `len` | `usize` | number of ranges |

### class

```mach
pub fun class(name: View) opt[Table]
```

the table of a class name as RE2 accepts it: a general category, a script or Any

| Parameter | |
| :--- | :--- |
| `name` | the class name, case-sensitive |
| **returns** | the class's table, or none for an unknown name |

## Functions

### simple_fold

```mach
pub fun simple_fold(cp: u32) u32
```

the next code point in cp's simple case folding orbit, as go's unicode.SimpleFold

| Parameter | |
| :--- | :--- |
| `cp` | a code point |
| **returns** | the smallest code point in the orbit greater than cp, else the smallest in the orbit, or cp itself when it has no fold |

