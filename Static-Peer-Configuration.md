# Static Peer Configuration

Static peers are manually specified to ensure stable, persistent connections without relying on peer discovery — especially critical under CGNAT conditions.

---

## Internal Peers (Windows ↔ WSL)

### WSL Node → Windows Node

```
enode://<WINDOWS_ENODE>@YOUR_LAN_IP:WINDOWS_PORT
```

### Windows Node → WSL Node

```
enode://<WSL_ENODE>@YOUR_LAN_IP:WSL_PORT
```

> **How to obtain enode:** Run `admin.nodeInfo.enode` in the node console of each respective node, then substitute the value above.
>
> **How to find YOUR_LAN_IP:** Run `ipconfig` on Windows → look for **IPv4 Address** under your active network adapter.

---

## Official DAC Testnet Nodes

The following are the DAC authority nodes used as primary external peers. Official enodes are publicly available at: [https://enodes.dachain.tech/testnet/](https://enodes.dachain.tech/testnet/)

| # | IP Address       | Role           |
|---|------------------|----------------|
| 1 | 157.173.127.30   | Authority Node |
| 2 | 157.173.127.21   | Authority Node |
| 3 | 157.173.127.31   | Authority Node |

---

## Configuration File

Add the following to your `static-nodes.json` in each node's datadir:

```json
[
  "enode://<WINDOWS_ENODE>@YOUR_LAN_IP:WINDOWS_PORT",
  "enode://<WSL_ENODE>@YOUR_LAN_IP:WSL_PORT",
  "enode://<OFFICIAL_ENODE_1>@157.173.127.30:30303",
  "enode://<OFFICIAL_ENODE_2>@157.173.127.21:30303",
  "enode://<OFFICIAL_ENODE_3>@157.173.127.31:30303"
]
```

> Replace each `<..._ENODE>` with the actual enode public key obtained from each node via `admin.nodeInfo.enode`.
> Replace `YOUR_LAN_IP`, `WINDOWS_PORT`, and `WSL_PORT` with your actual values.

---

## Notes

- Internal peers use the **Windows host LAN IP** for both nodes — WSL routes through the host, so both share the same external-facing IP.
- Each node must use a **unique port** — no two nodes can share the same port on the same machine.
- Official node ports may vary — verify against the latest DAC testnet documentation.
- Static peers take priority over dynamic peer discovery.
