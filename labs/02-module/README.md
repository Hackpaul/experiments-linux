[Course](../../README.md) · [Guide](../../GUIDE.md) · [Report](report.md) · [Patches](patches/)

# Lab 2 · Build a loadable counter

Easy · 3–5 h

**Goal** · Separate a module's lifetime from the built-in veth driver. Build a small external module called labpulse in a separate source directory.

1. Check CONFIG_MODULES and that the guest matches the build tree. Read Documentation/kbuild/modules.rst. Treat the module loader as a service.
2. Register an unsigned starting count at load time. Expose a read-only count. Log one initialization and one exit message. No timer yet.
3. Predict behavior for missing, valid and malformed arguments. Now trace one parameter declaration to its type handler. Stop before the general sysfs implementation.

**Pass** · Load with default and 7, check the value, reject malformed input and verify no residue after a failed load. Repeat ten load/unload cycles in the guest. Include the build file, source patch and evidence.

<details><summary>Hint</summary>Compare modinfo with the live parameter directory. Which exists before loading? Check the output tree for generated headers.</details>

**Viva** · When can initialization code be discarded? What changes if this module is built in?

[Next lab](../03-tracing/README.md)
