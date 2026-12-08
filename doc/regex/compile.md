[regex](README.md) / **compile**

# regex.compile

compiling a parsed pattern to the byte program every engine runs

the program is the contract between the compiler and the matching engines:
instructions over bytes with explicit successors, code points as utf-8
sequences, and capture slots two per group.

Source: [`src/compile.mach`](../../src/compile.mach)

| Forwards | |
| :--- | :--- |
| [`compile`](#compile), [`MAX_INSTS`](#max_insts), [`reverse`](#reverse), [`Assert`](#assert), [`Inst`](#inst), [`Look`](#look), [`Prog`](#prog), [`Save`](#save), [`Sparse`](#sparse), [`Split`](#split), [`Trans`](#trans), [`dnit`](#dnit), [`size`](#size), [`Seq`](#seq), [`encode`](#encode), [`sequences`](#sequences) | |

---

## Forwards

### compile

Forwards [`regex.compile.compiler.compile`](compile/compiler.md#compile).

```mach
pub fun compile(a: *std.allocator.Allocator, tree: *regex.syntax.Ast) res[Prog, regex.syntax.Error]
```

compile an Ast to a program

### MAX_INSTS

Forwards [`regex.compile.compiler.MAX_INSTS`](compile/compiler.md#constants).

```mach
pub val MAX_INSTS: usize = 1048576
```

the most instructions a program may hold

### reverse

Forwards [`regex.compile.compiler.reverse`](compile/compiler.md#reverse).

```mach
pub fun reverse(a: *std.allocator.Allocator, tree: *regex.syntax.Ast) res[Prog, regex.syntax.Error]
```

compile an Ast to a program that reads the text right to left

it accepts a text reversed exactly when the forward program accepts the text,
so run backward from where a match ends, it finds where the match can begin.
it records no captures and has no prefix.

### Assert

Forwards [`regex.compile.program.Assert`](compile/program.md#assert).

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

### Inst

Forwards [`regex.compile.program.Inst`](compile/program.md#inst).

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

### Look

Forwards [`regex.compile.program.Look`](compile/program.md#look).

```mach
pub rec Look {
    assert: Assert;
    next:   u32;
}
```

test an empty-width assertion

### Prog

Forwards [`regex.compile.program.Prog`](compile/program.md#prog).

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

### Save

Forwards [`regex.compile.program.Save`](compile/program.md#save).

```mach
pub rec Save {
    slot: u32;
    next: u32;
}
```

record the position in a capture slot

### Sparse

Forwards [`regex.compile.program.Sparse`](compile/program.md#sparse).

```mach
pub rec Sparse {
    start: u32;
    len:   u32;
}
```

a run of the program's transitions, sorted and disjoint

### Split

Forwards [`regex.compile.program.Split`](compile/program.md#split).

```mach
pub rec Split {
    x: u32;
    y: u32;
}
```

two ways on, the first preferred

### Trans

Forwards [`regex.compile.program.Trans`](compile/program.md#trans).

```mach
pub rec Trans {
    lo:   u8;
    hi:   u8;
    next: u32;
}
```

a byte range and where a byte in it leads

### dnit

Forwards [`regex.compile.program.dnit`](compile/program.md#dnit).

```mach
pub fun dnit(p: *Prog)
```

release everything a program holds

### size

Forwards [`regex.compile.program.size`](compile/program.md#size).

```mach
pub fun size(p: *Prog) usize
```

the number of instructions

### Seq

Forwards [`regex.compile.utf8.Seq`](compile/utf8.md#seq).

```mach
pub rec Seq {
    len: u32;
    lo:  [4]u8;
    hi:  [4]u8;
}
```

a sequence of byte ranges, one per encoded byte

### encode

Forwards [`regex.compile.utf8.encode`](compile/utf8.md#encode).

```mach
pub fun encode(cp: u32, out: *u8) u32
```

encode a code point into out, which holds 4 bytes, giving its length

### sequences

Forwards [`regex.compile.utf8.sequences`](compile/utf8.md#sequences).

```mach
pub fun sequences(lo: u32, hi: u32, out: *Vector[Seq]) bool
```

append the sequences of a code point range, in order

