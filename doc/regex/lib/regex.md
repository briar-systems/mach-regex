[regex](../README.md) / [lib](README.md) / **regex**

# regex.lib.regex

regular expressions with RE2 syntax, matched in linear time

the public surface of mach-regex, so consumers write `use regex.lib.regex;`
and reach everything through it. the syntax tree, the compiler and the
unicode tables stay reachable by their full paths, regex.syntax,
regex.compile and regex.unicode, for tools that need them.

Source: [`src/lib/regex.mach`](../../../src/lib/regex.mach)

| Forwards | |
| :--- | :--- |
| [`Cache`](#cache), [`Iter`](#iter), [`Match`](#match), [`NONE`](#none), [`Options`](#options), [`Regex`](#regex), [`cache`](#cache-1), [`cache_dnit`](#cache_dnit), [`captures`](#captures), [`compile`](#compile), [`compile_with`](#compile_with), [`dnit`](#dnit), [`error_text`](#error_text), [`find`](#find), [`group_count`](#group_count), [`group_index`](#group_index), [`group_name`](#group_name), [`is_match`](#is_match), [`iter`](#iter-1), [`next`](#next), [`quote`](#quote), [`slot_count`](#slot_count), [`Error`](#error), [`Kind`](#kind) | |

---

## Forwards

### Cache

Forwards [`regex.api.Cache`](../api.md#cache-1).

```mach
pub rec Cache {
    vm:  regex.exec.pikevm.Cache;
    bt:  regex.exec.backtrack.Cache;
    one: regex.exec.onepass.Cache;
    fwd: regex.exec.dfa.Dfa;
    bwd: regex.exec.dfa.Dfa;
}
```

the scratch of searching with one Regex

### Iter

Forwards [`regex.api.Iter`](../api.md#iter).

```mach
pub rec Iter {
    from: usize;
    last: usize;
}
```

where a search for successive matches has reached

### Match

Forwards [`regex.api.Match`](../api.md#match).

```mach
pub rec Match {
    start: usize;
    end:   usize;
}
```

a match's bounds

### NONE

Forwards [`regex.api.NONE`](../api.md#constants).

```mach
pub val NONE: usize = 0xFFFFFFFFFFFFFFFF
```

a capture slot for a group that took no part in the match

### Options

Forwards [`regex.api.Options`](../api.md#options).

```mach
pub rec Options {
    case_insensitive: bool;
    multi_line:       bool;
    dot_all:          bool;
    ungreedy:         bool;
    longest:          bool;
    literal:          bool;
}
```

how a pattern is compiled

### Regex

Forwards [`regex.api.Regex`](../api.md#regex).

```mach
pub rec Regex {
    a:       *std.allocator.Allocator;
    prog:    Prog;
    rev:     Prog;
    names:   Vector[u8];
    offsets: Vector[usize];
    longest: bool;
    onepass: regex.exec.onepass.OnePass;
}
```

a compiled pattern

### cache

Forwards [`regex.api.cache`](../api.md#cache).

```mach
pub fun cache(a: *std.allocator.Allocator, re: *Regex) res[Cache, Error]
```

make the scratch for searching with a Regex

### cache_dnit

Forwards [`regex.api.cache_dnit`](../api.md#cache_dnit).

```mach
pub fun cache_dnit(c: *Cache)
```

release a Cache

### captures

Forwards [`regex.api.captures`](../api.md#captures).

```mach
pub fun captures(re: *Regex, c: *Cache, text: View, from: usize, slots: *usize) bool
```

the leftmost match at or after an offset, with every group's bounds

slots holds slot_count(re) offsets: slot 2n is group n's start and 2n+1 its
end, group 0 being the whole match, and NONE for a group that took no part.

### compile

Forwards [`regex.api.compile`](../api.md#compile).

```mach
pub fun compile(a: *std.allocator.Allocator, pattern: View) res[Regex, Error]
```

compile a pattern with the default options

### compile_with

Forwards [`regex.api.compile_with`](../api.md#compile_with).

```mach
pub fun compile_with(a: *std.allocator.Allocator, pattern: View, o: Options) res[Regex, Error]
```

compile a pattern with options

### dnit

Forwards [`regex.api.dnit`](../api.md#dnit).

```mach
pub fun dnit(re: *Regex)
```

release a Regex

### error_text

Forwards [`regex.api.error_text`](../api.md#error_text).

```mach
pub fun error_text(e: Error) str
```

the message for a compile error

### find

Forwards [`regex.api.find`](../api.md#find).

```mach
pub fun find(re: *Regex, c: *Cache, text: View, from: usize) opt[Match]
```

the leftmost match at or after an offset

### group_count

Forwards [`regex.api.group_count`](../api.md#group_count).

```mach
pub fun group_count(re: *Regex) usize
```

the number of capturing groups, not counting the whole match

### group_index

Forwards [`regex.api.group_index`](../api.md#group_index).

```mach
pub fun group_index(re: *Regex, name: View) opt[usize]
```

the index of a named group

### group_name

Forwards [`regex.api.group_name`](../api.md#group_name).

```mach
pub fun group_name(re: *Regex, index: usize) View
```

a group's name

### is_match

Forwards [`regex.api.is_match`](../api.md#is_match).

```mach
pub fun is_match(re: *Regex, c: *Cache, text: View) bool
```

whether the Regex matches anywhere in a text

### iter

Forwards [`regex.api.iter`](../api.md#iter-1).

```mach
pub fun iter() Iter
```

a search for successive matches from the start of a text

### next

Forwards [`regex.api.next`](../api.md#next).

```mach
pub fun next(re: *Regex, c: *Cache, text: View, it: *Iter) opt[Match]
```

the next match of a successive search, as Go's FindAll gives them

an empty match directly after the previous match is skipped, and after an
empty match the search moves on by one code point.

### quote

Forwards [`regex.api.quote`](../api.md#quote).

```mach
pub fun quote(text: View, out: *Vector[u8]) bool
```

append a text with every metacharacter escaped, so it compiles to a pattern
that matches exactly that text

### slot_count

Forwards [`regex.api.slot_count`](../api.md#slot_count).

```mach
pub fun slot_count(re: *Regex) usize
```

the capture slots a captures call fills, two per group and two for the match

### Error

Forwards [`regex.syntax.Error`](../syntax.md#error).

```mach
pub rec Error {
    kind:   Kind;
    offset: usize;
}
```

a syntax error

### Kind

Forwards [`regex.syntax.Kind`](../syntax.md#kind).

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

