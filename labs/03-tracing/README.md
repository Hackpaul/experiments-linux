[Course](../../README.md) · [Guide](../../GUIDE.md) · [Report](report.md) · [Patches](patches/)

# Lab 3 · Follow one packet

Moderate · 4–6 h

**Goal** · Explain how one request reaches a veth peer on a stock kernel. Reuse Lab 1's guest topology. Leave kernel code unchanged.

1. Predict a short path from a ping request to the peer. Warm the neighbor cache. Choose a quiet baseline and a single stimulus.
2. With ftrace, check available functions or events before selecting a narrow filter. Capture both runs, stop tracing and restore settings. Keep at most 20 annotated lines.
3. Verify three edges against source including one callback. Label each edge observed or inferred. Open exactly one helper whose behavior surprised you.

**Pass** · Distinguish request, reply and background traffic. Repeat in the reverse direction. Explain one missing or unexpected trace entry. Record the filter, commands and kernel revision. No patch required.

<details><summary>Hint</summary>A task filter may hide work in another context. An inlined function may lack an independent trace entry. Check Documentation/trace/ftrace.rst.</details>

**Viva** · Can two adjacent trace lines prove a direct call? What observation would falsify your diagram?

[Next lab](../04-workqueue/README.md)
