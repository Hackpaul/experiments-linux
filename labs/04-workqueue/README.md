[Course](../../README.md) · [Guide](../../GUIDE.md) · [Report](report.md) · [Patches](patches/)

# Lab 4 · Stop a worker safely

Challenging · 6–9 h

**Goal** · Extend labpulse from Lab 2 with a periodic counter that can be unloaded safely.

1. Define the lifetime of one dynamically allocated state object. Include the pending callback, read-only count and owner in a diagram. Identify which contexts can sleep.
2. Use delayed work to increment the count at a configurable nonzero interval fixed at load. Reject unreasonable values. Document how readers observe the count.
3. Design shutdown before implementing startup. Explain how a pending callback and a running callback differ. Trace only the cancellation contract in the workqueue documentation and source.

**Pass** · Demonstrate progress, an invalid interval, unloading before the first tick and unloading after several ticks. Repeat 20 cycles with bounded observation. Show that no callback can outlive its state using a timeline and source references. Include error-path cleanup and report any warnings.

<details><summary>Hint</summary>Consider a callback about to schedule its successor just as teardown starts. What could a synchronous wait itself be waiting for?</details>

**Viva** · Which operation establishes that releasing memory is safe? Could a lock held by teardown prevent progress?

[Next lab](../05-selftests/README.md)
