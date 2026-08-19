Gathers the captures from the devices themselves, over SSH, so the other commands have
something to read. Requires the optional extra: `pip install 'nettopo[collect]'`.

```bash
nettopo collect --inventory devices.txt
```

It asks for the credentials, works through the inventory one device at a time, and writes
one capture file per device into `~/configs`. Then `nettopo all` turns those into diagrams.

| Option | Values | Default | Meaning |
|---|---|---|---|
| `-I`, `--inventory` | file path | *(required)* | The devices to collect from. See [Inventory](#inventory) below. |
| `-o`, `--output` | directory path | `~/configs` | Where the capture files go — the same directory the other commands read by default. |
| `--report` | file path or `-` | `nettopo-collect-report.csv` | Where the run report goes, relative to the directory you ran the command from. `-` writes it to stdout. |
| `-u`, `--user` | username | *(prompted)* | SSH username. There is deliberately no password option; see [Credentials](#credentials). |
| `--port` | port number | `22` | SSH port. |
| `--timeout` | seconds | `30` | Wait for the connection, banner and authentication. |
| `--command-timeout` | seconds | `120` | Wait for one command's output. Raise it for a large `show interfaces` on a busy chassis. |
| `--host-key-checking` | `strict`, `none` | `strict` | Whether a device's SSH host key must already be known. See [Host keys](#host-keys). |

## Inventory

A flat list of devices, each named by hostname or IP. One device per line:

```
# devices.txt
sw-core
rtr-edge
172.12.25.21          # the access stack's management address
sw-access-01
```

Or the same list as YAML, if `.yaml`/`.yml` suits your tooling better:

```yaml
- sw-core
- rtr-edge
- 172.12.25.21
- sw-access-01
```

That is the whole format. There are no groups, no per-device variables and no credentials
in it — which is exactly why it needs no encryption, and why it is not an Ansible
inventory even though it looks like the simplest kind of one. A `- sw-core: {ansible_host: ...}`
mapping is refused with a message saying so rather than silently ignored.

## Credentials

Username, password and enable password are asked for on the terminal at the start of the
run, held in memory for that run, and **never written anywhere** — no vault, no credential
file, no cache.

There is no `--password` and no `--enable-password` option, and this is a deliberate
omission rather than a gap: anything on the command line is visible to every user on the
host through `ps`. For the same reason `collect` refuses to run without a terminal instead
of letting `getpass` fall back to an echoing prompt.

**Enable.** The prompt for the enable password says it may be left empty. Per device: one
that logs straight into privileged mode is left alone, one that asks for enable gets it,
and one that asks for it when you gave no enable password is **skipped** — reported and
recorded in the report, with the run continuing to the next device. That way a network
where only some devices need enable takes one run, not two.

## What it sends, and what it does not

Collection is read-only. Every command is matched against `^show ` immediately before it is
written to the session, so a future edit to the command tables cannot ship a `clear counters`
by accident. The commands are a fixed list of literals; nothing from the inventory or from
a device's own output is ever built into a command.

| Platform | Commands |
|---|---|
| IOS / IOS-XE | `show version`, `show cdp neighbors detail`, `show lldp neighbors detail`, `show ip interface brief`, `show interfaces`, `show vlan brief`, `show spanning-tree`, `show standby brief`, `show etherchannel summary`, `show ip bgp summary` |
| NX-OS | the same, except `show port-channel summary` replaces `show etherchannel summary`, and `show standby brief` is dropped |

The platform is detected from each device's own `show version`, which is sent first — so a
mixed IOS/NX-OS network needs no flags and no separate runs. NX-OS drops `show standby brief`
because it spells that command `show hsrp brief`, for which nettopo has no parser; collecting
it would only add a section nothing reads.

A command the device rejects (`% Invalid input`, `% BGP not active`) is skipped and the
device carries on. A switch with no BGP configured is a healthy device answering correctly,
not a failed run. The report's `commands` column shows how many sections each device
actually yielded, so a thin capture is visible rather than silent.

> **One honest caveat.** netmiko sends `terminal length 0` and `terminal width 511` when it
> establishes the session, and `exit` when it closes it. Those are not `show` commands.
> They are session-local, change no configuration and no counters, and disabling paging is
> unavoidable for CLI scraping — but "only `show` commands are sent" would not be strictly
> true without saying so. No netmiko write API (`send_config_set`, `save_config`) is ever
> called.

## When something goes wrong

Collection is **serial**, one device at a time, and **stops at the first error** — an
unreachable device, a timeout, a rejected password, a rejected enable secret. Whatever went
wrong is reported along with the device it happened on, the captures already collected stay
on disk, the report is written, and the command exits `1`.

The one exception is the missing-enable case above, which is skipped rather than fatal.

Stopping is what bounds the damage of a mistyped password to **one** failed authentication
attempt. One wrong password against two hundred devices is an account lockout, and on a
TACACS-backed network that locks you out of everything, not just nettopo. It is also why
collection is not parallel: with five workers in flight, five devices would present the bad
password before the first rejection came back. nettopo never retries an authentication and
never re-prompts mid-run, for the same reason.

The trade is real and worth knowing about: one decommissioned device left in the inventory
will stop every run until you take it out.

## The run report

Every run writes a CSV to the directory you ran it from — `nettopo-collect-report.csv` unless
`--report` says otherwise. It has one row per **inventory entry**, so a device that was never
reached is as visible as one that was collected, and it is written even when the run failed
outright.

| Column | Meaning |
|---|---|
| `target` | The entry exactly as it appears in the inventory. |
| `hostname` | The name the device reported. Empty if it never answered. |
| `status` | `ok`; `duplicate-hostname`; `no-enable` (skipped, run continued); `failed` (this device stopped the run); `skipped` (never contacted, because an earlier device stopped the run). |
| `platform` | The detected platform, `cisco_ios` or `cisco_nxos`. |
| `commands` | How many command sections the device actually yielded. |
| `capture_file` | Where its capture was written. |
| `detail` | Why it failed, or which device it shares a hostname with. |

## Duplicate hostnames

Capture files are named after the device's own hostname — from its `show version`, falling
back to its prompt — rather than the inventory entry, which is why an inventory of bare IPs
still produces `sw-core.txt`. That is the same name the model will use, so the file is named
after the node the diagram will draw. When two devices report the same
name (both still called `switch`, say), **both** files are suffixed with their inventory
entry — `switch_10.0.0.11.txt` and `switch_10.0.0.12.txt` — so neither overwrites the other
and neither keeps the clean name by the accident of being collected first.

> **This does not make the diagram right.** nettopo's model is keyed by hostname, so a later
> `nettopo all` will still merge two identically-named devices into a single node carrying
> both of their links. Distinct filenames cannot prevent that; only distinct hostnames can.
> `collect` warns loudly and marks both rows `duplicate-hostname` precisely because at
> collection time it can see what the model never will — that these are two different boxes
> at two different addresses.

## Host keys

`collect` defaults to **strict** host key checking: a device's SSH host key must already be
in your `known_hosts`. netmiko's own default is to accept an unknown key silently, which is
not a reasonable default for a tool whose purpose is typing device credentials into a
socket — a machine impersonating a switch at first contact collects a working login and an
enable secret in one exchange.

The cost is a first run against devices you have never reached from this host. Populate
`known_hosts` deliberately:

```bash
ssh-keyscan -H sw-core rtr-edge 172.12.25.21 >> ~/.ssh/known_hosts
```

`--host-key-checking none` accepts any key and warns on every invocation. Labs only.
