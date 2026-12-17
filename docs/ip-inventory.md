# IP inventory sweep

The IP inventory compares what NetBox says about the address space with what answers on the network. NetBox is read for its prefixes and IP addresses; every address of a prefix you opt in is probed slowly, about once a day, with an ICMP echo and, only when it answered and only if you allow it, one SNMP read of the device's name. Each address gets a class (silent although NetBox calls it active, answering although NetBox has no record, a name that is not the NetBox device's, and so on), and a change of class makes an event.

Seshat only reads. It sends echo requests and one SNMP `GET` per answering address, and it never writes to NetBox or to a device. It is off until you turn it on, and no prefix is probed until someone turns monitoring on for that prefix.

## Turn it on

1. Set `SESHAT_INVENTORY=1` and restart. It needs the Device Tracker's reachability probe (the same raw-socket ICMP permission, see [Device Tracker](device-tracker.md#reachability)); an edge that sweeps needs the same.
2. Enable the NetBox connector (Settings, Connectors) and turn its inventory import on, or by the API (the connector's `inventory` object):

        PUT /api/connectors/netbox
        {
          "enabled": true,
          "url": "https://netbox.example.com",
          "token": "...",
          "inventory": {
            "sync": true,
            "roles": ["access"],
            "tags": [],
            "ip_ranges": false,
            "monitor_tag": "",
            "exclude_tag": ""
          }
        }

3. The prefixes appear in the list within a minute of the first import (`POST /api/inventory/sync` asks for one now; otherwise one runs every `SESHAT_INVENTORY_SYNC_INTERVAL`). Monitoring is off for all of them.
4. Turn monitoring on for the prefixes you want swept:

        PATCH /api/inventory/prefixes/12
        { "monitor": true }

The NetBox connector with the inventory import is the only source. Nautobot is not read by the inventory: saving the import on any other connector is refused.

### What is imported

| Filter (connector `inventory`) | Meaning |
|---|---|
| `vlans` | VLAN ids (the VLAN's `vid`, not NetBox's internal id). |
| `roles`, `tags`, `tenants`, `sites` | Slugs. |
| `vrfs` | VRF route distinguishers. |
| `ip_ranges` | Also import NetBox IP ranges (as `kind: range`). A range has neither a VLAN nor a site, so ranges are skipped while `vlans` or `sites` is set. |
| `monitor_tag` | A NetBox tag (slug). A prefix that carries it and that nobody decided about is turned on by the import. Empty: no tag turns anything on. |
| `exclude_tag` | A NetBox tag (slug), not the same as `monitor_tag`. A prefix or IP range that carries it is never swept, and its range is taken out of every prefix around it; an IP address record that carries it is never probed. Empty: no tag excludes anything. See [Skipped addresses](#which-prefixes-are-swept-and-which-addresses). |

Empty lists mean no filter. A prefix that disappears from NetBox (or stops matching the filters) is marked gone, is not swept, and keeps its settings and results for seven days in case it comes back, then it is removed with its results.

Monitoring has a provenance: `monitor_by` is empty (never decided), `tag` (the NetBox tag set it) or `operator` (someone set it through the API). An import never changes a prefix whose `monitor_by` is `operator`, in either direction. `PATCH` with `"monitor": null` puts a prefix back to undecided.

An import that a NetBox change asks for (a webhook, `POST /api/inventory/sync`) starts at once only when the last one began more than 60 seconds ago; requests that come sooner are held and become one import when the 60 seconds are over, so a burst of changes does not read all of NetBox again for each one.

The VRF of a prefix is matched to the VRF of the site's polling scope by name: a NetBox VRF named like the scope's VRF is swept from where that scope is polled. A prefix with a VRF that no scope uses is swept as the default VRF's would be only when the names are equal; name the NetBox VRFs as the scopes are named.

## Which prefixes are swept, and which addresses

A monitored prefix that is swept can carry `warnings` (code and message):

- `probe_errors`: the last probes could not be sent (see [The probe](#the-probe)).
- `stalled`: it has a sweeper and no result came for more than its period and the hand-over hold, counted from when the sweeper took it or it was monitored again, whichever is later. Look at the sweeper's counters: the edge's status page for an edge, `sweeper` of `GET /api/inventory/status` for the server.
- `site_default_server`: the server sweeps it only because nothing names the poller of its site (the site has no *Polled by* setting), on an instance that has edges. The message names the edges that hold the site, or says that none does (a site that is not the slug of a NetBox site, for instance). Setting the site's *Polled by*, to an edge, a group or the server, ends it. An instance without edges never gets it.

 The listing, the summary and the MCP tools carry them too.

A prefix that is refused stays in the list with a `refusal` that says why (`site_undecided`, `too_large`, `ipv6_too_large`, `too_fragmented`, `too_many_excludes`, `excluded_by_tag`, `gone`, `invalid_prefix`, `nothing_to_sweep`).

- **A site is needed.** The site decides who polls it (below). It is the NetBox site's slug (the prefix's `site`, or its scope when the scope is a site), the same key the devices imported from NetBox, the edges and the per-site *Polled by* setting use; or `site_override` when an operator sets one (give the slug there too). A prefix with neither is refused with `site_undecided`. A prefix that an earlier release stored with the NetBox site's name gets the slug at the next import (one runs at every start), and keeps its monitoring, its settings, its results and any `site_override`. While servers of the earlier release and of this one share the database, each import writes the site its own way, so the site of a prefix (and who sweeps it) can switch between the name and the slug until every server runs this release.
- **Leaf prefixes.** NetBox holds containers (a /16) and the prefixes under them. By default (`mode: leaf`) a container is not swept for its own range: the leaf prefixes under it are. Set `mode: range` on a container to sweep its whole range, children included (the addresses are probed once even if two prefixes cover them).
- **Pieces and lists.** A job is sent to an edge as address blocks, skipped addresses and an exclude list, and an edge accepts at most 4,096 blocks, 8,192 skipped addresses and 256 exclude entries (the instance list and the prefix's own together) per prefix. A prefix that other, more specific monitored prefixes cut into more pieces than that is refused with `too_fragmented`, and one whose exclude lists come to more entries is refused with `too_many_excludes`; nothing is cut off silently. An edge is sent at most 2,000 prefixes: the lowest ids are sent, and `edge_jobs_dropped` of `GET /api/inventory/status` names each edge that is over and by how many (those prefixes are not swept until some are moved to another poller or turned off).
- **Size.** At most 1,048,576 addresses per prefix. An IPv6 prefix is swept only when it is `SESHAT_INVENTORY_IPV6_MIN_LEN` (default 120) or longer: a /64 is never enumerated.
- **Skipped addresses.** The network and broadcast addresses of an IPv4 prefix, and anything in `SESHAT_INVENTORY_EXCLUDE` or the prefix's own `exclude` list, are never probed.
- **The NetBox exclude tag.** With `exclude_tag` set on the connector, a prefix or IP range that carries the tag is refused with `excluded_by_tag`, and so is a monitored prefix that lies inside one; a prefix around a tagged one gets the tagged range on its exclude list (it counts towards the 256 entries). An IP address record with the tag is skipped by the prefix that holds it (it counts towards the 8,192 skipped addresses), keeps no row in the inventory and makes no event; the prefix lists them in `tag_exclude`. The import reads the tags, so a tag set or taken off in NetBox applies after the next import. While the import is switched off, the tag the last import used still applies until a restart. Only imported prefixes and ranges are seen: a tagged prefix that the import filters leave out (another VLAN, role or site) is never read, so its range is not taken out of a monitored container around it; put such a range on the container's `exclude` list, or tag its IP address records.
- **No rows for what is left out.** An address inside a prefix's exclude list (its own, the instance's, or a tagged prefix's range) or tagged by NetBox has no row in the inventory, even when NetBox has a record for it, and makes no event. A node removes the rows of tagged addresses on its first plan after a start too.

## The probe

Every address of a swept prefix is probed once per period (default 24 hours; 6 to 48 hours; a prefix may set its own `period_s`).

- **Spread.** Each address has its own fixed offset inside the period, worked out from the address and the period, so the probes of a prefix trickle out over the day instead of arriving as a burst, and the same address is probed at about the same time every day. A prefix also has a rate cap (`SESHAT_INVENTORY_RATE`, default 5 probes a second, or the prefix's `rate`) that sits on top of the spreading.
- **ICMP.** `icmp_count` echo requests (1 to 3, default 1), waiting up to `SESHAT_INVENTORY_TIMEOUT` (default 1 second) for the last reply.
- **SNMP, only if enabled and the address answered.** With `snmp_identity` on for the prefix, an address that answered the echo gets one SNMP `GET` of `sysName.0`, `sysObjectID.0` and `sysDescr.0`, using the SNMP profile of the prefix's site (never for an address outside the profile's networks, and never for one that did not answer). It is off by default. Its outcome is kept per address: `ok`, `none` (no answer), `skipped` (no profile, or outside its networks) or `error`.
- **Nothing on the receive path.** No probe, database read or NetBox call happens while an event is received or enriched.

- **A probe that cannot be sent.** When the host refuses to send the echo (a firewall that drops the output on an interface, no ICMP socket, or any other send error; an unreachable network or host is not a send error: it counts as a lost echo, the address is silent), the address is not called silent: nothing was sent. The poller reports the error instead, and the prefix counts it: `probe_errors` (how many so far), `last_error`, `last_error_at` and `last_error_by` (the poller). While the last error is newer than the last probe that was sent, the prefix carries the warning `probe_errors` with the error; the Inventory page shows it on the prefix. When only some addresses of a prefix fail (one interface of two, say), the warning comes and goes as the probes of the failing and the working addresses alternate; `probe_errors` only grows, so a count that keeps rising is the steady sign.

Probes that happen to be due while Seshat was not running, or while a prefix was changing hands, are not made up: the address is probed in its next period. A restart therefore does not probe the whole inventory at once.

## Classes

Each probed address has one class. An address that has not been probed yet has none.

| Class | Meaning |
|---|---|
| `ok` | Nothing to report: it answers and NetBox agrees, or it is silent and nothing is expected of it. An address that answers although NetBox calls it retired is `ok` too: the record exists. |
| `netbox_active_silent` | NetBox says the address (or the device it is assigned to) is `active`, and the address has not answered for `silent_after` probes in a row (default 3). |
| `unknown_live` | The address answers and NetBox has no IP record for it. |
| `identity_mismatch` | The address answered the SNMP read with a `sysName` that is neither the NetBox device's name nor the record's DNS name. |
| `retired_silent` | NetBox says `offline`, `decommissioning`, `planned`, `deprecated`, `staged`, `failed` or `inventory`, and the address is silent: expected. |

Notes on what is compared:

- Only `sysName` is compared. NetBox has no field for `sysObjectID` or `sysDescr`, so Seshat keeps them (they are in the address list and the CSV) and does not judge them.
- A name without a domain (`sw1`) matches the same host name in any domain (`sw1.example.com`); two names that both have domains match only when they are equal. Case and a trailing dot do not count.
- The NetBox status used is the status of the device the address is assigned to when there is one, and the IP record's own status otherwise.
- A single silent probe is not an outage: `netbox_active_silent` needs `silent_after` probes in a row, which at the default period is three days.

## Who sweeps: the server, an edge, an edge group

A prefix is swept from where its site is polled, the same rule the Device Tracker uses for devices ([Edge ownership](edge.md)): by the server, by the edge assigned to the site, or by a member of the edge group assigned to it. The `sweeper` of a prefix says which (`server`, `edge:<id>`, `none`).

- An edge sends its raw results to the server in batches. The classes, the history and the events are all worked out on the server, so a hand-over loses nothing.
- **Hand-over does not probe everything again.** The last-probe time of every address stays in the server's database. The schedule of an address is a function of the address, the period and the clock, not of who runs it, so the new owner carries on at the same point: the addresses whose time has not come yet are not probed, the ones whose slot passed while the previous owner was handing over are probed in their next period. The new owner starts after a short hold (two minutes, or the group's lease for a group) so two pollers never probe at once, and results older than the hand-over are refused.
- The first owner a prefix gets has nobody to wait for and starts at once.
- An edge that does not report the sweep capability (an older edge) is never given a sweep job. A prefix whose site is assigned to such an edge, or to a group with no member, has the sweeper `none`: nobody sweeps it, and the API says so rather than falling back to the server.
- When several servers share a database, each sweeps the share of the addresses that its hash gives it.
- Results carry the poller that made them; a result from anything but the current owner of the prefix is dropped (`seshat_inventory_dropped_total{reason="not_owner"}`).
- An edge reports the probes it could not send and shows its sweep counters on its status page, in its heartbeat and in its metrics ([IP inventory sweep on an edge](edge.md#ip-inventory-sweep-on-an-edge)).

## Settings

Instance defaults, from the environment (a restart applies a change). Each is validated at start; a value outside its range stops the start with a message that names the variable.

| Variable | Default | Range | Meaning |
|---|---|---|---|
| `SESHAT_INVENTORY` | `0` | `0`, `1` | Run the import and the sweep. |
| `SESHAT_INVENTORY_PERIOD` | `24h` | 6h to 48h | Time between two probes of one address. |
| `SESHAT_INVENTORY_COUNT` | `1` | 1 to 3 | Echo requests per probe. |
| `SESHAT_INVENTORY_TIMEOUT` | `1s` | 200ms to 5s | Wait for the last reply. |
| `SESHAT_INVENTORY_SILENT_AFTER` | `3` | 1 to 30 | Probes in a row without an answer before an active address is called silent. |
| `SESHAT_INVENTORY_RATE` | `5` | above 0, at most 100 | Most probes a second that one prefix sends. |
| `SESHAT_INVENTORY_IPV6_MIN_LEN` | `120` | 108 to 128 | Shortest IPv6 prefix that is swept. |
| `SESHAT_INVENTORY_EXCLUDE` | | | Comma-separated prefixes and addresses that are never probed. |
| `SESHAT_INVENTORY_SYNC_INTERVAL` | `6h` | 5m or more | Time between imports from NetBox. |

A prefix can override `period_s`, `icmp_count`, `snmp_identity`, `silent_after`, `mode`, `site_override`, `exclude` and `rate`; `null` puts one back to the instance default.

## API

All routes belong to the Device Tracker area: reading needs the area's read access, changing needs the area. A viewer, and any token or user limited to some sites or tenants, is refused with 403: the inventory is one list for the whole instance. Without the inventory on the instance every route answers 503 `inventory_unavailable`. Changes are written to the audit log (`inventory.prefix.update`, `inventory.sync`).

| Route | Purpose |
|---|---|
| `GET /api/inventory/status` | Whether it is on, the instance settings, the NetBox source and the last import, the number of prefixes by state, the address counts by class (monitored prefixes only), the sweeper's counters (with `probe_errors` and `last_probe_error`), `probe_errors` (the probes that could not be sent, as the server's sweeper and the edges reported them to this node), the limits and `edge_jobs_dropped`. |
| `GET /api/inventory/summary` | The classes in total and per monitored prefix: addresses, probed, answering, utilisation (the share of the prefix NetBox has records for), last probe and any refusal. |
| `GET /api/inventory/prefixes` | The prefixes. Filters: `monitored`, `refused`, `vlan`, `vrf` (`vrf=` is the default VRF), `site`, `role`, `tenant`, `tag`, `kind` (`prefix` or `range`), `q` (text in the prefix), `include_gone`; paging with `limit` (1 to 1000, default 200) and `offset`. Answers `prefixes`, `total`, `limit`, `offset`. |
| `GET /api/inventory/prefixes/{id}` | One prefix: the NetBox fields, the prefix's own `settings`, the `effective` ones, `monitor` and `monitor_by`, `can_monitor` and any `refusal`, `sweep_addresses`, the `sweeper`, `counts` (addresses, probed, answering, silent, per class, last probe), the probes that could not be sent (`probe_errors`, `last_error`, `last_error_at`, `last_error_by`) and any `warnings`. |
| `PATCH /api/inventory/prefixes/{id}` | Change `monitor`, `period_s`, `icmp_count`, `snmp_identity`, `silent_after`, `mode`, `site_override`, `exclude`, `rate`. A field that is absent stays; `null` puts it back to the default (for `monitor`: undecided). A value that is not valid is a 400 that names the field. |
| `GET /api/inventory/prefixes/{id}/addresses` | The addresses of one prefix. |
| `GET /api/inventory/addresses` | The addresses of all prefixes. Filters: `prefix_id`, `class`, `answered` (`false` means probed and silent), `probed`, `q` (address, name or NetBox device), `limit`, `offset`. |
| `POST /api/inventory/sync` | Ask for an import from NetBox now (202). 409 `disabled` when the inventory is off, 409 `no_source` when the NetBox import is not on. |

Each address in a listing carries `mac` when the Device Tracker's ARP/ND data has a MAC holding the address now (the open entry confirmed last, in the prefix's VRF; the default VRF for a prefix without one). It is read when the list is asked for and not stored with the inventory; the classes do not use it.

The address listings take `format=csv` for a spreadsheet: one row per address with `address`, `prefix_id`, `class`, `class_since`, `answered`, `last_probed`, `last_answered`, `rtt_ms`, `silent_sweeps`, `sys_name`, `sys_object_id`, `netbox_status`, `netbox_device`, `netbox_dns_name`, `probed_by` and `mac`, at most 500,000 rows. A cell that a spreadsheet would run as a formula (it starts with `=`, `+`, `-`, `@`, a tab or a carriage return) is written with a leading apostrophe, because names in it come from devices on the network.

The MCP server has read tools for the same data (`list_inventory_prefixes`, `list_inventory_addresses`, `get_inventory_summary`) for administrators and operators. MCP has no write tools, so turning monitoring on is an API or web action only.

## Events and metrics

A change of an address's class makes one `seshat.inventory` event (`event.action: class-changed`; fields under `seshat.inventory.*`, see the [field reference](schema/fields.md)). Events are made on a change only: the first sighting of an address that is `ok` makes none, and an address that leaves the inventory makes none. The events go through the usual routing and alerting (the alert rule labels `class` and `prefix`; the route fields `seshat.inventory.class`, `previous_class`, `prefix`, `vrf`, `address` and `netbox_status`) and are not counted by the storm detector.

Prometheus metrics (labels come from fixed sets, except the per-prefix class counts, which carry the monitored prefixes the operator chose, at most 500 of them, in id order; there is never a label for an address):

| Metric | Labels | Meaning |
|---|---|---|
| `seshat_inventory_addresses` | `class` | Addresses by class, over the monitored prefixes (a prefix that is not monitored, or is gone from NetBox, is not counted). |
| `seshat_inventory_prefix_addresses` | `prefix_id`, `prefix`, `vrf`, `class` | Addresses by class of each monitored prefix. |
| `seshat_inventory_prefixes` | `state` | Prefixes: imported, monitored, refused. |
| `seshat_inventory_probes_total` | `result` | Probes the server's own sweeper ran (`answered`, `silent`, `send_error`: the echo could not be sent). |
| `seshat_inventory_probe_errors_total` | | Probes whose echo could not be sent, as the server's sweeper and the edges reported them to this node. |
| `seshat_inventory_identity_reads_total` | `result` | SNMP identity reads by outcome. |
| `seshat_inventory_backlog` | | Addresses whose slot has come and that wait for the rate cap. |
| `seshat_inventory_jobs` | | Prefix jobs the server sweeps itself. |
| `seshat_inventory_dropped_total` | `reason` | Results dropped (not the owner, not in the prefix, too old). |
| `seshat_inventory_sync_ok` | | 1 when the last import succeeded. |
| `seshat_inventory_last_sync_timestamp_seconds` | | Time of the last import. |

## Limits and what it does not do

- It reads NetBox only (not Nautobot), and only the prefixes, IP ranges and IP addresses.
- It does not write to NetBox: a finding is a class and an event, not a changed record.
- It does not compare `sysObjectID` or `sysDescr` with anything.
- It does not scan ports and does not use anything but ICMP echo and one SNMP `GET`.
- A prefix is swept about once per period. A device that is up for an hour in the middle of the day between two probes is not seen.
- The probes of an address are not made up after an outage of Seshat, a restart or a hand-over; the next period probes it.
- Two prefixes in different VRFs may have the same range; they are kept apart by VRF. The VRF name in NetBox has to be the name the polling scope uses. The pinger is not VRF-aware: the same address in two VRFs is probed once for each VRF's entry, from the same host, so both entries see the same answer.

