[Labs](../../README.md) · [Report](report.md) · [Patches](patches/)

# Lab 1 · Who owns the packet?

Moderate · 5–8 h

**When a veth packet exceeds a configurable length limit, how can the driver drop it safely while another CPU changes the limit?**

The limit applies to all veth pairs and defaults to 256 bytes. At transmit entry, a packet exactly at the limit remains eligible for normal forwarding. Each packet must use one complete setting, even during an update. What happens to packet ownership on each exit, including a retry?

<details>
<summary>Hint 1</summary>

Where does the right to read the packet end?

</details>

<details>
<summary>Hint 2</summary>

Does the protection for the peer pointer also cover the length limit?

</details>
