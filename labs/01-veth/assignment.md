[Course](../../README.md) / [Lab 1](README.md)

# Lab 1 · Who owns the packet?

Allow two or three sessions. Work in a disposable vng guest. Keep the guest isolated from real traffic. The policy affects every veth pair in that kernel.

## Before coding · 20 minutes

Start with your pending change in drivers/net/veth.c. The first experiment added accounting and a hardcoded cutoff. Your staged edit introduced a writable uint called rate_limit with a default of 256. This value measures bytes per packet. What would a rate per second require that this experiment never measures?

Keep the existing checkout intact. Read the three views from the Linux source root.

```sh
git status --short
git diff --cached -- drivers/net/veth.c
git show HEAD -- drivers/net/veth.c include/linux/netdevice.h
rg -n 'veth_xmit|veth_forward_skb|ndo_start_xmit|rate_limit' drivers/net/veth.c
```

For the observed history, HEAD is your first experiment and HEAD^ is the clean kernel. Verify this with git log before choosing a base. Build your fresh patch against the clean revision in a separate worktree. Include everything the patch requires. Your reader will have no prior experiment installed.

**First checkpoint** · Start at the final packet-length log and walk backward. Mark the last line on each path where you can justify reading the packet. Stop here until you can explain one path aloud. Avoid running the old experiment while ownership is unresolved.

## Part A · Draw the exits

Read only the transmit callback and the nearest forwarding helper. Use the clean implementation as your reference. Treat the rest of the network stack as a service with a return contract. Open one more function only when you cannot justify a row.

Copy this table to your report. Split a row if two return values imply different ownership.

| Path | Who owns the skb on exit? | What may still be read? | Return to caller | Evidence |
|---|---|---|---|---|
| Missing peer or malformed packet | | | | |
| Intentional drop | | | | |
| Forwarding succeeds | | | | |
| Forwarding fails or requests retry | | | | |

Compare this with xv6 E1000. When a descriptor changes hands, what tells you the previous owner may reuse it? Find the corresponding evidence here. A successful transmit return alone does not prove peer delivery.

## Part B · Specify the smallest change

Write five predictions before editing.

- Use one driver-wide unsigned byte limit, default 256. Choose a name with units. Preserve the current experiment's strict greater-than comparison at transmit entry.
- Allow privileged runtime updates. Use the parameter interface to reject malformed input. Document the behavior at zero.
- Make one consistent decision per packet. A simultaneous change may yield either complete setting. The packet path must remain non-sleeping.
- Leave the ordinary forwarding, retry and error behavior intact. Preserve the stock statistics interfaces. Explain how a deliberate drop is accounted for and what the sender sees.
- Keep the change local to veth. Avoid per-packet printing. You may discard the first experiment's generic net_device field. Use existing observations wherever sufficient.

First make the fixed policy understandable on paper. Then expose the writer. Find the actual uint setter in kernel/params.c and its declaration machinery in include/linux/moduleparam.h. Write down which code executes during a sysfs write and which executes per packet. Identify both sides of every shared access. Explain why your synchronization choice works on both sides and what the existing RCU section protects. Do not assume a lock is required just because xv6 used one.

## Part C · Build a repeatable test

Use your usual out-of-tree build and vng workflow. Record the base, config, kernel release and boot command. Check that the guest is running your build. With CONFIG_VETH=y the driver is built in. Look under /sys/module/veth/parameters in the guest.

Run the following as root **inside a fresh guest only**. It creates two separate network stacks so traffic has to cross the pair. Requires iproute2, ping and namespace support. Check that left and right are unused first.

```sh
ip netns add left
ip netns add right
ip link add vl type veth peer name vr
ip link set vl netns left
ip link set vr netns right
ip -n left addr add 192.0.2.1/24 dev vl
ip -n right addr add 192.0.2.2/24 dev vr
ip -n left link set vl up
ip -n right link set vr up
ip netns exec left ping -4 -c 2 -W 1 -s 32 192.0.2.2
ip -n left -s link show vl
ip -n right -s link show vr
```

Run a clean baseline first. Warm up neighbor discovery. Keep the MTU unchanged and use small unfragmented IPv4 probes. Record counter deltas on both sides. A reply crosses the pair again. Account for ARP and unrelated traffic before interpreting totals.

| Test | Required evidence |
|---|---|
| Clean guest | Small and large probes both reach the peer |
| Default | Show parameter value and predict outcomes before sending |
| Boundary | Derive payloads for entry lengths 255, 256 and 257. Verify lengths independently. Expect pass, pass, drop on the request path |
| Live update | Same probe changes outcome after changing the limit and changes back after restoration |
| Invalid write | Record error and confirm the previous value survives |
| Shared scope | Predict and check a second pair with distinct names and addresses |
| Concurrent changes | Alternate two valid settings for a bounded run while probing. Test one always-small, one intermediate and one always-large size. Restore the default and confirm stable behavior |

For concurrent tests use bounds comfortably above ARP size. Collect peer observations and kernel messages. Separate ordinary packet loss from policy outcomes. A quiet log cannot prove race freedom. Include a source-based argument. Stop background jobs before cleanup. Remove the test namespaces and discard the guest.

```sh
ip netns del left
ip netns del right
```

## Hints · open one at a time

<details><summary>1 · I cannot find callers</summary>

Look for the operation table that stores the callback. Search for the field name when the function name stops producing callers. Mark one indirect edge and stop.
</details>

<details><summary>2 · My boundary is wrong</summary>

What does ping count in its size argument? Draw the headers through Ethernet. Which are present at your observation point? Compare with a peer capture or a bounded trace. Avoid assuming all packet representations have identical lengths.
</details>

<details><summary>3 · I am stuck on synchronization</summary>

Draw two columns for the parameter writer and transmit reader. Circle protection that both actually participate in. Which guarantees involve the peer pointer and which involve the integer? Consult Documentation/dev-tools/lkmm/docs/access-marking.txt if available.
</details>

<details><summary>4 · I see no replies</summary>

Check the clean guest, link state, neighbor table and request arrival in that order. Distinguish a missing request from a missing reply. Change one variable at a time.
</details>

## Hand-in · 100 points

- 25 for ownership table with source references and all exits justified.
- 25 for the scoped policy, build and concurrency argument.
- 30 for reproducible boundary, update and concurrent test evidence.
- 10 for a fresh patch that applies to the documented clean base.
- 10 for explaining a wrong prediction and answering the viva without notes.

Unresolved packet lifetime, a missing writer argument or an untested build means the lab stays in progress. Keep an experimental policy local.

**Viva** · Why can a packet be processed without being delivered? What could break if the threshold became a pair of related values? Where would you start if the same policy had to be per device?

[Continue to Lab 2](../02-module/README.md)
