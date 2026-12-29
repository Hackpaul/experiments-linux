[Course](../../README.md) · [Guide](../../GUIDE.md) · [Report](report.md) · [Patches](patches/)

# Lab 6 · Investigate an unfamiliar driver

Independent · 8–14 h

**Goal** · Investigate a second virtual network driver independently. Choose dummy or another locally available software driver you have never studied. Stay within one observable behavior.

**Brief** · What does a successful transmit mean for this device, and how can a user observe it? Compare with veth. Predict a difference before reading either implementation. Select your own entry point, tracing method and controls. Work in the guest.

**Scope** · Limit the investigation to one callback, one statistics path and one test. After 90 minutes, record what remains unknown and narrow the question if needed. Use source, history, docs and tools independently.

**Pass** · Provide a clean baseline, two contrasting cases, one falsifiable prediction, a source-backed ownership argument and a reproducible local test patch or documentation improvement. Explain one alternative interpretation you ruled out. Verify from a fresh guest. No upstream submission required.

**Viva** · Explain your result in five minutes without notes. Then identify the first three steps you would take on a third driver. Ask for review only after writing the report.

[Return to progress](../../README.md)
