[Labs](../../README.md) · [Report](report.md) · [Patches](patches/)

# Lab 4 · Stop a worker safely

Challenging · 6–9 h

**Can the counter from Lab 2 advance periodically using delayed work and still unload safely at any moment?**

The interval must be positive. Readers must see a valid count. What guarantees that no callback can access released state if unloading begins before the first tick or during a tick?

<details>
<summary>Hint 1</summary>

Can a running callback arrange another invocation?

</details>

<details>
<summary>Hint 2</summary>

What resource might a callback need while teardown waits for it?

</details>
