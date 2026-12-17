# Device knowledge base

Seshat keeps one record per device in memory and uses it to stamp every event with who sent it:
name, vendor, model, site, role, tenant, tags and, for traps, the interface name behind an
`ifIndex`. This page is the operator's view. The
fields it fills are in `docs/schema/fields.md` (`seshat.device.*`, `seshat.enrichment.*`).

The one rule: **events never wait for the knowledge base to learn**. A sender Seshat has never
seen is forwarded at once as `unknown`; the lookup, DNS query or inventory call that might make
it known happens in the background, and the next event benefits.

## How a device becomes known

A record is **known** when at least one fact came from an inventory connector or from an operator
(adopt, CSV import). Everything else is **unknown**, however much Seshat has worked out about it.

| Way in | Source recorded | Confidence | Makes it known? |
|---|---|---|---|
| Operator adopts it, or imports a CSV in the UI | `manual` | 1.00 | yes |
| NetBox, Nautobot, CSV file, HTTP connector (lookup, seed, webhook) | `inventory` | 0.95 | yes |
| Opt-in SNMP poll (sysDescr, sysObjectID, sysName, ifTable) | `snmp` | 0.80 | no |
| Vendor pack signature (vendor and pack hints from the input) | `pack` | 0.70 | no |
| Seen in traffic (sysName from a trap, SNMPv3 engine ID, syslog hostname) | `learned` | 0.60 | no |
| Reverse DNS | `dns` | 0.50 | no |

Per field, a source only replaces a value if it is at least as confident as the one recorded, so
an operator's entry beats the inventory, which beats a guess. Every field remembers its source,
when it was observed and its confidence; the device drawer in the UI shows them, and the
`seshat.device` index carries them as `seshat.device.provenance`.

`seshat.enrichment.level` says how much the knowledge base contributed: `full` (known),
`partial` (unknown, but some facts learned) or `none`.

### Tracing an event

Each event also says which source set each value it carries: `seshat.enrichment.fields` maps a field
(`seshat.device.model`, `host.name`, ...) to an origin and `seshat.enrichment.origins` names the
origin, for the knowledge base the source of the record (`manual`, `inventory`, `snmp`, `pack`,
`learned`, `dns`), the connector behind an inventory or DNS source (`netbox`, `nautobot`, `csv`,
`http`, `dns`) and when it was observed. It is the record's per-field provenance as it stood when the
event was enriched, so it stays true after the record changes. The console's **Inspect** page shows it
beside the original message and the enriched document, with a link to the device record;
`docs/inspector.md` has the details and `deploy/dashboards` the saved searches for the data store.

## Unknown, stale, and what the hot path does

* **Unknown.** The first event from an unseen (site, VRF, address) creates a small *stub* record
  and queues a learning job. Stubs are capped (`SESHAT_KB_UNKNOWN_CAP`, default 50,000; the least
  recently seen is evicted first) and expire if the sender is not heard from again
  (`SESHAT_KB_UNKNOWN_TTL`, default 24 h). Creating stubs is rate limited per site and VRF
  (`SESHAT_KB_CREATE_RATE`, default 200 per second, burst 1000), so a flood of spoofed UDP from
  random addresses cannot churn the table; while the limit is hit the events still flow, as
  `unknown` with no stub behind them. Known and ignored devices never count against the cap or
  expire.
* **Stale.** Known facts carry a refresh time (`SESHAT_KB_REFRESH`, default 24 h). Past it the
  record is *stale*: it is still used for enrichment (`seshat.device.status: stale`, level
  unchanged) while a refresh runs in the background. Nothing stops working because an inventory
  is slow.
* **Never reported.** A known device (inventory or operator entered) that the knowledge base has
  never looked up traffic for is *never reported*, not stale: it was listed but nothing has come
  from it. *Stale* is kept for a device that did send something and then went silent past its
  refresh time. The Devices page, `GET /api/devices?status=never_reported`, the summary counts and
  `seshat_kb_devices` show them apart. A record written by an older release counts as heard once, when it
  is first read, if its last-seen had moved off its first-seen; after that only traffic does (a seed, a
  merge or replication of last-seen times never does). Events never carry it: an event is a sighting.
  The `known` filter and count do not include never-reported devices, as they never included stale ones.
* **Unknown senders are retried** about hourly, so a device added to the inventory later turns
  known without anyone touching Seshat. An inventory webhook (below) makes it immediate.
* **Scope.** A device is identified by *(site, VRF, address)*, so `192.0.2.1` at two sites is two
  devices. The site and VRF come from the listener: set them under Inputs, SNMP, Site and VRF
  (`seshat.source.site`, `seshat.source.vrf`). Untagged listeners use the site `default`.
  Behind NAT, a trap's SNMPv3 engine ID, once learned or inventoried, identifies the device even
  when the address does not.

