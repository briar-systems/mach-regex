[regex](../README.md) / [exec](README.md) / **prefix**

# regex.exec.prefix

finding the next place a match could begin, by a fingerprint scanned a block at a time where the machine allows

Source: [`src/exec/prefix.mach`](../../../src/exec/prefix.mach)

| Functions | |
| :--- | :--- |
| [`skips`](#skips) | whether a search can skip ahead while no thread is alive |
| [`prepare`](#prepare) | pick the scan this machine runs best |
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
| **returns** | whether it has something to skip to |

### prepare

```mach
pub fun prepare(p: *Prog)
```

pick the scan this machine runs best

| Parameter | |
| :--- | :--- |
| `p` | the program, its fingerprint built |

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

