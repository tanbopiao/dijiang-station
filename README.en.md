# Dijiang Station (地机驿站)

> **Naming as Seed**: this repository grew out of Daotong naming — the name carries the mapping of "naming → logical ontology → architecture → operators", and the architecture grows out of the name.
> Full essay: "[Naming as Seed: A Software Growth Paradigm Grown from the Daotong](https://www.huodouai.com/whitepaper/naming-as-seed-article-20261128.html)" · Repository panorama: [Open-Source Window](https://www.huodouai.com/whitepaper/opensource-window-20261128.html)

[中文](README.md) | English

> **Naming as seed**: Diji (地机) means "the mechanism of the earth" — bearing load without showing off; Yizhan (驿站) means "relay station" — stopping over and passing on.
> One-line architecture: **catch, store, and forward messages reliably between nodes — receipt on arrival, ledger in transit, seal on delivery.**

## Naming-to-Architecture Mapping

| Name | Logical ontology | Architecture component | Operator code |
|---|---|---|---|
| **Diji** (earth mechanism) | The fixed duty of a bearing node: receive, store, forward — nothing more | `Station` (station node, holds the local ledger) | `Station.receive / forward` |
| **Yizhan** (relay stop) | Relay and parking of messages: register on arrival, write off on departure | `Waybill` (waybill: message + credential) | `Waybill.seal / settle` |
| **Hop-by-hop forwarding** | Advance hop by hop: every hop leaves a trace, breakpoints are resumable | `route` (hop-by-hop routing table) | `Station.tick` (advance one step) |
| **Yizhao** (waybill seal) | Proof of delivery: content fingerprints chained hop by hop | `ledger` (hash-chained ledger) | `verify_ledger` |

## Design Rules

1. **Receipt on arrival**: a message is sealed (content hash) the moment it enters a station; no credential, no acceptance.
2. **Ledger in transit**: every hop appends to the ledger, chained by hash to the previous link — tampering shows itself.
3. **Seal on delivery**: after the terminal station signs off, the waybill is written off; duplicate deliveries are idempotently rejected.
4. **Resumable from breakpoints**: after a station crashes and restarts, it resumes from waybills not yet written off — completed hops are never re-walked.

## Quick Start

```python
from dijiang_station import Station, Waybill, send

a = Station("函谷驿")   # origin station (Hangug relay)
b = Station("陈仓驿")   # middle station (Chencang relay)
c = Station("陇西驿")   # terminal station (Longxi relay)
a.route = [b, c]

wb = send(a, Waybill("军报", "腊月初三，匈奴渡河"))
a.tick()   # → b
b.tick()   # → c (terminal signs off and writes off)

print(wb.settled)          # True
```

## Self-Test and Regression

```bash
python3 selftest.py
```

Covers: sealed credentials, hop-by-hop forwarding, terminal write-off, idempotent rejection, breakpoint resumption, ledger chain verification, tamper detection, plus the "military dispatch across three relays" regression case.

## License

Apache-2.0 — see [LICENSE](LICENSE).

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">ModelScope · Works page</a></p>
<!-- PORTAL:END -->