The per-lookup cost is a few hundred nanoseconds with no locks and no allocation: the index is
sharded copy-on-write, readers do one atomic load. Measured with 10,000 devices: 166 ns per lookup on one thread, 63 ns
aggregate across 16 threads, 0 allocations.

### The same inventory object on several server nodes

A record made for an object an inventory connector numbers gets an id worked out from the object (the
site, the VRF, the connector and the object's number), the same on every node. Server nodes that import
one inventory at the same moment, before they have read each other's rows, therefore create one record
per object, not one each, and their copies are one record: nodes on a shared database take the copy
written last, peers that replicate to each other merge the copies field by field. An object whose record
an operator merged into another and that is imported again gets the same id back, and with it whatever
per-device settings and location history were left under that id. Records made any other way (a stub from traffic, a device without an object
number) keep a random id, and so do all records that exist already: an upgrade renames nothing. Two
connectors that number the same device still reach one record only through the device's address, as before.

#### Duplicates an earlier release made

Releases before the derived id gave every record a random id, so nodes that imported one inventory at
the same moment each made their own record of the same object, and a node of such a release still does
during a rolling upgrade. Seshat folds those duplicates into one record, and only those:

* Two records are folded only when both carry the **same object number of the same connector** in the
  same site and VRF. An address, a serial or an SNMP engine id alone never folds anything (two gateway
  objects that share a virtual address, stack members, placeholder serials stay apart).
* Never when either record is **ignored**, and never when the two carry different object numbers for a
  connector they both have (two objects of that inventory, whatever else they share). Names may differ:
  the same object number is the same object, renamed in the inventory between imports.
* The record kept is the one that carries **operator data** (a fact entered or adopted by an operator),
  else the one whose id is the object's derived id, else the smaller id. That is a function of the two
  records alone, so every node keeps the same one.
* The other record's facts are merged into it the way replication merges two copies of one device (the
  later observation of each field wins, address and name lists are unioned), except that a field either
  record holds from an operator keeps the operator's value (the newer one when both do): a later inventory
  observation never replaces a name, tags or custom fields an operator entered. The kept record is written
  only when the merge changed it.
