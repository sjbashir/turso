# Turso Blocking Checkpoint Sibling Read Specification

TLA+ specification for how a B-tree balance reads its sibling pages during a
blocking MVCC checkpoint. It shows that the balance always gets its siblings, so
that the checkpoint cannot loop forever. It also has the code before the fix as a
configuration. The specification itself (`CheckpointSiblings.tla`) is the primary
documentation — generate the PDF for a typeset version.

## Quick Start

```bash
# Print the behavior that froze the checkpoint before the fix (a few seconds)
make reproduce

# Check the configurations in which the checkpoint cannot freeze
make check

# Generate PDF
make CheckpointSiblings.pdf
```

## Configurations

| File | Question | Result |
|---|---|---|
| `BeforeFix.cfg` | Did the checkpoint always continue before the fix? | No. TLC prints the freeze. |
| `CurrentCode.cfg` | Can it freeze now that the waiter steps I/O for an explicit yield? | No |
| `KeepSiblings.cfg` | Can it freeze if, as a different fix, the balance keeps the siblings that it has read? | No |

These configurations describe the code before the fix:

| File | Question | Result |
|---|---|---|
| `Permanent.cfg` | Can a frozen checkpoint continue later? | No |
| `InOrder.cfg` | Can it freeze if I/O completes in the order of submission? | No |
| `AfterAllocation.cfg` | Can it freeze if a page allocation came just before the balance? | No |

The test `mvcc::checkpoint_sibling_reads` in `tests/integration/` makes the
same order of I/O happen in `turso_core`.
