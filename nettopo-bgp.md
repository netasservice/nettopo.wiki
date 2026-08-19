Renders the BGP neighbor (session) graph: which routers peer with which, in what AS, and
whether each session is up. Needs only `show ip bgp summary` in the captures;
`show ip interface brief` (or `show interfaces`) is what lets two captured routers be
recognized as the two ends of one session rather than as four separate boxes.

```bash
nettopo bgp -i ./captures
```

There is one diagram for the whole network, at `output/bgp/bgp.drawio` — a fixed
filename, since the command takes no view-specific options. BGP sessions do not partition
into VLANs the way STP and HSRP do, so there is nothing for a `--vlan`/`--all` pair to
select between; a network large enough to want splitting up wants it by AS or by region,
which v1 does not model.

Nodes are labeled with the router's name over its AS number and its BGP router ID
(`RID 10.255.0.1`, read from the summary's `BGP router identifier` header line), links
with the session's state (`Established`, `Idle`, `Active`, …) and colored by session
type — blue for iBGP, purple for eBGP. When both ends of a session were captured and they
disagree about its state, both are shown (`Established / Active`), in device-name order.
A line is left out when its value is unknown, so a device we hold no summary for is
labeled with its name alone.

A peer whose address matches no captured interface keeps a node of its own, drawn faded
and labeled with its address and AS number — never a router ID, since the summary prints
one for the device reporting it and names every far end by address only. `peer_device` in
`bgp.csv` stays empty regardless: resolving a peer IP to a hostname in the *model* is out
of scope for v1 (see
[`PROJECT_SPEC.md` §2](https://github.com/netcraftworks/nettopo/blob/main/PROJECT_SPEC.md)),
so the address matching is a drawing decision only and the CSV stays a faithful record of
what each device reported.

v1 draws the session graph and nothing more — no route tables, policies, communities or
route-reflector modeling. Only the default VRF is read: `show ip bgp summary` covers it,
and every row's `vrf` column is `default`.

See the [Example Gallery](Example-Gallery#nettopo-bgp--who-peers-with-whom-and-where-the-as-boundary-is)
for an iBGP mesh with two eBGP sessions to uncaptured peers.
