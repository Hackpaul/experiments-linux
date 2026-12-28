[Labs](../../README.md) · [Report](report.md) · [Patches](patches/)

# Lab 2 · Build a loadable counter

Easy · 3–5 h

**Can a loadable module expose a read-only counter whose initial value is chosen at load time?**

The counter defaults to zero. Invalid input must leave no live module state. What should a fresh load observe after unloading an instance that started at seven?

<details>
<summary>Hint 1</summary>

When does a module parameter become visible to the initializer?

</details>

<details>
<summary>Hint 2</summary>

Which state belongs to one lifetime of the module?

</details>
