# Device Tracker

The Device Tracker answers one question: **where is this device, right now, and where has it been?**
You give it a MAC address, an IP address, a hostname or a user; it answers with the device's
identity, its current attachment point (switch port or access point), its IP addresses and a
history, and every fact says how old it is and how Seshat learned it.

It is **read-only toward the network**. Nothing in the Device Tracker writes to a device (see
[the read-only guarantee](#the-read-only-guarantee)).

The wire contract with the Device Tracker portal is [`schema/tracker.md`](schema/tracker.md); the
collector and sighting file format is part of the vendor pack format.

## How location is determined

Two kinds of source feed the same store.

**Polling** (`source` = `poll-fdb`, `poll-arp`, `poll-wireless`, `poll-subscriber`). For every device you enable,
Seshat reads the tables below with SNMP GET and GETBULK, using the collectors of the vendor pack
that matches the device:

| Table | Learns | Collector |
|---|---|---|
| `dot1dTpFdbTable`, `dot1dBasePortTable` (BRIDGE-MIB) | MAC to bridge port to ifIndex | `bridge-fdb` |
| `dot1qTpFdbTable`, `dot1qVlanCurrentTable` (Q-BRIDGE-MIB) | MAC to port, with the VLAN | `qbridge-fdb` |
| `vtpVlanTable` plus BRIDGE-MIB per VLAN (Cisco) | the same, one bridge instance per VLAN | `cisco-bridge-fdb-per-vlan` |
| `ipNetToPhysicalTable`, `ipNetToMediaTable` (IP-MIB) | IP to MAC, per VRF | `arp-ip-net-to-physical`, `arp-ip-net-to-media` |
| `ifTable`, `ifXTable` (IF-MIB) | port names, descriptions (`ifAlias` becomes the inventory trace), status | `interfaces` |
| LLDP-MIB, CISCO-CDP-MIB | neighbours, for uplink exclusion | `lldp-neighbors`, `cisco-cdp-neighbors` |
| controller client tables | client to AP, SSID, band, channel, signal, user | `cisco-aireos-clients`, `cisco-c9800-clients`, `aruba-wlan-stations`, `ruckus-zd-stations` |
| `docsIfCmtsCmStatusTable` (DOCS-IF-MIB), HUAWEI-XPON-MIB ONT tables | cable modem or ONT to circuit, IP | `docsis-cmts-modems`, `huawei-gpon-onts` |

A **binding** in the pack chooses which collectors run for which device (by vendor, product, model,
OS, role or pack, highest priority wins), with a fallback collector when the first fails or is
empty. The Tracked devices page shows the binding that applies.

**Events** (`source` = `trap`, `dhcp`, `radius`, `ad`, `flow`). The same patterns that classify
syslog and traps also extract tracker facts as the events go by, so a location can be seconds old
instead of minutes. See [event-driven sightings](#event-driven-sightings).

The current location of a MAC is the open location or wireless interval that was confirmed most
recently (a MAC in several VLANs can have one open location per VLAN, see [Locations per VLAN](#locations-per-vlan)). A port that has a switch or router behind it is never a location (next section).

### Address bindings: one view per reporting device

A polled ARP/ND table (`poll-arp`) is one device's **own view** of the addresses it knows, so the bindings it
produces are kept per device: an address (in a VRF) can have **one current MAC per reporting device**. Two switches that both
report a shared gateway address, each with the router MAC of its own, keep one open binding each and never close each other's;
a device whose own view changes (the address is now behind another MAC) closes its own binding and opens a new one. Every
binding carries the device that reported it (`device` in the lookup, the prefix bindings, the CSV export and the
`tracker_public.intervals_l3` view). Bindings from every other source (DHCP, sightings, traps, flow records, subscriber
tables, controller APIs) carry no device and keep the rule they always had: the address belongs to one MAC, and an
observation of another MAC closes the open bindings of the first, whichever device reported them. A binding without a device
(written by such a source, or before the device was recorded) is **adopted** by the first device whose ARP table reports the same
MAC, and closed when a device reports another MAC for the address. A lookup of an IP therefore returns every current holder,
each with its device; where one answer is needed the newest confirmation wins, then the highest interval id.

**Entry types.** Where a device reports the type of an ARP/ND entry (`ipNetToPhysicalType`, `ipNetToMediaType`: other, invalid,
dynamic, static, local) the poller sends it with the binding. An entry of type **local** is an address the device itself holds
(an interface or gateway address): it answers with the device's own MAC, and no host is there, so it is not a binding. It is
dropped and counted (`local_arp` in the poll report of the server's own poller, `obs_arp_local` in
`seshat_tracker_edge_poll_refused_total` for a poll an edge ran). A **static** entry is kept like a dynamic one. An entry with no
type (a device that does not report it, an edge of an earlier release) is handled as before. The standard collectors read only
dynamic, static and other entries, so a local entry is already left out where the device reports the type; the rule catches
a collector (a vendor or custom pack) that does read them.

### Why uplinks are excluded

A MAC learned on a trunk or inter-switch port is not "on" that port. It is somewhere further away
and merely reachable through it. If every switch's FDB counted, an endpoint would appear on every
switch between it and the core, and the answer would flap between them.

So after each poll Seshat decides which ports are **uplinks** and never reports a MAC learned on
one as an endpoint's location:

- a port whose LLDP or CDP neighbour is itself a switch, router, firewall, controller or AP that the
  device knowledge base already knows (matched by management address, name or chassis MAC), or
- a port whose neighbour advertises a capability of `bridge`, `router` or `wlan-access-point`,
  unless it also advertises `telephone`, `station-only` or `docsis-cable-device` (an IP phone
  bridges, but the PC behind it is an endpoint). The lists are `uplink_detection` in the packs and
  are merged across packs.

Entries skipped for these reasons are counted in the poll report (Tracked devices, Poll now) so you
can see them. A port with no neighbour information at all is treated as an access port, so a
switch that does not run LLDP or CDP toward an unmanaged downstream switch will report the
downstream MACs on that port. That is the best available answer, and it is correct for the unmanaged
switch case.

A MAC that appears on several non-uplink ports in one poll is placed on the lowest ifIndex, so the
choice is stable between polls and never flaps.

**Port-channels (LAGs).** LLDP and CDP are seen on the physical members of a port-channel, nothing is
advertised on the port-channel interface itself, and the forwarding table learns the MACs on the
port-channel. The poller therefore does **not** decide what a port-channel is: it emits the entries
learned on it as for any port, and reports to the server which interfaces are members of which
port-channel and which members have a neighbour (membership from the IEEE8023-LAG-MIB
`dot3adAggPortAttachedAggID`, or `ifStackTable` where a device lacks it, by the standard `lag-members`
collector; it never makes a poll partial). The neighbour rule of an edge is looser than the server's
(a hypervisor bond or a Linux bridge advertises `bridge`), so the decision is the server's, below.

### Uplinks and port-channels on the server

The rule above is applied by the poller, from the neighbours it saw in its own poll. With a
port-channel the neighbour is usually on the physical members while the FDB learns the MACs on the
port-channel's own interface, so the port-channel is not an uplink to the poller, and an edge of
0.11.x does not know about port classes at all. Every switch of a trunk would then locate every MAC
behind it, and each poll would move the MAC from the switch polled before. The server therefore
applies the [port classes](alerting.md#port-classes) to the polled MACs it stores, whichever
version the edge is, and the server's own poller and "Poll now" apply the same rules. Only wired
locations from FDB polls are judged (a subscriber circuit is a place of its own, not a port a MAC is
learned on). The class is looked up by the ifIndex the poll carries for that device, then by the
port name, from memory:

| What the port classes say | What happens to a polled MAC learned there |
| --- | --- |
| **Uplink on structural evidence**: a switch or router neighbour, an inventory role (`uplink`, `trunk`, `core`, `backbone`, `interconnect`), a selector's bridge rule, or an operator's override to uplink | Not located. Nothing is written (not even the identity's last seen); counted as `obs_uplink`. |
| **Infrastructure by an operator's override** | Not located; counted as `obs_infrastructure`. |
| **Port-channel (or a member) and nothing else** (class source `lag`) | *Weak*: see below. |

A port-channel is an uplink on structural evidence (class source `neighbor`) when **any up member has a
neighbour that makes a port an uplink**, by the rules a neighbour has on a port of its own, and the server
decides. There are three ways a trunk port-channel becomes an uplink automatically: (a) the neighbour is
in the inventory with a switch or router role (read through `infra_roles_include` and `infra_roles_exclude`, so a mapped abbreviation counts) (members need not agree on one neighbour: a multi-chassis
LAG faces two); (b) the site's selector sets `unknown_bridge_neighbour: uplink`, which takes a neighbour
that advertises bridge or router for an uplink when it is not in the inventory or its role says nothing about a port; (c) an inventory interface role
or tag (`uplink`, `trunk`, ...). Otherwise it stays weak and shows as a suggestion. A neighbour left on a
member that is down is not counted, and a host bond (members with no neighbour, or only an unknown bridge
under the default selector) stays weak and located. Members are known from the inventory (the interface's
LAG) or from the poll. An edge sends, with the result of each full poll, the neighbours and port-channel
membership of the ports (the same facts the server's own poller hands to the port classes; an empty list
clears what was sent before), so a device polled on an edge is classed the same way as one the server
polls; an edge of an earlier release sends nothing, and its port-channels stay as before. Rows already open on the port-channel when it becomes an uplink are
closed once the verdict has held (see [Close of locations on ports the polls make an uplink](#close-of-locations-on-ports-the-polls-make-an-uplink)),
or at once if you set the port-channel's class to uplink (which closes the open rows of that port).
| **Access**, **unknown** (no interface table in the knowledge base), and every infrastructure port an operator did not set (a selector that leaves the port out, an access point or server neighbour, the interface type `other`) | Located as before. Those ports are not "behind" anything: dropping them would hide real devices. |

**Weak** (a port-channel and nothing else): the MAC is located there only if it has no open location
anywhere, and an interval already open at that device and port (in any VLAN) is extended. A MAC whose open
location is elsewhere is **moved only on positive evidence that it left**, and **never when that open location is itself on a weak port**
(moving between two transit ports says nothing about where the MAC is: a MAC seen in several VLANs at once, a router or hypervisor interface,
is on the port-channels of several switches, and stays where it was first located until an observation that is not weak, or the expiry,
says otherwise; the port classes judge the open location's port as they judge an observation): the device of that open
location completed a successful poll after the location's last confirmation (by more than two
seconds) and that poll did not re-confirm it. However often devices are polled (a 30-minute interval,
a short tolerance, a device in backoff), an access-port MAC is therefore not moved between its device's
polls, and live flapping between two trunks, where each switch re-confirms its own row at every poll,
moves nothing. When the poll time of that device is unknown (a row from a trap or syslog sighting,
a device that is not polled) or its last poll failed or was partial, the MAC is not moved. A host that really
moved from an access port onto a bond follows at the first poll of its old switch that no longer sees it.
The same holds for a sighting from the device that holds the open location: a poll arrives in several records, and a MAC can be in two VLANs
of one device, so only the completed poll (recorded after its last record) tells that the MAC is gone from the access port. A server's bond stays located; an ignored observation writes nothing. An access
observation always wins and moves a MAC off a port-channel location. To make a host-facing
port-channel an ordinary port, set its class to **access** (Alerts, Port classes, override). Setting
a port to uplink or infrastructure skips it, and closes its open rows (below). The same rules
apply to sightings from traps (MAC notifications) when the port is known by ifIndex.

Known, rare race: two replicas that weak-open the same MAC at the same moment (a MAC seen for the
first time on port-channels of two switches polled by two nodes) can leave two open rows for it; a
weak observation that extends one does not close the other. The next access observation of the MAC
closes the extra, or it expires.

Locations that were opened on such ports before the upgrade are not re-confirmed any more and close
after `expire_after_hours` like any stale interval; the [one-off close](#one-off-close-of-locations-on-uplink-ports)
does it at once for ports that are uplinks on structural evidence.

### Locations per VLAN

By default the tracker keeps **one open wired location per MAC**. A MAC that lives in several VLANs at once (a router or gateway
interface, a hypervisor) is then one row whose VLAN, or even place, changes with every poll that sees it. The tracker setting
**`locations_per_vlan`** (Tracked devices, Settings; **off by default**) keeps **one open wired location per MAC and VLAN** instead:
each VLAN of the MAC has its own row at its own place, and nothing flips. Turn it on only after **every node** of a cluster, **and every edge that polls devices** (an edge group counts as all its members), runs a release that
knows the setting, and avoid mixed modes (an older node that saves the tracker settings drops the field). Nodes in different modes do not
converge quietly: the node with the setting off closes the sibling rows at its next observation of the MAC and the node with it on opens
them again, one `closed` event per cycle and no row lost. Turning the setting off everywhere needs no cleanup: the next observation of a
MAC with several rows keeps the row at its place and closes the others.

What the lookup returns for a MAC with several open wired locations: `location` is the one **confirmed most recently**, exactly as
before (it can alternate between the locations of a multi-VLAN host as each is re-confirmed), and the additive `locations[]` lists
**all** open wired locations, the one in `location` first (a MAC that has two open rows from the weak-open race described above gets
`locations[]` too, with the setting off). For a caller whose scope hides the newest location, `location` is the first visible one. The CSV export has one `current-wired` row and one `current-wired-other`
row for each further location. The history lists each row as an interval of its own; intervals of different VLANs can overlap in time.
The Device Tracker portal receives the other rows with the interval history, and its lookup answers with `locations[]` as well
(without the cable trace, which only the primary location carries).

How a normal (not weak) observation of a MAC is stored with the setting on:

| Observation | What happens |
| --- | --- |
| A row at the same place and VLAN | It is extended. A VLAN-less observation (VLAN unknown) extends the newest row at the place; a second row for "no VLAN" is never opened beside a row that has one. A row without a VLAN takes the VLAN of the first observation that has one. |
| The same place, another VLAN | A **new row** for that VLAN beside the first. The old VLAN's row closes when it is no longer reported (below). |
| A new place, the same VLAN (or a row without VLAN) | The old row closes at once and a new one opens: a move, as without the setting. |
| A new place, another VLAN | A new row opens; the MAC is **not** reported as moved. The old row closes when the evidence below says the MAC left it. |
| A new place, VLAN unknown | A MAC with exactly one open row is moved at once (as without the setting). With two or more rows, a row without VLAN opens beside them. |

A row of another VLAN or place is closed only on **positive evidence**: its own device completed a successful poll after the row's last
confirmation without re-confirming it. The row is then closed at the time of that poll, the next time the MAC is stored from any
source. A poll that arrives in several records, a resent record, a failed or partial poll and a device that is not polled prove
nothing; such a row stays until it expires after `expire_after_hours`. So after a host is re-homed to another switch **and** another
VLAN, both rows are open for up to one poll interval, then the old one closes, and the change is reported as an opened and a closed
location, **not as a move** (the move events and the watch reason "moved" belong to a move in the same VLAN).

Weak observations (port-channels, above) keep their rules: they never move a MAC off a normal row without evidence, never move it from
one port-channel to another, and open a row beside the port-channel rows of a MAC only for a VLAN none of them has. One move of a MAC is
reported once per record even when it takes several VLAN rows along.

#### What a poll reports

Without the setting a poll of a device reports **one location per MAC**: the entry on the lowest port number (a normal port before a
port-channel), whatever its VLAN. With the setting on, the same poll reports **one location per MAC and VLAN** of that device, so a MAC in
VLANs 10 and 20 on one trunk port gets both rows from one poll, and both are re-confirmed by every poll (nothing opens or closes while the
host stays in both). The poller follows the setting at runtime, without a restart: the next poll of a device after the change reports
accordingly, on the server's own pollers and on the edges.

- **Which entry represents a MAC and VLAN.** When the same MAC and VLAN appear on several ports of one device, the representative is chosen
  as before: a normal port before a port-channel, then the lowest port number. Each VLAN has its own representative.
- **Unknown VLAN.** Some devices list a MAC without a VLAN. The pair (MAC, VLAN 0) is **left out** of a poll when the same MAC has a known-VLAN pair
  there whose representative is on a normal port, or on the same port as the VLAN-0 one: at the same port it adds nothing, and at another port it
  would move the MAC between the two ports at every poll, because an unknown VLAN is compatible with any row. When the known VLANs are seen only on
  port-channels and the VLAN-0 entry is on an access port, the VLAN-0 location is **kept** (it is the MAC's real port; a port-channel location never
  moves a MAC off a normal one). `vlan_unknown` in the poll report counts the (MAC, VLAN 0) pairs left out, not table entries. A MAC whose entries
  all have no VLAN keeps the one location it has today. On a poll of a single port the rule only sees that port.
- **Bound.** A MAC is reported in at most **64 VLANs** per poll and device (a real host has a handful; more means a flooded or hostile
  table). The pairs over the bound are counted in the poll report as `vlan_cap` and logged. The pairs kept are those whose entry has the lowest port
  number over all entries of the pair, then the lowest VLAN, so the same 64 are kept at every poll; a pair that falls out of that window because the
  MAC gained a VLAN on a lower port loses its row once, by the evidence rule. The server enforces the same bound on what an edge sends (at most 64
  wired locations of one MAC in a record; the rest is counted as `vlan_cap` among the refusal counters and the record is accepted). The number of
  locations of a poll is still bounded by the number of forwarding-table entries the poll reads: with the setting on it is at most the number of
  distinct (MAC, VLAN) pairs, which is never more than the number of entries.
- **Edges.** The setting travels to an edge with the configuration the server serves it (the poll section), so an edge reports per VLAN
  only when it **runs this release**. An older edge ignores the field and keeps reporting one location per MAC, which the server stores as it
  always did; a server older than this release never sends the field, and an edge of this release then reports one location per MAC. Neither mix
  breaks anything, but a **mixed edge group** with the setting on is not quiet: the two kinds of member report different rows for the same device, so
  each hand-over of a device from an older member to a newer one closes the MAC's rows and reopens them (a spurious `closed` event and a new row) until
  every member is upgraded. Turn the setting on only after every server node and every edge of a group runs this release.

Limits. A MAC in the **same VLAN on two switches** (NIC teaming, a virtual router MAC) still alternates: the key is the MAC and the
VLAN. A device that is polled by an edge of an older release keeps one location per MAC and device until that edge is upgraded.

### Marking trunks in the inventory

The simplest way to say once which ports are trunks is the interface role in the inventory. The
roles `uplink`, `trunk`, `core`, `backbone` and `interconnect` make the port an uplink (case-insensitive);
the tracker then drops what is polled there and the one-off close closes the rows already open.

**Mark only ports that face another switch or router.** `trunk`, `core`, `uplink`, `backbone` and `interconnect` mean "this
port leads to another switch or router": the tracker stops locating MACs there and closes the rows already open on it. An 802.1Q trunk
to a **server or hypervisor must not be tagged that way** (the hosts behind it would lose their locations); leave it
untagged (a port-channel to a host then stays weak) or override it to access.

- **Nautobot**: the interface's `role` (read from its name, slug or label).
- **NetBox** (no interface role of its own): an interface **custom field named `role`** (text or a
  choice field), or an interface **tag** whose slug or name is `uplink`, `trunk`, `interconnect`, `core` or
  `backbone`. Precedence: a `role` the API already gives (Nautobot), then the custom field, then the tag. Any other tag is
  ignored. Interfaces are read only when the connector fetches interfaces (see the device
  knowledge base), and an interface without the ifIndex custom field is skipped.
- **CSV file and HTTP JSON connectors**: they carry no interface table at all today, so there is
  no per-interface role to set there. Use the port class override (Alerts, Port classes, or
  `PUT /api/devices/{id}/port-classes/override`) or the suggestions below.

### Suggested interconnects

A port-channel between two switches has no neighbour on its own interface, so the tracker also
looks at what the ports hold. Every 5 minutes the leader reads the MACs located per port in the last
30 minutes (open rows and rows closed meanwhile: a MAC that flaps has one open row at a time) and
**suggests** the ports that look like interconnects. **A suggestion is advisory: it never changes a
port's class, what is located there or what is closed.** The operator confirms it, or not.

The rule is spread: port P on device X is suggested when, for some other polled device Y, at least
`MinShared` (16) of P's MACs are seen on Y **and on at least `MinSpread` (2) distinct ports of Y
that are not Y's own uplinks** (a port the classes call uplink, from any source, or an
infrastructure port an operator set, does not count on Y's side, and a device whose interface table
is unknown is not used). A trunk toward Y aggregates MACs that Y sees on several of its access ports.
An access port, a hub, a dual-homed (MLAG) host or a VM that moved shows its MACs on Y on one port. The number
of switches in one layer 2 domain is not limited; a port holding more than 50 000 MACs is sampled
(the same MACs on every port). A suggestion
can still be wrong (a mass evacuation of VMs to two hosts of another switch, clients roaming to two
access points, a loop cable show the same spread), which is why nothing acts on it by itself. The other switch may be reached through switches that are not polled (two switches off one
unpolled aggregation pair), so the evidence says the port carries transit traffic, never that the two ports are cabled together. The number
of MACs on a port is shown as a hint beside the evidence and never suggests a port by itself.

Limits, stated plainly: **a trunk is suggested only when the other polled switch sees its MACs on at least two of its non-uplink
ports**; if it sees them on one access port (even with far-side MACs on its own trunk), nothing is suggested and a port-channel stays weak.
A physical (non-LAG) trunk of the other switch with no LLDP/CDP evidence and no inventory role is not an uplink to the classes, so it
still counts on that side.

Where to see them: `GET /api/devices/{id}/port-classes` (a `suggested` field on the port, with the evidence: "shares 310 of 340 MACs with
Example Switch 2, which sees them on 42 of its ports (most, 120, on ethernet1/1/49): the port carries transit traffic", class unchanged, and
`suggested_evidence` with the same numbers), the device page under each port's class, the console's port classes, and `/api/tracker/status`
(`suggested_interconnects`, not shown to a caller limited to some sites or tenants).

What the operator does:

- **Confirm**: set the port's override to uplink (`PUT /api/devices/{id}/port-classes/override`), or
  `POST /api/devices/{id}/port-classes/detected/confirm?interface=` which does the same with the note "confirmed suggestion: <evidence>".
  `POST /api/port-classes/suggested/confirm` with `{"device_id": ...}` or `{"site": ...}` (exactly one: there is no confirm-all) confirms every
  current suggestion in that scope and returns the ports with their evidence; `"dry_run": true` returns the list and writes nothing, and
  `"expect": [{"device_id": ..., "interface": ...}]` (the ports of the dry run) confirms only those, so a suggestion that appeared since is not
  confirmed. A suggestion that was settled since it was made (an override, a changed class, an interface that left the table) is refused
  (409 for one port) or skipped and listed with the reason (bulk); setting an override or dismissing removes the suggestion at once. Each
  confirmation closes the port's open rows (counts logged and audited, no MACs); a bulk confirm writes one audit record with the scope and the count.
- **Dismiss**: `DELETE /api/devices/{id}/port-classes/detected?interface=`. A dismissed suggestion stays dismissed until its
  evidence shows again 24 hours after the dismissal. Override the port to access to keep it from being suggested at all.

A suggestion stays until the operator acts on it, or until its interface is no longer in its device's interface table (a device
whose table is unknown or empty keeps its suggestions). Suggestions are stored in the `portclass.detected` setting and updated with a
compare-and-set, so nodes and operators do not lose each other's changes.

### One-off close of locations on uplink ports

Once per cluster per rule version, after the port classes know the devices' interface tables, the leader closes the **open
wired locations on ports the classes drop**: uplinks on structural evidence (a neighbour, an inventory role, a selector's bridge
rule, an operator's override to uplink) and ports an operator overrode to infrastructure. Access, unknown, every other
infrastructure port, weak port-channels and ports that are only suggested are never touched. A row closes at its last confirmation, as expiry
does, and is reported as a close change; the port's class is checked again when the row is closed. It works in transactions of
500 rows, logs counts per device, class, source and port type (no MACs), and a device without a port table is left for a later pass;
after 24 hours from the first attempt the job finishes anyway and the device's rows expire as before. **It runs only when every live
node of the cluster runs the release that no longer locates MACs on uplink ports** (the nodes list `tracker_port_roles` in their
heartbeat; docs/ha.md): an older node would write the rows again; until then the tracker status shows `uplink_cleanup` with the state
"waiting for nodes" and the nodes that do not run it yet. Its state is in the tracker status (`uplink_cleanup`, the same on every replica: it
is read from the node-local `local.tracker.uplink_cleanup` setting, and the waiting state from `local.tracker.uplink_cleanup_waiting`, which the leader clears when the gate opens). Two nodes starting together close each row once. Setting a port to uplink or infrastructure later
(an override, or confirming a suggestion) closes that port's open rows the same way.

The rule is versioned, and the version rose when a neighbour's role began to be read through `infra_roles_include` and `infra_roles_exclude`: **after
an upgrade from a release that did not, the one-off runs once more** and closes the open rows on every port that is an uplink only now (a mapped role,
a known neighbour with an unrecognised role that bridges under `unknown_bridge_neighbour: uplink`). Ports whose class a person set by hand
are judged by that class (an access port set by hand keeps its rows), and a second pass closes nothing. Every location it closes produces its usual `closed` event (and integration delivery), once, so a deployment with many addresses on newly recognised uplinks sees a burst of them after the upgrade. In a cluster of SQLite peers each node runs the job for its own rows (the state is not replicated); on a shared database one node runs it for all. **Changing the role lists or a site selector
later does not run it again**: rows already open on a port that thereby becomes an uplink are no longer confirmed and expire after
`expire_after_hours` (default 168), unless the polls make the port an uplink on a neighbour (below); to close them at once set the port's class by hand. In the other direction, when an excluded role (or a removed
mapping) turns an uplink into an access port, the addresses of the switch behind it are located on that port from the next poll that sees them there.

### Close of locations on ports the polls make an uplink

When the polls make a port an uplink (a switch or router neighbour on the port, or on a member of its port-channel, read through the
role lists and the selector's `unknown_bridge_neighbour` as above), the tracker stops locating MACs there at once, and closes the port's
open wired rows once the verdict has held: **3 full polls in a row over at least 2 hours**. A poll that finds the port anything else
starts the count over, so a switch plugged into an access port for an hour, or a single partial poll, closes nothing. The close uses
the rules of an override to uplink: the class is checked again when each row is closed, a row closes at its last confirmation (nothing
is deleted), each close produces its usual `closed` event, and the counts are logged (no MACs). It is recorded in the audit log as
`port_class.observed_uplink.close`, actor `system`, with the device, the interface, the reason and the rows closed. A close that
fails part way (a lock timeout on a later batch) still records the rows the earlier batches closed, with `partial: true`, and the next
poll closes and records the rest; on a shared database two nodes may each record a part of one port's rows. It is made once per
verdict; a node that restarts counts again, and its close then finds nothing left to close. Access, unknown, weak and suggested-only
ports, and ports whose class an operator set, are never touched by it. It runs in the background after the port classes took the poll
(the server's own polls and an edge's), never on the intake path, for at most two devices at a time, and waits like the one-off while a
node of an older release is in the cluster.

## Poll intervals

| Class | Default | Used by |
|---|---|---|
| `access-switch` | 10 min | switches |
| `core` | 10 min | routers, firewalls, L3 |
| `arp` | 10 min | ARP-only collectors |
| `wireless` | 5 min | controllers |

The class comes from the binding; each device can override the class or set an interval of 30 s to
24 h. Polls are **spread**: a device's first poll is at a stable offset inside its interval (a hash
of its id), later polls are jittered by plus or minus 10 %, so pollers do not fire together.

After **3 consecutive failures** the device is marked `paused` and polled with exponential
backoff (the interval doubles per further failure, capped at 6 h) until a poll succeeds. The status
and the last error are on the Tracked devices page.

Limits per device: `SESHAT_TRACKER_RATE` requests per second (default 50) **shared by the tracker poll and
the metrics poll of that device** (one budget per device, whichever class asks), a PDU budget per
collector, a 5 minute timeout per collector, `SESHAT_TRACKER_WORKERS` device polls at a time
(default 4; the metrics class has a pool of its own, `SESHAT_TRACKER_METRIC_WORKERS`, default 4). `SESHAT_TRACKER_POLL=0` turns the pollers off on an instance. To spread polling over
replicas, give each one `SESHAT_TRACKER_SHARD=i/n`: a device is polled by the instance whose index
equals the hash of the device id modulo n.

### SNMP timeout and retries per device

The timeout per attempt and the retry count of a device's SNMP reads come from the SNMP polling profile of its site (Settings, SNMP
polling; with none set, 3 s and no retries on the server). One device that answers its table reads slowly should not need the
whole site's profile changed, so a device can carry **its own** two values:

| Setting | Meaning |
|---|---|
| `metrics.snmp_timeout_seconds` | The wait for one answer, 1 to 10 seconds. Absent: the site's profile decides. |
| `metrics.snmp_retries` | How often a request that got no answer is sent again, 0 to 2. `0` means no repeat; absent means the site's profile decides. |

They sit with the other per-device settings (`PUT /api/tracker/devices/{id}`, or the Tracked devices page, *Settings*, *Metrics*, under
the interface filters), have no effect on anything but timing (never the SNMP version, the community or user, the port or the
networks a profile may be used on: those stay the profile's), and apply to **every** SNMP read of the device: the tracker poll, the
metrics poll, poll now and the SNMP reachability probe, whether or not the metrics class is switched on for it. Like the other
settings of that object they are the device's own: saving them makes the device's metrics settings its own (the page says so), and
`metrics_inherit: true` removes them again. A bulk change that names filters but no timing leaves each device's own timing as it is.
A site's metrics defaults cannot carry them (they are per device).

A value outside the bounds is refused with `400` and the field named (`metrics.snmp_timeout_seconds`, `metrics.snmp_retries`);
the bounds are those an edge puts on a profile, so a value means the same wherever the device is polled. Whatever is stored is
brought into the bounds again when it is used.

A device's list entry (`GET /api/tracker/devices`, the *SNMP timing* line of the page) shows the timeout and retries its reads run
with and where each comes from, `device` or `profile`.

**Server and edges.** A device the server polls uses the values at its next poll. A device an **edge** polls gets them in the edge's
configuration (a change reaches the edge at its next sync, like any other device setting), and the edge brings them into its own
bounds. This needs an edge of this release or later: an older edge does not know the fields and keeps using the site's profile for the
device. The server knows whether an edge has reported that it applies them, does not send the fields to one that has not, and says so in the device's entry:
`snmp.override_applied` is `false` with a note, and the page shows it under *SNMP timing*, so an operator is never left believing the
value applies. Update the edge to apply it.

**What it costs a poll.** A request that gets no answer takes timeout times (retries plus one): at most 10 s times 3, so 30 s,
with the largest values. A collector asks at most one such request per poll (after a table timed out it is read last and with smaller
requests from the next poll on), so a single slow table cannot make a poll longer than that. A collector that reads the device once
per VLAN or VRF pays it once for every context that does not answer, so on a device with many contexts that stay silent a large
timeout adds up; and the SNMP reachability probe of a device that is down waits that long before it says so (it holds one of the probe's slots meanwhile;
other devices' probes go on). A metrics poll still has its deadline
(45 s, and for a short interval two seconds less than the interval, at least 10 s); if the deadline comes first, the poll is cut at
that point and fails with the message that it did not finish within its limit, as for any other slow poll. With the largest values, one unanswered request fits the default deadline; two collectors that both wait that long do not,
and with an interval below about 32 s even one may not. Choose the smallest timeout and retries that let the slow device answer.

### Polled by the server or by an edge

A device is polled by **one** poller: this server (the default), an [edge](edge.md#polling-on-the-edge) on the
device's network, or an [edge group](edge.md#edge-groups) of such edges, which assigns the device to one of its members. The setting is per site, with a per-device override (Tracked devices, *Who polls the devices*, which also lists the edge groups of the site; the
`polled-by` routes in the API), and the Tracked devices page and `GET /api/tracker/devices` show the owner of each device
(`owner`). Whoever owns a device polls it with these same packs, intervals, spreading and backoff, and the result is stored
the same way; the status columns (last poll, error, failures, next poll) are written by whoever polled. A server that does
not own a device does not poll it, whatever `SESHAT_TRACKER_SHARD` says, and poll-now for an edge-owned device is done by
the edge. If the edge is offline the server does not take the device over: its status stays as the edge last reported it and
poll-now answers `503 edge_offline` ([when the edge is offline](edge.md#when-the-edge-is-offline)).

A **link-up trap** (or its syslog twin) triggers an immediate, single-port poll: only the
forwarding, bridge-port, neighbour and interface collectors run, and only entries on that port are
stored. Bursts for one device are coalesced for 2 s and spaced at least 20 s apart.

### Per-VLAN contexts on Cisco

A Catalyst-style switch keeps one bridge instance, and so one FDB, per VLAN, and exposes it
through BRIDGE-MIB only when the request names the VLAN: on SNMPv1/v2c as the community suffix
`<community>@<vlan>`, on SNMPv3 as a context. Walking only the default context therefore finds only
VLAN 1.

The `cisco-bridge-fdb-per-vlan` collector walks `vtpVlanTable` once in the default context, takes the
operational Ethernet VLANs (excluding 1002 to 1005, the FDDI and Token Ring defaults), and then reads
the bridge tables once per VLAN in that VLAN's context. SNMPv3 uses the context name
`vlan-<id>` (`v3_context_template`). The number of contexts is capped at 1024 per poll; a larger
VLAN list is truncated and the poll report says so.

Cost to expect: the walk is repeated for every VLAN, so a switch with 200 VLANs costs roughly 200
times the requests of a single-FDB switch. The per-device rate limit bounds the load on the
switch, at the price of a longer poll, so give such a device a longer interval. Configuring the
switch so that these contexts exist (the SNMP community or the v3 context to VLAN mapping) is a
platform setting: follow your platform's documentation. A context the device refuses is reported
as a poll warning and the other VLANs still load.

For VRF-aware ARP (`per-vrf-context`), list the VRF names on the device; SNMPv3 uses the VRF name as
the context name, SNMPv1/v2c needs a community per VRF (`name=community`).

## SNMP metric polling

Besides the MAC tables, the poller can read **metrics** from the same devices: interface traffic, errors and status, CPU,
memory, temperature, power supplies, fans and optics. They are the way to get counters from devices that cannot stream
telemetry or export flows, and they leave as `seshat.metric` events in the shape streaming telemetry produces
(`seshat.metric.source` is `snmp`), so every metric destination (Prometheus remote write, InfluxDB, OTLP) and every
route that matches `event.dataset == "seshat.metric"` takes them unchanged. Counters are sent raw (64 bits where the
device has them, `seshat.metric.kind: counter`); take the rate in your backend.

**One form for interface metrics.** An interface series has the same form whichever input made it (SNMP polling, sFlow
counter samples ([`inputs/flows.md`](inputs/flows.md)), gNMI): the keyed path
`/interfaces/interface[name=<if>]/state/counters/in-octets`, the single label `interface`, a `kind`, and the name
`ifName`, else `ifDescr`, else the ifIndex. The pack writes the keyless path (`interfaces/interface/state/...`); the
event carries it with the interface as the key. `host` comes from `host.name` (the inventory name of the device) and
`site` from the device's scope, so an interface counter read by SNMP and by sFlow from the same device is the same
Prometheus series (same name, same `host`, `interface` and `site` labels); only `seshat.metric.source` differs.

**Turn it on per device** (Tracked devices, *Settings*, *Metrics*, or `PUT /api/tracker/devices/{id}` with
`metrics_enabled`). The device must be tracked (enabled) or monitored (see *Monitoring without tracking* below), and a
metric binding must apply to it. It is off by default, so an
upgrade adds no polling.

| Setting | Meaning |
|---|---|
| `metrics_interval_seconds` | 0 is the class default of 60 s; 30 s to 24 h. Spread and jittered like the other classes. |
| `metrics.include`, `metrics.exclude` | Glob patterns (`*`, `?`, case-insensitive) on the interface name: with `include` only matching interfaces are polled, `exclude` removes matches. They apply to every per-interface series, state included. |
| `metrics.up_only` | Leaves out the counters and gauges of interfaces that are not oper-up; their oper-status series is still sent, so a down port stays visible. |
| `metrics.max_series` | The cap on series per poll (default 10000, 10 to 100000). State and health series (oper and admin status, CPU, memory, sensors) are kept first, then interface counters, cut by whole interface in ifIndex order, so an interface never has half its counters. A poll over the cap reports `partial` with the number left out (`last_metrics_dropped`, `seshat_tracker_metric_series_dropped_total{reason="capped"}`). |

**Site defaults and bulk changes.** For a fleet, set the metrics once per site: `PUT /api/tracker/metrics/defaults`
(`{"sites": {"<site>": {"enabled", "interval_seconds", "metrics": {...}}, "*": {...}}}`; the key `*` covers every site without
an entry; the Tracked devices page has the editor under *Metrics defaults*; audited as `tracker.metrics.defaults.update`).
A tracked device that has no metrics settings of its own follows its site's entry and shows `metrics_inherited`; the first
setting saved on the device makes its settings its own (`metrics_override`), and `metrics_inherit: true` gives it back to the
site. Edges are served the effective settings with the device assignment, so a change reaches them in their configuration.
`PUT /api/tracker/metrics/bulk` changes many devices at once: name `device_ids`, or a `selector` with a `site` (and optionally
`role` and `class`), plus the settings to apply or `metrics_inherit`; with `"dry_run": true` it only counts (`matched`,
`changed`, and the `skipped` devices with the reason: not tracked, no metric binding).

**Monitoring without tracking.** Health metrics (CPU, memory, temperature, uptime, interfaces) and SNMP reachability do not
need MAC tracking. A known device (from the inventory or adopted, with an address; a device the knowledge base only
learned about is never monitored, whatever its site or its own switch says) is **monitored** when its site's entry says `"monitor": true`
(`PUT /api/tracker/metrics/defaults`, the *Monitor untracked devices* switch of the editor; the interval and interface
bounds of the entry apply) or its own switch says `"monitor": "on"` (`PUT /api/tracker/devices/{id}`, or in bulk);
`"off"` keeps one out of a monitored site and `"inherit"` (empty) follows the site. A monitored device runs the metrics class (tracked or not: tracking it later does not switch its health polling off), and one that is not tracked
runs the metrics class and the reachability probes, and **nothing else**: no FDB, ARP, neighbour or sighting collector
runs, and the tracker class never lists it (`enabled` stays false; the effective state is `monitored`, with
`monitor_inherited` when it came from the site). Everything else is as for a tracked device: one owner (server, edge or
edge group member), the same lease, hand-over hold and fence, read-only SNMP, and one request budget per device address
shared by every class. An edge is served such a device with `monitor_only` and the metrics settings in the same
configuration (and etag) as its other devices. Reachability follows the site's reachability settings
(*Settings*, *Reachability*): the probes must be on for the site, and with ICMP unavailable (the default container has no
raw socket) they are SNMP-only. Tracked devices behave exactly as before; the monitor switch does not change them.
An edge says in its heartbeat that it understands such devices; an edge that does not (an older release) is never served one, and an
edge group never assigns one to a member that does not. The health source of a device whose edge is too old says `edge_too_old`
with the edge's name and version.

**Bulk.** `PUT /api/tracker/metrics/bulk` takes `"monitor": "on"|"off"|"inherit"` besides the metrics settings, and its
selector narrows by `vendor` and `os` (case-insensitive, `*` matches any run) as well as `site`, `role` and `class`;
`dry_run` counts without writing.

**Why a device has no health.** `GET /api/tracker/health-source?device=NAME[&site=SITE]` (also the `health_source` member
of `GET /api/metrics/device`) answers `status` `ok` or `none` and the reasons: `not_monitored`, `metrics_off`,
`no_snmp_profile`, `no_binding`, `no_address`, `not_known`, `edge_too_old`, `not_in_inventory` (blocking: no health source), and `reachability_off`, `icmp_unavailable`,
`last_poll_failed` (only part of it is missing). The Device health page shows them instead of an empty page.

**What runs.** The *metrics class* is a second scheduler beside the tracker class. It runs only the metric collectors
(the `metric` emit of the pack format), not the 10-minute tracker collectors, and has its own cadence, failures, backoff and pause
(three failures in a row, then doubling, capped at **5 minutes** for this class; the tracker class still caps at 6 hours): a
device whose metric tables time out is not paused for tracking and the other way round.

**Time limits of a metrics poll** (not the tracker's 5 minutes per collector): the whole poll has a deadline of 45 s, never
more than the interval, and a poll that runs into it fails with that message. If the first request of the first collector
gets no answer the device is marked unreachable for this cycle and the other collectors are skipped (one timeout, not one per
table). A poll that takes longer than its interval is reported `partial` with "overrun" and counted
(`seshat_tracker_metric_overruns_total`). The workers of the metrics class are a pool of their own
(`SESHAT_TRACKER_METRIC_WORKERS`, default 4), so slow metric polls cannot starve the tracker polls.

**Counter width.** The 64-bit interface counters are read first. Only when the device answers the high-capacity table with
nothing (no such object, end of view, empty) and no error are the 32-bit counters used, and the device stays on them (a series
never changes width because of a lost packet) until the 64-bit table answers again; it is asked again every 20th poll. A walk
that fails makes the poll `partial` with the error, never `ok`, and the 32-bit collector is not run. In the metrics poll a collector has at most one request that gets no answer: the first one that
times out ends the collector for that poll, and nothing is asked again. The series of the tables that answered before it are
stored; the table that timed out and the tables not asked are named in the collector's report and in the poll's error, and the poll is
`partial` without counting as a failure (a table that fails without costing time, with an error status or no row whose index the pack
can read, does not end the collector). A series that needs a table that failed or was not read (a label looked up in it) is left out
whole. A table that timed out is asked, from the next poll on, after the collector's other tables and at 5 repetitions: a slow table is
therefore delivered from the poll after the one in which it first timed out, never in the same poll. A table that answers there is
asked once more, in the next poll, at the full count (if that times out too, the table is missing from that one poll and is read at 5
from then on, with a new try at the full count after 20 polls); one that does not answer is asked last, and the dead tables of a
collector take turns (each is asked once every n-th poll, n being their number), until it answers. A device that has answered nothing
in a poll (error answers included) and whose request times out is unreachable and nothing is remembered from that poll. The states
live in memory, so the first poll after a restart, or after an edge hands its lease over, behaves as a first poll; in the polls in which
a table is not read (the poll in which an earlier table of its collector timed out, the confirmation poll of a slow table, its probe
every 21st poll) its series are missing, so an alert rule on missing data with a window shorter than two poll intervals can fire. The
stored error says "suspect" or "dead". See the pack authoring guide (Slow and silent tables). A vendor collector that
replaces a standard one (the Cisco processor view for `hr-cpu`) does so only when it returned series in that poll, so a model
without the vendor MIB keeps the standard collector. Interfaces are labelled by ifName, else ifDescr, else the ifIndex; two
interfaces with the same label are reported (`seshat_tracker_metric_label_collisions_total`, and the poll is `partial`). The standard pack reads IF-MIB (64-bit counters, with a 32-bit fallback for devices without
them; errors and discards; oper and admin status; `ifHighSpeed`), HOST-RESOURCES-MIB (processor load, memory and disk),
ENTITY-SENSOR-MIB (temperature, voltage, current, power, fan speed and optical power, with scale and precision applied,
labelled by `entPhysicalName`) and UCD-SNMP-MIB (load, memory, CPU, for Linux-based devices such as EdgeOS and OS10).
Vendor packs add Cisco, Juniper, Dell (OS9 and OS10), Fortinet, Palo Alto and Ubiquiti EdgeSwitch; see their READMEs for what is
untested on real hardware.

**Which vendor collectors a device gets.** A vendor's collectors apply when the device record's vendor and OS text match the pack's
binding (a `*` in a binding matches any run of characters, so the platform names an inventory import uses, such as "Force10 OS"
or "Dell OS10", are listed in the bindings). When the vendor matches a vendor binding but another field of the record does not,
the device falls back to the generic binding and the poll report and the Tracked devices page say so in one line, for example:
`vendor "Dell" matched; OS "Example OS 1" matches no Dell binding (they ask for ...); the generic binding was used`. Change
the platform text in the device record to one the binding lists to get the vendor collectors. A request budget applies as it does for the tracker: the same rate limit, PDU budget and
read-only session.

**Status.** Each device shows the last metrics poll, its status, its error and the number of series on the Tracked
devices page and in `GET /api/tracker/devices` (`last_metrics_at`, `last_metrics_status`, `last_metrics_error`,
`last_metrics_series`, `metrics_failures`, `next_metrics_at`, and the effective `metrics_interval_seconds` and
`metric_collectors` of the entry). Prometheus: `seshat_tracker_metric_polls_total{result}` (ok, partial, error) and
`seshat_tracker_metric_series` on the server (`seshat_tracker_edge_metric_samples_refused_total{reason}` counts the samples an edge's admission refused, by reason); an edge exports `seshat_edge_poll_metric_polls_total{result}`,
`seshat_edge_poll_metric_series` and `seshat_edge_poll_metric_samples_total`.

**Who polls.** The same poller that owns the device for tracking: the server, an edge, or a member of an edge group
(docs/edge.md, "Polling on the edge"). There is one metrics poller per device at any time; a metrics poll on a group
member stops, and sends nothing, when the group lease ends.

**A hand-over stops the old poller.** The server cancels a metrics (or tracker) poll it is running when the device is handed to
an edge, and the stream receiver drops SNMP metric samples from an edge that is not the device's poller (counting
`seshat_edge_metric_samples_not_owner_total`), allowing the hand-over grace for a poll that ran across it.

Not covered: a device that is not tracked (metrics ride on tracking), SNMP traps for the same events, and rates
(counters are raw; OTLP carries every value as a gauge, so take the rate downstream).

## Reachability

Seshat also tells whether a tracked device is **up**. Every enabled tracked device is probed at a short interval by
the poller that owns it, with two checks:

- **ICMP echo**: `SESHAT_TRACKER_REACH_COUNT` echo requests (default 3), one every 100 ms, and a wait of
  `SESHAT_TRACKER_REACH_TIMEOUT` (default 2 s) for the last reply. The result is up (any reply), the average
  round-trip time and the loss in percent. A reply counts when its identifier, sequence and random payload are ours,
  from whatever address it comes (a device with several addresses, or a router, may answer from another one).
- **SNMP up**: one GET with the device's own credential profile (the profile polling uses, through
  the same read-only session, target rules and per-device rate limit). It answers whether the device talks SNMP
  and gives its uptime (`sysUpTime.0`), so an **uptime that goes backwards is a restart**. The same request also asks for
  `sysDescr.0` and `sysObjectID.0`, so the number of SNMP requests of a probe is one, as before ([the identity the probe
  reads](#the-identity-the-probe-reads)).

**On by default**, with an interval of **60 s** and **3** failed probes in a row before a device is called down. The
settings are in the tracker settings (Tracked devices, *Settings and data*, *Reachability probes*; `GET`/`PUT
/api/tracker/settings`, section `reach`, audited as `tracker.settings.update`): on or off, the interval (10 s to
1 h), the failures before down (1 to 10), and an **override per site** of the three (the site is the device's
knowledge-base scope site, as for *Polled by*). The first start of a deployment seeds them from
`SESHAT_TRACKER_REACH_INTERVAL` and `SESHAT_TRACKER_REACH_DOWN_AFTER` (on, never off), and only when the stored
tracker settings were read successfully and hold no reach section: a failing read changes nothing and is tried again at
the next start. After that the stored settings are the truth. `SESHAT_TRACKER_REACH=0` is not a setting and is never
stored: it only turns the probes off on that instance whatever the settings say (the instance stops probing and stops
serving them to edges), and the other instances go on. `SESHAT_TRACKER_REACH_COUNT`, `_TIMEOUT` and `SESHAT_TRACKER_REACH_CHECKS` (`icmp`, `snmp` or `icmp,snmp`, the
default) stay the instance's. The settings reach the edges with the rest of their configuration, and a change is
applied at the edge's next sync. Probes are **spread** like the poll classes, by a stable offset per device inside the
interval, and are checked for being due every 5 s, so the effective interval is a multiple of 5 s.

A device is probed by one poller only, the one that owns it ([above](#polled-by-the-server-or-by-an-edge)): the
server, an edge, or the member of an edge group that holds it. A probe follows exactly the rules of a scheduled
poll: it is not made while another poller may still own the device (a hand-over settling), it is not made without a
valid lease, and a probe that is running when an edge group's lease ends is cancelled and reports nothing: nothing is
sent to the device once the right to probe it has ended, not an echo and not an SNMP request, even one that was
waiting for its slot in the device's rate limit ([edge.md](edge.md#reachability-probes)).

**State.** A device is `up` when any check answered and `down` when at least one check was made and none answered. A
check that could not be made (refused by a safety rule, ICMP unavailable, no SNMP credential, a local error) is no
evidence either way and changes nothing. An SNMP answer that carries no usable uptime (an error response,
noSuchObject, a rejected SNMPv3 user, a value of the wrong shape) means the device answered: it is alive, the
`snmp/up` sample is 0 and the state is not down. Only **silence** counts as a failure of the SNMP check. A refused connection (ICMP port unreachable: a host is there and nothing listens on the SNMP port) is an answer, so the device is alive; "no route to host" and "network unreachable" are silence. A wrong SNMPv2c
community is silence too, and cannot be told from a device that is down. A device is called down after
`down_after` probes in a row failed, up again at the first probe that is answered. A first probe that finds the device up
is a baseline and makes no event; one that finds it down makes `device-down` once the failures needed have been seen.

When **ICMP is unavailable** (or switched off) the verdict rests on SNMP alone: the device is down only after `down_after`
probes in a row met silence, and the event says `basis: snmp-only`, with the words "seen by SNMP only" in its message. A
wrong community, a firewall that drops SNMP from the poller, or an agent that is down all look the same then. A device that
answers ICMP while SNMP fails is up: its samples show `snmp/up` 0, and there is no event for that.

The state lives on the server, in the database, whichever poller probes: a restart, a failover of the server, and a
hand-over of the device from one poller to another all continue the same state, and do not make events of their own. A
state change is announced once: the node that sees it writes it to the row of the device with a compare-and-set on a
sequence number and emits the event only if that write wins, so two replicas that see the same change, or a restart that
sees it again, do not both announce it; when the write fails nothing is announced and the change is found again by the
next probe. A result that is not newer than the last from the same poller (or is older than the last from any) is dropped.
Routing these events to a downstream alerting system keeps working. Seshat also has a built-in [alert engine](alerting.md), off until rules are enabled, with a starter rule for `device-down` and `device-up`; it is additional, not a replacement for the routes.

**Samples**, one `seshat.metric` event per measurement of every probe, in the shape the
[metric destinations](outputs.md) read, so Prometheus remote write, InfluxDB and OTLP take them unchanged
(`seshat.metric.source` is `reach`; the destinations label a sample with the device's `host` and `site`):

| Path | Type | Meaning |
|---|---|---|
| `/reachability/icmp/up` | bool | any echo answered |
| `/reachability/icmp/rtt-ms` | double | average round trip of the answered echoes, only when up |
| `/reachability/icmp/loss-pct` | double | share of unanswered echoes |
| `/reachability/snmp/up` | bool | the sysUpTime read was answered with a value |
| `/reachability/snmp/uptime-s` | uint64 | the device's uptime in seconds, only when up |

A check that was not made produces no sample. At the default interval a device with both checks makes five samples
every 60 s; size the metric destinations for that times the number of tracked devices.

**Events**: one `seshat.reachability` event per change ([schema](schema/fields.md), example
[`reachability.json`](schema/examples/reachability.json)), on its own data stream, so a route can send them to
alerting and nothing else:

| `event.action` | When | Notable fields |
|---|---|---|
| `device-down` | the device went down | `basis`, `seshat.reachability.error` (which checks failed), `previous_state`, `since` (when it was last up), `loss_pct` |
| `device-up` | back up after an outage | `down_for_s`, `rtt_ms`, `uptime_s` |
| `device-restarted` | sysUpTime went backwards | `cause: uptime_went_backwards`, `uptime_s`, `previous_uptime_s` |

`device-restarted` means what the device said: its uptime went backwards, because the device **or its SNMP agent**
restarted; sysUpTime does not tell which. A device that comes back after a restart gives `device-up` and
`device-restarted`. sysUpTime is a 32-bit counter of hundredths of a second and wraps after 497 days; a drop from just
below the wrap to a small value is read as the counter wrapping, not as a restart. A route that sends the events
somewhere matches `dataset == "seshat.reachability"` (or `event.action`, `seshat.reachability.state`), for example
`dataset == "seshat.reachability" && event.action == "device-down" && role == "core"`.

**Probes off.** When the probes are switched off for a site, the state of its devices becomes `disabled` instead of keeping its last up or down on show; switching them on again starts from a new baseline.

**Capacity.** The two checks of a probe run at the same time, each in a pool of its own (ICMP 256 slots, SNMP at least 64,
more with more tracker workers), and a probe holds a slot only while its check is on the wire, so devices that do not answer
cost slots for their timeout and do not hold the healthy ones back. A pool of n slots serves devices of an interval i
whose checks take t at most about n·i/t at once; with 64 SNMP slots, 60 s and a 3 s timeout that is over a thousand
silent devices. A probe that starts more than a couple of ticks after it was due is an **overrun**: it is counted
(`seshat_tracker_reach_overruns_total`), the largest lateness of the last minutes is a gauge
(`seshat_tracker_reach_max_lag_seconds`), and the Tracked devices page says "probes are starting late" while it lasts.

**ICMP needs a socket the process may open.** Seshat tries an unprivileged ICMP datagram socket first (the kernel's
`net.ipv4.ping_group_range`, which must include the group the process runs as) and a raw socket second (`CAP_NET_RAW`),
for IPv4 and IPv6 separately (a host can have one family and not the other; the status shows both). If neither opens,
ICMP is **unavailable**, and says so plainly: the reachability lines of `GET /api/tracker/status` and the Tracked devices
page show `icmp unavailable: <reason>` **for each poller** (the server and every edge that has the problem, with the range the
host has), the SNMP check carries on, and a device is judged by SNMP alone, as above. The default container and systemd
settings of Seshat grant neither, and they are not changed; to turn ICMP on, choose one:

| Where | Setting |
|---|---|
| Docker Compose | add `sysctls: {net.ipv4.ping_group_range: "65532 65532"}` to the service ([`deploy/compose/reach-icmp.example.yaml`](../deploy/compose/reach-icmp.example.yaml)). `cap_add: [NET_RAW]` alone is not enough: the service runs as uid 65532 and does not keep the capability |
| Kubernetes (Helm) | the chart value `tracker.pingGroupRange: "65532 65532"` (a pod sysctl, a safe one on current Kubernetes), or the `NET_RAW` capability |
| systemd (`seshat`, `seshat-edge`) | the host sysctl `net.ipv4.ping_group_range = <gid> <gid>` with the gid of the unit's group (`id -g seshat`), or the drop-in that grants `CAP_NET_RAW` ([packaging](packaging.md#capabilities)) |

The range names the service's own group only. A wide range such as `0 2147483647` is refused with `EINVAL` where the container
runs in a user namespace (rootless Docker, `userns-remap`), because the range may only name gids mapped there, and it grants the
socket to groups that have no use for it.

An echo goes only where an SNMP request may: never to loopback, link-local, multicast or unspecified addresses
(`never_poll`), and on an edge never outside the edge's own [ceiling](edge.md#the-edge-local-ceiling-for-snmp-reads) or
allow-list. A refused target is counted under its rule and its result says which.

**Where to see it.** The Tracked devices page shows each device's state, how long it has been in it, the last round-trip
time and loss, what each check said and the device's uptime; `GET /api/tracker/devices` carries the same as
`reachability` on each device and a `reachability` section (settings, devices per state, the ICMP problem of each
poller, the probers' counters), and `GET /api/tracker/status` the same section. On `/metrics`:
`seshat_tracker_reach_devices{state}`, `_events_total{action}`, `_results_total`, `_samples_total`,
`_stale_results_total`, `_transitions_lost_total`, `_save_errors_total`, and for the server's own prober `_probes_total{check,result}`,
`_refused_total{rule}`, `_probes_cancelled_total`, `_send_failures_total`, `_icmp_available`, `_running`,
`_overruns_total` and `_max_lag_seconds`.

## IP inventory

The tracker's ICMP probe is also used by the [IP inventory sweep](ip-inventory.md), which compares the prefixes and IP addresses in NetBox with what answers: every address of a prefix you opt in is probed about once a day, and a change of class makes a `seshat.inventory` event. It is a separate feature with its own settings (`SESHAT_INVENTORY*`) and is off by default.


## Event-driven sightings

A tap behind the enrichment stage sees every trap, syslog message and flow record after the device
knowledge base stamped it. It does a dataset check and puts the event on a bounded queue: it never
blocks the hot path, never modifies or copies the event, and drops (and counts, in
`seshat_tracker_sighting_dropped_total`) when the queue is full. A worker applies the pack
patterns.

| Source (`seshat.tracker.source`) | What it means | Typical confidence |
|---|---|---|
| `poll-fdb` | read from a switch's forwarding table | 0.8 |
| `poll-arp` | read from a router or L3 switch's ARP/ND table | 0.9 |
| `poll-wireless` | read from a wireless controller's client table | 0.9 |
| `poll-subscriber` | read from a CMTS or OLT subscriber table | 0.9 |
| `api` | read from a controller or cloud API (UniFi, Meraki, Mist) | 0.9 |
| `trap` | reported by the device itself, as a trap or its syslog twin: MAC notification, port security, 802.1X success, link up/down, association | 0.6 to 0.9 by rule |
| `dhcp` | a DHCP server handed out the lease (MAC, IP, hostname, option 82 circuit and remote id, fingerprint) | 0.9 |
| `radius` | RADIUS or 802.1X accounting named the user, the MAC, the port or the AP | 0.85 to 0.95 |
| `ad` | a domain controller logged the user on from an IP (4624 interactive, unlock, RDP, cached; 4768) | 0.6 to 0.7 |
| `flow` | a flow record shows the IP active; with a MAC, an L3 binding | 0.5 |
| `oui`, `fingerprint` | the vendor from the IEEE registry; the device type from a DHCP fingerprint | 1.0, 0.4 to 0.7 |

Rules that ship: ISC dhcpd, Kea, Windows DHCP audit lines, a site `log()` line for DHCP
fingerprints and option 82, FreeRADIUS-style attribute text for wired and wireless accounting,
Windows Security 4624 and 4768 text, flow records, IF-MIB link traps, and for Cisco the
CISCO-MAC-NOTIFICATION-MIB trap, the CISCO-PORT-SECURITY-MIB trap and the matching syslog messages,
`LINK-3-UPDOWN`, 802.1X and MAB success, Catalyst 9800 client run state and `DOT11-6-ASSOC`.
Every sample message in the tests and in `seshat-gen sightings` is synthetic.

Two things are worth knowing about the Cisco MAC-notification trap. Its history varbind packs
11-byte records (operation, VLAN, MAC, port); the port field is read as a BRIDGE-MIB bridge port
number and mapped to an ifIndex through the device's last poll, falling back to the field as an
ifIndex when the device has no such bridge port. That reading is covered by synthetic fixtures; check it
against a real device of yours before relying on it. And a trap from a device the knowledge base does
not know cannot be attributed to a port, so it is ignored.

Option 82: the DHCP circuit and remote id are kept on the L3 interval (`circuit_id`, `remote_id`)
and shown in the lookup. They are not turned into a switch port because their format is
site-specific; they become a **circuit location** instead (see [CPE and access networks](#cpe-and-access-networks)). To make ISC dhcpd log them, add a statement such as
`log(info, concat("circuit-id=", binary-to-ascii(16, 8, ":", option agent.circuit-id), " remote-id=", binary-to-ascii(16, 8, ":", option agent.remote-id)));`
to the log line, and for fingerprints
`log(info, concat("dhcp-fingerprint mac=", binary-to-ascii(16, 8, ":", substring(hardware, 1, 6)), " opt55=", binary-to-ascii(10, 8, ",", option dhcp-parameter-request-list), " vendor-class=\"", option vendor-class-identifier, "\""));`.
Those two lines are examples for the patterns that ship; adapt them to your server and check the
output before relying on it.

## Wireless sources

Wireless clients come from four places, all stored as `tracker_wireless` intervals (AP, SSID, band,
channel, signal, VLAN, from/to) plus an L3 binding for the client address and identity hints (the user
name, and a host name when the controller knows one):

| Source | How | Pack |
|---|---|---|
| Cisco AireOS controller | SNMP, `bsnMobileStationTable` (user, VLAN, protocol), `bsnMobileStationStatsTable` (signal), `bsnAPTable` and `bsnAPIfTable` (AP name, channel) | `cisco/cisco-aireos-clients` |
| Cisco Catalyst 9800 | SNMP, `cldcClientTable` (CISCO-LWAPP-DOT11-CLIENT-MIB) with AP names from `cLApTable`; the table has no per-client signal | `cisco/cisco-c9800-clients` |
| Aruba controller | SNMP, `wlsxWlanStationTable` (BSSID, channel, VLAN, signal), mapped to the AP through `wlsxWlanAPBssidTable` and `wlsxWlanAPTable` | `hpe-aruba/aruba-wlan-stations` |
| Ruckus ZoneDirector / Unleashed | SNMP, `ruckusZDWLANStaTable` | `ruckus/ruckus-zd-stations` |
| UniFi, Meraki, Juniper Mist | controller or cloud HTTP API ([below](#cloud-and-controller-apis)) | `ubiquiti`, `cisco`, `juniper` |
| RADIUS accounting, controller syslog | [event-driven sightings](#event-driven-sightings) | `standard`, `cisco` |

All SNMP collectors are marked `experimental` in the pack and in the poll report: the table and column
numbers were read from the public MIB modules (see each pack's `mibs/SOURCES.md`) and the collectors are
tested against synthetic agents (`seshat-gen snmp-agent --profile wlc`), not against production
controllers. **Ruckus SmartZone** has no station table in its SNMP MIB (only an AP table), so it cannot be
followed by SNMP; use a controller API source for it when a profile exists. Controllers are bound by
classification: `os aireos`; `os ios-xe` with role `wireless-controller` (Catalyst 9800); vendor Aruba with
`os arubaos`; vendor Ruckus with product ZoneDirector. Set these on the device when the banner rule misses.

Access points are located by the switch port they are plugged into, like any device. The LLDP/CDP uplink
rule excludes the MACs learned behind an inter-switch port, and a port whose neighbour advertises
`wlan-access-point` is one of those ports (the stations bridged behind the AP are wireless, not wired, and
must not be located there). The AP's own address is the exception: when the neighbour's LLDP chassis id is
a MAC and that MAC is learned on the port, it is located on the port like any endpoint.

### Cloud and controller APIs

An **API source** reads the client list of a controller or cloud account over HTTPS and stores it with
`source` = `api`. The mapping from the JSON response to the wireless fields is pack data
(`api_collectors:` in the pack): path to the array, query, paging, rate limit,
authentication header, and a field map. Three profiles ship, all `experimental`, written from public API
descriptions and tested only against synthetic responses:

| Profile | Endpoint | Authentication | Paging |
|---|---|---|---|
| `ubiquiti/unifi-network-clients` | `<base>/proxy/network/api/s/<site>/stat/sta` (empty prefix on a standalone Network application) | API key in `X-API-KEY` | none |
| `cisco/meraki-network-clients` | `https://api.meraki.com/api/v1/networks/<network_id>/clients` | `Authorization: Bearer <key>` | `Link: rel=next` (same host only) |
| `juniper/mist-site-clients` | `https://api.mist.com/api/v1/sites/<site_id>/stats/clients` | `Authorization: Token <token>` | `page` and `limit` until a short page |

Configure a source with the API (admin or operator; there is no UI page yet):

```sh
curl -X PUT .../api/tracker/api-sources/branch-unifi -d '{
  "profile": "ubiquiti/unifi-network-clients", "base_url": "https://unifi.example.com",
  "params": {"site": "default"}, "secret": "<api key>", "site": "example-site-a",
  "interval_seconds": 300, "enabled": true }'
curl -X POST .../api/tracker/api-sources/branch-unifi/poll     # read now; returns the status
curl .../api/tracker/api-profiles                             # shipped profiles and their parameters
```

The `base_url` is shown as `scheme://[user:***@]host:port/***` on every read, for every role (the list, the answer to a save and to a
poll, the audit trail): its path and query, a reverse-proxy prefix or a token in them, are a secret as a whole. Send the form you read
back to keep them, a full URL to replace them; a `***` anywhere else in the path or query is refused, and so is the shown form with
another scheme, user, host or port than the stored one (enter the full URL). `last_error` and the log show a failed request's URL as
`scheme://host:port/***`. A path that literally contains `***` is written percent-encoded (`%2A%2A%2A`); a user name in the URL is
shown (only a password is hidden), so a token does not belong in the user-name position.
At rest the path and query are sealed for the source (its id) once every node that shares the configuration reads the sealed
form ([ha.md](ha.md)); until then they are stored as typed. A path that starts with `/~sealed~` is refused.

The credential is sealed with the secret key and never returned (`secret_set` says whether one is stored). Leaving `secret`
out of an update keeps it, with these exceptions: `"clear_secret": true` removes it, and an update that **re-points the source**
(another `profile`, another base URL scheme, host or port, or another `username`) drops it unless the same request supplies a new
`secret`, so a credential can never be sent to a destination chosen by someone who cannot read it. A source without a credential
saves (`secret_set` is false) but does not poll and sends nothing. Requests are GET only, to the base URL
you configured; a redirect or a paging link to another host is not followed, so the credential cannot leave
for another host.

The base URL is checked when it is saved and again when the connection is made (so a name that later resolves elsewhere is
refused too): loopback, link-local (169.254.0.0/16, fe80::/10), the unspecified address and cloud metadata addresses are
refused with an error that names `SESHAT_ALLOW_LOCAL_TARGETS`. Private (RFC 1918) addresses stay allowed. An administrator who
really polls a controller on the same host sets `SESHAT_ALLOW_LOCAL_TARGETS=1`. A self-signed controller certificate needs `"insecure_skip_verify": true`, which logs
nothing and is for evaluation only. Failures (rejected credential, HTTP 429, a response that is not the
expected array) are shown in the source's status and never stop the other sources.

## CPE and access networks

Subscribers behind a cable plant, a PON or a BNG have no switch port. Their location is a **circuit**:
`location.kind` = `circuit`, shown as **"Circuit <id> on <relay>"** with the usual age and source. A circuit
is stored in `tracker_location` (`kind` = `circuit`, with `circuit_id`, `remote_id`, `circuit_kind`) and the
modem or session address in `tracker_l3`. A MAC can have a wired and a circuit location at once (a host
behind an option 82 relay switch): the lookup leads with the switch port and still shows the circuit, with
its own age and source, in `location.circuit`.

| Source | What becomes a circuit | Pack / rule |
|---|---|---|
| DOCSIS CMTS | each registered cable modem (`docsIfCmtsCmStatusTable`): circuit `cm<index>`, the upstream channel interface as the port, the modem's management IP | `cablelabs/docsis-cmts-modems`, bound to role `cmts` |
| Huawei GPON OLT | each ONT with a management MAC (`HUAWEI-XPON-MIB`): circuit `ont<pon ifindex>-<ont id>`, serial number, PON port | `huawei-pon/huawei-gpon-onts`, bound to vendor Huawei with role `olt` |
| PPPoE through RADIUS accounting | the session: circuit = `Agent-Circuit-Id` (also `ADSL-Agent-Circuit-Id`), else `NAS-Port-Id`; the `Acct-Session-Id` is kept in the trace; `Framed-IP-Address` becomes the L3 binding and `User-Name` the user | sighting `radius-acct-pppoe` (standard) |
| DHCP option 82 | `circuit-id` / `remote-id` behind the relay (`via <address>`): circuit on the relay device, or on `relay:<address>` when the relay is not in the knowledge base | sighting `isc-dhcpd-ack` (standard) |

ONTs that report no management MAC cannot be keyed (the tracker is keyed on MACs) and are only counted in
the poll report (`skipped.unkeyed_subscribers`). **ZTE ZXAN** ONU tables are not implemented: no public
module text was available to check the numbers against, and the loader will not take an OID on faith. The
`subscriber` fact is the extension point if you have the module. CMTS and OLT devices are classified by
banner rules that are weak evidence; set the role (`cmts`, `olt`) on the device.

## Inventory trace

When a location resolves to a switch port, the lookup asks the inventory for the **cable trace** of that
interface and adds the far side to `location.trace[]`: interface to front port to rear port to patch panel
and so on, to the far-end interface or circuit, each hop with the device it is on and that device's room
and rack. The UI draws the chain as breadcrumbs. Details:

- NetBox only (the enabled `netbox` connector): the interface is found by device name and interface name
  (`/api/dcim/interfaces/?device=<name>&name=<ifName>`), then `/api/dcim/interfaces/{id}/trace/`; the
  device of each far-end termination is read once per trace for its role (a role containing "patch"
  turns `front_port` / `rear_port` hops into `patch_panel`), location and rack. The device names in the
  knowledge base must match NetBox's.
- **Nautobot: not implemented** (it has no equivalent trace endpoint); the lookup behaves as if the
  inventory had no trace.
- The result is cached per device and interface for `trace_ttl_minutes` (default 30, a tracker
  setting). An uncabled interface, an unknown interface and an inventory failure are cached for a minute,
  so a slow or broken NetBox costs at most one 4-second attempt a minute per port and the lookup still
  answers with the port description. It is read-only: only GETs are sent.
- Hops are hidden from the `user` role with the rest of the trace (`location.trace` redaction). The trace
  is looked up on Seshat; the portal's push and database modes carry only the stored port description.

## The interval model, freshness and history

Facts are stored as **intervals**: "this MAC was on this switch port in this VLAN from A to B".

- **Extend**: seeing the same fact again extends it (`last_confirmed`), whatever the source.
  Repeating an observation changes nothing else, so a replayed poll or a duplicate trap is harmless.
- **Close**: a different fact for the same entity closes the old interval at the new observation's
  time and opens another (a move). An observation older than what is already known elsewhere is
  stale evidence and is ignored. A `linkDown` closes every interval on that port. An IP seen on
  another MAC closes the first holder's interval; a DHCP acknowledgement for a new address ends the
  MAC's other addresses of that family.
- **Tolerance**: an entity that reappears at the place its interval closed within the tolerance
  window (default 10 minutes, a setting) continues that interval instead of opening a new one. A
  link flap or one poll that missed an FDB entry therefore leaves no hole in the history.
- **Expiry**: an interval nothing has confirmed for 7 days (a setting) is closed at its last
  confirmation. A DHCP lease that ended with no later confirmation closes at the lease end.
  Nothing is closed just because a poll did not see the entry: a laptop asleep for an hour still
  has its last known location, marked stale.

Every fact in a lookup carries the **provenance set**: `observed_at` (the last confirmation, not
when it was stored), `age_seconds` (computed by the server, so a client needs no synchronised
clock), `source`, `confidence` and `stale`. A fact is `stale` when its age exceeds
`stale_after_seconds` (default 30 minutes, a setting; the response states the value it used). The UI
shows "40 s ago via trap" and marks stale facts in words and with an icon. A client must never present
a stale fact as current. `data_as_of` is the newest observation in the store.

An IP or a user can match several devices, so a lookup returns one result per MAC, newest first.
No match is `200` with an empty list.

## Identity

- **Vendor**: the IEEE registry (MA-L, MA-M and MA-S, about 54,000 prefixes) is embedded. Refresh
  it with `make oui` at build time (offline: download `oui.csv`, `mam.csv`, `oui36.csv` from the
  IEEE and run `make oui OUI_DIR=<dir>`), or at run time with **Refresh OUI registry** or
  `POST /api/tracker/oui/refresh` (the only outbound request of the tracker), or upload a file with
  `POST /api/tracker/oui` (an IEEE CSV or the compact form). Settings can enable an automatic refresh
  every 30 days; it is off by default. A refreshed or uploaded registry is kept in the data
  directory and survives a restart.
- **Randomised MAC**: the locally-administered bit (`0x02` of the first octet) marks a privacy
  address. Those have no registered vendor and are shown as "Randomized MAC".
- **Device type**: from a DHCP fingerprint (option 55 request list, option 60 vendor class) through
  a built-in table. The table is small and coarse on purpose, built from widely
  published request-list patterns, with confidence capped at 0.7: it names an OS family, not a model.
  Extend it by adding rows and rebuilding.
- **Hostname** from DHCP, **user** from RADIUS or AD, as the sightings report them; the newest wins.

## Watch lists and approved devices

A **watch list** entry (MAC, IP or prefix such as `198.51.100.0/24`, user, hostname, vendor prefix or
vendor name) fires when a matching device appears or moves. It publishes a `seshat.tracker` event
with `event.action` `watch.hit` and `seshat.tracker.watch.{id,kind,value,label,reason}`, reason
`appeared` (a MAC never seen before), `moved` (a new location) or `seen`. The same entry stays quiet
for the same MAC and reason for 10 minutes. Route those events to a destination to be told; see
[`outputs.md`](outputs.md).

The **approved list** (MACs and vendor prefixes) is the set of devices you expect. Once it has an
entry, every other MAC that appears for the first time publishes `unknown.appeared`. An empty list
raises nothing unless "enforce approved" is set in the settings.

Other events: `interval-opened` and `interval-closed` always; `interval-extended` only if the
setting is on (high volume). The fields are in [`schema/fields.md`](schema/fields.md).

## Infrastructure roles

A device's **role** in the device record decides two things: which tracker binding (which collectors) it
gets, and whether it counts as infrastructure (a switch, router, firewall, controller or access point the
tracker already knows), so that a port whose neighbour is infrastructure is flagged as an uplink and
its MACs are not reported as end devices. Both use the same matching.

**Matching is by word.** The role is lower-cased, runs of white space are collapsed and the ends trimmed
(so "Backbone  Switch" is "backbone switch" when compared whole), and it is split into words on space,
`-`, `_`, `/`, `,`, `(`, `)`, `.` and `:`. It stands for a **role class** for each of these words:
`switch`, `router`, `firewall`, `ap`, `core`, `distribution`, and the two-word names `wireless controller`
(class `wireless-controller`) and `access point` (class `access-point`). "Backbone Switch" is `switch`;
"core-router" is `core` and `router`; "Edge_Firewall" is `firewall`; "Switch (Core), Stack" is `switch` and `core`;
"Switchboard" and "Storage Controller" are nothing (a word is matched whole).

**Bindings.** A pack binding with `applies_to: { role: X }` (packs.md)
applies to a device whose role equals `X` (as before) **or** has `X` among its classes. So the shipped
`role: switch` bindings cover "Backbone Switch". When more than one binding matches, the choice is always
the same for the same packs, in this order:

1. the higher binding `priority`;
2. at equal priority, the stronger class, in this fixed **class precedence**:
   a value equal to the whole role, then `switch`, `wireless-controller`, `firewall`, `router`, `access-point`, `ap`, `core`,
   `distribution`, then a class an include entry took from a pack (`olt`, `cmts`, ...), then a binding that names no role;
3. the lower binding id.

So an L3 "Switch/Router" gets the switch binding (and its bridge-table collectors), a "Firewall Router" the firewall
binding, a "Core Router" the router binding. The order of the words in the role never matters.

**Settings** (Tracked devices, *Settings and data*, *Infrastructure roles*; `GET/PUT /api/tracker/settings`,
fields `infra_roles_include` and `infra_roles_exclude`, both empty by default; operators and administrators change
them, every change is in the audit log as `tracker.settings.update` with the lists):

- `infra_roles_include`: entries `{"pattern": "Spine*", "as": "switch"}`. A device whose role matches the pattern also has
  the class `as`, so "Spine" takes the bindings of a switch and counts as infrastructure. `as` must be a class the
  system knows: one of the classes above, or a role value that a loaded pack binding uses (`olt`, `cmts`, ...); anything
  else is refused with `400` and the list of valid classes. Several entries may name one role: it then has all their classes.
- `infra_roles_exclude`: roles that are never infrastructure, such as `lab`. **Exclude wins over everything, and it
  also blocks exact equality**: an excluded role has no class and matches no binding's `role` value at all, not even a
  binding that names exactly that role. It does **not** affect bindings that name no role (a binding with only
  `vendor`, `os` or `model` still applies to the device).

The same lists decide what the role of a neighbour makes of the port facing it (an uplink, an infrastructure port or an endpoint; see "Neighbour roles" in the alerting guide): map a site's own abbreviation here once and it works for bindings and for port classes. A role in the exclude list is never an uplink neighbour, and since an exclude entry matches the whole role or any one word of it, a short entry also takes the real trunks whose neighbour role holds that word out of the uplinks: read the port's reason to see what decided.

A pattern matches the whole role or any one word of it; `*` stands for any run of characters (`wlc*`, `*gateway*`).
Blank lines and repeats are dropped; a pattern may be at most 64 characters (counted as characters, not bytes), a list
holds at most 100 entries, a pattern that is only `*` is refused, and control characters and invisible formatting
characters (zero-width, right-to-left overrides) are refused (400). The lists take effect at once, without a restart.

> **Warning: the generic words also catch roles that are not network devices.** `core`, `distribution`, `ap` and
> `firewall` (and `switch`, `router`) are matched anywhere in a role, so "Core Banking Server", "Distribution Warehouse"
> or "Ap Payments Database" count as infrastructure and bind a pack. Add such roles to `infra_roles_exclude`
> (`*banking*`, `distribution warehouse`, ...); it is the fix. Look at *Role* on the Tracked devices page and in the
> device detail to see how a role is read.

**Changing the lists can unbind devices.** A device that is enabled and loses its binding (an exclude entry, or a
removed mapping) stops being polled. `PUT /api/tracker/settings` answers with `unbound_enabled_devices`, the number of
enabled devices that had a binding before the change and have none after it, and the page shows a warning with the count.
The device's poll report then says why: `role "Lab Switch" is excluded by the tracker setting infra_roles_exclude`,
and switching such a device on is refused with the same words.

The server sends both lists to every edge that polls devices, with the devices (the edge's configuration etag covers
them), so an edge picks the same binding as the server; an older edge ignores them and keeps the default word matching.

**Seeing why.** `GET /api/tracker/devices` and the Tracked devices page show, for each device, `role_match`: `word` (the role
holds one of the words above), `setting` (only an include entry names it) or `none` (nothing matches, or the exclude list
names it), and `role_class`, the class it matched as (the class of the binding the device got, else its strongest class).
A device with no binding and no tracker settings is not on that page; `GET /api/devices/{id}` (and the device detail
sheet under Devices) carries `role_match`, `role_class` and `tracker_binding` for every device, so you can see why "Spine"
was not picked up.

### Binding on the classified vendor and OS

A binding that names a vendor compares the device record's own vendor and OS text, which an inventory import or an operator
wrote. When that text matches no vendor binding (an empty OS, a platform name spelled in a way the bindings do not list) and the
device has answered a poll with a `sysObjectID` or `sysDescr` that a classification rule of a pack recognises
(packs.md) with `medium` or `high` confidence, the binding, for the
tracker and for the metrics class, is chosen on the vendor and OS that rule gives. Nothing is written into the record: the
device detail and the Tracked devices list show the classified value next to the record's, with the rule and its confidence
(`classified`), `binding_basis` says `record` or `classified`, and the poll report names the rule (`classified_rule`) and says in
its note that the binding was chosen on the classified value. A device that gets a vendor binding this way runs that vendor's
collectors from its next poll (more SNMP requests per poll), and where the vendor's metric binding replaces a generic collector
its CPU or storage series change their labels (packs.md lists what
changes). There is no switch for it: a record that names the device's vendor and OS is bound on the record, always. The result is worked out when the device's identity first becomes known or changes and when
the packs are reloaded, not on every poll, and it costs no SNMP request. A device an edge polls is bound the same way, by an edge that has
been upgraded to the release that evaluates the rules: the edge reads the same `classify.yaml` files of the packs it received from
the server, takes the device's `sysObjectID` and `sysDescr` from its copy of the device record (the edge sends no extra SNMP
request for it), and applies the same decision as the server's own poller. Its poll results say which value the binding was chosen
on, and the device shows `binding_basis` `classified` with the classified value, exactly as for a device the server polls; what
the edge reports is shown and is never written into the record. An edge that has not been upgraded keeps binding on the record's
text alone, and its devices show `binding_basis` `record`: a server-only upgrade changes nothing for them. To see beforehand
what the upgrade of an edge changes, read `classified_preview` in `GET /api/tracker/devices`: a device whose edge does not evaluate
the rules (or whose edge group has not assigned it to a member yet) carries it when the classified value would change what the
device runs with: the tracker `binding` it would get, the `metric_collectors` it would run, and the `rule` and its `confidence`.
A class that stays the same is left out (a device whose record already matches a vendor's metric binding shows no
`metric_collectors` there), and a device without the field stays exactly as it is. The response's `classified_previews` counts
them: `devices`, and of those `tracker` and `metrics`. It is the server's reading, from its own copy of the record and its own
packs; an edge decides from the copies it has synchronised. The field goes away once the edge that polls the device reports that
it evaluates the rules. The identity on the record
comes from the knowledge base's Active SNMP polling (off by default, per site; [device-kb.md](device-kb.md)), which for a device an
edge owns is carried out through the edge, or from the [reachability probe](#the-identity-the-probe-reads), which reads both values in
the request it already sends and so classifies a device where Active SNMP polling is off: a device is classified once either has read its
`sysObjectID` and `sysDescr`. While neither has run for the device (the probes and Active SNMP polling are both off for the site, or
the first probe has not run), the device is bound on its record as before. Each
entry of `GET /api/tracker/devices` says whether its record has one (`has_identity`, and the record's `sys_object_id`), and the
response's `identity` section counts the listed devices `with` and `without`: the devices the rules can and cannot decide for. An edge-polled
device is bound from the classification at the first poll after the edge has synchronised the record, not necessarily the very
next poll. What an edge reported for its latest poll is known to the server node that received the result; another node shows what
the server itself computes from the same record and packs, which is the same value except while the edge's copy of the record or its
packs lag.

### The identity the probe reads

A device is classified from its own answers, its `sysObjectID` and `sysDescr` ([Binding on the classified vendor and OS](#binding-on-the-classified-vendor-and-os)).
The probe reads both in the request it already sends (one GET of `sysUpTime.0`, `sysDescr.0` and `sysObjectID.0`), with
every probe, and the server puts them on the device record as an SNMP fact: the same source and confidence as the answer
of the knowledge base's Active SNMP lookup, so a value an operator or an inventory entered is kept and the classification
rules read it as they read a looked-up one. A record is written only when a value differs from what it holds, so a probe
that finds the same identity again writes nothing. This is what classifies a device on a site where **Active SNMP
polling is off** (it is off by default, per site): the device is bound by the classification after its first probe, with
no further request to it. It works the same for a device an edge polls: the edge reports the two values with the probe's
record, and the server applies them after the checks it makes for every result of that edge (the edge owns the device
now, and the device is in the edge's site and VRF); an identity reported for a device the edge does not poll is refused
with the rest of the result and counted with the other refusals.

A device whose agent answers the uptime but not the two other objects (a `noSuchObject`, a value of another type) is up
as ever and keeps the identity it had. A device that refuses the larger request as a whole (an error status, or a v1 agent's noSuchName) is read with one more request, for
the uptime alone, and is asked for the identity again only once a day, so its uptime and restarts are still seen; silence and a rejected credential are not retried. Not covered: a site with the reachability probes **off** gets no identity from
this; it still needs Active SNMP polling for the site, or an inventory that gives the devices a vendor. An edge needs
to be of the release that sends the identity (an earlier edge sends none, and nothing changes for its devices); a server of
an earlier release ignores it.

## Roles and the API

| Endpoint | user | viewer | operator, admin |
|---|---|---|---|
| `GET /api/tracker/lookup?q=` | yes | yes | yes |
| `GET /api/tracker/export.csv?q=` | yes (its own query) | yes | yes |
| `POST /api/tracker/lookup/batch`, `GET /api/tracker/bindings` ([bulk reads](#bulk-reads-for-integrations)) | 403 | yes | yes |
| every other `GET` under `/api/tracker/` (status, settings, devices, ports, port history, sources, lists, OUI) | 403 | yes | yes |
| every `PUT`, `POST`, `PATCH` and `DELETE` under `/api/tracker/` (including poll-now and the polled-by settings) | 403 | 403 | yes |

`PUT /api/tracker/settings` (including the [infrastructure role lists](#infrastructure-roles)) is in the last row: operator and admin only, audited.

A `user` or `viewer` gets `403 forbidden` where the table says so, never an empty list. Every lookup, export and port history is written
to the audit log (who, what, when). Settings can hide facts from the `user` role (user name,
hostname, inventory trace, user history, IP history); the hidden paths are listed in the response's
`redactions` so the UI can say "hidden by policy". CSV cells that start with `=`, `+`, `-` or `@` are
prefixed with a quote so a spreadsheet does not run them. In the CSV export the `device` column is the name of the device a row
belongs to (a location's switch, or the polled device that reported an L3 binding) and `device_id` its id; where no name is known
`device` repeats the id, and both are empty for a row no device reported.

The endpoints are in `GET /api/openapi.json`. Operator and admin pages: **Device Tracker** in the
navigation (Lookup, Tracked devices, Port history, Watch lists, Approved devices).

## Reading the data from PostgreSQL

On PostgreSQL the schema `tracker_public` holds only views over the tracker tables
(`devices`, `sightings_current`, `intervals_location`, `intervals_l3`, `intervals_wireless`,
`intervals_user`; comment `seshat-tracker-contract 1`), created at start. Where the database user may
create roles, `tracker_portal_ro` (NOLOGIN, `USAGE` and `SELECT` on that schema only) is created
too; otherwise create it yourself with the statements in [`schema/tracker.md`](schema/tracker.md). On
SQLite, which has no schemas, the same views exist as `tracker_public_<view>`.

## MAC lookup: IP history and the most likely edge port

On a flat layer 2 network one MAC is learned on dozens of trunk and inter-switch ports, so a list of every port it was seen on is
noise. The MAC lookup answers two things for one MAC instead: its **IP history** and the **one switch port it is most likely plugged
into**, with a confidence and the reason. It is read-only.

- **API**: `GET /api/tracker/mac/{mac}` (any common notation: `aa:bb:cc:dd:ee:ff`, `aa-bb-…`, `aabb.ccdd.eeff`, `aabbccddeeff`) or
  `GET /api/tracker/mac?ip=<address>` (the address is resolved to its MAC first: the first MAC the caller may see answers,
  `resolved_from` and `other_macs` say what was resolved). Administrators, operators, viewers and API tokens holding `tracker.read`;
  limited to the caller's site/tenant scope like the lookup (a MAC with nothing in scope answers 404). Every call is audited
  (`tracker.mac_lookup`). Contract `seshat.tracker.mac` version 1.
- **MCP**: the read tool `locate_mac` (MAC or IP), which never reads a device.
- **UI**: Device Tracker, MAC lookup (`/tracker/mac`, linked from the Lookup tab; raw sightings collapsed by default). Not for the `user` role.

**What it reads.** Everything the tracker already holds for the MAC: the location intervals from polled forwarding tables, traps and
syslog sightings, the address intervals from polled ARP tables, DHCP sightings (with option 82 and the relay where the line carried
them), the history (up to 1000 intervals; `history_truncated` says when there were more), the port classes, the open locations per
port, and the inventory's cable trace (NetBox).

**IP history.** One row per address and VRF: first and last seen over every interval of that address, whether it is current, the
sources (`dhcp`, `poll-arp`, `trap`, `live-arp`, ...), the reporters (the router whose ARP table reported it, the DHCP relay, the
gateway) and the lease end where a DHCP sighting carried one. Newest first. A caller whose role hides `history.l3` gets no rows.

**The edge port.** Every port the MAC was seen on is judged; a **transit port is never chosen**:

| Rule | A port is discarded when |
|---|---|
| Neighbour | the port classes saw an LLDP/CDP neighbour on it that makes it an uplink |
| LAG | it is a port-channel or a member of one |
| Port class | the classes drop what is learned there: an uplink on structural evidence (inventory role, selector bridge rule, override) or an infrastructure override |
| Inventory cable | the inventory cables it to a switch, router or other network device (the cable trace of the best candidates, at most 8 per lookup) |
| Suggested interconnect | the interconnect detection suggests it |
| Many MACs / VLANs | it carries more than `mac_lookup.max_macs` MACs (default 16) or more than `mac_lookup.max_vlans` VLANs (default 4) in open locations (for a port with none, the count of an on-demand read) |

The ports that remain compete when their last sighting is within the stale window (`stale_after_seconds`) of the newest one; older
ones are **superseded** (the MAC moved). Among the competitors, in order: the **CPE port class** (an access port by the site's
access-port selector, a name or description match, rather than by default), **fewer MACs** on the port, the switch **furthest from
the core** (fewest uplink ports by the port classes), then the **newest sighting**.

Confidence: **high** when the winner is ahead on the port class or the MAC count, or alone; **medium** when only the distance from
the core or recency decided, when several MACs share the winning port (a hub, an unmanaged switch or a CPE bridge behind it), when the
switch's interface table is not known, or when the newest sighting is stale; **low** when nothing told two ports apart, or when every
port was a transit port (then there is no answer and the summary says so: the edge port is on a switch that was not read). The
answer carries the switch, port, VLANs, port description and trace, the one-line reason ("access port, 1 MAC, CPE port class, switch
with 2 uplink ports; seen on 14 transit ports that were discarded"), the number of transit ports discarded and, when the confidence
is not high, a **runner-up**. Every port with its verdict (`chosen`, `runner-up`, `candidate`, `superseded`, `discarded`) and reason
is in `sightings[]`, collapsed by default in the UI.

### On-demand reads

A lookup can also ask the switches directly, so it does not need tracker polling on every switch: `?live=1`. It runs only when
**both** the call asks and the tracker setting `mac_lookup.live` is on (Tracked devices, Settings, "Let the MAC lookup read switches and gateways on demand"; off by default; the thresholds and bounds below are in the same place, under MAC lookup, and in `PUT /api/tracker/settings`), and only for a caller holding the tracker
area (or a token holding `tracker.poll`, like Poll now); anyone else gets 403. `live_note` says why nothing ran when the setting is
off.

- **Forwarding table**: on the devices of the MAC's sites that a pack binding knows how to read (the devices that reported the MAC
  before first), `dot1qTpFdbPort` for **that one MAC** in each VLAN it is known in (or in every VLAN the device lists, at most 64),
  with GET requests of 16 objects, then `dot1dTpFdbPort` on a device without Q-BRIDGE, and the bridge port's interface. A device that
  keeps one bridge instance per VLAN behind a community suffix is read in its default context, unless
  `mac_lookup.live_vlan_contexts` is on (off by default): when the default context has no answer, the read opens the per-VLAN
  contexts (`community@vlan` on v1/v2c, the context `vlan-<id>` on v3) of the VLANs the MAC is known in, or else the VLANs
  CISCO-VTP-MIB lists, at most 8, each one more session. The read also counts the MACs the switch has on the port it found (in that
  VLAN, stopping above `max_macs`), so a port the store holds no open locations on still gets its MAC count and the transit rule (a port the store already counts is
  not walked). The per-VLAN contexts follow the device's binding: its context mode and its `v3_context_template` (default `vlan-${vlan}`).
- **ARP**: only when the store has no fresh address for the MAC, on its gateways (the devices whose ARP table reported it, and devices
  whose role names a router, gateway, firewall, L3 or core device): `ipNetToPhysicalPhysAddress`, then `ipNetToMediaPhysAddress`, at
  most 4096 rows each.

Bounds: at most `mac_lookup.live_max_devices` devices per lookup (default 16, at most 64), inside
`mac_lookup.live_timeout_seconds` (default 10, at most 60; a request in flight ends at that deadline, it does not run on for its own
timeout times its retries), one read of a device per `mac_lookup.live_min_interval_seconds` (default 30; kept per device, so the
forwarding-table and ARP reads of one device in one lookup count once, and a read that never started because the lookup's time ran
out does not hold the device), and the device's shared SNMP request budget. Sessions are bounded across lookups: at most
`mac_lookup.live_max_sessions` open on one node at once (default 16, at most 256) and 4 per caller, so ten concurrent lookups do not
open forty sessions; a read that waits for a session past the lookup's time is listed as skipped. Only devices the caller may see and a
pack binding can read (a device no binding reads is not listed at all). A device **an edge polls** is listed as skipped, unless
`mac_lookup.live_edges` is on (below); a device whose poller cannot be resolved is not read (skipped, never read from the server by
default). What was read is in `live[]` (device, read, status, requests, duration); what it found shows as the sources `live-fdb` and
`live-arp`. Nothing it reads is stored. The reads use the same read-only session as every poll (GET and GETBULK only).

What a live read costs and does not do:

- **The device's budget.** A forwarding-table read is a VLAN table walk (up to 4096 rows), one GET per 16 VLANs and a few GETs for the
  port; the MAC count is one more walk of the port's VLAN (up to 4096 rows). Against the default budget of 50 requests a second per
  device that is up to about a third of a second of the device's budget per read, shared with its scheduled polls.
- **It finds a MAC, it does not discover one.** A lookup reads the devices of the sites the MAC already has evidence in (a location,
  an address or an identity in scope). A MAC with no stored evidence at all has no site, so nothing is read and the answer is 404.

**Through an edge** (`mac_lookup.live_edges`, off by default): a device an edge polls is read through that edge's
[SNMP reads](edge.md#snmp-reads), with the site's own profile, as **one** read request per device and read (the edge's spacing outside a
window is one request per client and device per 60 seconds; the lookup counts as one client). The edge must have its SNMP reads on and
allow the device (its allow-list, its ceiling or the profile's networks); otherwise the read is listed with the edge's refusal. One
request means: the forwarding table is asked for the MAC in the VLANs it is known in plus `dot1dTpFdbPort`, with the bridge port table
and `ifName` walked in the same request (no VLAN discovery, no per-VLAN contexts and no MAC count through an edge); the ARP read walks
both ARP tables. Nothing changes on the edge.

### External sources

Three read-only sources outside the tracker, all off until the operator configures them in the environment of the server nodes (not in
the UI: their addresses and credentials are deployment facts), each bounded to 5 seconds per lookup and asked in parallel, at most 4 calls in flight per node, and an answer for one MAC reused for
30 seconds:

| Source | Variables | What it adds |
|---|---|---|
| Kea DHCP server (Control Agent with the `lease_cmds` hook) | `SESHAT_MACLOOKUP_KEA_URL`, `_NAME` (default `kea`), `_SITE`, `_USER`, `_PASSWORD` or `_PASSWORD_FILE` | its leases of the MAC (`lease4-get-by-hw-address`, then `lease6-get-by-hw-address` where the server has it) as `ip_history` rows of source `dhcp`, reporter `dhcp server <name>`, with the lease end |
| ISC Stork server (2.x), which asks the Kea servers it monitors | `SESHAT_MACLOOKUP_STORK_URL`, `_USER`, `_PASSWORD` or `_PASSWORD_FILE` (both required), `_NAME` (default `stork`), `_SITE` | its lease search (`GET /api/leases?text=<mac>`, after signing in with `POST /api/sessions`); a lookup that started from an address (`?ip=`) searches that address too. The current leases the MAC holds (not declined or expired-reclaimed ones; a DHCPv6 lease Kea stored without a hardware address is not shown, since nothing ties it to the MAC) become `ip_history` rows of source `dhcp`, reporter `stork <name> / <Kea server>` (the daemon label Stork gives), with the lease end. A Kea server Stork could not ask is named in `source_notes` beside the leases of the others |
| OpenSearch or Elasticsearch log store | `SESHAT_MACLOOKUP_LOGSTORE_URL`, `_INDEX` (index pattern), `_NAME`, `_SITE`, `_USER`, `_PASSWORD` or `_PASSWORD_FILE`, `_TIME_FIELD` (default `@timestamp`), `_MESSAGE_FIELD` (default `message`), `_MAX_DAYS` (default 90), `_MAX_HITS` (default 50, at most 500) | one `_search` for records whose message names the MAC in any common notation, newest first, as `log_history[]` (time, index, message cut to 1 KiB): history older than the tracker's own |

A source's results are shown only to a caller that may read its `_SITE`; a source without a site only to callers that are not limited
to some sites or tenants, and a limited caller's lookup does not ask it. A MAC only a source knows is still found. A source that fails is
named in `source_notes` and the lookup answers with the rest. A role that hides the IP history (`history.l3`) gets no `log_history` either. Nothing a source returns is stored. A bad variable of any source is logged at start and
**no** external source is used until it is fixed (the lookup runs on the tracker's own evidence). The MCP tool `locate_mac` (the same route, never with on-demand reads) gets them too.

**Stork** answers only a signed-in user: give the source a read-only Stork user of the internal authentication method (Stork's
"read-only" group is enough; the source only signs in and searches). The session cookie is kept in memory and reused while Stork
accepts it; a 401 signs in again, once (or uses the session another lookup made meanwhile). A 403 means the user may not search
leases and is named in `source_notes` without signing in again. Nothing is written to Stork or to the Kea servers.

#### Through an edge

Each source takes `_EDGE` (an edge id) or `_EDGE_GROUP` (an edge group id; one, not both), for example `SESHAT_MACLOOKUP_KEA_EDGE`,
`SESHAT_MACLOOKUP_STORK_EDGE_GROUP`, `SESHAT_MACLOOKUP_LOGSTORE_EDGE`. With it the source reaches its target **only** through that
edge's [relay](edge.md#relay): every connection of the source is a relay session of intent `read` to the URL's `host:port` (the
default port of the scheme when the URL has none), opened in the server's edge service as `POST /api/edges/{id}/relay` opens one,
and TLS runs on top of it with the certificate checked against the URL's host name. The server never connects to the target itself:
on a node without the edge service, or before it is up, the source fails with `relay_unavailable`. It needs no edge upgrade (any edge
of 0.30.0 or later). The audit log gets the records an API client's session gets, with actor `system` and caller
`system:mac-lookup`: `edge.relay` refused (code, class, `refusal_source`, the edge's message, the group member that answered), or a
start and an end record (bytes both ways, outcome; `group` and `members_tried` for a group), and `edge.relay.report` when the edge
sends its end notice.

**Who causes these sessions.** The sessions go through the same mode, allow-list, edge check, `max_streams` and HA path as an API
client's, but not through an API client's edge or group scope or its concurrent-session cap: the operator who set the variables
chose the edge and the target. Any caller allowed a MAC lookup that may see the source's `_SITE` (or, for a source without a site,
any caller not limited to some sites) makes the server open read sessions to that one target, at most 4 calls in flight per node and
none for a MAC answered in the last 30 seconds. Set `_SITE` to limit who can.

What the edge has to allow:

- the relay on, in mode `read` or `read+write`, with `max_streams` room for these sessions (a lookup opens one or two per source,
  kept at most 10 seconds idle);
- an allow-list entry for the URL's host and port **written the way the URL names it**. A URL that names a host
  (`https://dhcp.example.com:8000/`) needs a name-pinned entry, `dhcp.example.com@192.0.2.0/28:8000`; a URL with an address needs
  `192.0.2.10:8000` or a network that covers it;
- when the edge has an [edge-local ceiling](edge.md#the-edge-local-ceiling), the same name in the ceiling: a ceiling entry pinned to a
  name only keeps a pushed entry pinned to that same name, so a ceiling of `dhcp.example.com@192.0.2.0/28:8000` does not keep a
  pushed `192.0.2.10:8000` (or the reverse) and the relay answers `target_not_allowed`.

A refused session is named in `source_notes` with the relay's code as the edge service gave it, for example
`dhcp server kea: edge relay refused: target_not_allowed: ...`, `edge_offline` (no node holds the edge's control connection),
`limit_exceeded` (the edge's `max_streams`), `relay_disabled` or `dial_failed`; the lookup answers from its other sources. The same
bounds apply as without an edge (5 seconds per source and lookup, at most 4 calls in flight per node, 30 seconds of reuse).

**Windows DHCP** is not a source: it has no read-only HTTP API (its leases are read through PowerShell or WMI on the server). Forward its
DHCP audit log or events to Seshat's syslog listener instead (DHCP sightings), or reach it through an integration that exports leases.

## The read-only guarantee

- A collector can only express SNMP GET, GETNEXT and GETBULK on the OIDs it names; the pack loader
  rejects any key it does not know, so a pack cannot carry a command, a SET or a port action.
- The poller's `Session` interface has Get, GetNext and GetBulk and nothing else. A test scans the
  poll package, and the credential helper it uses, for any SNMP write call and fails the build if one
  appears. The synthetic agent answers read PDUs only.
- Credentials are the read-only SNMP polling profiles of Settings (`/api/connectors/snmp`): a v2c
  community or a v3 user. Use read-only credentials. Polling is enabled per KB device by an
  operator; Seshat never polls an unknown device. Each profile only ever polls its allowed networks
  (when none are listed, any device an operator enabled for tracking; never an address known only from
  traffic) and never loopback, link-local or multicast addresses ([details](device-kb.md#where-polling-is-allowed-to-go)).
- The [reachability probe](#reachability) is one SNMP GET of `sysUpTime.0`, `sysDescr.0` and `sysObjectID.0` through the same `Session` and an ICMP echo
  request; it sends nothing else to a device.
- The [pollers on an edge](edge.md#polling-on-the-edge) are these same pollers: the same `Session`, the same source
  scan, and the same never-poll, allowed-networks, allow-list and ceiling checks, made on the edge before a datagram leaves.
- The on-demand [SNMP reads through an edge](edge.md#snmp-reads) run on the same read-only `Session` and the same
  credential helper, take the same never-poll and allowed-networks checks on the edge, and are covered by the same
  source scan (it reads their package too).
- The on-demand reads of the [MAC lookup](#on-demand-reads) are GET and GETBULK requests through the same `Session` and the
  same credential and target checks as a poll; they write nothing to the store.
- CLI collectors are not implemented: where SNMP is not enough (for example some NX-OS tables), the
  binding says so and that data is simply not collected.
- **What the guarantee covers.** It is about what Seshat itself sends to network devices: its collectors, its
  poller and its API. It does not cover a session a client runs through an edge's
  [TCP relay](edge.md#relay). That is a separate capability, off on every edge until an administrator turns
  it on and lists the hosts it may reach. Seshat carries the client's bytes and originates no protocol
  traffic through it, so it cannot see or restrict what such a session does; a `read` intent that the client
  declares is recorded and checked against the edge's mode, not enforced inside the stream. An edge whose
  relay is off or in mode `read` refuses sessions that declare write intent.


## Limits

- Sightings taken from syslog, trap and flow events are bounded per sending address, because any host
  that can reach a listener can send a "DHCPACK"-style line: `SESHAT_TRACKER_SIGHTING_RATE`
  observations per second (default 1000, burst `SESHAT_TRACKER_SIGHTING_BURST`, default 5000) and
  `SESHAT_TRACKER_SIGHTING_MACS_PER_HOUR` distinct new MAC addresses per hour (default 50 000). Over a
  bound the observation is dropped and counted (`seshat_tracker_sightings_limited_total{reason}`,
  `rate` or `new_macs`); a renewal of a MAC the sender already introduced is never counted as new.
  Free-text fields (hostname, user, SSID, circuit ids) are clipped to 253 bytes. Identity rows with no
  remaining intervals and not seen for `tracker_interval_days` are removed by the retention job.
- The inventory trace is the port's `ifAlias` plus, with a NetBox connector, the cable trace
  ([above](#inventory-trace)); Nautobot has no trace.
- Wireless location comes from controller client tables (Cisco AireOS and 9800, Aruba, Ruckus
  ZoneDirector), the UniFi, Meraki and Mist APIs and association logs. Ruckus SmartZone has neither a
  station table nor an API profile. All of these collectors and profiles are experimental.
- There is no UI page for API sources yet (use the API), and the portal in push or database mode
  does not receive the NetBox cable trace or the circuit shown beside a wired location.
- Flow sightings are implemented and tested against synthetic flow events, and stay inert until a
  flow input produces `seshat.flow` events; enable them in the settings.
- In a multi-replica deployment pollers are spread only by the static `SESHAT_TRACKER_SHARD`
  setting; there is no automatic rebalancing. Devices an edge owns are left out of every shard.
- The Device Tracker portal ([`device-tracker-portal.md`](device-tracker-portal.md)) reads the tracker's
  tables and views in every data mode and receives pushed data into the same interval tables, so
  there is one set of tables and one set of `tracker_public` views. Its change feed
  (`tracker.Service.Stored`) wakes the push-sync publishers; with no portal configured it costs nothing.

## Scope on the lookup and the device routes

`GET /api/tracker/lookup`, the batch lookup, the prefix bindings, the CSV export, the device list, a device's ports, a port's history and poll-now all
answer only what the caller's scope allows, by the same test (a device is in scope when its site or its tenant is
listed). A device outside the scope answers `404 not_found`, the same as an id that does not exist, so a scoped
token cannot tell other sites' devices from missing ones; the device list leaves them out, and for a scoped caller
it does not list the SNMP credential profile names either. `PUT /api/tracker/devices/{id}` follows the same rule.
Routes that are not about one device (status, settings, watch and approved lists, API sources, OUI registry) and
the device inventory (`/api/devices*`) are not filtered: they stay operator-only (see
[`security.md`](security.md#api-tokens) for what a scoped operator token can still read and do). API tokens
and every account with the `user` role, local or SSO, are limited to their own site/tenant scope, and
an account with no scope sees nothing (a local `user` has no scope, so it sees nothing: use SSO groups
or a scoped token); administrators, operators and viewers see everything. The portal in `api` mode adds the signed-in user's scope
as repeated `site=` and `tenant=` parameters, and both scopes must allow a fact (a fact is visible when
its site or its tenant is listed). A device none of whose facts is visible is left out of the answer.
The response carries sites but not tenants, so a client cannot re-check a tenant scope itself; it
relies on this filtering.

A scope that admits every site and tenant (`*`) restricts nothing: such a token behaves like an operator session
(it also reads the ports and history of a device that has left the inventory, and gets the profile names).

Because the scope is the lookup's, **an API token with no scope sees nothing** on the device routes too, whatever
its role (the token list marks an unscoped `tracker:read` token with a warning). Give a token the sites and tenants
it needs, or `*` for all.

### Bulk reads for integrations

An integration that checks many devices at once (a DHCP manager comparing leases with what the network sees, a change tool
verifying a cutover) should not loop over the single lookup. Two calls serve it, both inside the caller's site/tenant scope and
both in the contract of [`schema/tracker.md`](schema/tracker.md) (field-level detail and examples there):

- `POST /api/tracker/lookup/batch` with `{"queries": [...]}` (up to 500 MACs, IPs, hostnames or users) returns one
  single-lookup answer per query, unchanged, in request order. A query with nothing visible to the caller is counted in
  `warnings`. One audit event (`tracker.lookup.batch`) records the count and a SHA-256 of the sorted queries, not the queries.
- `GET /api/tracker/bindings?site=<site>&prefix=<cidr>` returns the current ARP / ND / DHCP bindings of one site inside an
  IPv4 or IPv6 prefix, paged with an opaque cursor (default 500 rows, at most 5000; a short page with a cursor means "continue", only a null
  cursor is the end). The site must be inside the caller's scope (`403 out_of_scope`, also audited, as `denied`). One audit
  event (`tracker.bindings`) per page. An address that several devices report appears once per reporting device (each with its `device`). A batch is bounded too: history per item is the `history_limit` setting, at most
  2000 devices in all, body up to 256 KiB.

Both are open to admin, operator, viewer, `tracker:read` tokens and integration clients holding `tracker.bulk` (rate limited per call: a batch is one admit), and closed to the `user` role: they return many devices
per call, which the lookup page never needs. The DHCP sighting fields (`lease_expires`, `circuit_id`, `remote_id`,
`relay_agent`, `location.circuit`) are part of the answer. The audit action filter on the Audit page is exact, so enter
`tracker.lookup.batch` or `tracker.bindings` to see these events.

### Read-only integration tokens (`tracker:read`)

> New integrations should be registered as an **integration client** holding the capabilities `tracker.read` (and
> `tracker.poll` for poll-now, `tracker.bulk` for the batch lookup and prefix bindings): see [`integrations/README.md`](integrations/README.md). A `tracker:read` token is
> exactly a client with `tracker.read`, `tracker.poll` and `tracker.bulk` and keeps working unchanged; what follows describes it.

An integration that only needs to read the tracker (for example a change-planning tool that checks switches before a
cutover) should not hold an operator token, which can also change device settings, watch lists and approved lists.
Create a token with the role **`tracker:read`** (Settings, API tokens, or `POST /api/tokens` as an administrator):

```json
{"name": "cutover-check", "role": "tracker:read", "scope": {"sites": ["site-a"]}, "expires_in_days": 90}
```

It opens exactly these routes, within its site/tenant scope:

| Route | |
|---|---|
| `GET /api/tracker/lookup`, `GET /api/tracker/export.csv` | lookup and CSV export |
| `POST /api/tracker/lookup/batch`, `GET /api/tracker/bindings` | batch lookup and prefix bindings ([bulk reads](#bulk-reads-for-integrations)) |
| `GET /api/tracker/devices` | the device list |
| `GET /api/tracker/devices/{id}/ports` | a device's ports from the last full poll |
| `GET /api/tracker/ports/{device}/{ifindex}/history` | who has been on a port |
| `POST /api/tracker/devices/{id}/poll` | poll now: a read-only SNMP poll (no SET, no change on the device); for a device an edge owns, done by the edge, with the same answer plus `owner` and `results_stored` |

Every other route answers **403 `forbidden`** (never an empty list), including `PUT /api/tracker/devices/{id}`,
settings, watch and approved lists, the device page's endpoints tab (`GET /api/tracker/devices/{id}/endpoints`: its rows carry
watch-list and approved-list marks), the account routes, `/metrics` and the OpenAPI document.
Poll-now goes through the scheduler the UI's "Poll now" button uses: one poll of a device at a time (a second
request while one runs gets a report saying so), the shared limit on concurrent polls, and the polling target
policy and credential profiles of the site. For API tokens (this role and any other) it is limited further: a
device an operator switched off is refused with `409 device_disabled`, and one device is polled at most once every
60 seconds per Seshat instance, otherwise `429 rate_limited` with a `Retry-After` header. A signed-in session (the
UI button) is not subject to either rule. Every call is audited as `token:<name>`. `tracker:read` is a token role
only; an account cannot hold it. Data is not redacted for it (the `user` role's redactions do not apply), so scope
it as you would an operator token.

