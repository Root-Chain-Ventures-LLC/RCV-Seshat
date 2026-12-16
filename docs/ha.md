# High availability

Seshat runs as one box or as a cluster. This page is the operator's guide to **modes 1 and 2**
(built-in VRRP: active/standby and multi-VIP active/active) and **mode 3** (built-in BGP anycast,
[below](#mode-3-bgp-anycast)). **Mode 4** (external load balancer, Kubernetes) is [below](#mode-4); the
cluster-wide rules below apply to all four.

This page is about **server nodes**. The edge collectors of an [edge group](edge.md#edge-groups) can share a receiving address
with the same VRRP engine (modes 1 and 2, no BGP and no drain), but it is configured per group on the server, runs on the edges
and has its own health signals, key, ceiling and capabilities: see
[VRRP on the edges of a group](edge.md#vrrp-on-the-edges-of-a-group). The wire format, the failover timers and the differences from RFC 5798 below are the
same there.

| Mode | Mechanism | What the network must provide | Covered here |
|---|---|---|---|
| 1. Active/standby | built-in VRRP, one floating address, health-driven | a shared L2 segment, multicast allowed | yes |
| 2. Multi-VIP active/active | the same VRRP engine, one address per node; every node masters one and backs up the rest | the same | yes |
| 3. Anycast active/active | built-in BGP speaker announcing a /32 (/128) from every healthy node | BGP and ECMP on the router | yes, [Mode 3](#mode-3-bgp-anycast) |
| 4. External load balancer | `/api/health`, `/api/ready` (503 while draining), Helm chart, DSR guides | an LB that preserves the source IP | yes, [Mode 4](#mode-4) |

## What you get

- **One floating address (or several) that follows the healthiest node.** Senders (switches,
  firewalls, exporters) are pointed at the virtual address once and never reconfigured.
- **Health-driven failover, not just liveness.** A node whose database, listener, output or disk
  queue is in trouble lowers the priority it advertises, so a healthier node takes the address while
  the sick one is still running.
- **Drain.** One click (or `POST /api/cluster/drain`) moves a node's addresses to the others and
  keeps the node processing until its queues are empty, so it can be stopped or upgraded without
  losing what it already accepted. A normal stop (SIGTERM) does the same first.
- **One SNMPv3 identity per cluster.** One engine ID and one set of USM users, so a sender that
  fails over from one node to the other keeps authenticating.
- **Shared state.** In PostgreSQL mode the database is shared. In SQLite mode a small authenticated
  peer protocol replicates settings (including the installed vendor packs), v3 users, flow templates and the device knowledge base.

## Cluster-wide invariants (every mode)

These are in the specification (section 10) and the design follows from them:

1. **Source IP is preserved.** Nothing between the sender and Seshat may rewrite it (no SNAT). VRRP
   satisfies this by construction: the address is simply on the node. Seshat's inputs bind the
   wildcard address (`:1162`, `:1514`, `:2055`...), so a virtual address that appears later is served
   the moment it is programmed; a test proves it with a listener created before the address exists.
2. **Sender-to-node stickiness.** All traffic of one sender must keep reaching the same node, because
   per-sender state is local: SNMPv3 engine boots/time and replay windows, the flow template cache
   and sequence tracking, TCP and TLS syslog connections, rate-limit buckets. In VRRP modes the
   virtual address *is* the stickiness: a sender talks to one address, held by one node at a time.
   With several virtual addresses (mode 2) give each sender exactly one address; never spread one
   sender over two. In the ECMP modes the router must hash on the source address (at least
   source IP) so one exporter stays on one node.
3. **Flow templates are shared.** A node that takes over an exporter mid-stream must be able to decode
   the data records that follow, so templates are replicated (SQLite mode) or read from the shared
   database (PostgreSQL mode). Until a template is known, records are counted as
   `no_template` and dropped, exactly as for a new exporter.
4. **One SNMPv3 engine ID and one USM key set per cluster.** Stored in the settings, see below.
5. **Device knowledge base replicated, per-field last-writer-wins by observation time.**
6. **Graceful drain before stop; rolling upgrade without loss.**

Known limit: a node's local disk queue is not reachable while the node is down. Events already
queued on a failed node are delivered when it comes back. (The optional shared message bus described in
`outputs.md` removes the limit.)

## Requirements

| Need | Why | How to check |
|---|---|---|
| Nodes on the same L2 segment (VLAN) | VRRP is link-local: multicast `224.0.0.18` (IPv4) / `ff02::12` (IPv6), IP protocol **112** | `tcpdump -ni eth0 ip proto 112` on a node shows the other node's advertisements |
| The segment forwards that multicast | IGMP/MLD snooping switches must not prune it (VRRP speakers join the group); some virtual switches filter protocol 112 by default | same capture; check vSwitch/port-security settings |
| A free address in the interface's subnet | the virtual address; it must not be used by anything else | `ping` it first; it must not answer |
| `CAP_NET_ADMIN` and `CAP_NET_RAW` in the process's effective set | add/remove the address; raw IP protocol 112 and gratuitous ARP | the Cluster page shows the exact missing capability and never crashes |
| Host networking (containers) | the address is programmed onto the real interface | `network_mode: host` |

Not on a Linux host with a real interface (Kubernetes pod networking, a container without host
networking)? Use mode 3 or 4 instead; VRRP cannot work there and Seshat says why on the Cluster page.

### Containers

The image's default user is non-root and holds no capabilities, so run the HA services as root with
the two capabilities added (the example file does):

```yaml
network_mode: host
user: "0:0"
cap_add: [NET_ADMIN, NET_RAW]
stop_grace_period: 40s
```

See [`deploy/compose/ha-pair.example.yaml`](../deploy/compose/ha-pair.example.yaml). It starts two
nodes with their own data directories; because two nodes on one machine cannot share ports, the
example gives node-b shifted ports (on separate machines both use the defaults).

### systemd

With the `seshat` package ([`packaging.md`](packaging.md)) the unit runs as the unprivileged user `seshat`
with only `CAP_NET_BIND_SERVICE`. Add the two VRRP capabilities with the packaged drop-in
[`deploy/systemd/drop-ins/vrrp.conf`](../deploy/systemd/drop-ins/vrrp.conf):

```
install -D -m 0644 /usr/share/seshat/systemd/drop-ins/vrrp.conf /etc/systemd/system/seshat.service.d/vrrp.conf
systemctl daemon-reload && systemctl restart seshat
```

It adds `CAP_NET_ADMIN CAP_NET_RAW` to the ambient and bounding sets and `AF_PACKET` to the allowed
address families (gratuitous ARP), and carries a commented `ExecStopPost=` line for removing a virtual
address after a crash. Without the package,
[`deploy/systemd/seshat-ha.service.example`](../deploy/systemd/seshat-ha.service.example) is the same unit and
drop-in merged into one file, with the same sandbox (`SystemCallFilter`, `MemoryDenyWriteExecute`,
`ProtectSystem=strict`, ...) and `AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW`. The sandbox was exercised with
real VRRP (raw protocol 112 socket, address programming over netlink, release on stop) and the TCP-MD5 socket
option the BGP speaker sets. In Docker the HA examples run as root on the host network with every capability
dropped except those named in the file ([`hardening.md`](hardening.md)).

## Configuring VRRP

Everything cluster-wide is one setting (`cluster.vrrp`) edited under **Cluster > Configure** or with
`PUT /api/cluster/vrrp`. It is shared with the other nodes automatically (PostgreSQL: the database;
SQLite: the peer protocol), so you configure once.

```json
{
  "enabled": true,
  "instances": [
    {
      "name": "main",
      "vrid": 51,
      "vips": ["192.0.2.100"],
      "priorities": { "node-a": 150, "node-b": 100 },
      "advert_interval_ms": 1000
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `name` | label, lower-case letters, digits, `-` `_` |
| `vrid` | virtual router ID 1-255, **unique per instance and per VLAN**: another VRRP speaker (a router pair) using the same VRID on the segment would interfere. So would an [edge group's](edge.md#vrrp-on-the-edges-of-a-group) VRRP: do not give a server instance the VRID of an edge group whose members share its segment (the group's status warns about a VRID the cluster uses) |
| `interface` / `interfaces` | interface name; empty means "the interface whose subnet contains the first virtual address" (this is right for nearly everyone). `interfaces` overrides per node name when interface names differ (`eth0` here, `ens18` there) |
| `vips` | 1 to 20 addresses, one family per instance (use two instances for IPv4 and IPv6) |
| `priorities`, `default_priority` | base priority 1-254 per **node name**; a node not listed uses `default_priority` (100) |
| `preempt` (default true) | a higher priority node takes the address back; also lets a backup take it from a master whose priority has dropped. Health-driven failover needs it |
| `preempt_delay_ms` | wait this long before preempting a lower priority master (default 0: at once). A backup that keeps hearing the lower priority master restarts its master-down timer with every advertisement, so the delay is honoured however long it is; a master that stops advertising during the wait is replaced after the usual master-down interval |
| `advert_interval_ms` | 100 to 40950 in steps of 10; default 1000 |
| `auth` | sign advertisements, see below |

A node's **name** is `SESHAT_NODE_NAME` (default: the hostname). Priorities are keyed by it, so it
must be unique and stable. The node ID (kept in `<data dir>/node-id`) is what identifies the node
internally and never changes if you rename it.

### Mode 1: active/standby

One instance, the preferred node with the higher priority. When the preferred node comes back it
takes the address again (preemption, the default). With `preempt` off the address stays where it is
until you drain the node that holds it; note that without preemption a degraded master is *not*
replaced either (a backup defers to a live master whatever its priority), so keep preemption on if you
want health-driven failover.

### Mode 2: multi-VIP active/active

N instances, one virtual address each, and each node has the highest priority on one of them:

```json
"instances": [
  { "name": "vip-a", "vrid": 51, "vips": ["192.0.2.100"], "priorities": { "node-a": 150, "node-b": 100 } },
  { "name": "vip-b", "vrid": 52, "vips": ["192.0.2.101"], "priorities": { "node-a": 100, "node-b": 150 } }
]
```

Then **split your senders**: half the devices send to `192.0.2.100`, the other half to
`192.0.2.101`. Each sender uses exactly one address (stickiness). If a node dies, its address moves
to the other, which then serves both. The Cluster page shows every address, who holds it and the
state of every node on each instance, so you can see the split and the balance of senders you chose.

### Failover times

A backup takes over when it has heard nothing for `3 x advertisement interval + skew` (the skew is
`(256 - priority) / 256` of an interval). With the default 1 s that is 3.0 to 4.0 s for a crash or a
network cut; with 100 ms it is 0.3 to 0.4 s. A graceful stop or a drain sends a priority 0
advertisement and the backup takes over after the skew time alone (well under a second at the
defaults). The new master announces the address with gratuitous ARP (IPv4) or an unsolicited
neighbour advertisement (IPv6), three times, so switches and neighbours update at once.

Senders that keep state per connection (TCP, TLS syslog) reconnect; UDP senders do not notice
beyond the gap.

### What differs from RFC 5798 (and why)

- **No virtual MAC.** The address moves with the node's own MAC plus the announcements above (what
  keepalived does by default). It works with every switch; devices that cache the old MAC for a
  long time and ignore announcements are rare, and the mitigation is the announcement itself.
- **Priority 255 (address owner) is not used.** The address is always added by Seshat, so priorities
  are 1-254.
- **IPv6 needs no link-local virtual address.** The advertised addresses are the configured ones.
- **Optional trailer, node tag and authentication.** After the address list Seshat appends a small
  trailer: an 8-byte node tag, and (with `auth`) an HMAC-SHA256 keyed from `SESHAT_CLUSTER_SECRET`.
  RFC 5798 has no authentication (it was removed from the protocol in v3), so this is an extension
  **both ends must enable**: a node with `auth` and one without ignore each other (and both claim the
  address; see troubleshooting). The tag lets two processes that share one host and interface address
  tell each other apart; the HMAC is bound to the sender and group addresses. Enable `auth` when other
  hosts on the segment must not be able to steal the address: without it any host on the segment can
  forge an advertisement and take (or knock over) the virtual address, so **turn it on for every
  instance** (a first-time configuration saved through the API or the Configure dialog on a cluster that has
  a secret signs by default, an explicit `"auth": false` is kept, and an existing configuration is never
  switched by an edit that does not mention it; in the API an omitted `auth` means unsigned) whenever `SESHAT_CLUSTER_SECRET` is set (the Configure dialog does so for new instances,
  and Seshat logs a warning for every running instance that does not sign). The signature is not
  bound to a counter: an attacker on the same segment who captured an advertisement can replay it, which
  is why VRRP belongs on a segment you control. `"interop": true` (cluster-wide, API
  only) removes the trailer for the rare case of sharing a virtual router with a non-Seshat VRRPv3
  speaker; it disables `auth`.

## Health-driven failover

Every 2 s each node samples the same signals as `/api/ready`:

| Signal | Counts as failing when | Default penalty |
|---|---|---|
| database | the store does not answer | 100 |
| listeners | any input listener (HTTP, traps, syslog, flows) is not bound | 100 |
| outputs | a destination lags by more than 60 s | 40 |
| disk queue | a bounded queue has less than 10 % headroom | 40 |

A signal must fail **2 probes in a row** to count and pass **3 in a row** to clear (so a blip does not
move the address). Failing signals subtract their penalty from the node's base priority (never below
1) and the lower value is advertised at once. A healthier node with a higher advertised priority then
takes the address; when the sick node recovers it gets it back (with preemption).

**Tuning rule:** the penalty you want to trigger a failover must be larger than the gap between the
base priorities. With 150 and 100, an output lag (penalty 40) leaves the master at 110, still above
the backup: nothing moves, which is usually what you want for a slow destination. A dead database
(100) takes it to 50, below the backup: the address moves. Adjust under **Configure > Health-driven
failover**; a penalty of 0 turns a signal off. The node's health score (0 to 100) and the failing
components are shown per node on the Cluster page and exported as `seshat_cluster_health_score`.

## Drain, stop and rolling upgrade

**Drain** (Cluster page > Drain, or `POST /api/cluster/drain` with an optional `{"node": "<name or
id>"}`):

1. The node releases its virtual addresses (priority 0 advertisement) and stays out of the elections;
   the others take over.
2. It keeps listening and processing: what senders still address to it, and what is already queued,
   is handled and delivered.
3. The Cluster page shows `draining` with the queued event count, then `drained, queues empty`. Then
   it is safe to stop it.
4. `/api/ready` returns 503 (`cluster_drain: draining`) so a load balancer in front stops sending.

Undrain puts it back (it takes its addresses again if its priority is the highest). Drain is not
persisted: a restarted node starts active.

**Stopping** (SIGTERM, `docker stop`, `systemctl stop`) does the same first: release the addresses,
keep serving for `SESHAT_DRAIN_GRACE` (default 3 s; senders move to the other node), wait up to
`SESHAT_DRAIN_TIMEOUT` (default 20 s) for the output queues to empty, then shut the listeners down.
Give the service time for all of it (`stop_grace_period: 40s`, `TimeoutStopSec=40`). Whatever is still
queued stays on the disk queue and is delivered when the node returns.

**A killed or crashed process cannot release its address**, and with host networking the address then
stays on the interface of the dead node. While another node is master, a running Seshat node that
finds a leftover address on its own interface removes it; for a node that is down, add an
`ExecStopPost=-/usr/sbin/ip addr del <vip>/32 dev <if>` (the systemd example has it) or restart the
node. A machine that really died takes its addresses with it.

### Rolling upgrade, two nodes, no loss

1. On node-b (the one currently *not* holding the address, or either in mode 2): **Drain**, wait for
   `drained, queues empty`.
2. Stop it, upgrade the image or binary, start it. Migrations run once, under a lock, and they are
   additive within a release train; check the release notes before mixing versions for long. In SQLite
   mode the two nodes stay in sync across the versions ([hash schema](#rolling-upgrades-and-the-sync-hash-schema)).
   Metric history on a shared PostgreSQL (0.10.0 to the release with migration 0325): the series' last-sample time moves to a new
   table. A 0.10.0 node reads only the old column; while it is in the cluster the new nodes keep that column at most about 5 minutes
   behind (3-minute step), so it never shows a live series as stale, and they go back to one write an hour once it is upgraded
   (docs/metrics-store.md, "Last sample").
3. Wait until its row shows `active` and, in SQLite mode, the Cluster page shows the peer `in sync`.
4. Repeat for node-a. (With preemption the address returns to the preferred node on its own.)

### Rolling upgrade from 0.10.0: the metric history's open chunks

From the release after 0.10.0 the metric store writes an open chunk's new samples to a new table (`metric_tail`, migration 0326) instead of
rewriting the whole chunk row at every flush ([docs/metrics-store.md](metrics-store.md), "The write path and its WAL cost"). The migration only
adds tables, so a 0.10.0 node keeps working on the upgraded database, and the new nodes read everything 0.10.0 wrote. While both versions
run against one PostgreSQL:

- **A 0.10.0 node does not read tail rows.** For a series that a *new* node receives it sees the closed chunks (every hour that is over,
  at every resolution) and not the part still open: the last hour of raw samples, up to six hours of 5-minute buckets and up to a day of
  1-hour buckets of that node's open chunks are missing from its answers until the chunk closes (the new node then writes the whole
  row). Series the 0.10.0 node received itself are answered from its own memory, complete, as always. The merged answers (ranges, rates,
  top-N) therefore show a gap at the newest end for data held only by new nodes; the older data is whole.
- **What it never does** is return a wrong value or fail: it reads fewer rows, with no error. The latest-value reads (the fleet table, the
  device summaries) of a 0.10.0 node show such a series as unknown, or, in the first part of a new hour, with the value of the last
  closed chunk marked stale (older than the freshness bound); never as current. The node's own flush, retention and disk budget are unaffected.
- **Closing is a little later.** A head is closed by the clock two flush intervals after its window ends if no sample arrived for it in that
  time, so the whole chunk of a window reaches a 0.10.0 node about a minute later than before; for a device whose clock runs behind and keeps
  delivering samples of the ended window, up to an hour later.
- **The other direction is complete.** A new node reads the rows a 0.10.0 node wrote, including open chunk rows rewritten at every flush: they are
  chunk rows like any other, and the new node continues the series beside them (a restart or an upgrade in place starts a new run, whose
  chunk is merged with the earlier run's by time, as for any restart).
- **To keep a 0.10.0 node's view whole during the rollout**, set `SESHAT_METRICS_OPEN_CHUNKS=rewrite` on the new nodes until the last 0.10.0
  node is gone, then remove it. A node with it writes whole open chunks as 0.10.0 did (and none of the WAL saving); it still reads tail rows
  and folds those a former run left. Mixed nodes need nothing else.
- **A rollback** to 0.10.0 leaves the tail rows of the last run of each node unread: the open hour of data is missing in 0.10.0's answers until
  the next upgrade, when the node folds those rows into chunk rows at its first start (nothing is lost). Retention of a 0.10.0 node does not
  delete tail rows; the new release removes them.

### Rolling upgrade: uplink ports and the one-off close

An upgraded node judges the MACs it stores by the port classes (uplinks are not located, port-channels are weak, docs/device-tracker.md, "Uplinks
and port-channels on the server"); a node of an older release still locates every MAC a switch reports, trunk port-channels included, and moves it
between switches. The two write the same tables, so a mixed cluster works, but the older node keeps writing the rows the new rule avoids. The
one-off close of the open rows on uplink ports therefore waits until every live node lists the `tracker_port_roles` feature (the release that reads a neighbour's role through the tracker's role lists; it implies `tracker_uplink_rule`) in its heartbeat
(a node whose heartbeat is older than five minutes does not count); until then it does nothing and tries again at the next pass. A SQLite node, or a
cluster of one, is ready at once; each node of a cluster of SQLite peers runs the close for its own rows (the job's state is node-local and not replicated), and on a shared database one node runs it for all. Closing a port's rows because an operator set it to uplink does not wait: it is the operator's explicit decision.

### Rolling upgrade: sealed URL paths

The path and query of the URLs that carry a secret in their path (HTTP destinations, inventory connectors, event subscriptions,
Device Tracker API sources) can be stored sealed. A node of an earlier release cannot open that form: it would send the request
to the sealed text as a path (nothing secret leaves, but the request fails). So a save writes the sealed form only while every
node that shares the configuration lists the `url_tail_sealed` feature: on a shared database every live node (a heartbeat in
the last five minutes), and with SQLite peers every configured peer, each having answered. Until then a save writes the path as
typed, as the earlier release does, and every node reads both forms. Nothing is rewritten at start: a URL is sealed by its next
save after the last node was upgraded. A node of the earlier release that is started again later (after its heartbeat expired)
cannot use the sealed rows; upgrade it, or save the objects again once it is gone. No migration.

### Rolling upgrade from 0.12.1: how a poll is stored

A poll's MAC table is stored in batches (a few multi-row statements per few hundred MACs instead of several statements per MAC; the tracker store's
`Apply`). It writes the same tables and columns as 0.12.1 (no migration), so a 0.12.1 node and an upgraded node can store polls at the same time:

- The result of a poll is the same rows and the same changes either way. The batch path decides the timestamps against the stored row (a row another
  node confirmed later is not moved back, the identity's first seen only goes back and its last seen only forward), so two nodes never lose each
  other's newer confirmation.
- A batch sends its rows in a fixed order (interval rows by id, then identity rows by MAC), a 0.12.1 node writes them MAC by MAC; the order makes deadlocks rare, it does not rule them out. If two nodes store
  polls of the same MACs at the same moment, PostgreSQL may pick one of the two transactions as the victim of a deadlock: nothing of it is written, the
  upgraded node repeats its transaction (up to five times), and a 0.12.1 node reports a failed store that is sent again. A device is polled by one node
  at a time, so this is a window of one rollout, not a steady state.

### Rolling upgrade from 0.11.x: correlation rules and port classes

The release that adds correlation rules (incidents) and port classes (migrations 0327 and 0328) only adds tables, so a 0.11.x node keeps working on
the upgraded database and the new nodes read everything it wrote ([alerting.md](alerting.md#correlation-rules)). While both run against one
database:

- **A 0.11.x node does not know the `correlation` kind.** It skips an enabled correlation rule when it loads the rules (it logs `rule skipped` and
  `seshat_alert_rules_invalid` counts it) and never reads the member log (`alert_member_signals`), so a member of a correlation rule can never become
  an alert of its own on it. A starter or a rule left disabled costs it nothing.
- **Correlation rules take effect when every node runs this release.** Every node advertises `alert_correlation` in its cluster heartbeat. While a live node of a
  shared database lacks it, correlation is paused: an upgraded leader holds incidents back (`suppressed: correlation:paused`) and suppresses no member alert,
  so each port notifies as it did before, and the rule's status says "correlation paused". It is the safe state, because a 0.11.x leader would clear the suppression
  of the members' alerts on its next pass and page every port beside the incident. When the last older node is upgraded the suppression applies within seconds, and the incidents held back are released then: **each is notified once, in addition to the
  per-port pages already sent during the pause** (one extra notification per incident). A node that was decommissioned instead of upgraded keeps correlation
  paused until its heartbeat is five minutes old.
  SQLite nodes each have their own file, so nothing pauses there.
- **While a 0.11.x node holds the leader lease, no correlation rule opens, grows or resolves an incident**: members that went down in that time are
  logged by the upgraded nodes and folded when an upgraded node leads. Incidents already open stay open, are listed and are notified like any alert
  (they are ordinary alerts); an incident that should have resolved in the meantime resolves at the first pass of an upgraded leader. Upgrade the node that
  holds the lease last, or move the lease with a drain, to keep this window short.
- **A 0.11.x node never reads port classes** (`port_class_obs`, `port_class_selectors`, `port_class_overrides`); its device pages show no class and its
  interface rows are unchanged. Interface rows written by the new release carry two more optional fields (the LAG and the role of an interface in the
  inventory) that the older release ignores.
- **SQLite peers.** The devices section's hash schema is 2: it also covers the LAG and the role of an interface. The two nodes compare at the lower of their schemas (the older form), so they agree while no interface has either; a row from an older peer never wipes a LAG or role an inventory gave an interface here (the merge keeps whichever side has them); once an inventory gives one, a 0.11.x peer's digest cannot match for that device (it ignores the fields) and the Cluster page shows the devices section behind until the peer is upgraded. Nothing is lost.
- **A rollback** to 0.11.x leaves the new tables unread; open incidents then stay open as plain alerts until closed by hand or until the rule is deleted.

### Rolling upgrade: address bindings per reporting device (migration 0332)

Migration 0332 adds the nullable column `tracker_l3.device_id` (metadata only, no index and no rewrite) and recreates the `intervals_l3` view; it is expand-only, so a
0.12.x or 0.11.x node keeps working on the upgraded database. The new release keys a polled ARP binding by `(ip, vrf, device_id)` (see
[device-tracker.md](device-tracker.md#address-bindings-one-view-per-reporting-device)). While both versions write to one database:

- **A node of the previous release does not write the column**: its rows have `device_id` NULL, and it still keeps one open row per address,
  closing the rows of every device when it stores another MAC for the address. Until it is upgraded the old churn is possible again for the
  addresses it polls (one close and one insert per changed MAC), never a wrong binding; the new nodes adopt the rows it leaves behind (a row
  with no device is adopted by the first device that reports the same MAC, closed when a device reports another).
- **Readers**: a new node reads several open rows for an address when several devices report it; an old node reading the same table reads
  them all as well (its queries do not assume one) and shows the MACs of every row, with no device.
- **Push sync (portal)**: the `intervals_l3` entity gains an optional `device_id` as its last column: a record carries the key only for a binding that has a
  device, so a row without one is encoded and hashed exactly as before the column. A sender with the column and a receiver without it: the receiver
  ignores the key (contract rule: unknown keys are ignored). A sender without the column and a receiver with it: the key is absent and the receiver stores
  NULL. After the upgrade the sender re-sends **no** legacy row: only a row that has a device (a new binding, or a legacy one a device adopted) is sent, once.
  The contract version stays 1. Expect the table to hold up to N rows for an address that N devices report (one per reporting device), on the portal too.
- **PostgreSQL views**: `tracker_public.intervals_l3` gains `device_id` when the new node starts and recreates the views. A node of the previous
  release that restarts during the rollout recreates the views without the column. Until the next node of this release starts, lookups on the new
  nodes read NULL for `device_id` (a minute at a time), and the push sync skips `intervals_l3` (it keeps its state for it and sends the other entities as
  usual) rather than send the bindings without their devices; a snapshot in that state fails and is retried.

### Rolling upgrade: role areas (what an operator may change)

This release makes what the `operator` role may change a set of areas an administrator assigns ([Role areas](security.md#role-areas)). There is no
migration: the choice is one setting (`auth.role_areas`) and one marker setting, both ignored by a node of the previous release.

- **A node of the previous release** keeps its fixed rules: an operator may change alerting, port classes, the Device Tracker, devices and the inbox
  there, and nothing else. A mixed cluster is therefore at least as strict as the new rules for the new areas (an operator's write in an
  area the new default opens answers `403` on an old node and works on a new one, so a load balancer in front can show it intermittently), and **looser**
  where an administrator took one of those five areas away from operators: the old node still grants it. The Role permissions card, and the
  answer of `PUT /api/permissions/roles`, say so when a grant drops one of the five; the narrowing applies on every node once all run this release.
- **Who gains the new areas.** Only an operator that is not limited to some sites or tenants: an operator token without a scope, or with a site or tenant scope, and a single-sign-on operator without scope `*`, are refused the global areas (`403 out_of_scope`) on a new node as before, whatever the default. A token created with scope `*` gains them ([Scoped operators](security.md#role-areas)).
- **From a new node's first start** operators hold the default of the deployment (`operations`, or what `SESHAT_ROLE_AREAS_DEFAULT` says) until an
  administrator chooses. To start the new nodes with the old behaviour, either set `SESHAT_ROLE_AREAS_DEFAULT=as-before` (Helm: `roleAreasDefault`;
  package: `seshat.env`) before the first new node starts, or seed the setting in the database before it (`auth.role_areas` =
  `{"v":1,"operator":{"preset":"as-before"}}`). A value stored by an administrator is never overridden by the variable.
- **One audit entry per cluster** (`role_areas.default_applied`): the first node to start claims it in a marker setting, writes it, then marks it done; if
  that node dies in between, the next start (after two minutes) writes it. A later release that changes what a preset grants is announced the same way
  (`role_areas.preset_changed`).
- **SQLite mode (peer protocol)**: settings replicate by modification time, last writer wins, and the audit log is per node. A narrowing of operator
  permissions is therefore only as fast as the replication: after changing it, check the value on every node (`GET /api/permissions`, `version`), and
  expect the marker and its audit entry once per node, not once per cluster.
- **Downgrade**: the settings sit unused on a node of the previous release; operators go back to the five areas. Nothing needs undoing.

## What is shared, SQLite versus PostgreSQL

| Data | PostgreSQL mode (shared database) | SQLite mode (peer protocol) |
|---|---|---|
| Settings (branding, input settings, connectors, `cluster.vrrp`, ...) | one copy | replicated, last writer wins per setting by modification time |
| SNMP engine ID | one copy, generated once | each node generates one if alone; **the numerically lowest wins everywhere** so a node joining adopts the cluster's (the peer join runs before the inputs start) |
| SNMPv3 users, registered sender engine IDs | one copy | replicated; deletes are remembered (tombstones) and not undone; needs the same `SESHAT_SECRET_KEY` |
| Flow templates | one copy | replicated, newer template wins; loaded into the running decoder |
| Device knowledge base | one copy | replicated per field, last writer wins by observation time; deletes are remembered; bare "unknown sender" stubs stay local |
| Routes, destinations | one copy | **not replicated**: configure the same ones on each node (the output queues are local anyway) |
| Users, sessions, audit log | one copy | **per node**: create the same administrators on each node (or use SSO); sign in to the node you administer |
| Event data and queues | local disk queue per node, never in the database | the same |
| Cluster membership and health | heartbeat rows in the database | exchanged over the peer link |

**Device knowledge base copies with the same stamp (PostgreSQL mode).** A node adopts a stored device copy that is newer than its own. When the stamps are equal but the documents differ (for example the same host names in another order, which is meaningful because the first host name is the display name), the copy with the smaller digest wins on every node; a node that holds the winner while the store holds the other rewrites the winner once, and the others adopt it, after which nobody writes. The digest covers the replicated content, the order of the lists, the inventory object ids and the pack. A node on the previous release never adopts an equal stamp, so in a mixed cluster it may keep another order in memory than the stored one until its own next change; the stored document still stops changing.

**Cause, impact and update notifications (migration 0330).** The incident reasoning adds three tables (`alert_evidence`, `alert_incident_detail`, `alert_notify_refs`), expand-only and unread by a 0.11.x node. Every replica appends the evidence events it receives and the leader reads them when it decides an incident, so a leader change keeps the conclusion; the leader's own bookkeeping of what the last update said is in the database. A 0.11.x node ignores the new `cause`, `impact` and `escalate` fields of a rule and the `incident_update_s` setting (it skips correlation rules anyway), and the `alert_correlation` gate above still holds incidents back, with their cause, until every node has the release.

### The peer protocol (SQLite mode)

Enable it by setting, on every node (the same values except the peer lists):

```
SESHAT_NODE_NAME=node-a
SESHAT_CLUSTER_SECRET=<16+ characters, identical on every node>
SESHAT_CLUSTER_PEERS=http://192.0.2.12:8080          # the nodes' API addresses, comma separated; an entry equal to SESHAT_CLUSTER_ADVERTISE is skipped
SESHAT_CLUSTER_ADVERTISE=http://192.0.2.11:8080      # this node's own address (shown to the peers)
SESHAT_SECRET_KEY=<identical on every node>
```

- It is served on the API port under `/cluster/v1/`, outside the session API. Requests carry a
  timestamp, a random nonce and an HMAC-SHA256 (cluster secret) over method, path, timestamp, caller
  and nonce; a node accepts each nonce once (for four and a half minutes, longer than the clock-skew
  window), so a captured request, including `POST /cluster/v1/drain`, cannot be replayed. A request that
  changes state must carry a nonce. Responses carry an HMAC over the body **and the request it answers**
  (method, path, timestamp, nonce), so a response captured for one request does not verify for another.
  A wrong secret is rejected with 401 and the page says so. Every node holds the same secret and can
  therefore speak as any node: the secret is a cluster credential, not a per-node one.
- **Run it on a private network.** There is no encryption: the payloads are configuration (secrets in
  them are sealed under `SESHAT_SECRET_KEY`), device facts and node status, readable by anyone who can
  see the link. Put the nodes on a private segment, or front the API with TLS and use `https://` peer
  URLs (a private CA must be in the system trust store). Seshat logs a warning at start for every peer
  configured as plain `http://` on a non-loopback address.
- **Upgrading from 0.1.0.** A node that has the nonce rejects state-changing calls (drain, undrain)
  from one that does not, and a node that signs with the nonce rejects an older node's unbound
  responses; sync between the two resumes by itself once both are upgraded. Upgrade the nodes one
  after the other, back to back. The replay cache is in memory: a captured request stays replayable for
  up to about two and a half minutes after the receiving node restarts (the signed timestamp window), the
  same bound as without the nonce.
- Each node pulls from every peer every `SESHAT_CLUSTER_SYNC_INTERVAL` (default 5 s) after comparing
  content digests, so a quiet cluster costs one small request per peer; a mismatching section is
  transferred and merged. The same exchange runs once, before the inputs start, when a node boots
  (**join sync**), so a new node starts with the cluster's engine ID, v3 users and templates.
- The page shows per peer: link state, how long ago the data last matched (`in sync` or `N s
  behind`), which sections are in step, and the last error (a different `SESHAT_SECRET_KEY` is called
  out because sealed values cannot move between such nodes).
- Conflicts: a setting, v3 user or template is taken from whichever node modified it last; a device
  field from whichever observed it last (ties broken by confidence, source, then value, so every node
  makes the same choice). Addresses and hostnames of a device are unioned. Devices are matched by
  scope and address, engine ID or serial, never by internal ID.

### Rolling upgrades and the sync hash schema

**Rolling upgrades are supported from the previous release** (for example 0.8.x to the next one). A cluster
on 0.5 or older must go through 0.6 or later first: those releases hash the device records differently and never
report their devices in sync with a newer node.

During a rolling upgrade the two nodes run different releases for a while. The peer protocol keeps
them in step by comparing digests of the same *form*:

- Each replicated section (settings, SNMP, flow templates, devices) has a **hash schema** number: the
  version of the rule that turns the section into a digest. Every section is schema 1 today; that is the
  form releases 0.6.0 through 0.8.1 compute, and those releases send no schema at all, so a peer that names
  none (or an answer that reports none) is schema 1.
- A node asks for a peer's digest naming the schemas it knows (`GET /cluster/v1/digest?schemas=devices:2,...`).
  The answering node hashes each section at the **lower** of the two numbers and reports what it used
  (`hash_schemas`). The newer node then compares its own digest in the older form, so fields only the newer
  release knows cannot keep a mixed pair "not in sync".
- When a section is compared below the node's own schema, the peer's entry in `GET /api/cluster` carries
  `hash_schemas` (section to the schema it was compared at) and the Cluster page shows it next to the peer.
- The data itself still travels whole: an older node ignores fields it does not know, and a newer node fills
  them in once the older one is upgraded (the digests then differ again and the next round transfers them).


### The edge relay across nodes

An edge keeps one control connection (and, for the [relay](edge.md#relay), one short-lived pair of streams
per session) to *a* node, whichever one the load balancer, the anycast route or the VRRP address gives it.
A client's relay request may arrive at a different node. The node that receives it mints the request, asks
its peers which of them holds the edge's control connection (a small signed `POST` under
`/cluster/v1/ext/`), and has that node send the request down. The edge tags its answers with the ID of
the node that minted the request; whichever node receives an answer or a stream passes it on to that node
over the same signed peer protocol. A relay session therefore works whichever nodes the edge and the client
reach, at the price of one extra hop between nodes for the session's bytes when they differ. If no node holds
the edge's control connection the client gets `edge_offline`.

- The calls that carry a request or an answer (small JSON bodies) are signed together with a hash of the body,
  and the receiving node refuses them unless the body matches. The streams that carry a session's bytes are not
  covered by the signature (they are the client's own TLS or SSH, or plain bytes if the target speaks a plain
  protocol).
- Relay forwarding is refused towards a peer configured as plain `http://` on a non-loopback address, unless
  `SESHAT_CLUSTER_ALLOW_PLAIN_RELAY=1` says the link between the nodes is private enough. Use `https://` peer URLs
  or a private segment.
- Needs the peer protocol (`SESHAT_CLUSTER_PEERS` and `SESHAT_CLUSTER_SECRET`). The relay's bytes cross the
  link between nodes as the client sent them (inside the client's own TLS or SSH, unless the target speaks a
  plain protocol): the peer protocol signs requests but does not encrypt, so keep it on a private network or
  use `https://` peer URLs, as for the rest of it.
- With PostgreSQL and no peers configured, a node knows only its own control connections: point every edge
  and every client at one node (or an address that reaches one node at a time, such as the active-standby
  address), or configure the peers.
- Sessions do not survive the loss of a node: the client's connection ends and the audit entry says
  `edge_dropped`.

### Edge streams: one writer per series

An edge's stream requests (`POST /api/edge/v1/stream`) go wherever the load balancer sends them, so with several
nodes consecutive requests of one edge land on different nodes. Every node that takes a sample of a series builds
its own open chunk of it and writes it (the [metric store](metrics-store.md) keys a chunk by node, so the copies do
not collide): with N nodes taking an edge's stream, its series are written N times, and the database sees N times the
rows, the updates and the write-ahead log. Each series should have one writer.

**What the server does.** The node that holds the edge's control connection is the edge's *owner*. A node that
receives a stream request for an edge it does not hold asks its peers who does (the same question the relay asks,
answered from a short per-edge cache) and, if the owner is a node of this release, passes the request to it over the
signed peer protocol: the body as received (compressed, at most 8 MiB; a bigger one is taken where it arrived), in a
body the cluster layer has signed. The owner takes it as if it had arrived there (same lock, same decoding, same
sequence check, same pipeline), and its answer is what the edge gets: `accepted`, `duplicates`, `rejected` and
`last_seq` are the owner's, and an owner that is busy answers 503 with `Retry-After` as it would to the edge. The
forwarding node does no decoding and no enrichment; forwarding is per request, in the stream handler, and nothing
runs in the pipeline for it.

**Accept everything, block nothing.** A request is taken on the node that received it, whatever the reason, when
nobody holds the edge's control connection (the edge is reconnecting), when the holder is a node of release 0.10.0
(it does not know the forwarded request, so it never gets one; the holder question is answered with the header
`X-Seshat-Stream-Fwd: 1` by nodes that do), when the owner does not take the request within three seconds (a request
it did not take is not processed there: it sees the connection close), when the owner answers with an error before it
started, or when the body is over 8 MiB. Data is never dropped or refused because a peer is down. While that lasts the
edge's series have more than one writer again (as before this release), and the counters below say so. A forwarded
request is never forwarded again; one that reaches a node that does not hold the edge is taken there. One failure is
not retried locally: an owner that took the request and then failed (its node died mid-request) gets the edge a
`502 peer_failed`, because part of the batch may be processed already. Delivery is therefore **at least once** in that
case: the owner writes the edge's sequence mark at the end of a request, so the edge's resend after such a failure
repeats the events the dead owner had already handed on. The same holds for a node that dies mid-request without any
forwarding. An owner that is busy with the edge's previous request answers `503 busy` with `Retry-After`, which the
edge retries; the forwarding node does not take the request itself while the owner is working on the edge's stream.
The forwarder's three-second bound covers the transfer of the body to the owner and the owner's first reaction, not the
owner's wait for the edge's lock.

**What the edge view shows on each node.** The heartbeat of an edge reaches one node and its stream another, so the figures
of `GET /api/edges` (queue depth, lag, dropped, link state) come from the newest observation of any node, stored with the
edge's other statistics, and say in `figures` which node observed them and how old they are; a node never answers zero for
a heartbeat it did not receive. They agree on every node within one heartbeat interval plus about 2 s
([Which figures every node shows](edge.md#which-figures-every-node-shows-and-how-old-they-are)). In a rolling upgrade a node
of the previous release stores only the queue depth and link state: the answer is then marked `partial`. A node of the
previous release answers from its own memory as before (zero for a heartbeat it did not receive); upgrade all nodes to get the
same figures everywhere.

**Sequence and duplicates.** The edge's sequence mark is kept per node in memory and per edge in the shared database,
which a node advances before it answers. Before this release a node compared a batch with the mark it had loaded the
first time it saw the edge, so with requests alternating between nodes a batch resent after a lost answer was judged
against a stale mark on the other node (its events were taken again), and a node that sat out more than 200 000
sequence numbers refused the next batch as an implausible jump. A node now reads the stored mark of the edge on every
request (it is already part of the edge row it authenticates against) and uses the higher of the two. The two other
per-edge numbers that decide whether a record is plausible are on the edge's row for the same reason: an armed
`POST /api/edges/{id}/resync` and the sequence numbers the edge declared dropped in its heartbeats (`drop_budget`), so
they take effect on the node that takes the stream, whichever node the operator's request or the heartbeat reached. With
forwarding the owner sees every request, so this only matters while a request is taken somewhere else (the fallbacks
above).

**Peer links.** The batch crosses the link between the nodes as the edge sent it (compressed, inside the edge's own
TLS to the receiving node only, not to the owner), so it needs the same permission as the relay: `https://` peer URLs
or a private segment with `SESHAT_CLUSTER_ALLOW_PLAIN_RELAY=1`. Towards a plain `http://` non-loopback peer without
it the node cannot even ask who holds the edge, and takes every request itself.

**What it does not do.** It does not move the edge's control connection, and it does not elect owners: the owner is
wherever the edge's control request landed, and moves when the edge reconnects (the series then have two writers
for as long as the old node's open chunks last, as before). It needs the peer protocol (`SESHAT_CLUSTER_PEERS` and
`SESHAT_CLUSTER_SECRET`); without peers every node takes what it gets. During a rolling upgrade from 0.10.0 a 0.10.0
node never receives a forwarded request and a new node never forwards to it, so the edges held by 0.10.0 nodes keep
writing from whichever node the load balancer picks until their node is upgraded.

**Observing it.** `seshat_edge_stream_requests_total{result}` on every node: `local_owner` (this node holds the edge),
`forwarded` (handed over and answered by the owner), `received_forwarded` and `received_misdirected` (taken here for
another node; the second means this node no longer held the edge), the fallbacks `local_no_holder`,
`local_unsupported_peer`, `local_owner_unreachable`, `local_oversize`, `local_peer_link_refused` (the link to a peer is plain
http and not allowed; logged once per peer per ten minutes), and `forward_failed`. The fallbacks should stay
near zero with a healthy cluster; a steady rate means some edges have more than one writer. `GET /api/edges` carries
`throughput.stream_forwarded_per_min` and `throughput.stream_local_fallback_per_min` per edge.

**Idle bodies are bounded by the server.** A node reads an edge's stream body before it takes the edge's lock and
aborts a body that delivers no bytes for 15 s (`408`, nothing taken; the edge resends), so a stalled upload, or a proxy that
holds a chunked request open, cannot make the edge's next requests answer `503 busy`. This holds on the node that received the
request and on the owner of a forwarded one: a forwarding node reads and bounds the whole body before it hands it over, and
the owner already has the whole body when it takes the lock. A body over 8 MiB is not handed over: the forwarding node takes it itself (`local_oversize`), under the same bounds. Watch `seshat_edge_stream_busy_total` (should stay at zero),
`seshat_edge_stream_idle_body_aborted_total` (a steady rate means an edge or a proxy in front of it stalls uploads) and
`seshat_edge_stream_request_duration_seconds{outcome}`; a request over 2 s is logged with where its time went
([edge.md](edge.md#the-stream)). A 0.10.0 node does not do this; during a rolling upgrade it behaves as before.

**Pin an edge to one node at the load balancer as well.** A balancer that hashes on the edge's id sends all of its
requests to one node, so forwarding is rarely needed (and the answer stays right when the peers are down). Every edge
request carries `X-Seshat-Edge: <edge id>`. On Kubernetes the Helm chart renders a separate Ingress for `/api/edge/`
that does this for ingress-nginx (`ui.edgeIngress`, on by default when there are several replicas; see
[kubernetes.md](kubernetes.md#several-replicas-and-edges)). Any IngressClass name works: with `nginxHash: auto` the chart
hashes unless the class name is another controller's, and `nginxHash: true` forces it. When the Ingress is rendered without a
hash, the `helm` NOTES say so: the edges are then not pinned (the peer hand-over above still keeps one writer per series
when `cluster.enabled`). Elsewhere:

- nginx: `upstream seshat { hash $http_x_seshat_edge consistent; server ...; }` for `location /api/edge/`.
- HAProxy: `balance hdr(X-Seshat-Edge)` (with `hash-type consistent`) in the backend that serves `/api/edge/`.
- Envoy / Contour: a `ring_hash` or `maglev` load balancing policy with the hash policy on the header `x-seshat-edge`.
- A cloud load balancer that can only hash the source address still works: an edge's requests come from one address.

Hashing on the source address works too (an edge's requests come from one address), but it pins badly behind NAT or a
shared egress: many edges behind one address all land on one node. Prefer the header. The hash is also worth setting
because forwarding costs a hop: the batch (compressed, up to 8 MiB) crosses the link between the nodes and is held in
memory on the receiving node while it does, and the owner's answer comes back the same way, so with N nodes and no
hash about (N-1)/N of an edge's volume takes that extra trip.

A hash on the header does not need the nodes to agree on anything and survives a node leaving (consistent hashing
moves only the edges that were on it). It is an optimisation: forwarding is what makes the result right whatever the
balancer does.

### SNMP reads across nodes

The SNMP reads ([edge.md](edge.md#snmp-reads)) ride the same control channel, so a request that enters any node reaches the
node that holds the edge's connection. Nothing is stored for them: a window is a sealed, self-checking id every node can
verify, and the rates are counted on the edge, which sees every request whichever node it came through. The one thing
kept is each caller's window epoch (a setting in the shared database), so that revoking a caller's windows takes effect on
every node. An edge's answer can be large (a walk of 10,000 rows is a couple of MiB): when it lands on another node
than the one that asked, the peer protocol carries it as a signed body of up to 20 MiB.

## Mode 3: BGP anycast

Every healthy node announces the **same** service address (a /32, and a /128 for IPv6) to your
routers with BGP. The routers install one equal-cost path per node and spread senders over them
(ECMP). A node that is unhealthy, drained, stopping or has lost a listener or the database
**withdraws** the route, so the routers stop sending to it. There is no shared L2 segment, no
multicast and no virtual address to fail over: the nodes can be in different racks, subnets or
sites. The speaker is [GoBGP](https://github.com/osrg/gobgp) (Apache-2.0) embedded in the Seshat
process as a library; there is no second daemon to run.

### Requirements

| Need | Why | How to check |
|---|---|---|
| A router (or several) that speaks BGP and does ECMP | it holds the paths and spreads senders over them | `show ip route <service address>` lists one next hop per Seshat node |
| An AS number for the nodes (a private one, 64512-65534 or 4200000000-4294967294) and one for the router | eBGP between the router and the nodes; all nodes share one AS, each has its own router ID | router config: [`deploy/network/bgp/`](../deploy/network/bgp/) |
| IP reachability from each node to the router address(es) it peers with | the TCP session; Seshat connects out to the neighbour (port 179) | `ip route get <router address>` on the node |
| `CAP_NET_ADMIN` in the process's effective set | adds the service addresses to the loopback, and sets the TCP-MD5 key on the session | the BGP panel on the Cluster page shows the exact missing capability and never crashes |
| Host networking (containers) | the service address goes on the host's loopback so the wildcard listeners answer on it | `network_mode: host` |
| The same `SESHAT_SECRET_KEY` on every node | the neighbour passwords are sealed with it in the shared configuration | same as for SNMPv3 users |

With the `seshat` package, the drop-in
[`deploy/systemd/drop-ins/anycast-bgp.conf`](../deploy/systemd/drop-ins/anycast-bgp.conf) adds
`CAP_NET_ADMIN` (install it as `/etc/systemd/system/seshat.service.d/anycast-bgp.conf`, like the VRRP one).
`CAP_NET_RAW` and multicast are **not** needed (that is VRRP). If the process cannot add an address
to the loopback and the address is not already there, that prefix is **not announced** (announcing an
address the node does not answer on would attract traffic into a black hole) and the panel says why.
You may provision the addresses yourself (`ip addr add 198.51.100.10/32 dev lo`, or a systemd
network unit) and turn programming off (`program_addresses: false`); Seshat then only checks that
they are present.

The `deploy/compose/ha-anycast.example.yaml` file runs two nodes on one host for a trial;
[`deploy/network/bgp/`](../deploy/network/bgp/) has the router side for FRR, Cisco IOS-XE, Juniper
Junos, Arista EOS, MikroTik RouterOS and VyOS.

### Configuring it

Cluster page > BGP anycast > Configure (or `PUT /api/cluster/bgp`). The configuration is
cluster-wide: it is stored in the `cluster.bgp` setting, shared in PostgreSQL mode and replicated
in SQLite mode, so every node gets it within seconds. Only the router ID differs per node.

| Field | Meaning |
|---|---|
| `enabled`, `local_as` | the speaker and Seshat's AS (eBGP: it must differ from the router's) |
| `router_id`, `router_ids` | the BGP identifier (an IPv4 address) and per-node overrides by node name. Must be unique among the nodes; use each node's own address |
| `neighbors[]` | `address`, `remote_as`, optional `password` (TCP-MD5, RFC 2385: stored sealed with AES-256-GCM keyed from `SESHAT_SECRET_KEY`, **never returned** by the API; omit to keep it, `clear_password` to drop it), `multihop_ttl` (0 or 1: directly connected; 2-255: multihop eBGP), `ttl_security` (GTSM, RFC 5082: **on by default for a neighbour added now** when it is directly connected eBGP, so its router must send TTL 255 too, for example FRR/Cisco `ttl-security hops 1`; neighbours stored before this setting existed were set to `false` on upgrade; `false` also for a router that cannot do GTSM or a neighbour further away; see [`hardening.md`](hardening.md#bgp-anycast-speaker)), `hold_time_seconds` (default **9**) and `keepalive_seconds` (default a third of the hold time), `port` (179), `local_address`, `description`. A neighbour's address family decides what is announced to it: an IPv4 neighbour carries the /32s, an IPv6 neighbour the /128s. For both families configure two sessions |
| `prefixes[]` | the anycast service addresses: `prefix` (`/32` or `/128`), `communities` (`64512:100`, `no-export`...), `med`, `local_pref` (iBGP only) |
| `withdraw.on` | which conditions withdraw: `score`, `listeners`, `store` (default all) and `drain` (always; it cannot be removed) |
| `withdraw.min_health_score` | withdraw while the node's health score is below this (default **70**; the score is the one on the Cluster page and `seshat_cluster_health_score`) |
| `withdraw.min_up_seconds` | hysteresis: after process start and after every withdrawal the node must be continuously healthy this long (default **15**) before it announces again; 0 disables it |
| `program_addresses`, `address_interface` | add the prefixes to this interface (default `lo`) while the speaker runs, and remove them when it stops |
| `listen_port`, `listen_addresses` | also accept sessions the routers initiate (default off: Seshat connects out; port 179 needs `CAP_NET_BIND_SERVICE`) |

Sessions are started by Seshat (leave `listen_port` off): configure the router passive towards the nodes, so it
never initiates, which matters with TTL security because the library's listener does not answer with TTL 255. Import
only the service prefixes from the nodes (prefix-list examples in the router configs). Seshat accepts and ignores
whatever the router sends.

### When a node announces and withdraws

The speaker is driven by the same health report as VRRP priorities (probes every 2 s, a component
must fail 2 probes in a row to count and pass 3 in a row to clear). A node announces only while
**none** of the enabled conditions holds, in this order of precedence:

| Reason (metric label) | Condition |
|---|---|
| `drain` | an administrator drained the node, or the process is stopping (SIGTERM) |
| `store` | the database does not answer |
| `listeners` | an input listener (HTTP, traps, syslog, flows) is not bound |
| `unhealthy` | the health score is below `min_health_score` |
| `manual` | an operator withdrew it (see below) |
| `address` | a prefix whose address is not on the host and could not be added |
| `holddown` (state, not a withdrawal) | healthy, but not yet for `min_up_seconds` |

Withdrawals are sent at once (a BGP UPDATE with the prefixes withdrawn); a drain or SIGTERM
withdraws before anything else, then the node keeps serving for `SESHAT_DRAIN_GRACE` (3 s) while the
router converges and senders move, then flushes its queues. Re-announcing waits for the hold-down,
so a node that flaps between healthy and unhealthy never flaps the routes: the minimum up time
restarts every time it goes unhealthy.

**Manual override** (admin; Cluster page buttons with a confirmation and a required reason, or
`POST /api/cluster/bgp/withdraw` `{"reason": "..."}` and `POST /api/cluster/bgp/announce`):

- *Withdraw* keeps this node's prefixes withdrawn, whatever its health, until you resume.
- *Resume automatic* (`announce` without `force`) hands control back to the rules; if the node has
  been healthy for the minimum up time it announces immediately.
- *Force announce* (`{"force": true, "reason": "..."}`) announces regardless of health and the
  hold-down, for example to bring traffic back to the only node left. A drain still withdraws.

Overrides act on the node that serves the request and are not persisted: a restarted node follows
the rules again. (The reason is shown on the page and recorded in the audit log.)

### Failover timing (default timers)

| Event | What the routers see | Traffic moves after |
|---|---|---|
| Graceful stop (SIGTERM), drain, manual withdraw | a BGP UPDATE withdrawing the prefixes, immediately | the router's convergence time, normally well under a second to a few seconds; the node keeps serving `SESHAT_DRAIN_GRACE` (3 s) in the meantime |
| Node unhealthy (database, listener, score) | a withdrawal after 2 failed probes | 2 to 4 s of detection plus the router's convergence |
| Process killed | the TCP session is reset by the host: routes are removed at once | the router's convergence |
| Host powered off or cable pulled | nothing until the hold timer expires (**9 s**, negotiated down from the router's value) | up to 9 s; BFD would make it sub-second but is **not part of Seshat** (see below) |
| Node recovers | an announcement after the health probes clear (3 probes, about 6 s) plus the minimum up time (15 s) | about 20 s after the fault is gone |
| Process start | an announcement 15 s after start (the hold-down), once the listeners are bound | |

UDP senders lose the datagrams sent to a dead node during the detection time; there is no
retransmission. TCP and TLS syslog senders reconnect. **BFD** is out of scope: Seshat does not
speak it. If you need sub-second detection of a dead host, run BFD between the router and the
node's host with the operating system's own BFD (for example FRR's `bfdd` on the host) and keep the
hold timer as the backstop; the router examples show where the BFD line goes.

### ECMP, stickiness and locality

Invariant 2 above (sender-to-node stickiness) is now the router's job. Configure the router so that
**one sender always hashes to the same node**:

- Hash on at least the **source address** (an L3 hash of source and destination address does this;
  adding transport ports is fine for UDP senders that keep their source port but spreads one
  exporter's flows over several nodes if it uses several source ports, so prefer source and
  destination address only). The default of most routers is per-flow hashing on the L3/L4 tuple:
  check yours. On a Linux router use `net.ipv4.fib_multipath_hash_policy=0` (and the `net.ipv6`
  twin), which hashes source and destination address.
- Use **resilient (consistent) hashing** where the platform has it. With plain modulo hashing, adding
  or removing one of N next hops re-assigns most senders (about (N-1)/N of them); with resilient
  hashing only the senders of the removed path move, and a returning node takes back only its share.
- Multipath for eBGP with the same neighbouring AS needs no relaxation; with different AS numbers per
  node you need the platform's `multipath-relax` equivalent. The examples use one AS for all nodes.

What happens when a sender moves (a node was added, removed, withdrew or came back):

- **Flows (NetFlow/IPFIX/sFlow).** Templates are shared between the nodes (replicated every few
  seconds in SQLite mode, read from the database in PostgreSQL mode), so the new node can decode the
  moved exporter's data records at once. A template learned in the last replication interval may not
  have arrived: records using it are counted as `no_template` and dropped until it has, or until the
  exporter re-sends it. The loss is therefore **at most one template refresh interval** of that
  exporter's flows (typically 20 s to 10 min depending on the exporter), usually much less.
  Sequence-number gap tracking restarts on the new node.
- **SNMPv3.** One engine ID and one USM key set per cluster are shared (see Cluster-wide
  invariants). A sender that moves keeps authenticating and an inform's response matches the engine
  ID it cached. This is why **`SESHAT_SECRET_KEY` and the SNMP engine ID must be cluster-wide**.
- **Syslog.** UDP continues on the new node; TCP and TLS connections are reset by the move and the
  sender reconnects (standard behaviour).
- **Per-sender rate limits and counters** restart on the new node.

*Locality.* Anycast gives the nearest replica for free when the routers see paths of different cost:
each site's router peers with its local nodes and carries the remote ones over the WAN (or iBGP) at
a worse cost, so senders go to the replica in their site and only cross the WAN when no local one is
announcing. Steer with the attributes Seshat can set per prefix: `med` (lower wins between paths from
the same neighbouring AS), `communities` (match them in the routers' import policy to set a higher
local preference for the site-local group, or to keep a prefix inside a site with `no-export`), and
for different node groups use different prefixes. Keep the number of nodes per site at two or more
so a withdrawal does not push a site's senders over the WAN.

### Rolling upgrade with withdraw-first

1. On the node to upgrade: **Drain** (Cluster page, or `POST /api/cluster/drain`). The prefixes are
   withdrawn at once; the node keeps processing until the page shows `drained, queues empty`. (A
   manual *Withdraw* would also move the senders but does not wait for the queues.)
2. Check on the router that the node's next hop is gone from the ECMP set.
3. Stop it, upgrade, start it. It comes up withdrawn, announces 15 s after its listeners are bound,
   and the Cluster page shows `announcing` and the session `established`.
4. Check that the router lists the node again, then repeat with the next node. With at least two
   other healthy nodes the senders never see a gap; with one other node, plan for its capacity.

Stopping a node (SIGTERM, `docker stop`, `systemctl stop`) does the first step by itself: withdraw,
serve for the grace period, flush, exit. A drain first just lets you see it happen.

### Metrics, API and the page

| Metric | Meaning |
|---|---|
| `seshat_bgp_session_state{neighbor}` | 0 not running, 1 idle, 2 connect, 3 active, 4 opensent, 5 openconfirm, **6 established** |
| `seshat_bgp_prefix_announced{prefix}` | 1 while the prefix is announced, 0 while withdrawn |
| `seshat_bgp_withdrawals_total{reason}` | `unhealthy`, `listeners`, `store`, `drain`, `manual`, `address`, `disabled`, `shutdown` |

Alert on `seshat_bgp_session_state != 6` for more than a minute, on
`sum(seshat_bgp_prefix_announced{prefix="198.51.100.10/32"}) < 2` (fewer than two replicas
announcing) and on `increase(seshat_bgp_withdrawals_total[10m]) > 3` (flapping).

API: `GET /api/cluster/bgp` (admin, operator, viewer: speaker state, neighbours with session state, uptime,
prefixes sent and received, flaps and the last error, prefixes with the reason for any withdrawal,
the configuration without passwords, the other nodes' states), `PUT /api/cluster/bgp`,
`POST /api/cluster/bgp/withdraw`, `POST /api/cluster/bgp/announce` (admin). The Cluster page shows
the same in the BGP anycast panel.


### Troubleshooting (mode 3)

| Symptom | Likely cause |
|---|---|
| Session stays `active` or `connect` | the router is not reachable, or filters TCP 179; check `ip route get`, the router's neighbour config and ACLs; with a password, both sides must have the same key and the process needs `CAP_NET_ADMIN`; a neighbour with TTL security on (the default for one added now) never completes the session with a router that does not do GTSM (it sends TTL 1): enable GTSM on the router or set `ttl_security` to `false` for that neighbour; the status shows a hint after 30 s |
| Session flaps with a `hold timer expired` event | the keepalive is lost: raise the hold time, check the path MTU and CPU starvation of the node |
| Session `established` but the router has no route | the router's inbound prefix-list does not permit the /32 (/128), or the prefix is withdrawn on this node (the panel says why) |
| Prefix shown `withdrawn: address` | the process can not add the address to the loopback (capability) and it is not there; grant `NET_ADMIN`, or add the address yourself and set `program_addresses` to false |
| Only one path in the router's table | `maximum-paths` is 1 (the default on several platforms), or the paths differ in AS path length or origin; see the router examples |
| One exporter's flows land on two nodes | the router hashes on ports as well, or a different hash for IPv6; fix the hash (see above) |
| Neighbour shows `error: the stored password can not be opened` | `SESHAT_SECRET_KEY` on this node differs from the node that saved the configuration |
| Nothing is announced after start | the 15 s hold-down, a listener that is not bound yet, or the node is drained |

## Mode 4

Mode 4 hands the spreading and the failover to a load balancer you already have. Seshat's part is
to be a good back end: honest health signals, a graceful drain, no dependence on which replica gets
a packet, and a loud failure when the balancer rewrites source addresses.

### Contract with the load balancer

| Endpoint | Meaning |
|---|---|
| `GET /api/health` | liveness: `200 {"ok":true}`, unauthenticated, plain HTTP. Never fails while draining. |
| `GET /api/ready` | readiness: 200 when the store and every listener are up, 503 otherwise **and while draining**. Anonymous callers get only `{"ready":true|false}` and the status code; the body of an administrator, an operator, a viewer or the `SESHAT_METRICS_TOKEN` bearer also names each check (`store`, `snmp_trap`, `syslog-udp`, ..., `drain`, `source_ip`). Point the balancer's health check here. |
| `POST /api/drain?timeout_seconds=N` | become not ready, then wait (at most N seconds, default 25, maximum 600) for the destination queues to flush. Admin session, or the `X-Seshat-Drain-Token` header (an HMAC of `SESHAT_SECRET_KEY`, what `seshat --drain` sends). Intake is **not** paused: packets already in flight are accepted, not lost. `DELETE /api/drain` (admin) cancels. |
| `seshat --drain [--drain-timeout 25s] [--drain-hold 10s]` | the same call from the CLI, for `preStop` hooks, systemd `ExecStop` and keepalived notify scripts; `--drain-hold` keeps it from returning early so a health check can notice. Exit 0 when the instance is already gone. |

There is one drain switch per process. `POST /api/drain`, `POST /api/cluster/drain` (this node),
`POST /api/cluster/undrain`, `DELETE /api/drain` and a drain forwarded by a peer all set or clear the
same state: `/api/ready` answers 503 with `drain: draining` while it is set, and the VRRP/BGP manager
leaves the elections and withdraws its prefixes, so the Cluster page and the load balancer agree.
Intake is never paused. (A SIGTERM drains the cluster manager the same way.)

Stop sequence for any balancer: drain (not ready) -> the balancer stops sending (one to three health
intervals) -> SIGTERM -> the process stops its listeners, flushes queues, exits.

### Source address preservation

`SESHAT_EXPECT_SOURCE_IP_PRESERVED=true` with `SESHAT_LB_SNAT_CIDRS=<ranges>` turns on a check in the
listeners (SNMP, syslog UDP/TCP, flows). When a datagram or connection arrives from one of the
ranges you listed (the balancer's SNAT pool, the cluster's node addresses), `/api/ready` reports (to an administrator, an operator, a viewer or the metrics token)
`"source_ip": "snat_detected"`, the log carries `SOURCE ADDRESS REWRITING DETECTED` once a minute
while it continues, and the Dashboard shows a red "Source addresses" tile. The pod stays ready: the
check informs, because pulling every pod out of rotation would also take the UI away. The compare
is a few prefix tests and an atomic add; there is no I/O on the hot path. Alert on the check value.

### Kubernetes

The Helm chart (`docs/kubernetes.md`) implements mode 4 with a `LoadBalancer` Service that has
`externalTrafficPolicy: Local`. With `Cluster`, kube-proxy SNATs to a node address whenever it
forwards to a pod on another node, which is exactly the failure above. `Local` sends traffic only to
pods on the receiving node, so the balancer must health-check nodes (`healthCheckNodePort`) and
pods must be spread over the nodes that receive traffic.

**MetalLB.** `deploy/k8s/examples/metallb/`:

- *BGP* (`bgp.yaml`): every node with a ready pod announces the address; the router's ECMP spreads
  senders and keeps a sender on one node; a node without a ready pod withdraws the route. This is
  the mode-3-like behaviour on a cluster and the one to use for more than one receiving node.
- *L2* (`l2.yaml`): one node answers ARP/NDP at a time, so all intake lands on that node (no load
  spreading) and failover is an ARP move. Simple, source-preserving with `Local`, one receiving node.

**IPVS in direct-return (DSR) mode** (a keepalived/IPVS pair in front of VM or bare-metal nodes, or
nodes of a cluster that run the pods on `hostNetwork`). The balancer forwards the packet unchanged
to the real server, which answers directly, so nothing rewrites the source:

```
# on each real server (Seshat host): own the virtual address on loopback, do not answer ARP for it
ip addr add 192.0.2.10/32 dev lo
sysctl -w net.ipv4.conf.all.arp_ignore=1 net.ipv4.conf.all.arp_announce=2

# keepalived.conf on the balancer (one virtual_server per port; UDP traps shown)
virtual_server 192.0.2.10 162 {
    delay_loop 5
    lb_algo sh            # source hash: a sender sticks to one real server
    lb_kind DR
    protocol UDP
    real_server 198.51.100.11 162 {
        weight 1
        HTTP_GET { connect_port 8080  url { path /api/ready  status_code 200 } connect_timeout 3 }
    }
    real_server 198.51.100.12 162 { weight 1  HTTP_GET { connect_port 8080  url { path /api/ready  status_code 200 } connect_timeout 3 } }
}
```

The health check hits `/api/ready` on the UI port, so a draining or unhealthy node leaves the
rotation. The real servers must listen on the virtual address (Seshat listens on all addresses by
default). Two real servers in the same L2 domain as the balancer, no reverse-path filtering that
drops the loopback-addressed replies. (The `lb_algo sh` and DR settings are standard IPVS; they are
a starting point and have not been exercised by the maintainers.)

**Cloud network load balancers.** Use the passthrough/network type, keep `Local`, and check the
provider's client-address setting: the balancer must not proxy or SNAT. As the providers document it
(not verified by the maintainers): an AWS Network Load Balancer preserves the client address
for instance targets and offers `preserve_client_ip.enabled` on IP targets; GKE's passthrough
network load balancer preserves it with `externalTrafficPolicy: Local`; an Azure Standard Load
Balancer passes the client address through with `Local`. Application load balancers (HTTP) never fit
telemetry. After install, look at the Dashboard tile and `GET /api/ready` (with the metrics token) from a real device.

### Not covered by mode 4

A replica's local disk queue is unavailable while its pod is down (the optional shared message bus in
`outputs.md` removes that). Mode 4 does not make the balancer itself highly available; that is the
balancer's job (two MetalLB speakers, a keepalived pair, the cloud provider).

## Edge HA

The edge collectors have their own high availability, set up on the server for a group of edges rather than on the server nodes.
It uses the VRRP engine described on this page between edges on one segment, and adds what a server node does not need: the
server assigns the polling, the telemetry dial-in targets, the relay and SNMP reads to one healthy member and moves them when a member
stays away. Read [Edge HA](edge.md#edge-ha) for what a group is, a worked example of three edges and one address, what moves and
how fast, and the trade-offs. The parts that differ from the server's HA:

- No BGP mode and no drain. The members take modes 1 and 2 only, configured per group with `PUT /api/edge-groups/{id}/vrrp`.
- The advertisement key is the group's own, made by the server and served to the members; it is not the cluster secret.
- Health comes from the edge's own server link, queue age and listeners ([penalties](edge.md#vrrp-on-the-edges-of-a-group)).
- A VRID must not be used by both a server cluster instance and an edge group whose members share its segment (the group's status warns).
- Edge groups need PostgreSQL or a single SQLite node: a SQLite node that syncs with peers refuses them.

## Metrics, API and the page

| Metric | Meaning |
|---|---|
| `seshat_vrrp_state{instance,vrid}` | 0 init (or drained), 1 backup, 2 master |
| `seshat_vrrp_priority{instance,vrid}` | priority this node advertises now (after health penalties) |
| `seshat_vrrp_transitions_total{instance,vrid}` | state changes |
| `seshat_vrrp_advertisements_total{...,direction}` | sent and accepted |
| `seshat_vrrp_dropped_total{...,reason}` | `auth`, `checksum`, `ttl`, `malformed`, `trailer`, `vip_mismatch` |
| `seshat_cluster_health_score` | 0-100 |
| `seshat_cluster_drained` | 1 while drained |
| `seshat_cluster_peers{state="up"\|"down"}` | other members by liveness |

Alert on `seshat_vrrp_state == 2` summing to other than one per instance across the cluster (none:
nobody holds the address; two: split brain), and on `rate(seshat_vrrp_transitions_total[10m]) > 4`
(flapping).

API (all under `/api`, role-gated; see `/api/openapi.json`): `GET /cluster` (admin, operator, viewer),
`PUT /cluster/vrrp`, `POST /cluster/drain`, `POST /cluster/undrain` (admin). BGP (mode 3): see
[Mode 3](#mode-3-bgp-anycast).

## Trying it on one machine

Two containers with host networking on one machine share the interface and its address, which is
fine for VRRP (the node tag tells the two apart) but has consequences:

- Give each its own listen ports (the compose example does) and its own data directory.
- Both processes see the same network namespace, so "the other node's" address is the same one:
  when the master releases the address, the other process may add it before the first removes it;
  the master re-adds a vanished address within one advertisement interval. On separate machines this
  does not occur.
- Pick a **free** address in the machine's subnet for the virtual address and check with `ping`
  that nothing answers before you start. `ip -br addr show dev eth0` shows which process holds it.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Cluster page: "VRRP needs CAP_NET_ADMIN and CAP_NET_RAW..." | the process lacks the capabilities in its effective set; run as root with `cap_add`, or systemd ambient capabilities. The rest of Seshat keeps running |
| Instance state `fault`: "interface ... no subnet contains" | the virtual address is not in a subnet of any interface; set `interface` or choose an address in the segment |
| Two nodes both `master` (the page flags "more than one master") | they cannot hear each other: multicast/protocol 112 filtered, different VRID or addresses (counted as `vip_mismatch`), mismatched `auth` (`dropped_total{reason="auth"}`), different VLANs |
| Nobody holds the address | both nodes drained, a node not running VRRP (`SESHAT_VRRP_DISABLE=1`, role without listeners), or a fault shown on the instance |
| Address flaps between nodes | priorities too close together with health penalties, or advertisements being lost (raise the interval and check the switch); `preempt_delay_ms` smooths it |
| Senders do not follow after failover | the switch/router caches the old MAC and ignores gratuitous ARP; shorten its ARP timeout or enable gratuitous ARP handling |
| Peer shows `down` | wrong URL, port, or firewall; `SESHAT_CLUSTER_SECRET` mismatch shows as a 401/bad signature in the error |
| A setting changed on one node does not appear on the other (SQLite) | check the peer row: sections not "in step", a secret key mismatch, or a node name/URL error |
