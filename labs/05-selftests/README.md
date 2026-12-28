[Labs](../../README.md) · [Report](report.md) · [Patches](patches/)

# Lab 5 · Write a networking selftest

Challenging · 6–10 h

**Can a Linux networking selftest detect a regression in one veth peer behavior?**

Choose link state or MTU. The test must distinguish a genuine failure from a missing prerequisite, leave no devices or namespaces behind on any exit, and work on consecutive runs. What evidence would convince you that it can actually fail?

<details>
<summary>Hint 1</summary>

Which observation would contradict the behavior you expect?

</details>

<details>
<summary>Hint 2</summary>

What remains if setup stops halfway through?

</details>
