[regex](../../README.md) / [exec](../README.md) / [prefix](README.md) / **vector**

# regex.exec.prefix.vector

vector fingerprint scans: each skips whole blocks no position of which fits, the scalar check does the rest

Source: [`src/exec/prefix/vector.mach`](../../../../src/exec/prefix/vector.mach)

| Functions | |
| :--- | :--- |
| [`lanes`](#lanes) | how many bytes a scan takes at a time on this machine |
| [`skip`](#skip) | skip whole blocks no position of which fits a fingerprint |

---

## Functions

### lanes

```mach
pub fun lanes() u32
```

how many bytes a scan takes at a time on this machine

| Parameter | |
| :--- | :--- |
| **returns** | 32 with avx2, 16 with ssse3, else 0 |

### skip

```mach
pub fun skip(f: *Fingerprint, data: *u8, len: usize, from: usize) usize
```

skip whole blocks no position of which fits a fingerprint

| Parameter | |
| :--- | :--- |
| `f` | the fingerprint, scanned in blocks of f.lanes |
| `data` | the text's bytes |
| `len` | the text's length |
| `from` | where to begin |
| **returns** | from, or a later position with no fitting one before it |

