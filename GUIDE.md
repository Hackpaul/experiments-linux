# Working method

Use a disposable vng guest for kernel experiments. Keep a known-good build and use a clean base for each independent change. Labs 2 and 4 share a module. Labs 3, 5 and 6 use an unmodified kernel baseline. Times are estimates of active work.

## How to read unfamiliar code

1. Predict a visible outcome. Write the smallest command that would prove you wrong.
2. Find the entry point with rg or cscope. For a callback, search its registration field. Sketch only three edges.
3. Label each edge with the object passed, who owns it, execution context and return contract. Leave helper internals closed until one label needs evidence.
4. Check one prediction with a trace or isolated test. Record a mismatch before changing code. If stuck, shrink the test to the last known-good observation.
5. Read one adjacent implementation and one relevant in-tree document. Check the revision before trusting line numbers.

## Reduce assistance

For Labs 1–2, attempt the task before opening hints. In 3–4, bring a sketch and a failed prediction before asking for a conceptual hint. In 5, use documentation, history and neighboring tests independently until review. In 6, work without AI through the first complete report. Record any help honestly. A useful question names the observation, expected outcome and two possible causes.

## Publish evidence

- Keep a new experiment on its own local branch. Commit only the intended files. Check git diff --cached before committing. An empty git diff can mean the changes are staged.
- Export committed work from the source repository with git format-patch -o /absolute/path/to/this/lab/patches BASE..HEAD after replacing BASE with the verified starting revision. For standalone modules use a small separate Git repository. State dependencies and patch order.
- Inspect the result for private information. Check kernel patches with scripts/checkpatch.pl and verify application against a separate clean checkout. Keep experimental patches here unless a maintainer asks for them.
- Fill report.md, add short sanitized evidence under the lab directory and update the root progress table manually. Keep kernel builds and full traces out of Git. A tracing-only lab can say no patch required.
- Mark complete when the listed checks pass and you can defend the viva without notes. For a skipped test explain what prevented it. Keep unresolved requirements visible.

[Course](README.md)
