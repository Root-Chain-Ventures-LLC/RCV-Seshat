# Routing and outputs

Seshat accepts everything and forwards it where you tell it to. Two things decide where an event
goes: the **route table** (which events go to which destinations) and each **destination** (how the
event is shaped, queued, retried and delivered). Both live in the database, are edited in the UI
(Routes, Destinations) or through the API, and take effect on every change without a restart and
without losing events.

```
input -> route table -> destination A: intake -> render -> disk queue -> batch -> sender -> remote
                     \-> destination B: intake -> render -> disk queue -> batch -> sender -> remote
```

The hot path (receive, decode, route) does no network or database I/O. Routing evaluates the
compiled route table and hands the event to each matching destination's in-memory intake; everything
slow (rendering, the disk queue, the network) happens on that destination's own goroutines. **One
slow, stuck or full destination never delays another.**

## Routes

A route is `name`, `enabled`, `priority`, `match`, `stop`, `stream` and `destinations`. `stream` is `enriched` (the
default) or `passthrough` and decides which events the route sees; see
[The passthrough stream](#the-passthrough-stream). An event is copied to the
destinations of **every** enabled route it matches (once per destination, even if several routes
name it). Routes are evaluated in priority order (lower first, then by name); `stop: true` ends
evaluation after that route matches.

A fresh install has one route, **`everything`** (priority 1000, match `true`, no destinations), so
the table is never empty. Events that reach no destination are counted in
`seshat_route_unrouted_total` and appear nowhere else, so a missing route is visible rather than
silent. Delete the default route if you do not want it; it is not re-created.

### Match expressions

```
event.dataset == "seshat.trap" && event.severity >= 4 && host.ip in 192.0.2.0/24
```

| Syntax | Meaning |
|---|---|
| `field == value`, `field != value` | equality (strings are case-sensitive) |
| `<` `<=` `>` `>=` | ordering, number fields only (`event.severity`, `seshat.source.port`) |
| `field ^= "text"` | string prefix |
| `field =~ "regex"`, `field !~ "regex"` | RE2 regular expression, unanchored (`^`/`$` to anchor) |
| `field in [a, b, c]`, `field not in [...]` | set membership |
| `host.ip in 192.0.2.0/24` | CIDR membership; also `in [198.51.100.0/24, 203.0.113.9]`, `==`, `!=` |
| `a && b`, `a \|\| b`, `!a` | boolean AND, OR, NOT (the words `and`, `or`, `not` work too); parentheses group |
| `field` | true when the field is set (non-empty, non-zero) |
| `known` | true when the device knowledge base knows the sender (`seshat.device.status == "known"`) |
| `true`, `false` | constants. An empty expression matches every event |

Values are double-quoted, single-quoted or backtick-quoted strings (backticks are raw, handy for
regular expressions), integers, or bare IP addresses and CIDRs (IPv6 that starts with a letter must
be quoted). For multi-valued fields (`host.ip`, `seshat.device.tags`, `event.category`) a comparison
matches when **any** element matches, and the negated forms (`!=`, `!~`, `not in`) match when **none**
does. A missing value never matches an ordering or equality, and always matches the negated forms.

Fields: `event.{dataset,kind,module,action,id,category,type,severity}`, `message`, `error.code`,
`observer.{vendor,name}`, `host.{name,ip,mac}`, `related.{ip,hosts}`,
`seshat.source.{listener,input,protocol,ip,port,site,vrf,edge}`,
`seshat.device.{status,id,name,vendor,model,os,site,role,tenant,pack,tags}`,
`seshat.enrichment.level`, `seshat.trap.{oid,name,mib,enterprise,version,pdu_type}`,
`seshat.metric.{path,name,source,subscription}`, `seshat.metric.labels.<key>`, `seshat.reachability.{check,state}`, `seshat.feed.{id,name,format,initial}`, `seshat.feed.area.{id,description,out}`,
`seshat.feed.outage.{id,out}` ([status feeds](status-feeds.md)), `seshat.inventory.{prefix,vrf,address,class,previous_class,netbox_status}` ([IP inventory](ip-inventory.md)) and `known`.
Short names: `severity`, `dataset`, `input`, `listener`, `vendor`, `model`, `device`, `site`, `role`,
`tenant`. `GET /api/outputs/meta` lists them all.

**Telemetry samples.** The fields of a `seshat.metric` event ([`inputs/telemetry.md`](inputs/telemetry.md))
can be matched like any other text field, so a route can carry just the paths a consumer needs instead of
every sample of every subscription. `seshat.metric.labels.<key>` reads one label (`interface`, `component`,
`neighbor`, ...; the label names are in the event's `seshat.metric.labels`, they have no dots). A metric
field of an event that is not a sample is unset, so `==`, `^=`, `=~` and `in` do not match it and `!=`, `!~` and
`not in` do (a regular expression that matches the empty string, such as `.*`, therefore matches those events
too; anchor it or add `event.dataset == "seshat.metric"`). `seshat.metric.path` is the path exactly as the collector sent it: with a leading slash and the list keys
(`/interfaces/interface[name=Ethernet1/1]/state/oper-status`), so `==` on a path without keys never matches; use `^=` and `=~`. (The alert
engine and the metric store match on the key-free path instead.) Prefix and glob matching on the path use the
existing `^=` and `=~`:

```
# transceiver power only, from any subscription
seshat.metric.path =~ `^/components/component\[.*\]/transceiver/`

# interface error counters of one interface family, from gNMI
seshat.metric.name in ["in-errors", "out-errors"] && seshat.metric.labels.interface ^= "Ethernet" && seshat.metric.source == "gnmi"

# everything under /interfaces, nothing else
seshat.metric.path ^= "/interfaces/"
```

Expressions are compiled once when the route is saved (a bad one is refused with the column of the
error). Evaluation allocates nothing; parsed addresses are cached per event across routes.
Measured on the development host (16 cores, one goroutine, a mixed table of 1000 routes: CIDR,
regex, sets, prefix, `&&`/`||`): about **56 microseconds per event against all 1000 routes**, 0
allocations. The same mix with 20 routes (`Match20Routes`) takes about 1.2 microseconds per event.

**Try it first:** the Routes page and `POST /api/routes/dry-run` take an event document (paste one,
or "use the latest received") and show which routes match, which destinations it would reach, and,
while you type in the editor, whether the expression under edit matches. Nothing is delivered.

## Destinations

A destination has a `type` and the following common settings. Names are lower-case slugs
(`logstash-main`); the name is the `{id}` in the API and the `dest` label in metrics.

| Field | Meaning |
|---|---|
| `enabled` | disabled destinations do not run; their queue stays on disk |
| `content` | `enriched` (the schema document, default), `raw` (the original datagram, raw relay only) or `both` (the schema document with the original datagram in `event.original`: text as is, binary as `0x` hex) |
| `format` | `ecs-json` (default), `raw`, `syslog-5424`, `cef`, `leef`, `template` |
| `template` | (administrators write and change it) a Go `text/template` over the event as nested maps (`{{.host.name}}`, `{{.seshat.trap.name}}`, `{{._brand.org_name}}`, functions `json upper lower join`). On `elasticsearch`/OpenSearch and `beats` destinations every interpolated string is escaped for the inside of a JSON string (quote, backslash, control characters, line and paragraph separators), `{{json .x}}` still emits a complete quoted value, and the output must be exactly one JSON object: it is compacted to one line, and anything else (a second object, trailing text, an unquoted raw value that is not JSON) is a render error, the event is counted `rejected` with the reason in `last_error` and is never sent. Other destination types receive the template output exactly as written |
| `fields.include` / `fields.exclude` | dotted field paths to keep or drop (ecs-json and template). `@timestamp` is always kept. `seshat.route` is only present when an include list names it |
| `format_options` | `facility` (0-23, default 16), `app_name` (default `seshat`), `pen` (see syslog), `enrich` (`snmp_trap` and `syslog_relay` only, see NMS forwarding), `provenance` (`compact` keeps `seshat.enrichment.fields` and `seshat.enrichment.origins` in ecs-json and template documents; `off` leaves them out to save bytes. New destinations default to `compact`; destinations that existed at the upgrade that introduced it were set to `off` once so their documents did not change; see `docs/inspector.md`) |
| `batching` | `max_events` (500), `max_bytes` (4 MiB), `max_wait` (`1s`), `low_latency` (send as soon as an event is available) |
| `overflow` | `spill` (default), `drop_oldest`, `backpressure`; see below |
| `queue` | `max_bytes` (1 GiB, 0 = unbounded), `segment_bytes` (8 MiB), `fsync` (`interval` default, `always`, `never`) |
| `retry` | `initial` (`500ms`) doubling to `max` (`30s`), with jitter; `Retry-After` is honoured |
| `tls` | `enabled`, `server_name`, `insecure_skip_verify`, `ca_pem`, `cert_pem` (the client key is the `tls_key` secret) |
| `settings` | type-specific, below |
| `secrets` | write-only; sealed at rest, never returned, never written to the audit log |

**Secrets** are accepted in `secrets` on create and update, sealed with AES-256-GCM under
`SESHAT_SECRET_KEY` (the same facility as SNMPv3 passphrases) and returned only as `secrets_set`
(the names). On update, secrets you do not mention are kept and an empty value removes one.
**A stored secret stays with its address**: when an update points the destination at another type, host,
port, scheme or URL user (or adds another server to a list), nothing stored follows it. The secrets you
name in that request are kept, the others are dropped (the answer lists `secrets_dropped`, and the audit
entry `destination.update` does too), and a `***` header or URL value is refused with a field error
because there is nothing stored behind it any more; enter them again. The same applies to the same
address over a **weaker transport**: TLS switched off, certificate verification switched off, another
CA bundle or server name, a Kafka SASL mechanism changed to `plain` without TLS, a syslog or relay
protocol changed to a weaker one (tls, then tcp, then udp), an SNMP trap destination moved from v3 to v2c.
Switching to a stronger transport keeps the secrets. The names in `secrets_dropped` include sealed
header values (`header X-Api-Key`) and a password or token inside a settings URL (`url password`).
The protection applies once every node of a cluster runs this release: an older node in a mixed
cluster still keeps the secret on an address change.

**What this covers.** Connectors (token, auth value, URL credentials), output destinations (named
secrets, header values, URL credentials), the local outputs of an edge's configuration (the key of a
`syslog` or `raw_relay` output; see [Edge](edge.md#local-outputs-and-their-secrets)) and streaming-telemetry
targets (password, client key) follow this rule, as do the SNMP polling communities (see the device
knowledge base guide). Already strict: alert
channels, single sign-on settings and the Device Tracker API sources. Not a disclosed credential: the
integration-event webhook signing secret follows its URL (it signs deliveries rather than being disclosed to the receiver), and the cluster
BGP MD5 key is never transmitted. Known limit: a connector URL template with the device address in the host
sends its credential to every address looked up (see the HTTP connector).
Changing `SESHAT_SECRET_KEY` makes stored secrets unreadable; the destination then shows as invalid
until you set them again.

**To remove a secret** send an empty string or `null` for it in `secrets`, or list its name in
`clear_secrets` (`"clear_secrets": ["password"]`). An explicit clear wins over a value sent for the
same name in the same request. The destination form in the web UI has a **Clear** button next to
each secret that shows *set*.

**Credentials inside `settings` are secrets too.** Two places hold them besides `secrets`:

* HTTP header values (`settings.headers` of `webhook`, `prometheus_remote_write` and `otlp_metrics`):
  every value is sealed; the header names stay visible.
* URLs (`url` / `urls`): the password of `https://user:password@host` and the value of a query
  parameter whose name contains `token`, `key`, `secret`, `pass`, `pwd`, `auth`, `sig`, `cred`,
  `bearer`, `session`, `cookie` or `jwt` (so `?token=`, `?api_key=`, `?X-Amz-Signature=` ...).

**The path and query of a destination URL are a secret as a whole.** A webhook or collector URL usually carries its
token in the path (`https://hooks.example.com/services/<token>/<token>`), so for every destination type that sends over
HTTP (`webhook`, `splunk_hec`, `elasticsearch`, `prometheus_remote_write`, `influx_line` over HTTP, `otlp_metrics`)
everything after `scheme://host:port` is hidden on every read: every role, administrators included, gets the URL as
`https://hooks.example.com/***`, so you can still see where it sends and that the rest is kept. This holds for lists,
single reads, the answer to a save, the audit trail and the console. The rule is the same for every type: a URL whose
path is a fixed API path (`/api/v1/write`, `/services/collector/event`) is shown as `/***` too.

* **Keeping.** Send the form you read back (`https://hooks.example.com/***`) and the stored path and query stay. The
  console form shows the same text and says the path is kept.
* **Replacing.** Send the full URL. In the console, type the full URL over the shown one.
* **Half-edited is refused.** A path or query that contains `***` but is not exactly the shown form (`/***abc`,
  `/x/***`, `?k=***`) is a field error: send either the form as shown or the full URL. Nothing is stored from it.
* **A kept path stays with its address.** If the scheme, user, host or port you send differs from the stored one, the
  request is refused with a field error and you enter the full URL.
* **Lists of URLs** (`urls`, Elasticsearch): a kept entry takes what it keeps (its path and query, its user-info password, or
  both) from the one stored entry with the same scheme, user, host and port, so a server can be removed or the list reordered
  with the kept forms and every server keeps its own password. Where several stored entries share one address, a kept form
  is accepted at that address only when every entry of the request at that address is in a kept form and their number is the stored
  number (a no-op, or a reorder of forms nobody can tell apart); any other mix, such as one kept and one typed, is refused and asks for
  the full URLs of the entries at that address. A new server is a new address: enter the full URLs.
* A URL is stored without the blanks around it and `url` / `urls` may be named once (under one spelling) in `settings`. A row
  that an older release stored under two spellings (`url` and `URL`) can still be read, switched off and on and deleted with the
  settings sent back as they were read, each spelling keeping its own path at its own address; to get out of it, save the URL once,
  in full, under one spelling. A URL setting that is not a URL at all is shown as `***` alone; a `***` is refused for a URL
  setting that has no such value stored, also where the setting is not used (an `influx_line` destination in UDP mode).
* A path that literally contains `***` cannot be saved as typed; write it percent-encoded (`%2A%2A%2A`).
* A URL with nothing after the address (`https://es.example.com:9200`) has nothing to keep and is shown whole.
* **At rest** the path, query and fragment are sealed as a whole (AES-256-GCM with the secret key), bound to the object, the field and the address (scheme, user, host and port): a sealed path copied to another object, another field or behind another address does not open, and the object reports that its URL cannot be opened. A URL you send is never taken as sealed: a path that starts with `/~sealed~` is refused. Seshat writes the sealed form only once every node that shares the configuration reads it (see [ha.md](ha.md), "Rolling upgrade: sealed URL paths"); until then it writes the path as typed, and both forms are read. A URL stored before is sealed the next time it is saved after that (send the form you read back). The plain-HTTP warning for a credential in the query of an `http://` URL is recorded when the destination is saved.
* **What errors hide.** Errors, the **Test** result, `last_error`, the status, problems and log lines show the URL as
  `scheme://host:port/***`, and an upstream often answers with a snippet of the request it got (`Cannot POST /...`,
  `no handler found for uri [...]`), so the text is also searched for the pieces of the destination's own URL and these are
  replaced: the whole request target (path and query), the path, the query, each path segment, each query value and the user-info
  password, each as stored, decoded and as a URL encoder would write it (upper- or lower-case hex, `+` or `%20`). **One floor
  applies to all of them: a piece is used only when it is 8 characters or more.** Letter case does not matter (an upstream that
  echoes the path in capitals is still hidden), and the rest of the text is left as it was. When an upstream's snippet was really
  cut at its length limit inside an echo, the end of the text that is the beginning of one of these pieces (4 characters or more)
  is hidden too; a text that was not cut is never shortened. What is **not** hidden: anything shorter than 8 characters is not
  treated as a secret in an upstream's answer (`api`, `v1`, `event`, `metrics`, a path such as `/v1`, a query such as `a=1`, a short
  password stay readable in a message such as `remote write: out of order sample`; they are still hidden wherever the text holds the
  URL itself); a bucket or index name of 8 or more characters, such as `logs-event`, is hidden everywhere it appears, which is the
  price of that; and a path that the upstream rewrites or re-encodes in a way of its own is not covered. No claim is made that everything an upstream echoes is hidden.

In this release the database still holds the URL exactly as before: only what is shown changes. Sealing the path at
rest is a later change. **During a rolling upgrade do not edit HTTP destinations until every node runs this release:** a
node of the previous release does not know the shown form, so a destination read on an upgraded node and saved through a
node that is not upgraded yet would be stored with `/***` as its path. Alert channels already treat the whole webhook URL
as a secret, and streaming-telemetry targets are host and port only: nothing to change there.

The other credentials are sealed in place at rest, returned as `***` to every role (admin, operator and viewer) by every
endpoint, and kept when an update sends the `***` back (a header or parameter you leave out is
removed; a `***` with nothing stored behind it is a validation error). Destinations written by an
older version with these values in the clear keep working and are sealed at the next start (or the
next save). Prefer a header or the named secrets over URL parameters, and never put a credential in
the URL path. Errors, the **Test** result, `last_error` and log lines show URLs with these values
masked.

**Network guard.** Every destination is checked when you save it and again when the connection is made, on the address
actually used (a name that resolves to a blocked address is refused too). Cloud-metadata addresses are refused for every
destination and every caller, whatever the type and whatever `SESHAT_ALLOW_LOCAL_TARGETS` says. HTTP destinations
(webhook, Splunk HEC, Elasticsearch, Prometheus, OTLP, Influx over HTTP) also refuse loopback, link-local and unspecified
addresses; an administrator who really wants a local target (for example an OpenSearch on the same host) starts Seshat with
`SESHAT_ALLOW_LOCAL_TARGETS=1`; the error names this variable. The destinations that dial a TCP or UDP address themselves
(syslog, syslog relay, raw relay, Beats, Kafka, SNMP trap, Influx over UDP) may be aimed at loopback and link-local
addresses **by an administrator only**: an operator gets `403 field_admin_only` when it saves or tests one, the destination it
saves is marked and refuses those addresses when it connects, and an administrator's own destination to `127.0.0.1` keeps
working, also when an operator later switches it on or off or describes it: a request of an operator that edits a destination that sends to loopback or link-local (or to a name an administrator saved that does not resolve), or a `file` destination, may name only `enabled` and `description` (and `name` and `type` when they say what is stored); any other key answers `403 field_admin_only`, whatever its value. An operator does not create a `file` destination, and does not create or change a route that sends to one of these. Whatever else an operator saves is marked, address changed or not, so a name that is later pointed at a local address is refused when the sender connects. Private (RFC 1918) addresses are
allowed for everybody: reaching your internal collectors is what the destinations area is for.

**Template text is the administrator's.** An operator creates destinations with the built-in formats; it does not write or change the text of a template: the `template` of a destination (format `template`) and the `body_template` of a webhook (`403 field_admin_only` names the field). The text must stay exactly what is stored, empty included (taking an administrator's template away, or moving a template-format destination to another format, is refused too); every other field of such a destination stays editable. A template runs on the delivery path for every event, so its text is code. The limits below are there to catch a mistake in an administrator's template; they do not make a template safe to hand to anybody else, and a template can still use up to the clock for every event. A template that is saved (or whose text is changed) is refused when it is longer than 16 KiB, uses `define`, `template` or `block`, ranges over a number, a
literal or a function result, nests ranges deeper than two, nests parentheses deeper than four, assigns a variable twice, or gives `printf` a format that is not a
literal or has a width or precision above 256; and every render, of every stored template, is held to an output of 1 MiB per event, a budget of steps and bytes
spent by every action, every function call and every range iteration, and a wall-clock backstop of two seconds. The budget is 500,000 steps and 16 MiB handled. What a step is spent on: each template run, each action (a field read, an assignment, an `if`, a `with`, a `range`, a `break`, a template call) and each call of `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `index`, `slice` or `len`, each counted whether or not the branch it is in is taken; each function call and builtin that makes text (`print`, `printf`, `json`, `upper` and the like) for the bytes it makes; each iteration of a range, for the actions of its body, spent for all the items before the first iteration (a range over a million is refused before it starts; a range over a function or a channel is refused); and a comparison for its operands, one step for each operand after the first and one more for every 64 bytes of the shorter of two strings it compares, those bytes counted as handled, spent before the comparison is made. It fits a range over the 7,000 varbinds of one maximal trap with several calls for each item, with room to spare. An event that goes over fails for that destination only, with the reason in `last_error`, and is counted as rejected; nothing else stops. `call` is not available. A template stored before these rules stays editable as long as its text is not changed, and one stored with `define` is bounded the same way. The `body_template` of a webhook is rendered within the same bounds (output, steps and bytes, time), and fails as a template error does: the batch is dropped as a permanent error, with the reason in `last_error`. Its limits are those of a template destination plus an allowance that follows the batch: the output and the longest result of a function grow by 8 times the bytes of the events (a template may write them twice, or escape them), the bytes handled by 16 times, the steps by 64 for each event, so a template that only wraps or escapes a large batch is not stopped by the 1 MiB or the 500,000 steps; the two second clock stays the hard bound. **A webhook body template that uses a `printf` width or precision above 256, or `*`, no longer renders** (this bound is what keeps one `printf` from allocating a huge text), and its batches fail permanently. A range is paid in full before it runs, so a loop that leaves early with `break` still pays for every item. HTTP
redirects are followed only within the same scheme, host and port, so an `Authorization` header, an
API key header or the event batch is never forwarded to another host; a redirect to somewhere else
counts as a failed delivery (point the destination at the final URL).

**Warnings.** The destination (list, detail and status) carries a `warnings` array, shown as a badge
in the UI and logged once when the configuration loads, for: a credential (basic/API key/bearer
auth, HEC token, webhook authorization or HMAC secret, a sensitive header, a token in the URL) on an
`http://` URL; Kafka SASL `PLAIN` without TLS; `tls.insecure_skip_verify` on, which turns off
certificate verification (the server's identity is no longer checked). The same applies to streaming
telemetry targets (password without TLS, `insecure_skip_verify`).

### Formats and branding

Branding values are read at render time and never change a field name: `observer.vendor`
and the CEF/LEEF vendor are the organisation name, the data-stream namespace
(`data_stream.namespace`, the suffix of `logs-<dataset>-<namespace>`) is `org_short` lower-cased,
the HTTP `User-Agent` is `<OrgShort>-Seshat/<version>`, and a file destination without a `path` is
named `<org_short lower-case>-seshat-<destination>.ndjson`. A rebrand applies to new events at once;
events already queued keep the values they were rendered with.

* **ecs-json**: the schema document, one JSON object. Documents carry `data_stream.*` so any
  pipeline can route without re-deriving it.
* **syslog-5424**: `<PRI>1 TIMESTAMP HOST APP - MSGID SD MSG`. PRI is `facility*8 + event.severity`
  (default facility 16, severity 5), HOST is the sending device, MSGID the trap name or dataset.
  Structured data exists only when an enterprise number is known (`format_options.pen` on the destination, else the enterprise number in
  Settings > Branding): `[seshat@<pen> dataset=".." id=".." status=".." site=".." listener=".." trap=".."]`;
  without one the SD field is `-`. CEF, LEEF and JSON bodies sent by a **syslog** destination are
  wrapped in the same RFC 5424 header.
* **cef**: `CEF:0|<org name>|Seshat|<version>|<trap OID or dataset>|<trap name or message>|<0-10>|extensions`
  with severity mapped from the syslog scale and extension values escaped (`\`, `=`, newlines).
* **leef**: `LEEF:2.0|<org name>|Seshat|<version>|<id>|^|key=value^key=value`.

### Overflow policies

Every destination owns a disk queue, bounded by `queue.max_bytes`. What happens when it is full:

| Policy | At the limit |
|---|---|
| `spill` (default) | everything already queued is kept; new events for this destination are refused and counted (`dropped`). The disk is the buffer while the remote is down. |
| `drop_oldest` | the oldest segment is deleted to make room, so the newest data survives. Counted as `dropped`. |
| `backpressure` | the destination stops draining its in-memory intake (see below); when that fills, new events for **this destination only** are refused (`dropped`) and `/api/destinations/{id}/status` shows `backpressure: true`. Inputs and other destinations are untouched. |

Between the router and the queue sits an in-memory intake per destination, in one of two shapes.
A destination that sends the document's own JSON (`ecs-json` without a field filter or wrapper)
renders each event on the goroutine that received it and buffers the rendered records: at most 16384
records and at most `SESHAT_OUTPUT_INTAKE_MB` (default 64) MiB of record buffers, so the worst case is
64 MiB per destination whatever the record size. Every other format (template, filtered or wrapped
JSON, syslog, CEF, LEEF, Splunk HEC, raw, the SNMP formats) buffers up to 32768 events and renders
them in batches on the destination's own goroutine. A burst larger than the intake while the disk
cannot keep up is dropped for that destination and counted (`dropped`); a destination whose intake is
full refuses new events without spending any CPU on them.

### The queue directory

`$SESHAT_DATA_DIR/queue/<destination>/` holds that destination's queue: numbered segment files
(`00000000000000000001.seg`, 8 MiB each by default, append-only records of `length | CRC-32C |
enqueue time | payload`) and `consumer.pos`, the delivery offset. At most `queue.max_bytes` of
**undelivered** data is kept (plus up to a quarter segment of already-delivered data that is
reclaimed at the next segment roll), so the worst case on disk is the sum of the limits of all
destinations: with the default 1 GiB and five destinations, plan 5 GiB of free space in the data
volume (or lower the limits). An empty queue occupies almost nothing. Mount `/data` on a volume
that outlives the container.

Crash safety: on start each segment is validated record by record and a torn or corrupt tail is
cut off, in whichever segment it is; the records of the segments after a damaged one are kept
(logged, and visible as `recovered_bytes` in the status). Delivery is **at least once**: the offset
is saved after each acknowledged batch but synced to disk at most once per second (`fsync: always`
syncs every record and every commit), so after a crash up to about a second of already-delivered
events may be sent again.

Durability and ordering. With `fsync: always` a batch is on disk when it is acknowledged,
including the segment it rolled past, and so is the directory entry of a new segment and the
renamed `consumer.pos`. With `interval` (the default) the live segment is synced once per
interval and a rolled segment is queued for a background worker (up to 16 segments, 128 MiB with the
default segment size) that syncs them one at a time, **in the order they were rolled, and the live
segment only after them**. What that guarantees, exactly:

- A process crash (`kill -9`, panic) loses nothing that was appended: the kernel has it.
- After a **power loss or kernel crash**, what is lost is what was not yet synced: with a disk that
  keeps up, up to about one interval of accepted records. When the disk is behind, the loss is
  what is in the backlog: up to 16 rolled segments plus the live one, and the live segment's sync waits behind
  the worker, so there is no fixed time bound for it while the worker is behind (a disk that is
  steadily behind is also what makes a roll wait: `queue_depth` and the receive path show it).
- The order is the order in which the **fsyncs complete**. It is not an order of what reaches the
  disk: the kernel writes dirty pages back whenever it likes, so after a power loss a newer segment can
  hold data while an older segment lost its tail (a hole; at most the segments of the backlog, up to 16, can be
  involved). Every segment after the first of a queue therefore has a small **seal** file next to it, `<seq>.seal`
(the previous segment's sequence number, size and record count when it was rolled, checksummed; outside the segment
format, so offsets, `max_bytes` and the segment files are exactly what they were). It is written when the segment is rolled and
made durable by the background worker after the previous segment's fsync, and deleted with its segment. At start, a segment shorter than its
successor's seal says is reported: `queue_recovered_holes` / `queue_hole_bytes` in the destination status, the gauge
`seshat_queue_recovered_holes` (holes among the queued segments; it falls as they are consumed), and a warning in
the log. The records after the hole are kept and delivered (at least once for what survived); the
missing tail of the older segment is gone. A hole is counted only when a newer segment holds at least one record; a short tail with nothing after it is the ordinary loss of the last interval and is added to `recovered_bytes`. A seal that is missing, torn or unreadable is no information, never a hole, and the seal can itself be
lost in the same power cut, so the detection is best effort. Queues written by 0.11.x have no seals and are read as before; a 0.11.x node ignores the `.seal` files
(downgrading is safe; the files are left behind harmlessly).
- `consumer.pos` and the directory are fsynced by the consumer's commit without waiting for the
  background worker, so a power loss can also leave a new segment's file without its older segment
  being complete: the same hole, found by the same seal.
- **A failed fsync is final for its segment.** Linux reports a writeback error once per open file and
  then marks the pages clean, so a retried fsync can succeed without the data being on disk. The first
  fsync error of a segment is therefore counted (`queue_fsync_errors` in the status,
  `seshat_queue_fsync_errors_total`), logged once, and the segment is never marked durable and never synced
  again; the destination is `degraded` (`queue_degraded` says why, `queue_fsync_failed_segments` how many)
  until the failed segments have been consumed. The queue keeps working: later segments are synced
  as usual and the failed segment's records are still delivered from the page cache while the process
  lives. With `fsync: always` the append whose fsync failed returns an error (its records are stored and are delivered all the same, and the segment is never reported durable); the next append rolls to a new segment and is acknowledged again. After an fsync error the ordering and durability guarantees above no longer hold for the affected segment and the destination carries on degraded.
  `seshat_queue_fsync_errors_total` is the series an alert rule can use.
- The background worker does one extra fsync per rolled segment (its successor's seal), so a slow disk reaches the 16-segment limit, where a roll waits, sooner than before the seals.
- `Close` (stopping Seshat) syncs the backlog and then the live segment: with a slow disk it can take up to 16 segment fsyncs.
- Memory and handles: a rolled segment keeps its file handle open until its fsync is done: at most 16 + 1 handles
  and 16 segments of data (128 MiB by default) per queue. A segment that is consumed while it is waiting gives its handle back at once.

If an `fsync` of the directory or of `consumer.pos` fails, the failure is counted (`queue_sync_errors`, with the latest in `queue_sync_error`
in the status) and tried again at the next interval. The append path takes no lock for an `fsync` except in
one place: a roll that finds 16 rolled segments still waiting (a disk that cannot keep up with the write rate) waits, and with it the receive path,
until the oldest is done. Up to 0.11.2 the limit was one segment: at 200,000 flow records/s the queue rolls about forty times a second
and every roll waited for the previous segment's fsync (14 to 20 ms on the benchmark VM's ext4 disk), which showed as a p99 of 25 to 120 ms. Elasticsearch and OpenSearch destinations use the event
id as the document `_id`, so a repeat is a harmless version conflict. Disabling a destination or
stopping Seshat keeps its queue; deleting a destination deletes it (`?keep_queue=true` keeps it).

### What is guaranteed, exactly

These guarantees are tested by killing the process (`SIGKILL`) at each step of the write path and at random
moments, restarting it, and comparing what reached the destination with what was accepted.


- **Before the queue nothing is durable.** The receive path hands a rendered record to an in-memory buffer
  (up to 16,384 records per destination; a fanned-out event waits in an intake of 32,768). No sender is told
  anything. A crash (`kill -9`, panic, power) loses what is in those buffers at that moment.
- **Appended means written, not synced.** When an append returns, the batch has been `write(2)`n to the
  segment: it survives the death of the Seshat process (the kernel has it), and it survives a power loss or
  kernel crash only once the segment is synced: within `fsync: interval` (1 s) of the write, before the append
  returns with `fsync: always` (per batch), at the kernel's pace with `never`. A rolled segment is made durable
  before the one after it, so a crash loses a tail and never leaves a hole.
- **A crash never loses an appended record to the queue.** Recovery validates every record by its CRC and
  cuts a torn tail; the records before it and in later segments are kept (`recovered_bytes`).
- **Delivery is at least once and in order.** The first occurrence of every record is in append order. After
  a crash the queue re-sends from the persisted offset: with `fsync: always` at most the batch that was in
  flight (up to `batching.max_events`, 500 by default); with `interval` the records committed since the offset
  was last written, which is up to one sync interval plus a batch (the offset is written at most once per
  interval); with `never` the offset is also written without a sync, so the same bound holds after a process
  crash and is unbounded after a power loss. A destination must tolerate repeats (Elasticsearch and
  OpenSearch use the event id as `_id`).
- **The file destination** counts a record as delivered when `write(2)` of it returned (the file is fsynced at
  most once a second, whatever `fsync` says). It writes each batch through a 64 KiB buffer, which is flushed
  when full, so **a crash can leave the output file ending in half a line.** On the next open (first send after a start, and
  after each rotation) the sender writes a line break first if the file does not end in one, so the fragment stays a damaged line of
  its own and the next record is never glued to it. A strict NDJSON reader must skip that one partial line (about one per crash);
  usually the cut record is repeated intact right after. Rotated files are renamed away and never written again; a second process
  writing the same output file is not supported. A crash during rotation or compression can leave a rotated file both as
  `.ndjson` and `.ndjson.gz` (the compressed one is the complete copy) and a `.gz.tmp`.
- **Slow or down destinations** cost the disk, not the receive path: up to `queue.max_bytes` waits in the
  queue, then `spill` and `backpressure` refuse new records (counted) and `drop_oldest` deletes the oldest segment
  (counted).

### Hot reload

Saving a route or destination persists it, then swaps a new route table in atomically. Destinations
whose configuration did not change are not touched (same connection, same queue); changed ones are
reconfigured in place; removed or disabled ones are stopped after the swap, flushing what the router
had already handed them. A destination or route that cannot be built is reported (`problems` in the
list responses, state `invalid`) and skipped; it never blocks the others. Other nodes sharing the
database pick changes up within about five seconds.

## Destination types

All examples are the JSON body of `POST /api/destinations` (secrets in `secrets`). Addresses are
documentation names; use your own.

### Logstash (`beats`)

Lumberjack v2 over TCP, acknowledged, optional TLS, windowed, zlib-compressed frames. Pair with
`deploy/logstash/seshat-beats-input.conf`. Needs the `ecs-json` format.

```json
{"name": "logstash-main", "type": "beats", "enabled": true,
 "settings": {"addresses": ["logstash.example.com:5044"], "window": 1024, "compression": 3},
 "tls": {"enabled": true, "ca_pem": "-----BEGIN CERTIFICATE-----..."}}
```

`addresses` are tried in order. A connection lost mid-batch retries only the events the server had
not acknowledged. For client-certificate authentication add `tls.cert_pem` and the `tls_key` secret.

### Elasticsearch (`elasticsearch`)

`_bulk` with `create` actions into the data streams `logs-<dataset>-<org_short>`
(`logs-seshat.trap-rcv`), the index templates from `deploy/elasticsearch` installed first.

```json
{"name": "es-main", "type": "elasticsearch", "enabled": true,
 "settings": {"urls": ["https://es1.example.com:9200", "https://es2.example.com:9200"], "auth": "api_key", "compress": true},
 "secrets": {"api_key": "<id>:<key>"}}
```

`auth` is `none`, `basic` (`username` + `password` secret), `api_key` (`api_key` secret: `id:key` or
the base64 form) or `bearer` (`token` secret). A whole-request 429/503/5xx is retried with
backoff honouring `Retry-After`; a 413 splits the batch; per item, 201/200 and 409 are success,
429/5xx are retried alone, other 4xx (mapping errors) are rejected for good and counted
(`rejected`), with the first reason in `last_error`.

The bulk body is line-framed, so a document must be exactly one line. A queued body that is not a
single-line JSON object (a raw CR or LF) is refused before the request is built, counted `rejected`
and never sent; the rest of the batch is delivered. `template` documents are escaped and checked
when they are rendered (see the `template` option above), so a syslog message cannot add a bulk
action such as a delete for another index.

### OpenSearch (`elasticsearch`)

Same type; point it at OpenSearch and use `deploy/opensearch` templates.

**Seeing the original next to the enriched document.** `deploy/dashboards` ships saved objects for
OpenSearch Dashboards 2.x (`opensearch-dashboards.ndjson`) and Kibana 8.x (`kibana.ndjson`): index
patterns for `logs-seshat.*` and `logs-seshat.device-*`, and saved searches that show `event.original`
next to the enriched `seshat.device.*` fields, the provenance fields (`seshat.enrichment.fields`,
`seshat.enrichment.origins`) and the per-field provenance of device records (route the `seshat.device`
dataset to the store for that one). Import them under Dashboards Management, Saved objects (OpenSearch
Dashboards) or Stack Management, Saved Objects (Kibana), or with the saved objects import API; see
`deploy/dashboards/README.md`. `event.original` is stored but not indexed: Discover shows it, search
`message` instead.

```json
{"name": "os-main", "type": "elasticsearch", "enabled": true,
 "settings": {"urls": ["https://os.example.com:9200"], "auth": "basic", "username": "seshat"},
 "secrets": {"password": "<password>"}}
```

### Kafka (`kafka`)

`github.com/segmentio/kafka-go` (MIT). Any format. One fixed topic, or one topic per dataset
(`seshat.trap`, with an optional `topic_prefix`). Topics must exist (auto-creation is not used).

```json
{"name": "kafka-main", "type": "kafka", "enabled": true,
 "settings": {"brokers": ["kafka1.example.com:9093"], "topic_per_dataset": true, "topic_prefix": "net.",
              "key": "dataset", "compression": "zstd", "required_acks": "all",
              "sasl": "scram-sha-512", "username": "seshat"},
 "secrets": {"password": "<password>"}, "tls": {"enabled": true}}
```

`key` is `none` (spread across partitions), `event_id` or `dataset`. SASL: `plain`, `scram-sha-256`,
`scram-sha-512`. Each message carries a `dataset` header.

### Splunk HEC (`splunk_hec`)

JSON event objects to `/services/collector/event`, `Authorization: Splunk <token>`. JSON bodies are
sent as the event with `time` and `host` taken from `@timestamp` and `host.name`; other formats
(CEF, LEEF) are sent as a string event.

```json
{"name": "splunk-main", "type": "splunk_hec", "enabled": true,
 "settings": {"url": "https://splunk.example.com:8088", "index": "network", "source": "seshat", "ack": true},
 "secrets": {"token": "<hec token>"}, "tls": {"enabled": true}}
```

With `ack: true` the batch counts as delivered when the indexer acknowledges it (the token needs
`useACK`); otherwise on the 200.

### Syslog (`syslog`)

UDP, TCP or TLS. TCP/TLS use octet counting (RFC 6587) by default, `"framing": "newline"` for
receivers that need it. UDP sends one datagram per message and rejects (counts) messages over 65507
bytes instead of truncating them.

With `"content": "raw"` (format `raw`) the destination is a **relay**: it sends the original message of each
event byte for byte, with no syslog header and no escaping, over UDP, TCP or TLS. Over TCP and TLS the framing must be `octet` (RFC 6587 octet counting, the default): the
destination is refused at configuration time with `newline`, because a message that holds a line break
(`<14>x` LF `<10>forged`) would reach the collector as two messages, the second one chosen by whoever sent the
first. A message larger than a UDP datagram can carry (65507 bytes) is rejected and counted when relayed over UDP,
never truncated. A `syslog` relay carries syslog only: messages of the trap and flow inputs are skipped (counted as
`skipped`). Use it for the passthrough stream below, or for the original line of an enriched event. `raw_relay`
does the same over UDP, TCP and TLS, and can also preserve the source address.

Otherwise, one event is one log line: CR, LF and NUL inside a message are sent as the text `\r`, `\n` and
`\x00`, so a sender-supplied message cannot become several log lines at the collector. The setting
`"keep_newlines": true` sends CR and LF unchanged; it is only accepted with `protocol` `tcp` or `tls`
and octet framing (the length prefix delimits the message), and NUL is still escaped. The same
rule applies to the `syslog_relay` type. **Edges:** a 0.1.0 edge decodes destination settings
strictly and refuses a local syslog or file destination that carries `keep_newlines`; upgrade the
edges before using the setting on a destination an edge runs. The same holds for a Elasticsearch,
OpenSearch or Beats `template`: events an older edge queued with a pretty-printed or newline-ended
body are refused (permanently, counted) by the new sender, which requires one single-line JSON object.

```json
{"name": "siem-syslog", "type": "syslog", "enabled": true, "format": "cef",
 "settings": {"address": "siem.example.com:6514", "protocol": "tls"},
 "format_options": {"facility": 16, "pen": "32473"},
 "tls": {"enabled": true, "server_name": "siem.example.com", "ca_pem": "-----BEGIN CERTIFICATE-----..."}}
```

The default format is `syslog-5424`; any other format is wrapped in an RFC 5424 header.

### File (`file`)

One event per line (NDJSON for `ecs-json`), flushed per batch and fsynced at most once a second.
`path` is relative to `SESHAT_OUTPUT_DIR` (default `<data dir>/output`); absolute paths and `..` are
refused. Rotation by `max_size_mb` (default 256) and/or `rotate` (`hourly`, `daily`, UTC); rotated
files are named `<stem>-<UTC timestamp>.ndjson`, optionally gzipped, and `max_files` bounds them.
`file_mode` is the permission of the files (octal string, default `"0640"`: owner read/write, group read, so a
log shipper in the group can collect them; `"0600"` keeps them private). The process umask is 077, so this
setting, not the umask, decides; directories the output creates get the matching search bits (0750 for 0640).

With `"content": "raw"` the file holds the original messages, one per line, losslessly. `"raw_encoding"` chooses how:
`escaped` (the default) keeps valid UTF-8 as it is and writes the backslash, line feed, carriage return and NUL as
`\\`, `\n`, `\r` and `\0`, and every other control byte (and every byte that is not valid UTF-8) as `\xHH` with
two hex digits, so a syslog file stays readable and exactly reversible with those five escapes; `base64` writes the
standard base64 of each message, which is the choice for binary trap PDUs and flow datagrams. No message can ever
span two lines or forge another.

A record is always exactly one line: CR, LF and NUL inside a rendered event (a `syslog-5424`, `cef`,
`leef` or `template` body) are written as the text `\r`, `\n` and `\x00`. A template that writes
multi-line records on purpose can set `"keep_newlines": true`: CR and LF are then written unchanged
(NUL is still escaped) and a record may span several lines, so only use it for a destination whose
content you control.

With the Linux packages the service can write only below its state directory. For a `SESHAT_OUTPUT_DIR` elsewhere
add a systemd drop-in with `ReadWritePaths=-/that/directory` and create the directory (owned by `seshat`, mode
0700) first; otherwise the destination fails with `read-only file system` and its events stay queued
([`packaging.md`](packaging.md), "Configuration and data"). Containers: mount a volume there.

```json
{"name": "archive", "type": "file", "enabled": true,
 "settings": {"path": "traps.ndjson", "max_size_mb": 100, "rotate": "daily", "gzip": true, "max_files": 14}}
```

CSV output is not implemented yet; use a `template` format that renders a CSV line.

### Webhook (`webhook`)

`POST` of a JSON array of the rendered events (or your `body_template`), with extra `headers`, an
`authorization` secret sent as the `Authorization` header, and an optional signature: with the
`hmac_secret` secret set, the header `X-Seshat-Signature` (configurable) carries
`sha256=<hex HMAC-SHA256 of the exact body>`. 2xx is success; 408, 425, 429 and 5xx are retried
(`Retry-After` honoured); 401/403 are retried (a rotated credential must not drop queued events);
other 4xx discard the batch (`rejected`).

```json
{"name": "chatops", "type": "webhook", "enabled": true,
 "settings": {"url": "https://hooks.example.com/seshat",
              "body_template": "{\"text\": {{json (printf \"%d events\" .Count)}}, \"events\": [{{join \",\" .Events}}]}"},
 "secrets": {"hmac_secret": "<shared secret>"}}
```

### Raw relay (`raw_relay`)

Forwards the original datagram of each event byte for byte (content and format `raw`) to a UDP, TCP or TLS
target (`"protocol": "tls"`, with the same `tls` block and `tls_key` secret as the `syslog` destination;
`preserve_source` is UDP only). It works for every input that keeps the datagram on the event: traps and informs, syslog
(a UDP datagram, or one line or frame of a TCP/TLS stream) and, once the flow input lands, flow
datagrams. TCP and TLS can add `newline` or `octet` framing; the datagram is never altered, and with
`newline` framing a datagram that contains a line break is **refused and counted as rejected** instead of being
split into several messages at the receiver (use `octet` for binary or multi-line datagrams). By default the datagram leaves from Seshat's
own address; `preserve_source` changes that, see mode 1 below. Details in "NMS forwarding".

### Metric destinations (`prometheus_remote_write`, `influx_line`, `otlp_metrics`)

These three types consume the `seshat.metric` events of the streaming-telemetry input
([`inputs/telemetry.md`](inputs/telemetry.md)) and of the flow input's sFlow interface counters
([`inputs/flows.md`](inputs/flows.md), "sFlow interface counters": `seshat.metric.source` = `sflow`, the
same keyed paths and the single `interface` label as gNMI and SNMP polling, on by default). They read the `ecs-json` rendering, so the format
must be `ecs-json` and `fields.include` / `fields.exclude` must be empty. An event of any other
dataset is skipped and counted (`skipped_not_metric` in the destination's sender stats), so a
route such as `event.dataset == "seshat.metric"` is advisable but not required. Non-numeric samples
(`string`, `delete`) are skipped by Prometheus and OTLP (`skipped_non_numeric`); Influx keeps strings
as string fields. The Test button sends one synthetic interface counter. Metric events routed to
the other destination types (Elasticsearch, file, Kafka, ...) are plain JSON documents.

Series are identified by the path without list keys plus the labels: the `seshat.metric.labels`,
`host` (`host.name`, else the first `host.ip`), `site` (`seshat.device.site`, else the input's
site). A path label that is itself called `host`, `site` or `source` is renamed `label_<name>`.

Interface metrics have one form whatever input made them (gNMI, sFlow counter samples, SNMP polling): the keyed path
`/interfaces/interface[name=<if>]/state/...`, the single label `interface` (ifName, else ifDescr, else the ifIndex) and
`seshat.metric.kind` for counters, gauges and states. The same counter of the same device from two inputs is therefore
one series (`host` is the device name from the knowledge base when it is known); `seshat.metric.source` tells them apart.

| Type | Wire format | Settings |
|---|---|---|
| `prometheus_remote_write` | Remote-write 1.0: a snappy-compressed `WriteRequest` protobuf, `Content-Encoding: snappy`, `X-Prometheus-Remote-Write-Version: 0.1.0`. Metric name = `metric_prefix` (default `seshat_`) + the path without keys, non-alphanumerics as `_` (`seshat_interfaces_interface_state_counters_in_octets`). Booleans are 0/1. Samples of one series are sent in time order in one `TimeSeries`. | `url`, `username` + `password` secret (basic) **or** `token` secret (bearer), `headers` (e.g. `X-Scope-OrgID`), `metric_prefix`, `timeout`, TLS |
| `influx_line` | Line protocol. Measurement = `measurement_prefix` + the path without keys and without the leaf (`interfaces/interface/state/counters`); tags = labels, `host`, `site`, `source`; fields = the leaves sharing measurement, tags and timestamp (`in-octets=1843200i,out-octets=99i`): integers `i`, floats, booleans, strings quoted (see *Influx field types* below). Escaping follows the InfluxDB line-protocol reference: commas and spaces in the measurement, commas, equals signs and spaces in tag keys, tag values and field keys, and quotes and backslashes in string values; a backslash elsewhere is written as is. Line protocol cannot express a name or value that ends in a backslash, so trailing backslashes are dropped, and a line break is sent as a space; an empty tag key or value is omitted. The encoder is tested against the official InfluxData line-protocol parser. | `mode` `http` (default) or `udp`; HTTP: `url` and `bucket` (+ `org`, `token` secret) for InfluxDB 2 `/api/v2/write`, or `database` (+ `username`, `password` secret) for InfluxDB 1 `/write`; `precision` `ns` (default), `us`, `ms`, `s`; UDP: `address`, `max_packet` (default 1400, datagrams are filled with whole lines); `measurement_prefix`, `integer_fields` (`signed` default, `float`, `as_sent`; see below), `timeout`, TLS |
| `otlp_metrics` | OTLP/HTTP protobuf `ExportMetricsServiceRequest` posted to `<url>/v1/metrics` (optionally gzip). One resource per device (`host.name`, `seshat.site`), one gauge per dotted path (`metric_prefix` + `interfaces.interface.state.counters.in-octets`), one data point per sample with the path labels as attributes; integers as `as_int`, the rest as `as_double`. | `url`, `username` + `password` or `token`, `headers`, `gzip`, `metric_prefix`, `timeout`, TLS |

#### Influx field types

InfluxDB fixes the type of a field (integer, unsigned, float, string, boolean) by the first write to its shard,
and refuses a later write of another type (`422 field type conflict`). Streaming telemetry reports the same
leaf with different integer types depending on how the sender encodes it: gNMI `JSON_IETF` as a signed
integer, gNMI `PROTO`, Junos JTI and Cisco MDT as unsigned for a counter. Written as they came, two sources
of one leaf in one bucket are refused. The `integer_fields` setting makes the type depend on the leaf, not on
the sender:

| `integer_fields` | Integers | Notes |
|---|---|---|
| `signed` (default) | always signed: `in-octets=1843200i`, from int64 and uint64 alike | exact for every value up to 9223372036854775807. An unsigned value above that cannot be a signed integer; it is left out and counted rather than written as a float, which would give the field a second type. The count is `skipped_out_of_range` in the sender stats and `seshat_output_sender_total{dest,counter="skipped_out_of_range"}`, and one warning a minute is logged with the path |
| `float` | written as floats (Go's shortest form, so `1.8432e+06` for 1843200) | one type for a leaf that a sender sometimes writes as a whole number and sometimes as a fraction (JSON `1` and `1.5`); exact only up to 2^53 (9007199254740992) |
| `as_sent` | the type the source reported: `1843200i` or `1843200u` | the behaviour before this setting existed, for a bucket that already holds unsigned fields. Two encodings of one leaf conflict |

Booleans, strings and floats are written as they are in every mode. A destination created before the setting existed is stored with `as_sent` when the gateway first starts after the upgrade (so the types of the data already in its bucket do not change under it); a new destination, or one saved with the setting, has the value it names, `signed` by default. When InfluxDB does refuse a batch with `422 field type conflict`, the batch is rejected for good (a 4xx other than 408, 425 and 429 is permanent: retrying cannot help), counted per destination as `rejected` in `seshat_output_events_total{dest,result="rejected"}`, its samples counted as `rejected_field_type_conflict` in the sender stats and `seshat_output_sender_total`, shown as the destination's last error, and logged once a minute with InfluxDB's answer. Changing the setting on a bucket that
already holds the other type conflicts until InfluxDB starts a new shard (by default a week), or use a new
bucket or `measurement_prefix`. Floats that a source reports with no fraction are written as floats, so a leaf
that one source reports as a whole-number float and another as an integer needs `float` too.

Every sample is exported as an untyped gauge or a gauge data point: the telemetry stream does not
say whether a leaf is a counter, so use `rate()` / `non_negative_derivative()` on the cumulative
ones. Responses: 2xx is success; 429, 408 and 5xx are retried honouring `Retry-After`; 401 and 403
are retried (a rotated credential must not drop queued data); any other 4xx discards that batch
(Prometheus answers 400 for out-of-order samples).

## NMS forwarding

There are four ways to hand notifications to a network management system (NMS) or
another collector. They are ordinary destinations; route to them like any other.

| Mode | Destination | What the NMS receives | Use it when |
|---|---|---|---|
| 1. Raw relay | `raw_relay` | the original datagram, unchanged; with `preserve_source`, from the original device's IP and port | the NMS must see the device itself as the sender (access lists, per-device views, licences by source address) |
| 2. Re-originated trap | `snmp_trap` | a fresh v2c or v3 trap or inform from Seshat; original agent address in `snmpTrapAddress.0`, original community in `snmpTrapCommunity.0` | the NMS understands `snmpTrapAddress`, or you must change version or credentials (v1/v2c/v3 in, v2c/v3 out), want acknowledged informs, or cannot grant raw sockets |
| 3. Enriched trap | `snmp_trap` with `format_options.enrich` | mode 2 plus site, role, device name, interface name, enrichment level, vendor and tenant as varbinds under your enterprise number | the NMS can map extra varbinds (it loads the generated `<ORG_SHORT>-SESHAT-MIB`) and operators want the context in the alarm |
| 4. Syslog / flow relay | `raw_relay` (original bytes) or `syslog_relay` (parsed, re-emitted) | the original syslog line or flow datagram, or an RFC 5424 message with the original hostname, app-name, procid, msgid and timestamp | another collector or analyser should get the same data without Seshat's own format |

Mode 1 needs the network to cooperate. Modes 2 to 4 need nothing special, which is why they are the
default recommendation: start with mode 2, move to mode 1 only if the NMS cannot use
`snmpTrapAddress`.

### Mode 1: raw relay with source preservation

```json
{"name": "nms-raw", "type": "raw_relay", "enabled": true,
 "settings": {"address": "nms.example.com:162", "preserve_source": true}}
```

With `"preserve_source": true` each datagram is sent as a UDP packet whose **source IP and port are
the original sender's** (IPv4 and IPv6; `protocol` must be `udp`). Seshat builds the IP and UDP
headers itself and writes them to a raw socket (`AF_INET`/`AF_INET6`, `SOCK_RAW`, `IPPROTO_RAW`,
which implies `IP_HDRINCL`). Requirements:

* **`CAP_NET_RAW`** for the Seshat process. Seshat tries to open the socket at start. Without the
  capability the destination does not crash: its state is `failing`, `blocked` reads `needs
  CAP_NET_RAW ...`, the Destinations form says so next to the toggle, `seshat_output_blocked{dest}`
  is 1, and **events stay queued** until the capability is granted (Seshat probes again every ten
  seconds, so no destination edit is needed once the process has it). With the packages, grant it
  with the drop-in `nms-relay-preserve-source.conf` ([`packaging.md`](packaging.md#capabilities)).
* **A network path that accepts the spoofed source.** Switches and routers with unicast reverse-path
  filtering (uRPF), "IP source guard" or anti-spoofing ACLs, and cloud security groups, drop these
  packets silently. Seshat cannot detect that: it sees a successful send. Test with a packet capture
  on the NMS side (`tcpdump -ni any udp port 162`) before relying on it. Host `rp_filter` on the NMS
  or on a Linux router in between matters too (`net.ipv4.conf.*.rp_filter`).
* Linux only. On other platforms the destination reports that source preservation is unavailable.
* The relay target is resolved at send time; the original source must be of the same IP family as
  the target (an IPv6 device cannot be relayed to an IPv4 NMS this way, use mode 2). Datagrams without
  a usable source are rejected and counted, not retried.
* The IPv4 packet is sent without the DF bit and may be fragmented by the kernel when larger than the
  path MTU; the UDP checksum is always computed.

Granting the capability. A capability only helps a process that actually holds it after `exec`; a
non-root process in a container does not, unless it is an ambient capability. The published image runs
as the non-root user 65532, so for compose or Kubernetes run the container as root and drop
everything else:

```yaml
# docker compose (compose.yaml, service seshat)
    user: "0:0"
    cap_drop: [ALL]
    cap_add: [NET_RAW]
```

```yaml
# Kubernetes (container securityContext)
securityContext:
  runAsUser: 0
  capabilities:
    drop: ["ALL"]
    add: ["NET_RAW"]
```

```ini
# systemd (a drop-in: systemctl edit seshat); works for a non-root User=
[Service]
AmbientCapabilities=CAP_NET_RAW
CapabilityBoundingSet=CAP_NET_RAW
```

When the capability is missing, `GET /api/outputs/meta` (`capabilities.raw_socket`) and the
Destinations form say so. Port 162 or 514 below 1024 is a separate matter (`CAP_NET_BIND_SERVICE`, or
the compose port mapping to 1162 and 1514 that the image uses by default).

### Mode 2: re-originated trap (`snmp_trap`)

```json
{"name": "nms-trap", "type": "snmp_trap", "enabled": true,
 "settings": {"address": "nms.example.com:162", "version": "v2c", "rate_per_second": 200},
 "secrets": {"community": "the-nms-trap-community"}}
```

Each trap or inform that matches the route becomes a **new notification sent by Seshat**:

* `sysUpTime.0` (the original uptime) and `snmpTrapOID.0` (the original trap OID; an SNMPv1 trap is
  mapped per RFC 3584),
* the original varbinds, verbatim: same OIDs, types and values, in the original order,
* `snmpTrapAddress.0` (`1.3.6.1.6.3.18.1.3.0`, IpAddress): the original agent address (the sender's
  address when the trap did not say). For an IPv6 origin, which an IpAddress cannot hold, the 16 raw
  bytes travel as an OCTET STRING,
* `snmpTrapCommunity.0` (`1.3.6.1.6.3.18.1.4.0`) when the original was v1 or v2c: the original
  community (`settings.omit_community` leaves it out). A v3 original has none. If the original already
  carried either of these (a trap relayed by another proxy), it is kept as it is.

Settings:

| Setting | Meaning |
|---|---|
| `address` | the NMS, `host:port` (162) |
| `version` | `v2c` (default) or `v3`. Incoming v1, v2c and v3 are all translated to this |
| `inform` | send informs and wait for the acknowledgement instead of traps |
| `timeout`, `retries` | for informs: wait per attempt (default 5s) and extra attempts (default 2). An inform that is never acknowledged fails the delivery; the event stays in the queue and is retried with the destination's backoff |
| `rate_per_second` | per-destination cap; excess notifications wait in the queue, nothing is dropped |
| `omit_community` | do not carry the original community |
| secret `community` | the NMS's trap community (v2c). This is the **target** credential, unrelated to the original community |
| `v3.user` | v3 only: a user of the SNMPv3 user store (Inputs, SNMP); its stored passphrases are used |
| `v3.username`, `v3.auth_protocol`, `v3.priv_protocol`, secrets `auth_pass`, `priv_pass` | v3 only: an inline user instead (`SHA` default, `SHA224/256/384/512`, `MD5`, `none`; privacy `none` default, `AES`, `AES192/256`, `AES192C/256C`, `DES`) |
| `v3.context_name` | v3 context name |
| `v3.engine_id` | v3 traps: Seshat is the authoritative engine and must be known to the NMS. Hex, 5 to 32 bytes; empty derives a stable one from the destination name. Register it (and the user) at the NMS, exactly as for any v3 trap sender. Engine boots is the process start time, so it only grows across restarts. For informs the NMS is authoritative and engine discovery is automatic |

A stored `v3.user` is read when the destination loads; edit and re-save the destination after
changing the user. Counters (`GET /api/destinations/{id}/status` under `sender_stats`, and
`seshat_output_sender_total{dest,counter}`): `traps_sent`, `informs_acked`, `informs_unacked`,
`send_errors`, `rate_limited` (notifications that had to wait), `skipped` (events that could not be
translated).

Only events that are traps or informs are re-originated; a syslog event routed here is counted as
`skipped`.

**What an NMS does with `snmpTrapAddress`.** It is an ordinary varbind defined by RFC 3584 for trap
proxies; the NMS sees Seshat as the sender of the packet and the device only in that varbind. Whether
a given NMS uses it to attribute the alarm to the original device is product-specific and often
needs a setting, so check its documentation or try it (the "Trying it" steps below show the varbind
on the wire). If the NMS ignores it, use mode 1, or mode 3 so the device name also travels as
`seshatDeviceName`.

### Mode 3: enriched trap (`enrich`)

```json
{"name": "nms-enriched", "type": "snmp_trap", "enabled": true,
 "settings": {"address": "nms.example.com:162"}, "secrets": {"community": "the-nms-trap-community"},
 "format_options": {"enrich": true}}
```

With `format_options.enrich` the enrichment is **appended to the original notification** (same
`snmpTrapOID.0`, original varbinds first, then `snmpTrapAddress.0` and `snmpTrapCommunity.0`), as
scalar instances under your own enterprise number: `enterprises.<PEN>.1.1.<n>.0`, in this order:

| `n` | Object | From | Type |
|---|---|---|---|
| 1 | `seshatSite` | `seshat.device.site`, else `seshat.source.site` | OCTET STRING |
| 2 | `seshatRole` | `seshat.device.role` | OCTET STRING |
| 3 | `seshatDeviceName` | `seshat.device.name`, else `host.name` | OCTET STRING |
| 4 | `seshatInterfaceName` | `seshat.device.interface.name` | OCTET STRING |
| 5 | `seshatEnrichmentLevel` | `seshat.enrichment.level` (none 0, partial 1, full 2) | INTEGER |
| 6 | `seshatDeviceVendor` | `seshat.device.vendor` | OCTET STRING |
| 7 | `seshatTenant` | `seshat.device.tenant` | OCTET STRING |

Objects with no value are left out; the level is always present. The descriptors in the generated
MIB are brand-neutral (`seshatSite`, ...); only the module name carries your
organisation, and the OIDs and the order do not change when you rebrand.

**It needs your IANA enterprise number**, entered under Settings > Branding. Until it is set, saving
an enriching destination is refused with `409 needs_enterprise_number`, the Destinations form disables
the toggle and links to the setting, and an enriching destination that exists when the number is
removed turns `failing` with `blocked: enrichment needs the operator's enterprise number...` instead of
sending unenriched notifications. Download the MIB for the NMS from Settings > Branding or
`GET /api/mibs/generated/seshat.mib`.

### Mode 4: syslog and flow relay

* **Original bytes** (`raw_relay`): the syslog line or flow datagram exactly as received. For syslog
  over TCP/TLS each message is one line or frame; use `protocol: tcp` with `framing: newline` or
  `octet` (or UDP) to re-send. `preserve_source` works the same as for traps.
* **Parsed and re-emitted** (`syslog_relay`): the event is written as RFC 5424 with the **original**
  header fields: timestamp (as parsed, UTC with millisecond precision; the instant is preserved, the
  original UTC offset is not), hostname (the sender's own, else the sender's address), app-name,
  procid, msgid, PRI (facility and severity as sent) and the message. The original structured data is
  not carried (the parsed form flattens it) and **no Seshat structured data is added**, unless
  `format_options.enrich` is on, which appends `[seshat@<PEN> site=".." device=".." role=".."]` (the
  same enterprise-number rule as mode 3). Settings are the same as the `syslog` type (`address`,
  `protocol` udp/tcp/tls, `framing`, `tls`). Events that are not syslog are counted as `skipped`.

```json
{"name": "siem-relay", "type": "syslog_relay", "enabled": true,
 "settings": {"address": "collector.example.com:514", "protocol": "udp"}}
```

### Trying it

On a deployed box any trap receiver works as the NMS:

```
snmptrapd -f -Lo -On --disableAuthorization=yes udp:1162      # Net-SNMP, prints every varbind
```

or a second Seshat container (Inputs, SNMP, listener on `:1162`, Events tail). Point the destination
at it, press Test on the Destinations page (it sends a synthetic documentation-range trap from
`192.0.2.250`), then send a real one with `snmptrap -v2c -c public <seshat>:162 '' 1.3.6.1.6.3.1.1.5.3`.
Check `snmpTrapAddress.0` is the sending device, and for mode 1 compare the packet's source address
with `tcpdump` on the NMS side.

## The passthrough stream

An input can ship **two streams from the same traffic**: the usual enriched one, and a **passthrough** stream that is
the original message, untouched, taken at the listener before anything is decoded. The record is defined in
[`schema/passthrough.md`](schema/passthrough.md) (contract `seshat.passthrough`, version 1).

1. **Switch it on per input**: *Inputs, Syslog / SNMP traps / Flows, Passthrough* in the UI, or `"passthrough": true` in
   `PUT /api/inputs/syslog`, `PUT /api/inputs/snmp` (the `config` object) and `PUT /api/inputs/flow`. It is off by
   default, applies at once, and costs nothing while off.
2. **Route it**: create a route with `"stream": "passthrough"` and the destinations that should get it. Passthrough
   routes only see passthrough records and enriched routes never do, so existing routes keep their meaning. Send raw
   to one place and enriched to another, or both to the same destination (they then share its queue). The match
   expression can use the envelope fields (`seshat.source.input`, `.listener`, `.protocol`, `.ip`, `.port`, `.site`,
   `.vrf`, `.edge`, `event.dataset`).
3. **Choose how it is carried**, per destination:

| Destination | Setting | What arrives |
|---|---|---|
| `syslog` (UDP, TCP or TLS) | `"content": "raw"` | the original bytes, one message at a time, with only the octet-counting prefix added (syslog input only) |
| `raw_relay` (UDP, TCP or TLS) | the default | the original bytes; `preserve_source` (UDP) sends them with the device's own address |
| `file` | `"content": "raw"`, `"raw_encoding": "escaped"` or `"base64"` | one message per line, reversibly encoded |
| `elasticsearch` / OpenSearch, `beats` (Logstash), `kafka`, `splunk_hec`, `webhook`, `file` | `ecs-json` (the default) | the envelope as JSON with the original in `event.original` (text, or base64 when `seshat.passthrough.encoding` says so) |
| any of the above with a `template` | `"format": "template"` | your template over the same envelope |

   A destination that gets both streams shares one queue, intake and sender between them; the route list shows a
   warning, and `seshat_output_events_total` has a `stream` label. Prefer a destination of its own for the stream.

   Data stream: `logs-seshat.passthrough-<namespace>`, with its own index template under `deploy/`. A route to a
   destination that renders parsed fields (CEF, LEEF, RFC 5424 built from the event, `snmp_trap`, `syslog_relay`, the
   metric destinations) is refused and shown as a problem on `GET /api/routes`; nothing is sent there.
4. **Join** the streams with `event.id` of the passthrough record and `seshat.source.passthrough_id` of the enriched
   events from the same message.

The tap does no decoding, grammar match, knowledge-base lookup, enrichment or route-table scan beyond the passthrough
routes; it copies each message once and queues it per destination exactly like any other event. The source allow-list
applies; the input's rate limits do not (they protect the decode path). The stream has bounds of its own, applied
before a record is allocated: it is idle (and the message is not copied for it) while no passthrough route has a
running destination, a message is refused when every passthrough destination's intake is full, and the input's
`passthrough_max_eps` (records per second, 0 = 250000) caps what it can produce; refusals are counted
(`passthrough.dropped`, `seshat_passthrough_dropped_total`). Isolation is structural: the enriched path
never waits for the passthrough stream and the other way round, and every destination has its own bounded intake and
disk queue with its own overflow policy (`spill`, `drop_oldest` or `backpressure`; `drop_oldest` or `spill` is the
right choice for a stream that must never push back on a listener, and a refused record is counted in
`seshat_output_events_total{result="dropped"}`).

Monitoring: `seshat_passthrough_records_total{input}`, `seshat_passthrough_enabled{input}`,
`seshat_passthrough_routed{input}` and `seshat_passthrough_dropped_total{input,reason}` count and show the taps; `seshat_passthrough_unrouted_total` counts records that matched no passthrough route with a destination (turning
passthrough on without a route is visible here, and not in `seshat_route_unrouted_total`). The input status APIs show
`passthrough.enabled` and `passthrough.emitted`.

Through an edge, see [the edge guide](edge.md#the-passthrough-stream-through-an-edge).

## Shared message bus (optional)

By default a replica delivers only what it received, from its own disk queue: if
the replica is down, its backlog waits for it. With a shared bus between receive and deliver the
replicas **publish** rendered, per-destination batches to a durable log and **every replica
consumes every destination**, so a dead replica's backlog (anything that reached the bus) is
delivered by the others, and pods can be stateless. Two drivers: NATS JetStream and Kafka.

```
SESHAT_QUEUE_BUS_URL=nats://bus.example.com:4222            # or tls://..., or nats://a:4222,nats://b:4222
SESHAT_QUEUE_BUS_URL=kafka://broker1:9092,broker2:9092/seshat   # prefix after the host list; ?tls=1 for TLS
SESHAT_QUEUE_BUS_MODE=off|hybrid|only
```

Every variable is listed in `.env.example` (retention, TLS, credentials, parallelism, partitions);
a bad value stops the start with a message that names the variable. Nothing is created on the bus
until it is reachable, and a bus that is down at start does not stop the gateway.

### Modes

| Mode | Receive path | When the bus is down | Use it for |
|---|---|---|---|
| `off` (default) | router -> render -> **local disk queue** -> deliver | not involved | single box, or replicas with persistent `/data` |
| `hybrid` | router -> render -> **local disk queue (write-ahead)** -> forwarder -> bus -> every replica delivers | intake continues into the local queue; the forwarder retries with backoff and the queue drains when the bus returns; nothing is lost | the safe default once a URL is set; persistent `/data` |
| `only` | router -> render -> **publish to the bus** -> every replica delivers | events go to the local queue until the bus is back (the forwarder then drains it, oldest first, and publishing becomes direct again once it is empty) | stateless pods (ephemeral `/data`), lowest latency, no double write |

The trade-off between the two: `hybrid` writes every event twice (local queue, then bus) and adds
the local queue's latency (it forwards immediately, 100 ms at most), but an event that reached the
queue is durable on the receiving replica before anything else happens. `only` has no local write
in the healthy case, so a replica that crashes loses the events that were in its memory but not yet
acknowledged by the bus (the intake channel and the batch being published, normally well under a
second of traffic); and while the bus is down it depends on the local queue after all, which on an
ephemeral `/data` is lost if the pod restarts during that outage. Neither mode ever blocks the
receive path: when the intake channel is full events are dropped and counted, as without a bus.

Per destination: `queue.bus: "off"` keeps one destination on its own queue (changing it restarts
that destination on the same queue directory); `queue.bus_workers` sets the number of concurrent
consumers on each replica (default `SESHAT_QUEUE_BUS_PARALLELISM`, 1). `file` destinations
(a file belongs to one machine) and the edge upstream stream never use the bus.

### What goes on the bus

A message is a batch of the records the local queue holds, already rendered for the destination
(format, field filter, branding, the original datagram for raw relays) with their enqueue times;
at most `SESHAT_QUEUE_BUS_MAX_BATCH_BYTES` (512 KiB). The replica that **delivers** supplies the
connection, credentials and TLS settings of the destination from the shared configuration, so a
destination must be reachable from every replica; formatting was done by the replica that
received the event, so during a rolling change of a destination's format a few batches may carry
the old shape. A single record larger than the limit is dropped and counted
(`seshat_bus_publish_total{result="too_large"}`, `dropped` in the status).

* **NATS JetStream**: one stream `<prefix>_bus` with a subject per destination, work-queue
  retention (a batch is deleted when its destination acknowledges it), file storage, a durable
  explicit-ack pull consumer per destination shared by all replicas. `SESHAT_QUEUE_BUS_MAX_AGE`
  (default 72h) and `_MAX_BYTES` bound the stream; when `_MAX_BYTES` is reached the stream
  **refuses** new batches (the local queue keeps them) rather than evicting undelivered ones.
  Handlers send in-progress keep-alives, so a slow destination does not trigger a redelivery;
  a consumer that dies is redelivered to another after `SESHAT_QUEUE_BUS_ACK_WAIT` (60 s), and one
  that is shut down nacks its batch for immediate redelivery.
* **Kafka** (`segmentio/kafka-go`): topic `<prefix>.<destination>` created on first use
  (`SESHAT_QUEUE_BUS_PARTITIONS` partitions, default 6, `retention.ms` from `_MAX_AGE`,
  `retention.bytes` from `_MAX_BYTES`), consumer group `<prefix>-<destination>`, acks=all,
  manual offset commits after the destination accepted the batch. A group never uses more
  consumers than the topic has partitions (replicas x workers beyond that idle). Kafka does not
  refuse writes when a topic is full: size retention deletes the oldest segments even if nobody
  consumed them, so alert on `seshat_bus_consume_lag` well before that.

The bus carries event data in clear text. Use TLS and authentication, and keep it off networks the
events should not cross.

### Ordering and duplicates

* **Delivery is at least once.** A batch is acknowledged only after the destination accepted it.
* **Ordering is best effort.** One replica forwards its queue in order, and with one consumer
  per destination a single replica delivers in order, but several replicas (or workers) consume
  concurrently and a redelivered batch comes back late. Do not rely on arrival order; events carry
  their own timestamps. Destinations that need order should use one worker on one replica, which
  means giving up the shared drain.
* **Duplicates.** A repeat is possible in these cases, each at most one batch (default 500 events
  or 512 KiB): a consumer that delivered but died before acknowledging; an acknowledgement the bus
  did not confirm; a forwarder that published and then crashed before its queue offset was saved
  (the offset is synced about once per second, as without a bus). NATS removes a re-publish of
  identical records inside its 2 minute window (message id = hash of the records); Kafka has no
  such window here. Elasticsearch and OpenSearch destinations use the event id as `_id`, so a
  repeat is a harmless version conflict; for the other types the receiver sees the batch twice.
* **Loss.** Not in `hybrid` while the receiving replica's disk survives, and not once a batch is on
  the bus (subject to the retention you configured). In `only` see the trade-off above.

### Status and monitoring

`GET /api/destinations/{id}/status` gains `via_bus` and a `bus` object: `mode`, `state`
(`connecting`, `up`, `down`), `lag_batches` (batches the destination's consumers have not
acknowledged, across all replicas; `null` until measured, refreshed every 5 s), `workers`,
published and consumed counters, `fallback_events` (mode `only`: events that went to the local
queue), `backpressure` (the bus is reachable but refuses batches: stream full) and `last_error`.
A destination whose bus is down or refusing is `degraded`; `queue_depth` is then the local queue
holding the events. `GET /api/queue` summarises the mode, driver, bus URL (credentials removed),
state, publish counters, local backlog, per-destination rows and the standing warnings; Settings >
Queue shows the same and Destinations shows a "via bus" chip.

| Metric | Meaning |
|---|---|
| `seshat_bus_publish_total{result}` | batches by result: `ok`, `error` (unreachable or refused; the batch stays or goes to the local queue), `too_large`, `fallback` (mode `only`: writes that went to the local queue instead) |
| `seshat_bus_consume_lag{dest}` | batches on the bus not yet acknowledged by the destination's consumers, all replicas |
| `seshat_bus_state{mode,state}` | 1 for the current state (`off`, `connecting`, `up`, `down`), 0 for the others |
| `seshat_bus_consume_total{dest}` | batches this replica consumed and delivered |

### Stateless pods

With `mode=only`, PostgreSQL (`SESHAT_DATABASE_URL`) and a bus, `/data` can be an `emptyDir`.
Set `SESHAT_DATA_EPHEMERAL=1` in that case (the Helm chart should set it when persistence is off; see `docs/storage.md`). With the
bus mode `off` the process then logs an error at start, and `GET /api/queue` and Settings > Queue
show the warning: the disk queues and a SQLite database would vanish with the pod. See
`docs/storage.md` for the Helm values.

### Changing the mode

`off` -> `hybrid`/`only`: a queue left on disk is forwarded to the bus on the next start.
`hybrid`/`only` -> `off`: first let the bus drain (`seshat_bus_consume_lag` 0 and an empty local queue on
every replica), because batches left on the bus are not consumed by a replica with the bus off. Deleting a
destination leaves its backlog on the bus until retention expires it (NATS keeps the durable consumer
name `<destination>`; remove the stream or consumer with the `nats` CLI to reclaim it at once).

### Trying it on a box

```
docker run -d --name seshat-nats -p 4222:4222 -v seshat-nats:/data nats:latest -js -sd /data
# two Seshat processes (or containers) sharing one PostgreSQL, each with its own /data:
SESHAT_QUEUE_BUS_URL=nats://127.0.0.1:4222 SESHAT_QUEUE_BUS_MODE=hybrid   # same on both
curl -s -b cookies http://replica-a:8080/api/queue        # state "up"
# send traps/syslog to replica A, stop replica A, watch replica B deliver:
curl -s -b cookies http://replica-b:8080/api/destinations/<name>/status    # bus.consumed_events rises
```

## Monitoring

Per destination (`dest` label):

| Metric | Meaning |
|---|---|
| `seshat_output_events_total{dest,stream,result}` | `stream` is `enriched`, `passthrough` or `unattributed` (records evicted from a full queue to make room, which belong to either); `sent`, `failed` (events in an attempt that failed; they are retried), `dropped` (overflow, intake full), `rejected` (refused for good), `skipped` (no original datagram for a raw destination), `paused` (arrived while drained) |
| `seshat_output_queue_depth{dest}` | events waiting |
| `seshat_output_queue_bytes{dest}` | bytes waiting |
| `seshat_output_lag_seconds{dest}` | age of the oldest undelivered event (0 when empty) |
| `seshat_output_last_success_timestamp{dest}` | Unix time of the last delivery (0 before the first) |
| `seshat_output_blocked{dest}` | 1 while a standing condition stops delivery until someone acts (no `CAP_NET_RAW` for `preserve_source`, enrichment without an enterprise number) |
| `seshat_queue_fsync_errors_total{dest}` | queue segments whose fsync failed (each counted once; see "What is guaranteed, exactly"); the destination is `degraded` while one is still queued |
| `seshat_queue_fsync_failed_segments{dest}` | those that are still queued |
| `seshat_queue_recovered_holes{dest}` | gauge: queued segments that were found at start to have lost their tail to a power loss while newer data survived; falls as they are consumed |
| `seshat_output_sender_total{dest,counter}` | counters an output type keeps itself; `snmp_trap`: `traps_sent`, `informs_acked`, `informs_unacked`, `send_errors`, `rate_limited`, `skipped` |

Also `seshat_route_unrouted_total`, `seshat_passthrough_unrouted_total`, `seshat_passthrough_records_total{input}`,
`seshat_passthrough_enabled{input}`, `seshat_route_matched_total{route}` and
`seshat_output_destinations{state}`. `GET /api/ready` includes `"outputs": "configured=N healthy=M"` (for an administrator, an operator, a viewer or the metrics token)
and never fails readiness because a destination is down. A destination's state is `healthy`,
`degraded` (a failed attempt, a full queue or backpressure), `failing` (three or more consecutive
failures), `paused` (drained), `disabled` or `invalid` (its stored configuration cannot be built).

## API

Administrators write, and so do operators holding the `routes` and `destinations` areas (the route dry-run is open to every operator); other operators and viewers read; users get 403. Routes and destinations together decide where events go: an operator holding both can send the event stream to any address the server may reach, so grant them together on purpose (docs/security.md, Role areas).

| Method and path | |
|---|---|
| `GET /api/outputs/meta` | option lists for the editors |
| `GET/POST /api/routes`, `GET/PUT/DELETE /api/routes/{id}` | route table. `PUT` changes the fields the body names and keeps the rest (a body of `{"match": "..."}` leaves `enabled`, `priority`, `stream` and `destinations` alone); send a field with its empty value to clear it. Nothing is applied when the result is invalid |
| `POST /api/routes/dry-run` | `{"event": {...}, "match": "optional expression"}` |
| `GET/POST /api/destinations`, `GET/PUT/DELETE /api/destinations/{id}` | destinations (with live status). `PUT` also keeps what the body omits (`{"enabled": false}` pauses the destination and changes nothing else; blocks such as `batching` merge member by member, `settings` is replaced whole when named, stored secrets are kept unless named) |
| `POST /api/destinations/{id}/test` | send one synthetic event straight to the destination; returns `ok`, `latency_ms`, `error` |
| `GET /api/destinations/{id}/status` | queue depth and bytes, lag, last success, last error, counters |
| `POST /api/destinations/{id}/drain?timeout_seconds=30` | stop intake and wait for the queue to flush; events arriving meanwhile are counted as `paused` |
| `POST /api/destinations/{id}/resume` | accept events again |
| `GET /api/queue` | buffering mode, shared-bus driver and state, local and bus backlog per destination, warnings |

Validation errors are `400 {"error": {"code": "validation_failed", "fields": {"settings": "..."}}}`.
A destination that routes still use cannot be deleted (`409 in_use`).

