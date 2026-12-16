# Security and access

How Seshat decides who is calling, how long a sign-in lasts, and what an unauthenticated visitor can
learn. Everything here applies to Seshat and to the Device Tracker portal unless it says otherwise.
Variables are listed in `.env.example`.

## Behind a reverse proxy: `SESHAT_TRUSTED_PROXIES`

Seshat needs the real client address for the sign-in rate limit, the audit log and
`Secure`/HSTS decisions. A proxy reports it in `X-Forwarded-For` and `X-Forwarded-Proto`, but any client
can send those headers too, so they are believed **only when the TCP peer is a proxy you named**:

```sh
SESHAT_TRUSTED_PROXIES=192.0.2.10,198.51.100.0/24     # addresses and/or CIDRs, comma separated
```

* Nobody is trusted by default: headers from everyone are ignored and the client is the TCP peer.
* For a request from a trusted proxy the client is the **right-most** `X-Forwarded-For` entry that is not
  itself a trusted proxy. Entries further left are client-supplied and never used, so rotating a forged
  `X-Forwarded-For` does not change the key the rate limit uses.
* `X-Forwarded-Proto: https` makes the session cookie `Secure` (with `SESHAT_COOKIE_SECURE=auto`) and
  turns on HSTS only when it comes from a trusted proxy.
* Your proxy must **append** to `X-Forwarded-For` (nginx `$proxy_add_x_forwarded_for`, Caddy and Traefik
  do by default) and must set `X-Forwarded-Proto`.
* Without any trusted proxy, behind a proxy, every client shares the proxy's address. Seshat still works
  but the per-address limit then counts all users together (and a lock on the shared address applies to
  all of them): set the variable.
* A prefix shorter than /8 (IPv4) or /32 (IPv6), such as `0.0.0.0/0`, is refused at start: it would make
  the whole internet a "proxy" and the client address whatever a client claims.
* Set `SESHAT_PUBLIC_URL` to the external URL. SSO callback and logout-return addresses are built from it;
  without it they are derived from the request's `Host` header.

`SESHAT_TRUST_PROXY=1` still works for existing installs, with weaker semantics, and logs a warning at start.
It trusts **one hop**: when the TCP peer is a private or loopback address (127.0.0.0/8, ::1, 10/8,
172.16/12, 192.168/16, fc00::/7, link-local), the client is the right-most `X-Forwarded-For` entry (what a
single proxy appends), and nothing further left is ever read. It cannot tell a proxy from a client in the
same range, so **a client that can reach Seshat directly from a private network can claim any address**
(the per-address limit and the audit address are then forgeable for it; the per-address lock still applies
to the address it really has). `SESHAT_TRUSTED_PROXIES` closes that: list the proxies. If both are set the
list wins.

## Signing in

* **Per-address limit:** ten attempts, one more every six seconds, per client address (an IPv6 address
  counts as its /64). A successful sign-in gives its token back, so normal use never spends it.
* **Per-account lock, per address:** failures are counted per (normalised email, client address). Five are
  free; each further failure from that address locks that email **for that address** for 30 s, doubling to a
  ceiling of 15 minutes per lock; a success from the address clears its count, and a quiet half hour does
  too. While locked, every attempt from that address (even with the right password) gets `429` with
  `Retry-After`. Another address is not affected, so somebody who knows an administrator's email cannot lock
  that administrator out from their own address, and a person at their desk can still sign in.
  A shared address (a NAT, or a proxy you did not list) shares the lock among everyone behind it.
* **Slow-down across addresses:** when failures for one email come from several addresses, every attempt for
  that email (including a correct one) is delayed by 100 ms per failing address beyond the second, up to
  2 s. Guessing from many addresses is throttled to a few dozen tries a minute per email, and nobody is ever
  locked out by it.
* The counts are kept per email whether or not an account exists, so the response never says which emails are
  accounts. They live in memory per process: a restart clears them, and with several replicas each keeps its
  own. A determined attacker who controls many addresses is slowed, not stopped: use a strong password, and
  alert on `seshat_login_lockouts_total` and on bursts of `login.failed` in the audit log.
* **Unlock:** an administrator can clear an email's lock and slow-down at once: Settings > Users > "Clear
  sign-in lock", `POST /api/users/{id}/unlock` (audited as `user.unlock`), or on the server
  `seshat users unlock <email> [--data-dir DIR] [--database-url URL]`, which works while the server runs
  (it writes a marker to the database that the server honours at the account's next locked attempt, on any
  replica). Restarting the server also clears every lock.
