[regex](../README.md) / [compile](README.md) / **program**

# regex.compile.program

a compiled program: instructions over bytes with explicit successors

the contract every matching engine runs on. an instruction names the
instructions that follow it, so a program is a graph in a flat vector, and
a thread is an instruction index with its capture slots. code points are
utf-8 byte sequences here, so every position is a byte offset.

Source: [`src/compile/program.mach`](../../../src/compile/program.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Assert`](#assert) | `tag` | an empty-width assertion |
| [`Trans`](#trans) | `rec` | a byte range and where a byte in it leads |
| [`Split`](#split) | `rec` | two ways on, the first preferred |
| [`Save`](#save) | `rec` | record the position in a capture slot |
| [`Look`](#look) | `rec` | test an empty-width assertion |
| [`Sparse`](#sparse) | `rec` | a run of the program's transitions, sorted and disjoint |
| [`Inst`](#inst) | `tag` | one instruction |
| [`Prog`](#prog) | `rec` | a compiled program |

| On `Prog` | |
| :--- | :--- |
| [`init`](#init) | an empty program drawing on an allocator |
| [`dnit`](#dnit) | release everything a program holds |
| [`size`](#size) | the number of instructions |
| [`step`](#step) | where a byte leads from an instruction that reads one |

| Constants | |
| :--- | :--- |
| [`MAX_PREFIX`](#constants) | the most bytes of a required prefix a program keeps |
| [`MAX_FIRSTS`](#constants) | the most first bytes a program keeps |
| [`RANK`](#constants) | how common each byte is in typical text, higher for more common, from the memchr crate's default ranking, which is in the public domain |

---

## Assert

```mach
pub tag Assert: u8 {
    begin_line;
    end_line;
    begin_text;
    end_text;
    word_boundary;
    not_word_boundary;
}
```

an empty-width assertion

| Case | Payload | |
| :--- | :--- | :--- |
| `begin_line` |  | at the start of the text or just after a newline |
| `end_line` |  | at the end of the text or just before a newline |
| `begin_text` |  | at the start of the text |
| `end_text` |  | at the end of the text |
| `word_boundary` |  | between an ascii word byte and a byte that is not one |
| `not_word_boundary` |  | not at an ascii word boundary |

## Trans

```mach
pub rec Trans {
    lo:   u8;
    hi:   u8;
    next: u32;
}
```

a byte range and where a byte in it leads

| Field | Type | |
| :--- | :--- | :--- |
| `lo` | `u8` | the first byte |
| `hi` | `u8` | the last byte |
| `next` | `u32` | the instruction after a byte in the range |

## Split

```mach
pub rec Split {
    x: u32;
    y: u32;
}
```

two ways on, the first preferred

| Field | Type | |
| :--- | :--- | :--- |
| `x` | `u32` | the preferred successor |
| `y` | `u32` | the alternative |

## Save

```mach
pub rec Save {
    slot: u32;
    next: u32;
}
```

record the position in a capture slot

| Field | Type | |
| :--- | :--- | :--- |
| `slot` | `u32` | the slot, 2n for group n's start and 2n+1 for its end |
| `next` | `u32` | the instruction after |

## Look

```mach
pub rec Look {
    assert: Assert;
    next:   u32;
}
```

test an empty-width assertion

| Field | Type | |
| :--- | :--- | :--- |
| `assert` | `Assert` | the assertion |
| `next` | `u32` | the instruction after, when it holds |

## Sparse

```mach
pub rec Sparse {
    start: u32;
    len:   u32;
}
```

a run of the program's transitions, sorted and disjoint

| Field | Type | |
| :--- | :--- | :--- |
| `start` | `u32` | index of the first transition |
| `len` | `u32` | number of transitions |

## Inst

```mach
pub tag Inst: u8 {
    fail;
    match;
    range:  Trans;
    sparse: Sparse;
    split:  Split;
    save:   Save;
    look:   Look;
}
```

one instruction

a zeroed instruction is fail, so an unfilled slot never matches.

| Case | Payload | |
| :--- | :--- | :--- |
| `fail` |  | never matches |
| `match` |  | a match ends here |
| `range` | `Trans` | one byte in a range, then its next |
| `sparse` | `Sparse` | one byte in any of several ranges, each with its own next |
| `split` | `Split` | either successor, the first preferred |
| `save` | `Save` | record the position in a capture slot |
| `look` | `Look` | an empty-width assertion |

## Prog

```mach
pub rec Prog {
    insts:       Vector[Inst];
    trans:       Vector[Trans];
    start:       u32;
    slots:       u32;
    prefix:      [16]u8;
    prefix_len:  u32;
    firsts:      [16]u8;
    first_count: u32;
    inner:       [16]u8;
    inner_len:   u32;
    classes:     [256]u8;
    class_count: u32;
}
```

a compiled program

| Field | Type | |
| :--- | :--- | :--- |
| `insts` | `Vector[Inst]` | the instructions |
| `trans` | `Vector[Trans]` | the transitions of every sparse instruction |
| `start` | `u32` | the first instruction |
| `slots` | `u32` | the number of capture slots, two per group and two for the whole match |
| `prefix` | `[16]u8` | bytes every match begins with, the first prefix_len of them |
| `prefix_len` | `u32` | how many bytes of prefix are required, 0 for none |
| `firsts` | `[16]u8` | the bytes every match begins with one of, the first first_count of them |
| `first_count` | `u32` | how many, 1 to 16, or 0 when there are more or a match can begin without a byte |
| `inner` | `[16]u8` | a literal every match contains, the first inner_len bytes, kept only when no match can span a newline |
| `inner_len` | `u32` | how many bytes of inner there are, 0 for none |
| `classes` | `[256]u8` | each byte's class. the program never tells two bytes of a class apart |
| `class_count` | `u32` | how many classes there are |

### init

```mach
pub fun init(a: *std.allocator.Allocator) Prog
```

an empty program drawing on an allocator

| Parameter | |
| :--- | :--- |
| `a` | the allocator its vectors grow in |
| **returns** | the program, owning nothing until it grows |

### dnit

```mach
pub fun dnit(p: *Prog)
```

release everything a program holds

| Parameter | |
| :--- | :--- |
| `p` | the program to release |

### size

```mach
pub fun size(p: *Prog) usize
```

the number of instructions

| Parameter | |
| :--- | :--- |
| `p` | the program |
| **returns** | how many instructions it holds |

### step

```mach
pub fun step(p: *Prog, i: Inst, b: u8, next: *u32) bool
```

where a byte leads from an instruction that reads one

| Parameter | |
| :--- | :--- |
| `p` | the program |
| `i` | one of its instructions |
| `b` | the byte |
| `next` | where the instruction after goes, when the byte is taken |
| **returns** | whether the instruction reads the byte, false for any that reads none |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_PREFIX` | `u32` | `16` | the most bytes of a required prefix a program keeps |
| `MAX_FIRSTS` | `u32` | `16` | the most first bytes a program keeps |
| `RANK` | `[256]u8` | `[256]u8{ 55, 52, 51, 50, 49, 48, 47, 46, 45, 103, 242, 66, 67, 229, 44, 43, 42, 41, 40, 39, 38, 37, 36, 35, 34, 33, 56, 32, 31, 30, 29, 28, 255, 148, 164, 149, 136, 160, 155, 173, 221, 222, 134, 122, 232, 202, 215, 224, 208, 220, 204, 187, 183, 179, 177, 168, 178, 200, 226, 195, 154, 184, 174, 126, 120, 191, 157, 194, 170, 189, 162, 161, 150, 193, 142, 137, 171, 176, 185, 167, 186, 112, 175, 192, 188, 156, 140, 143, 123, 133, 128, 147, 138, 146, 114, 223, 151, 249, 216, 238, 236, 253, 227, 218, 230, 247, 135, 180, 241, 233, 246, 244, 231, 139, 245, 243, 251, 235, 201, 196, 240, 214, 152, 182, 205, 181, 127, 27, 212, 211, 210, 213, 228, 197, 169, 159, 131, 172, 105, 80, 98, 96, 97, 81, 207, 145, 116, 115, 144, 130, 153, 121, 107, 132, 109, 110, 124, 111, 82, 108, 118, 141, 113, 129, 119, 125, 165, 117, 92, 106, 83, 72, 99, 93, 65, 79, 166, 237, 163, 199, 190, 225, 209, 203, 198, 217, 219, 206, 234, 248, 158, 239, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, }` | how common each byte is in typical text, higher for more common, from the memchr crate's default ranking, which is in the public domain |

