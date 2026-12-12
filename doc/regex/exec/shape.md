[regex](../README.md) / [exec](README.md) / **shape**

# regex.exec.shape

where a program's capture slots sit relative to a match's bounds, so the dfas' bounds can give every group

Source: [`src/exec/shape.mach`](../../../src/exec/shape.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Shape`](#shape) | `rec` | the fixed parts of a program's matches |

| Functions | |
| :--- | :--- |
| [`init`](#init) | a shape that fixes nothing |
| [`dnit`](#dnit) | release a shape |
| [`build`](#build) | find what a program's matches fix |
| [`slot_at`](#slot_at) | a slot's value in a match with the given bounds, NONE when not fixed |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | an offset or length that differs between matches |

## Types

### Shape

```mach
pub rec Shape {
    length:  usize;
    offsets: Vector[usize];
    ends:    Vector[bool];
    derived: bool;
}
```

the fixed parts of a program's matches

| Field | Type | |
| :--- | :--- | :--- |
| `length` | `usize` | every match's length, NONE when they differ |
| `offsets` | `Vector[usize]` | each slot's distance from the match's start, or back from its end |
| `ends` | `Vector[bool]` | whether each slot's offset counts back from the end |
| `derived` | `bool` | every slot is fixed, so the bounds give every group |

## Functions

### init

```mach
pub fun init(a: *std.allocator.Allocator) Shape
```

a shape that fixes nothing

| Parameter | |
| :--- | :--- |
| `a` | the allocator its vectors grow in |
| **returns** | the shape |

### dnit

```mach
pub fun dnit(s: *Shape)
```

release a shape

| Parameter | |
| :--- | :--- |
| `s` | the shape |

### build

```mach
pub fun build(a: *std.allocator.Allocator, p: *Prog, s: *Shape) res[bool, std.allocator.Error]
```

find what a program's matches fix

a slot is fixed when exactly one save writes it, every path to a match passes
that save, and the bytes before it on every path, or after it, are the same.

| Parameter | |
| :--- | :--- |
| `a` | the allocator the analysis borrows scratch from |
| `p` | the program |
| `s` | a shape made by init, filled for the program |
| **returns** | true, or the memory error |

### slot_at

```mach
pub fun slot_at(s: *Shape, slot: usize, start: usize, end: usize) usize
```

a slot's value in a match with the given bounds, NONE when not fixed

| Parameter | |
| :--- | :--- |
| `s` | the shape |
| `slot` | the slot |
| `start` | the match's start |
| `end` | the match's end |
| **returns** | the slot's offset in the text |