* Audit: `login.failed` for each failure and `login.locked` when a lock starts or grows. Prometheus:
  `seshat_login_lockouts_total`, `seshat_login_blocked_total`.
* Failed sign-ins always answer after one bcrypt comparison, whatever the reason (unknown email, an email
  with control characters, disabled account, SSO-only account, wrong password), so timing says nothing about
  the account.
* Attempted emails and other attacker-supplied text are cut to 254 bytes before they are written to the
  audit log.

## Sessions

| Setting | Default | Meaning |
|---|---|---|
| `SESHAT_SESSION_TTL` | `24h` | absolute lifetime of a password session |
| `SESHAT_SSO_SESSION_TTL` | `8h` | absolute lifetime of a session started through single sign-on (never longer than the line above) |
| `SESHAT_SESSION_IDLE_TIMEOUT` | `2h` | a session with no request for this long ends; `0s` turns the idle limit off |

Set `SESHAT_SESSION_IDLE_TIMEOUT=0s` for a wallboard or NOC display that shows a page unattended: left
alone it signs out after two hours (the absolute limit still applies). Sessions that were already idle
for longer than the limit when you upgrade end once.

Any request made with the cookie counts as activity, except the web UI's own background polling while
nobody has touched the page for a minute (it sends `X-Seshat-Background: 1`), so a forgotten tab does not
keep a session alive. **Sign out everywhere** (Account page, `POST /api/account/logout-everywhere`) ends every session
of the signed-in user, including the current one. Changing your own password already ends the others.

### Single sign-on

* Role and site scope are read from the identity provider's groups **at sign-in** and again at every
  sign-in. Removing someone from a group (or disabling them at the provider) therefore takes effect when
  their Seshat session ends: at the latest after `SESHAT_SSO_SESSION_TTL`, sooner with the idle limit.
  To cut a person off immediately, disable the account in Settings > Users (that ends its sessions at once).
* A provider that sends `email_verified: false` is **refused** (`sso_email_unverified` on the login page);
  nothing is created or updated from an address the provider itself calls unverified. Providers that do not
  send the claim at all are accepted.

## First-run setup token

`POST /api/setup` creates the first administrator, so whoever reaches an un-set-up instance first would own
it. While no administrator exists the call therefore needs a **setup token**, sent as the
`X-Setup-Token` header or the `setup_token` body field (the setup page has a field for it):

* `SESHAT_SETUP_TOKEN=<at least 32 characters>` (for example `openssl rand -hex 32`): that value is the token.
* Otherwise the server generates a random token at start and writes it **once, at WARN level**, to the log:
  `journalctl -u seshat | grep setup_token` (packages) or `docker compose logs seshat | grep setup_token`.
  A restart before setup generates a new one.
* With several replicas (Kubernetes, clusters) set `SESHAT_SETUP_TOKEN`, from a Secret (`extraEnvFrom` in the
  Helm chart): each replica would otherwise generate its own.
* The token is discarded when setup completes, and nothing is generated at start once an administrator exists.
* Attempts are rate limited and wrong tokens are audited (`setup.rejected`).
* `SESHAT_SETUP_ALLOW_LOOPBACK=1` (off by default) lets a plain request from the machine itself skip a
  *generated* token (never a configured one): the TCP peer is loopback, there is no forwarding header and
  `Host` is `localhost`/`127.0.0.1`. Leave it off if a reverse proxy runs on the same host: such a proxy can
  make a remote request look local.

Still never expose an instance that has not been set up: complete setup before opening the port.

## Metrics and API description

`/metrics` needs a signed-in administrator or operator (session or API token) and `/api/openapi.json` also admits a
`viewer`. A `viewer` is refused on `/metrics` on purpose: the metrics name destinations, BGP neighbours and prefixes at
a finer grain than the console shows. For Prometheus use a dedicated bearer token instead of an account:

```sh
SESHAT_METRICS_TOKEN=$(openssl rand -hex 32)       # at least 32 characters
```

```yaml
scrape_configs:
  - job_name: seshat
    metrics_path: /metrics
    scheme: https
    authorization: { type: Bearer, credentials_file: /etc/prometheus/seshat-metrics-token }
    static_configs: [{ targets: ["seshat.example.com:443"] }]
```

The metrics token opens `/metrics` and the detail of `/api/ready` only; it is not an API credential.
`GET /api/health` (`{"ok":true}`) and `GET /api/ready` stay open for load balancers and probes. Anonymous
callers get only the verdict, `{"ready":true|false}` (and the status code); the per-check detail (listener
addresses, output counts, `source_ip`) is returned to administrators, operators, viewers and the metrics token.

