Runs every view and every CSV export in one invocation, producing the complete `output/`
tree from
[`PROJECT_SPEC.md` §8](https://github.com/netcraftworks/nettopo/blob/main/PROJECT_SPEC.md#8-rendering-and-export).

```bash
nettopo all -i ./captures -o ./output
```

```
output/
├── csv/          devices, interfaces, neighbors, vlans, stp, hsrp, bgp
├── l2/           l2_full.drawio, l2_full_port-channels.drawio, l2_network-only.drawio
├── stp/          one diagram per VLAN
├── hsrp/         one diagram per VLAN
└── bgp/          bgp.drawio
```

It takes only the [common options](Home#options-common-to-every-command) — no `--vlan`,
`--endpoints`, `--link-mode` or `--group-mode`. `all` is the "everything these captures
support" command, so those choices are made for you:

- **Per-VLAN, always.** The STP view runs as `--group-mode per-vlan`, which never
  collapses two VLANs into one drawing, and both per-VLAN views draw every VLAN they
  found. To collapse VLANs that render identically, run
  [`nettopo stp --group-mode topology`](nettopo-stp) separately.
- **Three L2 diagrams.** The physical view, the same view with port-channels collapsed
  into one link per bundle, and the network-only view (endpoints dropped). The fourth
  combination — `network-only` *and* port-channels — is left out on purpose: dropping
  endpoints already removes what makes a dense L2 diagram unreadable, so it would differ
  from `l2_network-only.drawio` only on the occasional bundle between two network devices.
  Run [`nettopo l2`](nettopo-l2) directly if you want it.
- **A view with no data is skipped, not an error.** Access switches that speak no BGP, or
  routers with no spanning tree, are ordinary input. Each such view logs a `WARNING`
  naming what it skipped, no directory is created for it, and the run still exits `0`.
  Only an unreadable input directory or a failed write makes `all` exit non-zero. A view
  you asked for by name (`nettopo bgp`) still writes its file, empty — being explicit is
  the difference.

Ingestion and parsing — the expensive stages — run **once** for all five outputs, rather
than once per command as running them in sequence would. `all` drives the same views the
individual commands do, not a second implementation of them: every file it writes is
byte-identical to what the corresponding command would have produced.
