[regex](../README.md) / [compile](README.md) / **ranges**

# regex.compile.ranges

sets of code points as sorted, disjoint ranges

a set lives in a Vector[Range] the caller owns. every operation leaves it
canonical: sorted by start, with no two ranges overlapping or touching.
appending may leave a set unsorted until canonical runs.

Source: [`src/compile/ranges.mach`](../../../src/compile/ranges.mach)

Uses types from [`regex.unicode`](../unicode.md).

| Functions | |
| :--- | :--- |
| [`append`](#append) | append a range, giving false when the allocator refuses |
| [`canonical`](#canonical) | sort the set and merge ranges that overlap or touch |
| [`negate`](#negate) | replace a canonical set with its complement over every code point |
| [`remove`](#remove) | take a code point out of a canonical set, which stays canonical |
| [`fold`](#fold) | add every case variant of a set's code points, as RE2 folds a class |
| [`append_table`](#append_table) | append a unicode table's ranges to a set |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_CP` | `u32` | `0x10FFFF` | the largest code point |

## Functions

### append

```mach
pub fun append(v: *Vector[Range], lo: u32, hi: u32) bool
```

append a range, giving false when the allocator refuses

| Parameter | |
| :--- | :--- |
| `v` | the set |
| `lo` | the first code point |
| `hi` | the last code point |
| **returns** | whether it was appended |

### canonical

```mach
pub fun canonical(v: *Vector[Range])
```

sort the set and merge ranges that overlap or touch

| Parameter | |
| :--- | :--- |
| `v` | the set |

### negate

```mach
pub fun negate(v: *Vector[Range], scratch: *Vector[Range]) bool
```

replace a canonical set with its complement over every code point

| Parameter | |
| :--- | :--- |
| `v` | the set, canonical |
| `scratch` | storage the complement is built in, emptied first |
| **returns** | false when the allocator refuses |

### remove

```mach
pub fun remove(v: *Vector[Range], cp: u32) bool
```

take a code point out of a canonical set, which stays canonical

| Parameter | |
| :--- | :--- |
| `v` | the set, canonical |
| `cp` | the code point, which need not be in it |
| **returns** | false when the allocator refuses |

### fold

```mach
pub fun fold(v: *Vector[Range]) bool
```

add every case variant of a set's code points, as RE2 folds a class

only code points case folding reaches are visited, each one's whole simple
folding orbit appended, then the set is made canonical again.

| Parameter | |
| :--- | :--- |
| `v` | the set |
| **returns** | false when the allocator refuses |

### append_table

```mach
pub fun append_table(v: *Vector[Range], t: regex.unicode.Table) bool
```

append a unicode table's ranges to a set

| Parameter | |
| :--- | :--- |
| `v` | the set |
| `t` | the table |
| **returns** | false when the allocator refuses |

