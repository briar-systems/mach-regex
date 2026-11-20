[regex](../README.md) / [exec](README.md) / **prefix**

# regex.exec.prefix

finding the next place a match could begin

a search with no thread alive can skip ahead. when every match begins with
the same literal bytes, it scans for the rarest of them sixteen bytes at a
time and checks the rest around it. when every match begins with one of at
most sixteen bytes, it compares sixteen bytes at a time with each of them.

Source: [`src/exec/prefix.mach`](../../../src/exec/prefix.mach)

| Functions | |
| :--- | :--- |
| [`skips`](#skips) | whether a search can skip ahead while no thread is alive |
| [`candidate`](#candidate) | find the next position at or after from where a match could begin |

---

## Functions

### skips

```mach
pub fun skips(p: *Prog) bool
```

whether a search can skip ahead while no thread is alive

| Parameter | |
| :--- | :--- |
| `p` | the program |
| **returns** | whether it has a required prefix or a small set of first bytes |

### candidate

```mach
pub fun candidate(p: *Prog, text: View, from: usize, at: *usize) bool
```

find the next position at or after from where a match could begin

| Parameter | |
| :--- | :--- |
| `p` | a program that skips |
| `text` | the text |
| `from` | where to look from |
| `at` | where a match could begin, when there is such a place |
| **returns** | whether there is one |

