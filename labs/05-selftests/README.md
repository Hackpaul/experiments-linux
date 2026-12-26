[Course](../../README.md) · [Guide](../../GUIDE.md) · [Report](report.md) · [Patches](patches/)

# Lab 5 · Write a networking selftest

Challenging · 6–10 h

**Goal** · Turn a manual veth observation into a repeatable kselftest on stock Linux. Use tools/testing/selftests/net as the starting directory.

1. Find two neighboring tests with namespaces. Compare their prerequisites, exit conventions and cleanup. Pick a behavior involving peer link state or MTU and state the expected transition from source.
2. Write one focused test with setup, positive and negative checks and cleanup. Follow the local runner conventions. Avoid a dependency on your private cutoff.
3. Run the individual test through its normal runner. In a temporary copy invert an expectation to verify failure. Exercise the missing-prerequisite path.

**Pass** · Show pass, intentional failure and skip. Run twice without stale devices or namespaces. Check cleanup on early exit. Include your test patch, runner command and short output. Explain where the runner discovers your file.

<details><summary>Hint</summary>Follow the nearest test from its Makefile entry to its first prerequisite check. Stop once you can describe the runner contract.</details>

**Viva** · How would you distinguish a kernel change from a broken test environment?

[Next lab](../06-independent/README.md)
