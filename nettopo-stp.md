Renders per-VLAN Rapid-PVST spanning-tree diagrams: switches only, root bridge
highlighted, links colored by forwarding (green) vs. blocking (red) port state and
labeled with role/state at each end. Node labels show the bridge MAC and effective
priority (base priority is in `stp.csv`).

## What it needs in the captures

Needs `show spanning-tree` **and** a neighbor-discovery command (`show cdp neighbors
detail` / `show lldp neighbors detail`) in the captures: spanning-tree output alone never
says who is on the other end of a port, so without CDP/LLDP the diagram has nodes and no
links. If the switches are joined by **port-channels**, `show etherchannel summary`
(IOS/IOS-XE) or `show port-channel summary` (NX-OS) is required as well — spanning-tree
names the bundle (`Po1`) while CDP/LLDP name its members (`Gi1/0/1`), and only the bundle
table connects the two. See
[Which commands each subcommand needs](Preparing-Captures#which-commands-each-subcommand-needs).

Each port-channel is drawn as a single link labeled with the bundle name, with the member
interfaces in the link's hover tooltip: spanning-tree treats a bundle as one logical port,
so drawing one line per member would misrepresent it.

Switches that appear only in a neighbor's CDP/LLDP output — no capture of their own — are
included **faded, in italics** and labeled with their name alone, since there is no
bridge data to show for them. They are reached only through ports that are *not*
Edge/PortFast, which is what keeps phones, access points and servers out of a
spanning-tree diagram.

If the root bridge is one of those uncaptured switches, it is highlighted only when an
LLDP chassis address matches the root address exactly. Without a match the run logs a
warning naming the root's MAC and highlights nothing, rather than guessing.

A diagram with several nodes and no links is always reported as a warning. To see why each
individual link was dropped, raise the log level — note that `--log-level` is a global
option, so it goes *before* the subcommand:

```bash
nettopo --log-level DEBUG stp -i ./captures --all
```

## Options

| Option | Values | Default | Meaning |
|---|---|---|---|
| `--vlan` | VLAN id, e.g. `10` | *(none)* | Restrict to a single VLAN's diagram. Mutually exclusive with `--group-mode`. |
| `--group-mode` | `per-vlan`, `strict`, `topology` | `per-vlan` | How to group VLANs that would render identically. `per-vlan`: one diagram per VLAN, no grouping. `strict`: group VLANs whose root, bridge priorities, *and* port roles/states all match. `topology`: group VLANs whose root and port roles/states match, ignoring configured priorities (a looser match than `strict`). Mutually exclusive with `--vlan`. |
| `--all` | flag | off | Write every resulting diagram (one per VLAN, or one per group under `--group-mode`) into `output/stp/`. |

Either `--vlan` or `--all` is required — with neither, there's no single sensible
default to render out of a potentially many-VLAN model, so the command exits with an
error asking you to pick one.

```bash
nettopo stp -i ./captures --vlan 10                       # one diagram, VLAN 10 only
nettopo stp -i ./captures --all                            # one diagram per VLAN
nettopo stp -i ./captures --all --group-mode strict         # grouped by exact match
nettopo stp -i ./captures --all --group-mode topology       # grouped by topology only
```

Filenames: `output/stp/stp_vlan10.drawio` for a single VLAN; for a group, a sorted,
filesystem-safe name listing every VLAN it covers, e.g.
`output/stp/stp_vlans-10_20_30.drawio`.

## What `--group-mode` does, on a real capture set

The [campus example](Example-Gallery) has four VLANs, and VLANs 10, 20 and 99 produce the
identical picture — only VLAN 30 differs. VLAN 99 is the interesting case: its tree
matches 10 and 20 exactly, but nobody configured `core-sw2` as its secondary root, so its
*priorities* differ. That is precisely the line between the two grouping modes:

| Command | Files written into `output/stp/` |
|---|---|
| `nettopo stp -i examples/campus --all` | `stp_vlan10`, `stp_vlan20`, `stp_vlan30`, `stp_vlan99` — four identical-looking diagrams for three identical trees |
| `nettopo stp -i examples/campus --all --group-mode strict` | `stp_vlans-10_20`, `stp_vlan30`, `stp_vlan99` — 99 splits off on its priority |
| `nettopo stp -i examples/campus --all --group-mode topology` | `stp_vlans-10_20_99`, `stp_vlan30` — two diagrams, one per distinct tree |
