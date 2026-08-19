Renders per-VLAN HSRP diagrams: which routers offer the VLAN's default gateway, which one
currently answers for it, at what priority, and on which address. Needs only `show standby
brief` in the captures — unlike `stp`, this view draws no physical links, so no
neighbor-discovery command is required (`show version` still helps, by naming each device
from its own capture rather than from its filename).

Each HSRP group is drawn as a **virtual gateway**: a plain rounded box labeled with the
VLAN, the group number and the virtual IP. It is deliberately not given a Cisco icon,
because it is an address rather than a device. Every router running that group links to
it, labeled `Vl10 active/150` — its SVI, HSRP role and priority — with the link colored
green when that router is active for the group and amber when it is the standby. The
active router itself is highlighted with a gold card.

Each router is also labeled with **its own SVI address** in that VLAN, beside the virtual
one, which is what tells you which box a given traceroute hop or ping reply actually is.
That address comes from `show ip interface brief` (or `show interfaces`), not from `show
standby brief` — the brief output names only the active and standby routers, and only by
address, so a member that is merely listening cannot be placed from it at all. Add one of
those two commands to the captures and every member gets its address; without them the
nodes are labeled with their names alone rather than a guess.

One VLAN is one diagram, including when its SVI carries **several groups**: two gateways
load-sharing a VLAN (each active for one group, standby for the other) is one picture with
two virtual gateways in it, not two pictures.

HSRP running on a routed port or a subinterface rather than an SVI is skipped with a
warning naming the interface: diagrams and CSV rows alike are keyed by VLAN, and such a
group has no VLAN to be keyed by.

## Options

| Option | Values | Default | Meaning |
|---|---|---|---|
| `--vlan` | VLAN id, e.g. `10` | *(none)* | Restrict to a single VLAN's diagram. |
| `--all` | flag | off | Write one diagram per VLAN into `output/hsrp/`. |

As with `stp`, either `--vlan` or `--all` is required.

```bash
nettopo hsrp -i ./captures --vlan 10                        # one diagram, VLAN 10 only
nettopo hsrp -i ./captures --all                            # one diagram per VLAN
```

Filenames are `output/hsrp/hsrp_vlan10.drawio`, one per VLAN.

## Why there is no `--group-mode`

Unlike `stp`, this view has no `--group-mode`, and passing one is an error. Grouping means
several VLANs render identically, and two VLANs' HSRP never does: each has its own virtual
IP and its own SVI address on every router, and the virtual IP is the headline fact of the
diagram. A grouped picture would have to drop every VLAN's addresses but one, or stack
three sets of addresses onto the same two boxes. `hsrp.csv` lists every VLAN's detail side
by side when that is what you need.

See the [Example Gallery](Example-Gallery#nettopo-hsrp---vlan-10--who-answers-for-the-default-gateway)
for a two-router gateway pair and a four-member group with two listeners.