## API tokens

New tokens expire after **90 days** unless the request says otherwise: `expires_in_days` between 1 and 3650,
or `0` for a token that never expires (an explicit choice; avoid it for the `admin` role). A token stops
working when the administrator who created it is disabled, demoted or no longer exists; re-issue it from a
current administrator. This also applies to push-sync (`sync`) tokens. **A token cannot create tokens**:
`POST /api/tokens` needs an administrator's signed-in session (403 `token_cannot_create_token` otherwise), so
no credential can outlive the administrator behind it. Tokens that an earlier version let a token create live
only while a live token of the parent's name does (a best-effort rule: names are not unique and the parent was
not recorded), and tokens from before creators were recorded have no creator and are not tied to an account.

A token's **role** decides which routes it opens (`admin`, `operator`, `viewer`, `user`), and its **scope** (sites and
tenants) decides which Device Tracker data it sees: an unscoped token sees none. **An `operator` token that is not scope `*` is a limited
caller** (see Scoped operators under Role areas): without a scope, or with a scope of some sites or tenants, it holds no global area and
no alert configuration, whatever areas the role holds; create it with scope `*` (every site and tenant) to hold them. Two roles exist for tokens only:
`sync` (push-sync ingest) and `tracker:read` (lookup, export, the device list, ports, port history and poll-now,
read-only; every other route is 403). Routes that merely require a signed-in caller (the account routes) refuse both.
See [`device-tracker.md`](device-tracker.md#read-only-integration-tokens-trackerread).

**What a scope does not limit.** The scope of an `admin` or `operator` token is enforced on the lookup, the
export and the Device Tracker device routes (device list, ports, port history, poll-now, `PUT
/api/tracker/devices/{id}`). It is **not** enforced elsewhere, because those routes are written for operators:

* A scoped operator token can still **read** the whole device inventory (`/api/devices`, `/api/devices/summary`,
  `/api/devices/{id}`), the tracker status, settings, watch list and approved list, the API sources, and the
  other administrative views its role opens.
* It can still **do** what an operator does: for example set any credential profile name on a device in its scope
  (`PUT /api/tracker/devices/{id}`), which makes Seshat poll that device with that profile's credentials, whatever
  site the profile belongs to.

So for an integration that only needs to read, use a **`tracker:read`** token with a scope, not an operator token:
it opens only the lookup, the export, the device list, ports, port history and poll-now, and answers 403 everywhere
else. Poll-now by any API token (this role included) is limited further: a device an operator switched off is
refused (409 `device_disabled`) and one device is polled at most once a minute per instance (429 with
`Retry-After`); a signed-in session is not limited.

## Cross-site request forgery

State-changing requests that rely on the session cookie must come from this site: an `Origin` header naming
this host (and, when a trusted proxy or our own TLS says what the request's scheme is, the same scheme), or
without `Origin` a `Referer` for this host or the header `X-Requested-With: seshat` (the web UI sends it on
every call). Anything else gets `403 cross_origin`. A foreign `Origin` is refused even when the custom header
is present, and so is a cookie-authenticated write the browser marks `Sec-Fetch-Site: cross-site`. Requests
that carry a **Bearer** token (API tokens, the edge protocol) are authenticated by the token alone, never by
the cookie, and are not affected (another `Authorization` scheme does not exempt a request), and neither are sign-in and setup from a client that has no
cookie yet (curl, scripts). If you script the API with a session cookie, add `-H 'X-Requested-With: seshat'`.
Single-sign-on sign-out is `POST /api/auth/oidc/logout` (the web UI does this); a `GET` only redirects to the
login page.

## Roles

Four roles for accounts, highest first: **admin > operator > viewer > user**.

| Role | Sees | Changes |
|---|---|---|
| `admin` | Everything, including users, API tokens, the audit log, storage and connector settings | Everything |
| `operator` | Every console page and endpoint that is not admin-only: dashboard, inputs, packs, devices, routes, destinations, cluster, edges, inbox, Device Tracker (including its settings, sources and lists) | The **areas** an administrator assigns ([Role areas](#role-areas)); by default alerting, port classes, the Device Tracker, devices and the inbox, plus inputs, routes, destinations, edges, connectors, packs, MIBs and the metric-store settings |
| `viewer` | The same pages and endpoints as `operator`, for every site (a viewer account is not scoped), with secrets shown as names only (`secrets_set`), never values | **Nothing in the console.** Every state-changing request is `403 forbidden` (never an empty list), including the ones an operator may make. Like every account it can change its own password and end its own sessions |
| `responder` | What a `viewer` sees (a route open to the viewer is open to it) | The areas of its own grant in the role permissions: by default only **alert response** (acknowledge with a note, unacknowledge, close, create, change and end silences); never rules, channels, policies, maintenance, alert settings or the pipeline unless an administrator ticks them |
| `auditor` | What a `viewer` sees, plus the audit log (`GET /api/audit`) | Nothing in the console, as a viewer |
| `user` | Device Lookup and the account page only, for the sites and tenants it has been given (none when it has none) | Its own password and sessions |

`responder` and `auditor` are presets on top of `viewer`: local accounts only (a token keeps the four fixed roles, and
single sign-on maps groups to the four fixed roles). An operator holding `alerting` also holds `alert-response`. Each console
role opens on a landing page an administrator chooses (Settings > Users & roles > Landing pages; `PUT /api/settings/landing`):
by default the dashboard, and the alert console for a responder.

A `viewer` is for people who need to watch the system, not run it: a wall display, an auditor, a help desk. It differs
from `operator` in three ways beyond the writes:

* **Not the audit log, users or API tokens** (admin only, as for an operator), and **not `/metrics`** (operators and the
  metrics token only; see [Metrics and API description](#metrics-and-api-description)).
* **No actions.** Poll-now and the route dry-run are `POST`s that an operator uses as actions, and they are refused.
  Account self-service is not a console write: a viewer can change its own password and sign out everywhere, exactly the
  routes the `user` role has (`/api/account/password`, `/api/account/logout-everywhere`, sign-out). An API token has no
  account behind it, so a token of any role is refused those two routes, a `viewer` token as a `user` token.
* **Scope.** A viewer *session* sees every site, like an operator. A `viewer` API token keeps its site/tenant scope on the
  Device Tracker routes, like an operator token (see API tokens below); an unscoped one reads the rest of the console but
  sees no device data on those routes, and the token list shows a warning for it.
* **Audited reads.** A viewer's lookups, exports and port-history reads are written to the audit log like anyone's, as
  `tracker.lookup`, `tracker.export` and `tracker.port_history` under the viewer's email (`token:<name>` for a token).
  Nothing else a viewer does is audited, because nothing else changes state.

Single sign-on maps groups to roles with `SESHAT_OIDC_ADMIN_GROUPS`, `_OPERATOR_GROUPS`, `_VIEWER_GROUPS` and
`_USER_GROUPS` (Settings > Sign-in has a field for each); a person in several groups gets the highest role, and
`SESHAT_OIDC_DEFAULT_ROLE` (`user`, `operator`, `viewer` or `deny`) covers everyone else. Roles are recomputed at each
sign-in. The same groups can drive the same three staff roles in every RCV app. The endpoint list per role is in
`/api/openapi.json` (each summary names the roles it admits).

## Role areas

What an operator may change is a set of **areas**, assigned by an administrator (Settings > Role permissions, or
`PUT /api/permissions/roles`). An administrator always holds every area; the `viewer` and `user` roles hold none and cannot
be given any; an API token with the `operator` role holds what operator accounts hold. Reading is not an area: every console
role reads what it read before, except that the lists an operator needs for its screens in an area it holds (the SNMPv3 user
names, the engine IDs, the connector configurations; names only, never a secret) are read by the holder of the area and not by a viewer.

| Area | An operator holding it may |
|---|---|
| `alerting` | rules, silences, maintenance windows, policies, notification channels, alert settings; acknowledge and close alerts |
| `port-classes` | port class selectors, overrides and suggestions |
| `tracker` | Device Tracker settings, polled devices, polling ownership, API sources, watch and approved lists, OUI data, poll now, the [IP inventory](ip-inventory.md) (which prefixes are swept and how; reading it needs the area and an unscoped account) |
| `devices` | adopt, merge, ignore and import devices |
| `inbox` | mute unknown OIDs, syslog templates and unknown flow elements |
| `inputs` | syslog, flow, SNMP and telemetry settings, SNMP engine IDs and SNMPv3 users (secrets are written, never read back) |
| `routes` | create, replace and delete routes (the route dry-run is open to every operator) |
| `destinations` | create, replace, delete, test, drain and resume destinations with the built-in formats (not template text, not a `file` destination, and not one that sends to the machine itself, beyond switching it on or off and describing it) |
| `edges` | edge configuration except its trust sections, resync, edge groups and members |
| `connectors` | inventory connectors (not their address), SNMP polling profiles (not their community, networks or port), connector test, knowledge-base seed |
| `packs` | upload, activate, roll back and deactivate packs |
| `mibs` | upload and delete MIB files |
| `metric-settings` | the metric store's flush interval and what it records (not `enabled`, the disk budget, the series caps, `pending_mb` or the idle days) |
| `feeds` | status feeds: add, change, delete, test and fetch-now of the external JSON documents the server fetches ([status feeds](status-feeds.md)). In no preset: a feed makes the server fetch from an address the holder names (https only, behind the outbound address rules), so an administrator ticks it on purpose (`custom`). A viewer reads no feed |

**Routes and destinations together decide where events go.** An operator holding both can send the whole event stream to any address
the server may reach (private addresses included). Grant them together on purpose; `as-before` grants neither.

### What an operator gains under the default (`operations`)

The list below is written from the route table by a test, so it is exactly what the code allows. Everything an operator could change
before (the first five areas) is unchanged and not repeated.

<!-- operator-gains:begin (generated from the route table by a test; SESHAT_WRITE_DOCS=1 rewrites it) -->

| Area | Writes an operator gains | Reads it gains (names only, no secret values) | Still administrators only inside the area |
|---|---|---|---|
| `inputs` | `DELETE /api/inputs/snmp/engine-ids/{id}`<br>`DELETE /api/inputs/snmp/v3-users/{name}`<br>`POST /api/inputs/snmp/engine-ids`<br>`POST /api/inputs/snmp/v3-users`<br>`PUT /api/inputs/flow`<br>`PUT /api/inputs/snmp`<br>`PUT /api/inputs/snmp/v3-users/{name}`<br>`PUT /api/inputs/syslog`<br>`PUT /api/inputs/telemetry` | `GET /api/inputs/snmp/engine-ids`<br>`GET /api/inputs/snmp/v3-users` | a target that an edge or edge group dials needs edges.reach; a loopback or link-local address, dialout_listen and allow_list: administrators only (field_admin_only); passthrough on with passthrough_redact_community off: administrators only (field_admin_only) |
| `routes` | `DELETE /api/routes/{id}`<br>`POST /api/routes`<br>`PUT /api/routes/{id}` | none | a route that sends to a file destination or to one that sends to a loopback or link-local address: administrators only, except switching an existing route on or off (field_admin_only) |
| `destinations` | `DELETE /api/destinations/{id}`<br>`POST /api/destinations`<br>`POST /api/destinations/{id}/drain`<br>`POST /api/destinations/{id}/resume`<br>`POST /api/destinations/{id}/test`<br>`PUT /api/destinations/{id}` | none | type raw_relay needs destinations.raw-relay; template text (template, settings.body_template), type file (create), a loopback or link-local address, naming any key but enabled and description in a request that edits, and deleting or testing, a destination that is a file or sends to a loopback or link-local address (or a name that does not resolve), and the SNMPv3 user of an snmp_trap destination: administrators only (field_admin_only) |
| `edges` | `DELETE /api/edge-groups/{id}`<br>`DELETE /api/edge-groups/{id}/members/{edge}`<br>`DELETE /api/edges/{id}/config/syslog/time_zones`<br>`GET /api/edges/{id}/snmp/key (needs edges.reach)`<br>`PATCH /api/edges/{id}/config`<br>`POST /api/edge-groups`<br>`POST /api/edge-groups/{id}/members`<br>`POST /api/edge-groups/{id}/relay (needs edges.reach)`<br>`POST /api/edge-groups/{id}/snmp (needs edges.reach)`<br>`POST /api/edge-groups/{id}/snmp/windows (needs edges.reach)`<br>`POST /api/edges/{id}/config`<br>`POST /api/edges/{id}/config/syslog/time_zones`<br>`POST /api/edges/{id}/relay (needs edges.reach)`<br>`POST /api/edges/{id}/resync`<br>`POST /api/edges/{id}/snmp (needs edges.reach)`<br>`POST /api/edges/{id}/snmp/windows (needs edges.reach)`<br>`PUT /api/edge-groups/{id}`<br>`PUT /api/edges/{id}/config/{section}` | none | sections relay, snmp_read, upstream, outputs and brand, the telemetry allow_list, dialout_listen, dialout_capture_dir and TLS material, and snmp passthrough_redact_community off: administrators only (section_admin_only); `edges.reach` is a separate permission |
| `connectors` | `POST /api/connectors/{name}/test`<br>`POST /api/kb/seed`<br>`PUT /api/connectors/snmp`<br>`PUT /api/connectors/{name}` | `GET /api/connectors`<br>`GET /api/connectors/snmp`<br>`GET /api/connectors/{name}` | adding or removing a profile and its version, v3_user, community, clear_community, allowed_cidrs and port: administrators only (field_admin_only); csv needs connectors.local-files; url, url_template, seed_url and resolver, and an http connector whose URL has a placeholder in its host: administrators only (field_admin_only) |
| `packs` | `POST /api/packs`<br>`POST /api/packs/{name}/deactivate`<br>`POST /api/packs/{name}/rollback`<br>`POST /api/packs/{name}/versions/{version}/activate` | none | nothing |
| `mibs` | `DELETE /api/mibs/upload/{file}`<br>`POST /api/mibs/upload` | none | nothing |
| `metric-settings` | `PUT /api/metrics/settings` | none | enabled, disk_budget_mb, max_series, max_series_per_device, pending_mb and series_idle_days: administrators only (field_admin_only) |

<!-- operator-gains:end -->

**Presets.** `operations` (the default) grants all of the areas above except `feeds`; `as-before` grants the first five, which are what an operator could
change before areas existed. Choose either in one click, or tick areas one by one (`custom`). A preset follows the code: a later release
that changes what `operations` grants changes it for everybody who chose it (or did not choose), and says so once in the audit log
(`role_areas.preset_changed`, the areas added and removed) and on the Role permissions card ("changed by release x.y.z");
a `custom` set never changes with a release.

**Default before anyone chooses.** `SESHAT_ROLE_AREAS_DEFAULT=as-before|operations` (Helm `roleAreasDefault`, the package's `seshat.env`)
sets what operators hold while no setting is stored. It never overrides a stored choice, an invalid value stops the start with a message,
and the audit entry of the first start and the card say where the default came from.

**Sub-permissions.** Three sensitive parts of an area are in no preset; an administrator ticks them separately:
`edges.reach` (the relay and SNMP reads or windows through an edge or edge group, and a telemetry dial-in target that an edge or an edge group
dials), `destinations.raw-relay` (destinations of type `raw_relay`, which can send datagrams with a forged source address) and
`connectors.local-files` (the `csv` connector, which reads a file of the server). Without them those routes answer
`403 sub_permission_required`.

**Always administrators**, whatever the areas: users, API tokens, the audit log, sign-in settings, retention and storage,
branding, setup, integration clients and their tokens, edge enrolment, credential rotation, revocation and CA rotation,
cluster and edge-group VRRP, BGP and drain, and these permissions. Inside the areas an operator holds, a few things stay with
administrators too (they answer `403 field_admin_only` or `section_admin_only`, and the refusal is written to the audit log as
`access.refused`, at most once a minute per caller, code, route and set of refused fields, and ten a minute per caller, code and route). Each is judged on what the request would leave stored, against what is
stored, never on the fields the request happens to carry:

* edge configuration sections `relay`, `snmp_read`, `upstream`, `outputs` and `brand`, and inside the `telemetry` section the dial-out
  `allow_list`, `dialout_listen` and TLS material, and inside `snmp` turning `passthrough_redact_community` off: they decide who may reach what
  from the edge, ship credentials to it and add local destinations;
* turning on the SNMP passthrough stream while community strings are left in it (`passthrough_redact_community` off);
* the metric store's `enabled` switch, any change of `disk_budget_mb` (lowering it deletes the oldest history; `0` or a higher value lets it take
  more disk), of the series caps (`max_series`, `max_series_per_device`), of `pending_mb` and of `series_idle_days`. What stays with an operator
  is `flush_seconds` and what is recorded (the resolutions, the table paths, the interface lists, the idle heartbeat, the core priority). A field named
  twice, in any case, is refused for everybody;
* the server's streaming-telemetry dial-out listener: `dialout_listen` and `allow_list` (who may connect, where it listens), like the edge's;
* template text: a destination's `template` (format `template`; the text is kept under other formats too) and a webhook's `settings.body_template` are
  Go templates that run on the delivery path for every event. An operator creates no destination with one and changes no text of one; the text of each of those fields must stay exactly what is stored (empty included: taking an administrator's
  template away, or moving a `template`-format destination to another format, changes what it sends and is refused with `403 field_admin_only`); every other
  field of such a destination stays editable. The render limits (an output of 1 MiB per event, a
  budget of steps and bytes that weighs every action, a wall-clock backstop of two seconds; the webhook body template is held to them as well, see `docs/outputs.md`) are there to catch an administrator's mistake, not to hold an operator off: a template
  can still use up to the clock for every event. An operator gains destinations with the built-in formats;
* a destination of type `file` (it writes on the server's disk) and a destination whose stored target is loopback or link-local, or a name that does not
  resolve (it may be local): an operator creates no file destination, and a request of an operator that edits one of these may name **only the keys
  `enabled` and `description`** (and `name` and `type` when they say what is stored). Any other key, whatever its value and in any case, answers
  `403 field_admin_only` naming the keys: nothing is compared, so a console form that sends the whole document back is refused too (the console shows
  such a destination read-only except for those two). An operator may not delete, test or convert them, and may not create or change a route that sends to
  one (an existing route that sends there can be switched on or off or deleted). Drain and resume stay open;
* SNMP polling profiles: adding or removing a profile and changing its version, SNMPv3 user, community (set or cleared), `allowed_cidrs` or
  `port`. Everyone, administrators included, is also held to the 0.13.0 rule that a kept community never follows a widened range or another
  port (`422 credential_scope`: enter the community again); an operator who tries to change these fields gets `403 field_admin_only` first, so
  the answer never reveals whether a community is stored;
* where a connector calls: its `url`, `url_template`, `seed_url` and DNS `resolver`. An operator keeps the mappings, the on/off switch, the timeout,
  the test and the seed of what an administrator pointed it at. An `http` connector whose URL has a placeholder in its host sends its credential
  to every device address looked up (0.13.0 documents that exposure; an address allow-list may relax this later): an operator cannot test or seed one;
* a destination of type `snmp_trap` that names a stored SNMPv3 user (`settings.v3.user`): an operator may not set or change the user, nor change the
  address or version of such a destination;
* where a destination or a telemetry dial-in target sends, see "Addresses" below.

**Addresses.** A cloud-metadata address (the AWS, Azure, Alibaba and Oracle ones, also written as an IPv4-mapped, 6to4 or NAT64 IPv6 address that carries it) is refused for every caller, at save and again when the connection is made, for every destination type
and for dial-in targets (a name that resolves to one is refused too; `SESHAT_ALLOW_LOCAL_TARGETS` never lifts this). Loopback and link-local
addresses are for administrators for the destinations that dial a TCP or UDP address themselves (syslog, syslog relay, raw relay, Beats, Kafka, SNMP
trap, Influx over UDP) and for telemetry dial-in targets: an operator gets `403 field_admin_only` when it saves or tests one, what it saves refuses
those addresses when it connects, and an administrator's own destination to `127.0.0.1` keeps working, also when an operator later switches it on or off or describes it. **A destination whose stored target is loopback or link-local (or a name that does not resolve, which counts as local for a destination an administrator saved; one an operator saved stays its own to fix), and every `file` destination, is the administrators'**: a request of an operator
names only `enabled` and `description` there (drain and resume stay open; a test, a delete, a conversion to another type and any other key answer `403 field_admin_only`, and so does a route of the operator's own that sends to it), because what an operator could write there would be the bytes that reach a local service the
administrator chose. Addresses are judged as the machine reads them: `127.000.000.001`, `0x7f.1`, `2130706433`, `LOCALHOST`, `[::1]` and
`[::ffff:127.0.0.1]` are all loopback. Every name is looked up once in a short while, under the request that asked, a few lookups at a time for the whole server; whatever a destination an operator saves or edits (that is not the administrators') is marked, so a name that is later pointed at a local address is refused when the sender connects. HTTP destinations and connectors refuse loopback and link-local for everybody unless the instance-wide
`SESHAT_ALLOW_LOCAL_TARGETS=1` switch is on (which also lifts the operator rule above). **Private (RFC 1918) addresses stay allowed for operators**: reaching
your internal collectors is what the area is for.

**Secrets stay write-only.** Operators write secrets exactly as administrators do and never read a value back: the API
returns names (`secrets_set`, `*_set`) or `***`. A stored credential also stays with the address it was stored for: changing
the address of a connector, destination or telemetry target drops what was stored for it, for everyone (the 0.13.0 rule; a weaker transport counts as another address, and the answer lists `secrets_dropped`).

**Scoped operators.** An operator limited to some sites or tenants is refused every
area that changes global objects (`inputs`, `routes`, `destinations`, `edges`, `connectors`, `packs`, `mibs`,
`metric-settings`, `feeds`) with `403 out_of_scope`, and `GET /api/me` leaves those areas out of its list. Limited means anything but scope all:
a single-sign-on scope, a token scoped to some sites or tenants, **and an operator token or single-sign-on operator with no scope at all**,
which is limited like a scoped one (it also sees no Device Tracker data). The only caller that holds the global areas is an operator whose scope is all:
a token created with scope `*` (a `*` in sites or tenants is stored as scope all, and the token list shows `all`), or a single-sign-on
group mapped to `*`. For an account or token without a scope the refusal names that remedy. The token list warns about an operator token that is not scope `*`, and
the token form says so. What it could change before (alerting configuration is already refused to it, and
the tracker and device areas keep their documented behaviour) is unchanged. The `alerting` area stays in the list of a limited operator because the part of it that
is not configuration stays its own: acknowledging, un-acknowledging and closing the alerts inside its scope (`POST /api/alerts/{id}/ack`, `/unack`, `/close`, `/api/alerts/bulk-ack`).
Rules, silences, maintenance windows, policies, settings and notification channels are refused to it. A limited caller with no scope at all has no alert in scope: it sees and acknowledges none, although `alerting` is listed for it.

**Refusals.** A route an operator does not hold answers `403 forbidden`, never an empty list. A node that cannot read the permissions answers
an operator `503 permissions_unavailable` (not a 403 that would say the area is missing): at cold start with an unreadable store, when a value it
read has been unreadable for more than five minutes, or when the stored value cannot be read by this release (the card says so). Administrators
and the other roles are not affected. The administrator's table of routes, with the access and area of each, is in `GET /api/permissions`;
`/api/openapi.json` names the area of each operation (`x-seshat-access`); `GET /api/me` lists the areas and sub-permissions of the signed-in
account, which the web console uses to hide what would only fail (it asks again on a refusal, when the window gets focus and every minute).

**Changing them.** `GET /api/permissions` returns a `version`; `PUT /api/permissions/roles` must send it (in the body or `If-Match`):
`428` without one, `409 settings_changed` when somebody changed the permissions meanwhile (the card reloads). A change that takes one of the
five original areas away from operators answers a notice: an older node of a mixed cluster still grants it until every node runs this release.

**Upgrades.** The default for operators is `operations`, also for existing operator accounts and tokens, **with one exception: an operator that is limited gains no global area** (an operator token without a scope or with a site or tenant scope, a single-sign-on operator without scope `*`; see Scoped operators). Operators signed in with a password, and tokens or single-sign-on accounts whose scope is all, gain them. Nobody has to choose it, and it
applies from the first start of the first upgraded node, not from the last. To keep the previous behaviour, either set
`SESHAT_ROLE_AREAS_DEFAULT=as-before` before the first upgraded node starts, or store the choice before it (`auth.role_areas` =
`{"v":1,"operator":{"preset":"as-before"}}`; a node of 0.13.1 ignores the row), or choose **As before** after: until then the window is from the first
upgraded node's start to the administrator's choice. The first node to start writes one audit entry, `role_areas.default_applied`, with the areas
operators now hold and how many operator accounts and tokens exist (claimed as pending and marked done once written, taken over by the next start if
that node died in between). Every change is audited as `role_areas.update`. During a rolling upgrade a node still on the older version keeps the older rules
(see the HA guide), so an operator may see an intermittent `403` on the new areas until the last node is upgraded. A node that cannot read the setting at start grants operators
nothing. A node of an earlier version that saves a destination (any edit of it) writes it back without its `no_local` mark: until the destination is saved
again on an upgraded node, it is no longer refused loopback and link-local addresses when it connects. Finish the rolling upgrade before operators edit
destinations, or save the destination again afterwards. The change reaches every node within a few seconds. Review operator tokens (their age, scope and expiry) before leaving the default in place.

## Accounts and what they can see in Device Lookup

An account with the `user` role sees only the Device Lookup page, and **only the sites and tenants it has been
given**. An account with no scope sees nothing, never everything. Scope comes from single sign-on group mapping
(Settings > Sign-in) or from an API token's scope. **A local `user` account has no way to carry a scope, so it
always sees nothing:** give people who need scoped lookups single sign-on groups or a scoped token, and use
`operator` or `admin` for staff who should see everything. Settings > Users says so next to such accounts.

## Audit log

`audit_days` (Settings > Storage, `PUT /api/retention`) must be `0` (keep forever) or at least **30**; shorter
values are rejected, and a shorter value stored by an earlier version is raised to 30 when the job runs.
Rows written by unauthenticated requests are bounded in size.

## Push-sync token

`SESHAT_PORTAL_SYNC_TOKEN` must be at least 32 characters; a shorter value stops the portal at start with an
error that says so. Failed credential checks on the sync endpoints are rate limited per client address (ten, then
one every six seconds); correct credentials are unaffected until that budget is spent.