* What the Device Tracker keeps under the id that goes moves to the kept one, once the store has removed
  the row (never for a fold the store skipped): tracker settings and binding (the kept record's own win
  where both have operator settings or a poller assignment; a kept row without any gives way to the other's), reachability,
  location history, port-class observations, overrides and device selector (the kept record's own win
  where both have one), resolved alerts and the open address bindings its ARP poll reported. An open alert
  stays under the old id (its fingerprint names it) and resolves on its own; metric series and alert
  evidence stay as they were written. A node that stopped between the store's fold and this move runs the
  move again at its next start for the folds of the last week (it is idempotent).
* The row of the record that goes is removed only while the kept record's row is stored, both rows
  locked in one transaction, so two nodes that fold a pair at the same moment cannot remove both. The
  fold is remembered (a tombstone), so a copy of the removed record that a node writes again later (its
  copy had a change waiting, or it runs the previous release) is folded into the kept record again on
  receipt instead of coming back.

When: at start, in the background (once the Device Tracker's rekey is in place; without it nothing is folded), after a
full re-read of the store, and whenever a record arrives from the shared database's change feed or from
a replicating peer and another record holds the same object. A run is idempotent: the next one finds
nothing. At start and after a full re-read the log says `kb: duplicate records of inventory objects folded` with
the count (a fold on receipt logs at debug level); nodes that share a database each fold the same pairs
the same way, so the count can appear on every node.

Not folded: two **different connectors** that number the same device (a CSV import and NetBox, each
node importing a different one first). The KB holds no reliable cross-reference between two
connectors' numbering, and the shared address is exactly what must not fold on its own; when one record
carries both connectors' numbers (an import found the device by address), that record is the cross-reference
and a copy holding either number is folded with it. Otherwise merge the two by hand: Devices, **Merge**
(`POST /api/devices/merge`), which moves the tracker data of the merged-away record as above.

### Inventory devices that change address

NetBox and Nautobot number every device. A seed finds a device by that number first, so a device
whose primary address changed in the inventory is the **same record** on the next seed: the
addresses the previous seed gave it and this one no longer lists are dropped (an address learned any
other way stays), the new ones added, and a record that something else made for the new address in
between (a stub from the device's own traffic, or a known record of the same name that no connector
numbered, such as a replica's copy) is folded in with what it learned. A record that holds the
address but carries another object's number is another device and is left alone. An object that
lost its primary address in the inventory loses the address the seed gave it.

A device record made by an older release gets its number the first time a seed or a lookup finds it by
address. Duplicates an older release already left (the record at the old address and the current one, same
name, neither numbered) are folded after a **complete** seed, and only when nothing is in doubt: same site
and VRF, same name (case-insensitive), the name held by exactly one object of the connector and by exactly
one known, un-ignored, un-numbered record, and none of that record's addresses claimed by a current object.
Its addresses are not carried over. Any collision leaves both records for an operator to merge.

Folding keeps what the Device Tracker holds under the absorbed record: its settings and binding (the
survivor's own win when it has some), its location history and its reachability state move to the
survivor's id; metric series and alert history stay under the old id. In a SQLite-mode cluster the object
number travels with the record, the newer side's seed decides which addresses are the object's, and an
address a fold or a re-address dropped is refused from peers for an hour, so a peer's old copy does not
bring a duplicate or the old address back; two nodes that have not both seeded yet may differ until they
have. CSV and HTTP sources number nothing and are matched by address as before.

## Connectors

Settings, Connectors (administrators, and operators holding the `connectors` area, who keep the mappings, the on/off switch, the test and the seed but not the address of a connector, which stays with administrators). Every form has **Test** (checks the unsaved values) and, where the
source can list its devices, **Seed now**. Secrets (tokens, webhook secrets, auth header values)
are sealed with `SESHAT_SECRET_KEY`, never shown again, and a blank field on save keeps the stored
one. To remove one, press **Clear** next to the field (API: `clear_token`, `clear_webhook_secret`,
`clear_auth_value` set to `true`, or the secret itself as `null`); the *set* flags in the view
always reflect what is stored. A stored secret stays with the address it was stored for: when the URL
now points at another scheme, host, port or user, a blank token or auth value is **not** kept (the
answer lists `secrets_dropped`; enter it again), the shown form of a URL (`https://host:port/***`) is refused, and **Test** with unsaved
values for another address never uses a stored secret (`secrets_not_used`). Order of asking: NetBox, Nautobot, CSV, HTTP, reverse DNS.

**The path and query of a connector URL are a secret as a whole** (`url` of NetBox and Nautobot, `url_template` and
`seed_url` of the HTTP connector; a credential in the URL, the `user:password@` part or a `token`, `api_key`,
`secret`, `signature` ... query value, is one too). Every read, for every role that may read connectors, administrators
included, shows the URL as `https://host:port/***` (a password in the user info as `user:***@`), in lists, single reads, the answer
to a save and the audit trail. The rule is the one of the destination URLs (docs/outputs.md):

* **Keeping.** Send the form you read back (`https://host:port/***`) and the stored path and query stay. The
  console shows the same text and says the path is kept.
* **Replacing.** Send the full URL.
* **Half-edited is refused.** A path or query that contains `***` but is not exactly the shown form (`/x/***`, `?token=***`) is a field
  error: send the form as shown or the full URL. Nothing is stored from it.
* **A kept path stays with its address.** If the scheme, user, host or port you send differs from the stored one, the request is
  refused (a **Test** of unsaved values too) and you enter the full URL.
* **A URL template** (`url_template`) is judged as text: the part before the first `/`, `?` or `#` after `://` is its address and stays
  visible, with a placeholder in it (`https://{ip}:8443/***`) as it is; the rest of the template, a `{ip}` in its path or query
  included, is hidden as a whole. A template with nothing after its address is shown whole.
* A URL with nothing after the address has nothing to keep and is shown whole.
* **What errors hide.** Test messages, errors and log lines show a URL as `scheme://host:port/***`, and an echo of the configured path
  pieces (8 characters or more) is hidden as well. What is not hidden there: a path piece shorter than 8 characters echoed in free
  text outside a URL (the shown form of the URL itself always hides the whole path).
* A path that literally contains `***` cannot be saved as typed; write it percent-encoded (`%2A%2A%2A`).
* **A user name in the URL is not hidden**, only a password: `https://name@host/path` is shown as `https://name@host/***`. Do not put
  a token in the user-name position; use the auth header or the password position.
* **At rest** the path, query and fragment are sealed as a whole (AES-256-GCM with the secret key), bound to the object, the field and the address (scheme, user, host and port): a sealed path copied to another object, another field or behind another address does not open, and the object reports that its URL cannot be opened. A URL you send is never taken as sealed: a path that starts with `/~sealed~` is refused. Seshat writes the sealed form only once every node that shares the configuration reads it (see [ha.md](ha.md), "Rolling upgrade: sealed URL paths"); until then it writes the path as typed, and both forms are read. A URL stored before is sealed the next time it is saved after that (send the form you read back).

Prefer the auth header over a token in the URL.

The address of a connector is its URL's scheme, host, port and user (connectors have no separate TLS
options): changing the scheme, even between `http` and `https` on explicit ports, counts as another
address. Path, query, the case of the host and a trailing dot do not.

Connector URLs go through the same outbound guard as destinations: a loopback, link-local or
cloud-metadata address is refused when you save and again when connecting (RFC 1918 is fine;
`SESHAT_ALLOW_LOCAL_TARGETS=1` lifts it). Redirects are only followed within the same scheme, host
and port, so the token or auth header never goes to another host. The connector view carries a
`warnings` array (shown as a badge) when a credential is configured on an `http://` URL.

Seeded devices are filed under the connector's *site to file seeded devices under* (default
`default`), which must equal the site tag of the listener the device sends to; or, with *Use each
device's inventory site*, under the site (and VRF) the inventory reports. Pick whichever matches
how your listeners are tagged.

### NetBox

Token authentication (`Authorization: Token ...`; a read-only token is enough).

* **Lookup** by address: `GET /api/ipam/ip-addresses/?address=<ip>` finds the interface the
  address is assigned to and its device (or virtual machine), then
  `GET /api/dcim/devices/<id>/` (or `/api/virtualization/virtual-machines/<id>/`) supplies name,
  manufacturer (vendor), device type (model), platform (OS), serial, role, tenant, site, location,
  tags and custom fields, and `GET /api/dcim/interfaces/?device_id=<id>` the interfaces.
  The device's **time zone** is, when the connector's **Time zone custom field** (`time_zone_field`, for
  example `time_zone`) is set, that custom field of the device (an IANA name or an offset such as `+08:00`; a
  value that is not a zone is ignored); otherwise, or when the device has none, the `time_zone` of its site (`GET /api/dcim/sites/?slug=<site>`,
  remembered for ten minutes per site). A site with no zone, or one that cannot be read, leaves the
  device's zone empty and changes nothing else. The syslog input uses it for timestamps that carry
  no zone (see the syslog input doc).
* **ifIndex.** NetBox does not model SNMP ifIndex. Create an interface custom field (default name
  `ifindex`, configurable) and fill it; interfaces without it are skipped, and interface names
  then come from the opt-in SNMP poll instead.
* **Pagination.** A `next` link is followed only if it has the configured URL's scheme, host and
  port. A link that leads anywhere else (a compromised server, a proxy rewriting links) stops the
  seed or lookup with an error, is logged and is counted in
  `seshat_connector_refused_links_total`; the token is never sent to that host. If your NetBox sits
  behind a proxy that advertises a different public host name, set the connector URL to that name.
* **Seed** pages through `/api/dcim/devices/` and `/api/virtualization/virtual-machines/`
  (devices without a primary IP are skipped). Interfaces are fetched while seeding only if
  *Fetch interfaces while seeding* is on, as that is one request per device; otherwise they are
  fetched on the first lookup or refresh. Measured against the synthetic test server, 10,000
  devices seed in under 2 s (about 4.5 s with the race detector).
* **Webhook.** Create a NetBox webhook for device and IP address changes, URL
  `https://<seshat>/api/connectors/netbox/webhook`, a secret, and put the same secret in the
  connector. Seshat checks the `X-Hook-Signature` HMAC-SHA512 of the body in constant time;
  anything else is rejected (401 for a wrong signature, 404 when the connector is off or has no
  secret) before any work is queued. A good one marks the matching devices stale and refreshes
  them immediately.

### Nautobot

Same connector with `flavor: nautobot` (a separate card). Differences handled: requests carry
`depth=1`; an address's owner is read from the reverse relations (`primary_ip4_for`,
`primary_ip6_for`, `interfaces`) when there is no `assigned_object`; `role`, `location` and nested
names are read the same tolerant way. Webhook at `/api/connectors/nautobot/webhook`, same
signature scheme. **Not verified against a live Nautobot** in this build (only against a test
server shaped from the Nautobot 2 REST documentation): run Test and a one-address lookup first and
file an issue with the response if a field is missing.

### CSV file

A path on the server (for example a file in the data volume). Header row required, any column
order, names case-insensitive, unknown columns ignored:

`ip` (required; several separated by `;` or spaces), `name`, `hostname`, `vendor`, `model`, `os`,
`os_version`, `serial`, `site`, `vrf`, `role`, `tenant`, `location`, `time_zone` (an IANA name such as
`America/Los_Angeles`; an unknown name is ignored), `tags` (`;` separated), `mac`
(`;` separated), `engine_id`, `custom.<key>` (any number).

The file is re-read within a second of its modification time or size changing; a broken edit keeps
serving the last good copy and shows the error under Test. The same format can be uploaded once
with **Import CSV** on the Devices page (or `POST /api/devices/import`); those rows are recorded
as `manual`.

### HTTP / JSON

`GET` a URL template with `{ip}` filled in; map fields out of the JSON by dotted path
(`data.0.hostname`, `hw.vendor`, array indexes are numbers). 404 means "no such device"; any other
non-200 is an error, not "unknown". Optional auth header (value sealed), optional seed URL that
returns the whole inventory (then `ip` must be mapped).

**Allowed networks (`allowed_cidrs`).** When the URL template has the device address placeholder in
the host (`https://{ip}/...`, `https://{ip}.example.com/...`), each request goes to the address of the
device looked up, with everything it carries: the auth header value, the user info, and the path and
query of the template, which are treated as a secret wherever they are shown. Device records can come
from an import. The connector therefore carries a list of
networks (CIDR prefixes or single addresses, IPv4 and IPv6, stored in canonical form, at most 256 entries,
as for SNMP polling profiles; the console form has a field for it). It applies only when the host comes from
the placeholder; with a fixed host, or with `{ip}` only in the path or query, there is no list to give and
none is stored.

* **Required.** A save of an enabled connector with the placeholder in its host is refused without the
  list (field error on `allowed_cidrs`), whether or not an auth header value is set: a token can sit in
  the user name, the path or a query parameter of any name, so the rule does not try to tell.
* **Outside the list: no request.** A lookup for an address outside the list is not made, so nothing is
  sent there. It is counted: `seshat_connector_refused_addresses_total` (all connectors) and
  `refused_addresses` in the connector's view (since the server started, kept across saves). The device
  is treated as not found by this connector.
* **Widening.** What is stored stays only while the list reaches nothing it did not reach before, as for
  the allowed networks of an SNMP polling profile. A save that adds a network (a prefix not inside one
  of the stored ones; an empty stored list counts as every address) is refused with `credential_scope`
  (HTTP 422) when it leaves the auth header value blank (field `auth_value`) or sends the template back
  in its shown form, `scheme://host:port/***` (field `url_template`): enter the value and the whole
  template again to save it. Narrowing, reordering and writing the same networks differently keep both.
* **Test.** The test action calls a documentation address in place of the device address. With a list
  set, that address is outside it and the test makes no request (it says so).
* **Who.** Creating or changing such a connector, its list included, stays with administrators (docs/security.md,
  Role areas).

**Upgrading.** A connector of this shape that was saved before the list existed keeps working exactly as
before (an upgrade never pauses it). It is flagged: its view carries `needs_allowed_cidrs: true` and a
warning, the console shows a badge on it, and the server logs one warning for it at start. Its next save
needs the list (set it to the networks your devices are in; giving a list does not require entering the
credential again, as it can only narrow where requests go). Until then requests still go to every
address looked up, so set the list soon. A disabled connector is not flagged and can still be saved; the
list is asked for when it is enabled. In a cluster, set the list once every node runs this release: a
node on an earlier release does not know the field and stores the connector without it when it saves.

### Reverse DNS

PTR query with a hard timeout (default 2 s), against the system resolver or one you name
(`host:port`). Skipped for devices that already have an inventory name.

## Opt-in SNMP polling

**Off by default, per site.** Under Settings, Connectors, Active SNMP polling, add a profile for a
site (or `*` for all sites without their own) and switch it on. For an unknown or stale device at
that site Seshat then reads sysDescr, sysObjectID, sysName and the IF-MIB columns (ifName,
ifAlias, ifHighSpeed, ifType) with a read-only v2c community or an SNMPv3 user from Inputs, SNMP,
v3 users, and records the answers as source `snmp`. It only ever GETs and walks; the poller has no
SET and a test fails the build if one appears.

The v2c community is sealed at rest and never returned (`community_set` per site says whether one is
stored). A blank community on save keeps the stored one; **Clear** (API: `clear_community: true`, or
`"community": null`) removes it. A profile switched to SNMPv3 never keeps a community: the stored
one is dropped on save.

Why it is off: it makes Seshat *originate* traffic toward devices on the strength of something
merely seen on the wire, which is something you should choose per site, and it needs credentials
you may not want on a collector. Leave it off where an inventory connector already supplies names,
and turn it on where it is the only source of interface names.

### Interface roles and LAGs

An interface row has, besides its name, alias, speed and status, an optional `lag` (the port-channel it belongs to) and `role` (the interface's role
in the inventory: `uplink`, `infrastructure`, `access`, `management`). The NetBox connector fills them from the interface's `lag` and `role` (and `mgmt_only`) when
it fetches interfaces; they feed the [port classes](alerting.md#port-classes), which decide which ports a correlation rule counts as access ports.

### Interface names for inventory devices

An inventory such as NetBox rarely lists ifIndex values, and a device it lists is *known*, so it is never
looked up the way an unknown sender is. For such a device, at a site whose polling profile is on, Seshat
therefore runs the same read-only poll on a schedule: every `SESHAT_KB_IFPOLL_EVERY` (default 24 h; `off`
turns it off), each device at its own offset of up to 20% either way so a fleet does not poll in one burst,
and at most 25 devices queued per 30-second sweep, run by two workers of their own (never the learning
workers). A device never polled is first scheduled at a random moment within ten minutes of a start, so a
restart does not poll everything at once, and in a cluster only the leader schedules. It applies to a known
device (inventory or operator entered) whose interface table did not come from the inventory or the
operator **and** that is a network device by role (the Device Tracker's infrastructure roles) or has sent
syslog, traps or flows: the site's community is not sent to every host an inventory lists, only to devices
that are, or demonstrably act as, network equipment. Each walk stops at 4096 rows; the answer fills
ifName, ifAlias, speed and type, and sysDescr and sysObjectID when no higher-confidence source gave them. A
poll that fails is retried after an hour, then two, and so on up to the schedule's own period; a
hand-over refusal that names a wait is waited out. The poll is
made by whoever owns the device: the server, an [edge](#from-an-edge) or the member of an edge group that holds
it (an edge only ever answers; it never starts a poll), under the same never-poll list, allowed networks,
rate limits, per-device budget and read-only rule as every other poll. `seshat_kb_interface_polls_total{result}`
(`ok`, `failed`) counts them. After one cycle the interface names appear on flows
(`seshat.flow.input_ifname`, `output_ifname`), on interface metrics and on traps
(`seshat.device.interface.name`).

**Names taken from the trap itself.** Until a device has been polled, a trap that carries an ifIndex but
finds no name for it in the knowledge base is named from its own content, for that ifIndex only and
without writing anything to the knowledge base: the IF-MIB `ifName` or `ifDescr` varbind of that row, else
the one interface the trap's text names the way vendors write it: a known type prefix followed by
slot/port numbers with a slash (Cisco `Gi1/0/14`, `Te1/1/1`, Dell OS9 `Te 0/31` as in `OSTATE_UP: Changed
interface state to up: Te 0/31`, OS10 `ethernet1/1/3:1`, Arista `Ethernet12/1`, Juniper `ge-0/0/14`). A
port-channel or loopback is taken only when the trap's own ifType says it is about one; times, IPv6
addresses and bare `Loopback 0` are never read as interfaces, and text naming two different interfaces says
nothing. The event says where the name came from in `seshat.device.interface.name_source` (`trap_varbind`
or `trap_text`): it is a hint, not inventory. A name the knowledge base has always wins, and a (device,
ifIndex) that gave nothing is not scanned again for 30 seconds.

**Names in syslog messages.** A syslog link message names its interface the way the device logs it (Dell OS9
`Te 0/4`, OS10 `ethernet1/1/10:1`), while the poller stores `ifName` (`TenGigabitEthernet 0/4`). When the
sender is a known device with interfaces and the message has `seshat.interface.name`, the name is matched
to the KB's interfaces, first exactly, then in a normal form: the long and short type words are one
(`Te`, `TenGig`, `TenGigabitEthernet`; `Gi`, `Fo`, `Twe`, `Hu`, `Fa`, `Eth`/`Et`/`Ethernet`, `Po`/`Port-channel`, `Vlan`,
`Lo`), case, and a space or hyphen after the type, do not matter, and the numbers (slot/port, `:1` breakout
suffix, `.100` subinterface) must be the same. Exactly one match gives the event
`seshat.device.interface.{name,index,alias}` (the KB's view) and `seshat.interface.index`;
`seshat.interface.name` stays exactly as the device wrote it. No match, or two interfaces that the name could
mean (including two with the same name), stamps nothing. Names with an unknown type word (`ge-0/0/1`) match
only exactly. The device's interfaces are indexed once per record revision (a bounded cache), so a lookup is
one map read with no I/O, run only for events that carry an interface name. Traps keep their ifIndex lookup.
Alert rules key on the `interface` label, which is `seshat.device.interface.name` when the KB resolved it and
the device's own spelling otherwise, so a syslog link alert is per interface either way.

### From an edge

For an address in a scope an [edge owns](edge.md#polling-on-the-edge) (the site setting of the Device Tracker names the
edge, or the device's own setting does) the lookup is made by the edge, from its network: the server sends the request
over the edge's control channel and stores the facts that come back as source `snmp`, exactly as for a lookup it made
itself. The edge reads the same OIDs, applies the rules below before a datagram leaves (and its own ceiling and allow-list),
takes the same per-device budget as its other SNMP requests, and uses the profile of its site (or `*`). If the edge is
offline the lookup fails and is tried again later; the server does not make it in the edge's place.

### What a profile's range means for its credentials

A v2c community is sent to every address the profile is allowed to poll, on the profile's port. That is
why the stored community does not follow a change that makes the profile reach more: saving a profile
with the community left blank keeps the stored one only while the allowed networks cover nothing they
did not cover before (narrowing, reordering and writing the same networks differently are fine; an
empty list counts as every adopted or inventory device) and the port is the same. Otherwise the save is
refused with a field error on the community and you enter it again; a community in the request is always
accepted. An SNMPv3 profile names a user from the SNMPv3 users list (`v3_user`) instead of holding a
secret: the passphrases belong to that user, not to the profile, and any profile that names the user uses
them for every address it may poll. Widening a v3 profile, or pointing it at another user, therefore needs no
re-entry and sends that user's credentials to the new range: grant the right to edit profiles accordingly.

### Where polling is allowed to go

A packet can come from anyone, and a spoofed source address must never be able to make Seshat send
a credential to it. Every poll, from the knowledge base and from the Device Tracker pollers alike,
passes these checks before a single datagram leaves:

1. **Never-poll addresses**, refused whatever the profile says: loopback (`127.0.0.0/8`, `::1`),
   link-local (`169.254.0.0/16`, which includes the cloud metadata address, and `fe80::/10`),
   multicast, the unspecified address, `0.0.0.0/8`, `240.0.0.0/4` (reserved, includes the limited
   broadcast), and the other cloud metadata endpoints (`168.63.129.16`, `100.100.100.200`,
   `192.0.0.192`, `fd00:ec2::/32`, `fd20:ce::/32`). Every IPv6 form that embeds an IPv4 address is
   judged by the address it carries (IPv4-mapped `::ffff:127.0.0.1`, NAT64 `64:ff9b::/96`, 6to4
   `2002::/16`, ISATAP); the forms that cannot be judged cleanly are refused outright (the NAT64
   local-use prefix `64:ff9b:1::/48`, Teredo `2001::/32`, the deprecated IPv4-compatible `::a.b.c.d`).
2. **Allowed networks, per profile, and who may be polled.** Each profile has an *Allowed networks
   (CIDR)* list (Settings, Connectors, Active SNMP polling; `allowed_cidrs` in `PUT
   /api/connectors/snmp`, one CIDR or single address per entry, validated on save).
   **An address seen only in traffic (a syslog, trap or flow packet) is polled only when it falls
   inside that list. With an empty list nothing is polled on the strength of a packet**, not even
   from private address space: any host that can send one packet from its own address could
   otherwise have the site community sent to itself. A device that an operator adopted or manually
   added, or that an inventory connector (NetBox and the like) listed, is polled with an empty list
   too (the never-poll addresses still apply). When the list has entries, **only those** addresses
   are polled, adopted or not. To poll public addresses (or ranges such as `100.64.0.0/10`) list them
   explicitly, for example `198.51.100.0/24`. An address outside the list is not polled and no
   credential is sent. A damaged list (an entry that does not parse) matches nothing, so it fails
   closed. The Device Tracker pollers poll devices an operator enabled, so they count as adopted.
3. **Rate limits**, in addition to the stub-creation limit (`SESHAT_KB_CREATE_RATE`), the unknown-device
   cap and the bounded learn queue: a global token bucket for polls started (default 20 per second,
   burst 40), and a per-address interval (default one poll per address per 5 minutes) that doubles
   after each consecutive failure up to a cap (default 6 hours) and resets on success. A refused poll
   leaves the device unknown and is retried later. Tune with `SESHAT_KB_POLL_RATE`,
   `SESHAT_KB_POLL_BURST`, `SESHAT_KB_POLL_INTERVAL` and `SESHAT_KB_POLL_MAX_BACKOFF`.
   `SESHAT_KB_POLL_ALLOW_LOOPBACK=1` (off by default) lets 127.0.0.0/8 be polled when the profile lists it,
   for a demo or simulator on the same machine; never set it on a production collector.

Seshat still accepts and forwards events from any sender; only the *active poll* is gated. A device
that is not allowed stays unknown (or is named by an inventory connector, which is not affected).

The counters are `seshat_kb_snmp_polls_total{result}` on `/metrics`, with `result` one of
`attempted`, `refused_address`, `refused_allowlist` and `rate_limited`. A steady rise in
`refused_allowlist` means devices outside your allowed networks are sending traffic: add their
network if they are yours, or ignore it if they are not.

**Upgrading:** profiles saved before these checks have no allowed networks, so they now poll only
adopted and inventory devices, no longer devices known only from traffic. Add the CIDRs of the
networks whose unknown devices you want learned by polling (including public addresses) to the
profile after upgrading, or that learning stops. Polling a device on `127.0.0.1` (for example a
local simulator) is no longer possible; bind the simulator to a private address instead.

*Not exercised against a real device in this build*: the poller is tested through a fake session
that records every operation. Try it on one device first.

## Review: adopt, merge, ignore

Devices, Unknown lists what no source has made known. **Adopt** makes a device known with facts
you type (recorded as `manual`; they win over everything). **Merge** folds a device that reached
Seshat under a second address into the one you already have (same site and VRF); the Device Tracker's
data of the merged-away device moves with it. **Ignore** sets
it aside without deleting it; it leaves the list, is never expired and shows as unknown on events.
Each action is in the audit log. Operators and admins can review; administrators, and operators holding the `connectors` area, edit connectors (the address fields of a connector stay with administrators).

## The device index and backfill

Every change to a known device is published to the sinks as a `seshat.device` document (one
revision per change, collected over 5 s per device so a seed or learn pass produces one). Index it
with the other datasets and join at query time, or fix up older events: events sent while a device
was unknown stay `unknown` in the destination until you backfill them.
To backfill, run an `_update_by_query` per device address over the time window in your destination.

## Settings reference

| Variable | Default | Meaning |
|---|---|---|
| `SESHAT_KB_UNKNOWN_CAP` | `50000` | most unknown (non-adopted, non-ignored) records kept |
| `SESHAT_KB_UNKNOWN_TTL` | `24h` | an unknown record unseen for this long is removed |
| `SESHAT_KB_REFRESH` | `24h` | known facts go stale after this |
| `SESHAT_KB_CREATE_RATE` | `200` | new unknown records per second per site and VRF |
| `SESHAT_KB_WORKERS` | `4` | background learning workers |
| `SESHAT_KB_LEARN_QUEUE` | `10000` | bounded learn queue; a full queue drops the job and retries on the next sighting |
| `SESHAT_KB_IFPOLL_EVERY` | `24h` | how often the interface table of an inventory-known device that gave none is polled (`off` disables) |

A record also bounds what senders can teach it. Hostnames come in two slots: up to 16 given by an
operator, an inventory connector, DNS, SNMP or a pack (the newest kept), and up to 8 learned from
syslog headers (the newest kept). A learned name can never push out a name from the first slot, so a
host spoofing a device's address cannot replace its real names; when a trusted source later names
the same host, the name moves to the first slot. At most 64 flow exporter ids
(`<address>/<observation domain>`) are kept, newest first. A hostname longer than 253 bytes is ignored
and other learned identity strings are clipped to 256 bytes, so the cost of every update stays flat
however many names one sender invents.

**Relays and rotating senders.** A device announces its own host name; a syslog relay, a
load-balanced or NATed sender or a flapping device announces many from one address. Learning every
new name would rewrite and re-index the device record for nearly every event, so a record takes new
names heard in traffic from a rate limit: three names at once, then one more per 30 seconds
(tokens in a bucket). The first name that finds the bucket empty marks the sender a **relay** for
10 minutes. While it lasts, the host names the sender announces that the record does not hold are
not learned (nothing is queued, nothing is rewritten; the counter
`seshat_kb_hostnames_suppressed_total` counts them), and every event keeps the `host.name` it
carries: the knowledge base only fills `host.name` when the event has none. Other facts heard from
the same address (sysName, engine id, exporter ids, pack hints) are still learned, and names given by
an operator, an inventory connector, DNS, SNMP or a pack never pass through the limit. A device that
is renamed learns its new name at once (the first three are free); one that changes names slowly
(less than one per 30 seconds) never becomes a relay. A relay's record therefore keeps the first
few names it was heard to use, not the newest ones. This is a deliberate change from earlier
releases, where the newest eight learned names always won.

The limits (3 names at once, one more per 30 seconds, a 10 minute hold) are built in; there is no
environment variable or setting for them. The state lives in memory on each node and is not
replicated: after a restart or a fail-over the node starts with a full bucket, so a relay gets one
more burst of three names before it is recognised again. Records replicated between nodes merge
their host names as a union (bounded by the list sizes above), so the names learned on different
nodes end up on the same device record.

Metrics: `seshat_kb_lookups_total{result=hit|stale|unknown|created|limited}`,
`seshat_kb_devices{status=known|unknown|stale|never_reported|ignored}`, `seshat_kb_learn_queue_depth`.

## Known limits

* Flow records: the enrichment step stamps whatever event it is given; the flow input will add its
  in/out interface lookup when it lands. Traps (`ifIndex` varbind) are covered now.
* Multi-node: each node holds its own KB and writes through to the shared store; peers pick up
  each other's changes at restart. Live replication between SQLite nodes is described in `docs/ha.md`.
* Tested with SQLite only here. The store code is portable SQL and the shared store suite runs
  the new device tests against PostgreSQL when `TEST_DATABASE_URL` is set; that was not available
  when this was built.
