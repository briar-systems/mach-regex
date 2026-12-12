[regex](../README.md) / [syntax](README.md) / **errors**

# regex.syntax.errors

why a pattern is not a regular expression

every error names its kind and the byte offset in the pattern where the
offending text begins. the kinds follow the errors RE2 and Go's
regexp/syntax report, with memory and duplicate names as their own kinds.

Source: [`src/syntax/errors.mach`](../../../src/syntax/errors.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Kind`](#kind) | `tag` | the kind of a syntax error |
| [`Error`](#error) | `rec` | a syntax error |

| Functions | |
| :--- | :--- |
| [`text`](#text) | the message for an error kind |

---

## Types

### Kind

```mach
pub tag Kind: u8 {
    missing_bracket;
    missing_paren;
    unexpected_paren;
    trailing_backslash;
    invalid_escape;
    missing_repeat_argument;
    invalid_repeat_op;
    invalid_repeat_size;
    invalid_char_class;
    invalid_char_range;
    invalid_named_capture;
    duplicate_capture_name;
    invalid_perl_op;
    invalid_utf8;
    nesting_depth;
    large;
    memory;
}
```

the kind of a syntax error

| Case | Payload | |
| :--- | :--- | :--- |
| `missing_bracket` |  | a [ is never closed |
| `missing_paren` |  | a ( is never closed |
| `unexpected_paren` |  | a ) closes no group |
| `trailing_backslash` |  | the pattern ends in a lone backslash |
| `invalid_escape` |  | a backslash escape RE2 does not define |
| `missing_repeat_argument` |  | a repetition operator follows nothing |
| `invalid_repeat_op` |  | a repetition operator follows another |
| `invalid_repeat_size` |  | a bound is over 1000 or the minimum exceeds the maximum |
| `invalid_char_class` |  | a \\p escape with no name or an unclosed brace |
| `invalid_char_range` |  | a range whose end precedes its start, or an unknown class name |
| `invalid_named_capture` |  | a group name that is empty or not a word |
| `duplicate_capture_name` |  | two groups share a name |
| `invalid_perl_op` |  | a (? construct RE2 does not define |
| `invalid_utf8` |  | the pattern is not valid utf-8 |
| `nesting_depth` |  | groups nest more than 1000 deep |
| `large` |  | the compiled program would be too large |
| `memory` |  | the allocator refused while parsing or compiling |

### Error

```mach
pub rec Error {
    kind:   Kind;
    offset: usize;
}
```

a syntax error

| Field | Type | |
| :--- | :--- | :--- |
| `kind` | `Kind` | what is wrong |
| `offset` | `usize` | the byte offset in the pattern where it begins |

## Functions

### text

```mach
pub fun text(k: Kind) str
```

the message for an error kind

| Parameter | |
| :--- | :--- |
| `k` | the kind |
| **returns** | a lowercase description, as RE2 words it |

