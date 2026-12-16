# Alert notification channels

Seshat delivers alert notifications to channels. The alert engine queues each notification; everything after that is
asynchronous and independent of the engine.


`Status` is `firing`, `update`, `resolved`, `acknowledged`, `escalated` or `test`; `Severity` is `critical`, `major`,
`minor`, `warning` or `info`. Queueing does no network I/O: it writes one outbox row per enabled channel.
The same `Key` sent twice to a channel is queued once. A missing or disabled channel is skipped (counted in
`seshat_alert_notifications_skipped_total`), not an error.

## Channel types

| Type | Needs | Notes |
|------|-------|-------|
| `email` | SMTP host, from, recipients | Implicit TLS (`tls`) or STARTTLS (`starttls`, default); optional AUTH PLAIN/LOGIN; text and HTML parts; a password is never sent over an unencrypted connection |
| `webhook` | URL | JSON body (`alert.notification` v1) or a body template; custom headers; optional HMAC-SHA256 signature (`sha256=<hex>`, header configurable) |
| `discord` | webhook URL | Embed coloured by severity; `username` and `avatar_url` are left out unless set; its [fields, title emoji and thumbnails](#chat-message-fields-and-look) are set per channel |
| `fluxer` | server URL, webhook id and token | Its own type with its own base-URL field (self-hosted). The URL is `<server><prefix>/webhooks/<id>/<token>` with prefix `/api/v1` by default (what a live Fluxer instance serves). Shares the Discord renderer, fields and thumbnails included. Fluxer rejects an empty `avatar_url`, so the field is omitted unless set |
| `irc` | server, nick, target | TCP or TLS, server password, SASL PLAIN (TLS only), channel key, flood control |
| `voice` | ARI URL, user, password, numbers | Pages incidents through your own Asterisk PBX: calls the numbers in rounds until the callee presses a key or enters a PIN to acknowledge the incident, with quiet hours. Only `firing` and `escalated` notifications of incidents at or above the lowest severity ring. See [Voice call notifications](notify-voice.md) |
| `slack`, `teams`, `matrix`, `telegram`, `pagerduty`, `ntfy` | see `GET /api/alerting/channel-types` | PagerDuty uses Events API v2 with a stable dedup key (`alert-<id>`), so a `resolved` notification resolves the incident the `firing` one opened |


Every outbound HTTP request carries a normal product `User-Agent` built from the branding values
(`<OrgShort>-Seshat/<version>`); some public edges reject an empty or unusual one.

## Delivery

* **Outbox.** Table `alert_outbox` (migration 0310, both backends): one row per (channel, key). Finished
  rows stay as the delivery history for 30 days.
* **Leader only.** Every replica runs the loop; only the replica that holds the cluster lease scans the
  outbox and sends, and it checks the lease (fencing token) just before sending. A new leader continues from
  the stored rows. A fail-over can repeat one notification whose answer was lost (at-least-once); the
  Matrix transaction id and the PagerDuty dedup key make those repeats harmless.
* **Retries.** A transient failure (network error, timeout, 408/425/429/5xx, SMTP 4xx) retries with
  exponential backoff (10 s doubling to 10 min; `Retry-After` is honoured) until the give-up time (24 h),
  then the row becomes `dead`.
* **Permanent failures.** 3xx answers (a redirect is never followed), 400, 401, 403, 404, 410 and other 4xx answers, SMTP 5xx, refused credentials,
  an IRC refusal (no such nick, banned, bad key) and SASL failures stop retrying: the row becomes `failed`
  and the channel shows `needs_attention` with the error until a later delivery succeeds.
* **One delivery at a time.** A pass claims each row (a conditional update that also moves its next attempt a
  few minutes ahead as a lease) before sending it, so two passes never send the same row. If the
  database write that records a delivery fails, the row is remembered as delivered and only the record is
  retried. The lease is checked before every send.
* **Whole-channel hold.** A failure that is the channel's own (a 429 or `Retry-After`, no connection, DNS, timeout,
  TLS, SMTP 421, or settings that cannot be built) holds the channel until that row's next attempt. A failure of
  one message (a 5xx that comes back for that payload) holds only that notification's own backoff and the later
  notifications of the same alert; other alerts go on. A successful test send or an edit clears the hold; the hold is kept in memory, so a new leader falls back to the
  per-row times. A channel whose settings cannot be built (for example a secret that no longer opens after a
  change of the instance key) keeps its rows and retries until the give-up time.
* **Scan window.** Per tick, for each enabled channel that is not on hold, at most 20 due rows are read through a
  partial index over the ready pending rows (migrations 0311-0312), so the cost follows the batch, not the backlog
  (about 1 ms with 250,000 rows, and under 1 ms with 30,000 notifications blocked behind a dead endpoint, on SQLite
  and PostgreSQL). Only the oldest pending notification of an alert is eligible (its `ready` marker is set when it is
  queued, and passes to the next one when it leaves the queue), so an alert's notifications go out one per pass, in order. The state change and the hand-over of the marker are one
  transaction, and a sweep about once a minute (leader only, migration 0313) restores the marker of a waiting
  notification that has no earlier pending notification and is over a minute old (a lost promotion, or a queue-and-deliver
  race on PostgreSQL); it counts them in `seshat_alert_notifications_healed_total`.
* **Circuit breaker.** After 5 consecutive 5xx answers for notifications of distinct alerts, the channel is held for
  60 seconds (in memory), then one notification is sent as a probe: success closes the breaker, another 5xx opens it
  again. One alert that keeps failing never opens it.
* **Size limits.** When a notification is queued its text is cut: title 512 bytes, summary 8 KB, device, interface,
  site, tenant and rule 512 bytes, label keys 128 and values 1 KB, at most 50 labels (the first 50 by name), a link 2 KB;
  a key over 512 bytes is refused.
* **At least once.** Delivery is at-least-once. The memory of a notification that was sent but whose record could not
  be written lives in the process only; after a restart or a change of leader that notification can be sent again
  (the Matrix transaction id and the PagerDuty dedup key make that harmless there).
* **Rate limit.** Per channel, `rate_per_min` (default 60). Rows over the limit wait for the next pass
  without an attempt being counted.
* **Order.** Notifications of one alert on one channel are delivered in order: a later row waits while an
  earlier one is pending or being retried. Other alerts are not held up.
* **History.** `GET /api/alerting/deliveries` (filters `alert_id`, `channel_id`, `state`, `before`,
  `limit`) and `GET /api/alerting/channels/{id}/deliveries`.

Metrics: `seshat_alert_notifications_total{type,result}` (`sent`, `retry`, `failed`, `dead`),
`seshat_alert_notifications_enqueued_total`, `seshat_alert_notifications_skipped_total`.

## Incidents in notifications

The alert of a [correlation rule](alerting.md#correlation-rules) is one incident for many members, and it reaches the channels as any alert does: `Title` and `Summary`
say what is down ("7 access ports down on Example Switch 3", the interface names), and `Labels` carries `incident_kind` (`switch` or `site`), `count`,
`members`, `devices`, `device_count`, `down_for`, `recovered` and `peak` besides the labels of its group, so a channel template can use
`{{.Labels.count}}` and a policy can send only site incidents to a paging channel (`incident_kind = site`). A notification is sent when the incident
is first due, again as an update while it is open and its picture changes (see below), and once when it resolves.

### Incident updates

While an incident is open its title, summary and labels change as members join and recover, and its likely cause may become clearer. When that
changes materially, the engine sends a notification with status `update`. It carries the same fields as the first one, with the current title,
summary and labels. The engine decides what is material and at most one update is sent per incident every 5 minutes, so a flapping group does
not flood a channel. `update` is a status like `firing`: chat channels colour it by severity, the webhook JSON says `"status": "update"`,
and PagerDuty receives another trigger event with the same dedup key, which updates the open incident.

How an update is delivered depends on the channel type. `GET /api/alerting/channel-types` says it as `updates` on each type:

| `updates` | Types | What happens |
|-----------|-------|--------------|
| `edit` | `discord`, `fluxer`, `matrix`, `telegram` | The first message of the incident is edited in place. Discord and Fluxer edit the webhook message, Matrix sends a replacement event for the first message, Telegram edits the message text |
| `message` | `slack`, `teams`, `email`, `irc`, `webhook`, `ntfy`, `pagerduty` | The update is a new message (PagerDuty deduplicates by key) |

Seshat remembers the id each channel gave the first message, per incident and channel, so editing keeps working across restarts and on every replica;
the id is dropped a day after the incident resolves. When a message cannot be edited (it was deleted, or the server does not support editing, which
Fluxer may not on every version), the update is sent as a new message once, and later updates edit that one. A temporary failure of the edit is
retried like any delivery. The resolve notice is always a new message.

The resolve notice carries a summary of the whole incident: its final counts and, when known, its cause. Policies and templates can use these labels of
an incident: `incident_kind` (`switch` or `site`), `cause` (a short statement of what the incident is probably caused by, when the evidence points to one), `confidence` (how sure the engine is of that cause) and `affected` (what the incident affects), besides `count`, `members` and the others
above.

## Templates

Each channel can override the title and body templates (`text/template`); otherwise the type's default is
used. The data is the notification plus `.Started`, `.Ended` and `.Duration`. Functions: `upper`, `lower`,
`title`, `trim`, `join`, `default`, `truncate`, `replace`, `contains`, `hasPrefix`, `hasSuffix`, `reReplace`, `reFind`, and the safe builtins (`index`, `len`, `eq`, ...).
Limits: 4096 bytes of source, 64 KB of output, then cut to the channel's limit (Discord 4000 characters,
IRC lines, and so on). The template is checked against an allow-list when the channel is saved: only text, reads of the notification's
fields and variables, `if`/`with`/`range`, variables declared with `:=` (assigning with `=` is refused), the functions
above and the builtins `and`, `or`, `not`, `eq`,
`ne`, `lt`, `le`, `gt`, `ge`, `len`, `index` (the comparisons, `len` and `index` are charged against the render budget like the other functions). `define`, `block`, `template`, `print`, `println`, `printf`, `html`, `js`,
`urlquery`, `call` and `slice` are refused. `range` is only allowed over `.Labels` (no nesting), with the
labels capped at 50 (the first 50 by name). Each render also has a budget: at most 5000 function calls and 4 MB of text
handled, a 2 second limit, and it stops with the request, so a template's total work is bounded whatever it says.
Every string function fails once its result would pass 64 KB (`replace` also refuses an empty search text). There are no file or network functions. Values from alerts are data: `{{` inside a label is not evaluated.

### Text functions

The text to work on is the last argument, so every function also pipes (`{{ .Title | hasPrefix "Unit" }}`).

| Function | Gives |
|---|---|
| `contains substr s` | true when `s` holds `substr` |
| `hasPrefix prefix s`, `hasSuffix suffix s` | true when `s` starts or ends with it |
| `reFind pattern s` | the first match of the pattern in `s`, or its first capture group when the pattern has one; empty when nothing matches |
| `reReplace pattern repl s` | `s` with every match replaced; `$1`, `$2` in `repl` stand for the capture groups. Write `${1}` when text follows the group: `$1x` is read as a group named `1x` and gives nothing |

The patterns are RE2 (the syntax of Go's `regexp`, no look-around and no back-references), which runs in time proportional to the text whatever the
pattern is. The pattern has to be a literal string written in the template, `"..."` or a raw `` `...` ``: it is compiled once when the template is saved, and
a pattern that is not valid, longer than 256 bytes, or read from a label or any other value is refused then. The text a pattern is run on may be 16 KB at most
(longer text fails the render, it is never cut silently), a replacement 1 KB, and the work of every call (the text length times the size of the pattern's program)
is charged to the render budget above.

One title prefix that varies with the stack unit and the software build, taken off with one pattern instead of one `replace` per variant:

```
{{ reReplace `^(Node\.\d+-)?Unit\.\d+:PRI \[\w+\], Example OS: ` "" .Title }}
```

For syslog alerts the packs have often parsed the pieces already: see the [labels `event_code` and `message_text`](alerting.md#labels-from-syslog-packs).

### Links to alerts

`.URL`, the title link of a Discord or Slack message, the *Open* action of a Teams card and the link of an email all point at the alert in the console, and they
are built from the server's public URL, the setting `SESHAT_PUBLIC_URL` (for example `SESHAT_PUBLIC_URL=https://seshat.example.com`). While it is not set,
`.URL` is empty and every one of those links is left out: no message carries a dangling link. The result of a test send, the render preview and the channel
form all say so: *links to alerts are left out: SESHAT_PUBLIC_URL is not set*. Seshat never adds a link to a message body by itself; a template that wants one
writes `{{ .URL }}` (and tests for it with `{{ if .URL }}`). With the URL set, the title links to `<public URL>/alerts/<id>`, and a test message to `<public URL>/alerts`.

## Chat message fields and look

Under its title and text a message of a chat channel shows a list of fields (name and value pairs). The list is a setting of the channel, `embed_fields`: JSON
text, a list of entries in the order they are shown.

| Entry key | Meaning |
|---|---|
| `name`, `value` | templates (the same as the title's, same functions, same checks); the field is shown with what they render |
| `inline` | true shows the field beside the others, false on a line of its own |
| `skip_empty` | default true: a field whose value renders empty (or whose name does) is left out. `false` shows a dash instead |
| `labels` | `{"labels": true}` stands for one field per label of the alert, **every** label (label name, label value), sorted by name; it takes `inline` and `skip_internal` |
| `skip_internal` | on a `labels` entry: leave out the labels the message shows already and the internal labels (below) |

**The default list.** A channel that sets no list shows `Severity`, `Status`, `Device` and `Site` (each left out when empty) and then the labels of the alert, inline,
except what the message shows already and the internal labels of the correlation engine. This is a change from the releases before it, which showed every label.

*Hidden* by the default list: `device` and `site` (the fixed fields), `device_id` (shown only when the alert has no device name, which the Device field would otherwise
fall back to), `message` (the raw text of a syslog alert; shown when a rule's own summary does not already contain it), `message_text` (it repeats the text), and the
engine's bookkeeping: `incident_group`, `incident_level`, `incident_parent`, `active_members`, `idle_members`, `fraction`, `flapping_members`, `members_dropped`, `spread`,
`access_ports`, `device_key` and `cause` (the machine-style cause).
*Shown*: `event_code` and every other label, and for an incident `incident_kind`, `count`, `members` and `devices` (one comma-separated field, cut to the field limit, not one
field per member), `device_count`, `down_for`, `recovered`, `peak`, `still_down`, `cause_text` (shown under the name `cause`), `reason`, `confidence` and `affected`.
The internal labels are defined in one place, and a label the correlation engine adds later is hidden until it is listed as one to show. The default is itself a list in
this format (`GET /api/alerting/channel-types` returns it as `default_fields`; the console's *Edit the list* starts from it). Slack has no default fields: its `default_fields` is
empty and a Slack message shows none until the channel sets a list.

```json
[
  {"name": "Severity", "value": "{{ .Severity }}", "inline": true},
  {"name": "Status",   "value": "{{ .Status }}",   "inline": true},
  {"name": "Device",   "value": "{{ .Device }}",   "inline": true},
  {"name": "Site",     "value": "{{ .Site }}",     "inline": true},
  {"labels": true, "skip_internal": true, "inline": true}
]
```

Write `{"labels": true, "inline": true}` (without `skip_internal`) to show every label with its value exactly as it is, as the old default did, and name an internal label in a field of your own to show one
of them: `{"name": "Fraction", "value": "{{ index .Labels \"fraction\" }}"}`. Teams cards use the same default list for their facts.

A list of your own **replaces** the default, so it can drop the fixed fields, drop the labels, or reorder them. `[]` shows no fields at all.

**Limits.** At most 25 entries in the list and 25 fields in a message; a name is cut to 256 and a value to 1024 characters; a Discord-compatible message holds 6000
characters in all, and fields from the end of the list give way first, then the text. The templates of the fields are checked when the channel is saved, with the
same error reporting as the title and body (the error names the entry and the template), and they are charged to the render budget like the title and body:
each template has its own, and together they have 4 seconds.

**Which channels use it.** `discord` and `fluxer` show the list as embed fields; `slack` as the fields of its attachment (without a list a Slack message shows none) and `teams` as the facts of its card (without a list: the default list). `matrix`, `telegram`, `email`, `irc`, `webhook`, `ntfy` and `pagerduty` have no
fields in their messages and refuse the setting.

**Title emoji and thumbnails.** `title_emoji` (up to 16 characters) is put before the title, and counts against the title's limit; it is available on every chat channel.
`discord` and `fluxer` also take a thumbnail per severity (`thumb_critical`, `thumb_major`, `thumb_minor`, `thumb_warning`, `thumb_info`) and one for resolved alerts
(`thumb_resolved`, used instead of the severity's); each is an `http(s)` URL of an image and shown beside the message, none by default.

**The time.** The timestamp of a Discord-compatible message is the alert's start, and the end for a resolved alert; it is not a field and is not configurable.

**When a template fails while a message is built** (a field that is cheap to save but too expensive for a long alert, the time limit of the fields on a busy host, a title that
reads something that is not there), the notification is never lost: a field that fails is left out and the rest is sent, a custom title or body that fails is replaced by the
built-in one for that message. Each such problem is counted (`seshat_alert_notification_render_problems_total{type,part}`), logged (at most once a minute for the same text)
and shown on the channel as `last_warning` (a warning, not a failed delivery; it is kept in memory of the node, so a restart or an edit of the channel clears it). The preview
shows the same message and lists the problem in `errors` and `notices`. A test send, which an operator is watching, still reports the failing template as an error.

The compiled templates and field lists are kept by their text, so a message is built without parsing anything again.

**Teams cards** are kept under about 28 KB: facts from the end of the list give way when the card would pass it (the preview says so).

### Example: a correlated port incident

A correlation rule gathers the access ports of one switch that went down together into one incident (see [correlation rules](alerting.md#correlation-rules)). Its
labels carry what is wrong, so the channel can show them as fields instead of lines of the body. Settings of a Discord channel (synthetic names; the body template is
left out so the message is the title and the fields):

```
Title emoji:  🔌
Title:        {{ .Title }}
Fields:
[
  {"name": "Ports",        "value": "{{ .Summary }}",                                 "inline": false},
  {"name": "Likely cause", "value": "{{ index .Labels \"cause\" }}",                  "inline": true},
  {"name": "Affected",     "value": "{{ index .Labels \"affected\" }}",               "inline": true},
  {"name": "Since",        "value": "{{ .Started }} ({{ index .Labels \"down_for\" }})", "inline": true}
]
```

For an incident on `Example Switch 3` this shows the title "7 access ports down on Example Switch 3", then the field *Ports* with the interface names on a line of its
own, and *Likely cause*, *Affected* and *Since* side by side. A field whose label is not there (an incident without a known cause) is left out.

### Example: a temperature alarm

A threshold rule on a temperature sensor puts the reading in `value` and the sensor in its labels. Settings of a Discord channel, with the threshold typed in the title
template (it is the rule's, not a label):

```
Title:   {{ .Title }}
Fields:
[
  {"name": "Reading",  "value": "{{ index .Labels \"value\" }} °C", "inline": true},
  {"name": "Limit",    "value": "70 °C",                              "inline": true},
  {"name": "Sensor",   "value": "{{ index .Labels \"component\" }}", "inline": true},
  {"name": "Where",    "value": "{{ .Device }}, {{ .Site }}",         "inline": false}
]
```

Here the reading and the limit are shown at a glance, and the labels used only for routing do not appear. Use the preview (below) with a real alert before saving.

## Previewing a message

*Preview with an alert* renders a channel for an alert and shows what it would send, without sending anything and without writing to the delivery history. In the console it
sits beside *Send a test* in the channel form and uses the settings in the form, saved or not (a destination's secrets are not needed): give an alert number or leave it empty for the
newest alert, and optionally show it as firing or resolved. The answer is the title, the text, the fields (name, value, inline), the link and the thumbnail, the templates that
failed (a failing template leaves its part empty and is reported, it does not fail the preview) and what was cut to fit a limit. It is built by the code that builds a real
message, from the same notification the engine sends for that alert, so it shows what a delivery would carry. Channels that show no fields preview as title and text.

## Security

* **Secrets** are sealed with `secrets.Box` (purpose `alert-channels`) field by field, as the form schema
  flags them (`secret: true`). The API returns `***` for a stored secret; sending `***` back on update keeps
  the stored ciphertext as it is, but only while every other setting of the channel (address, port, TLS
  options, the other secrets) is unchanged; if anything else changed the API answers with a field error and
  the secret has to be entered again, so a channel cannot be re-aimed at another server with a secret it
  was not given. Name, rate and enabled may change freely. The error text of a failed delivery and of a test send has every secret
  value removed, and for a URL its parts: the whole request target (path and query), the path, the query, each path segment, each
  query value and the password. One floor applies to these parts: a part of 8 characters or more is hidden wherever the answer echoes
  it, whatever the letter case; anything shorter than 8 characters (`hook`, `v1`) is not treated as a secret in an upstream's answer.
  When the upstream's answer was really cut at its length limit, a cut-off end that starts one of these parts (4 characters or more) is hidden too. A path that the upstream rewrites or re-encodes in a way of its own is not covered.
* **netguard** applies to every connection. HTTP channels use the guarded client (no proxy, connect-time
  address check, redirects only within the same host). SMTP and IRC are raw TCP, so they dial through a
  guarded dialer: loopback, link-local, multicast and cloud-metadata addresses are refused at connect time
  (metadata even when `SESHAT_ALLOW_LOCAL_TARGETS=1`), and the host is also checked when the channel is
  saved. A blocked target is a permanent failure.
* **Injection.** Email addresses with CR, LF or NUL are refused, the subject and every header value are built
  from parsed or sanitised text, and the body is quoted-printable (a leading dot cannot end the DATA).
  IRC strips CR, LF and NUL (and other control characters) from every field, and every configured nick,
  target, key and password is checked when saved. HTTP header values from templates have control characters
  removed; custom header lines are validated by name.

## Email

The client is written for this package (about 250 lines): `net/smtp` is frozen, cannot take a connection
that was dialled through the netguard guard, and has no deadline. It does EHLO, STARTTLS (required unless
`security` is `none`), AUTH PLAIN or LOGIN, MAIL/RCPT/DATA and QUIT. If some recipients are refused the mail
goes to the others and the failure is reported.

## IRC

**First design: a short-lived connection per batch of notifications.** Each delivery pass for the channel
connects, registers, joins, says the lines, sends `QUIT` and closes. There is no session to keep alive, no
reconnect logic and no state shared between replicas. The cost is a login per batch; a pass sends up to 20
notifications over one connection.

* A server password needs TLS, the target is at most 64 characters, and a transport failure fails only the
  messages not yet written (earlier ones stay delivered).
* Registration: optional `PASS`; `CAP REQ :sasl` and `AUTHENTICATE PLAIN` when SASL is on (TLS required);
  `PING` is answered at any point, including during registration; a nick in use (433) is retried with a
  `_` suffix up to three times; a banned or erroneous nick, a refused server password and a SASL failure
  are permanent.
* Channels (`#`, `&`, `+`, `!`) are joined with the key if set and the pass waits for the end of the names
  list; a nick target is messaged without joining. `NOTICE` by default.
* Flood control: a pause (`flood_delay_ms`, default 600) between lines, at most `max_lines` (default 6)
  lines per notification with the rest cut (`(more lines cut)`), lines split under 512 bytes on character
  boundaries.

## API

All under `/api/alerting`. Administrators and operators change, viewers read, the `user` role and tokens of
other roles get 403. Every change is audited (`alert.channel.create|update|delete|test`, without secrets).

| Route | |
|-------|-|
| `GET /channel-types` | The form schema: per type its label, fields (`name`, `label`, `kind`, `required`, `secret`, `default`, `help`, `options`) and default templates, plus the severities, the template data and functions, and `notices` |
| `GET /channels`, `GET /channels/{id}` | Channels with secrets masked and the delivery state (`last_success_at`, `last_error`, `needs_attention`, counters) |
| `POST /channels`, `PUT /channels/{id}`, `DELETE /channels/{id}` | Create, update (`***` keeps a secret), delete (the outbox goes with it) |
| `POST /channels/{id}/test` | Real delivery of a test notification; `{"ok":false,"error":"..."}` carries the redacted error text |
| `POST /channels/test` | The same for a channel that is not saved yet (a secret cannot be `***` there). Both answers carry `notices`, for example that links to alerts are left out while `SESHAT_PUBLIC_URL` is not set |
| `POST /channels/{id}/preview`, `POST /channels/preview` | [Preview](#previewing-a-message) the stored channel, or a draft configuration in the body, for an alert: `alert_id`, or `recent: true` for the newest alert the caller may see, and optionally `status` (`firing` or `resolved`). Same callers as the test send. Nothing is sent or logged. 404 for an unknown alert or channel, 400 when no alert is chosen |
| `GET /channels/{id}/deliveries`, `GET /deliveries` | Delivery history |

A panic inside a delivery fails that row (`internal`) and is logged; it does not stop the process.

Validation errors are `400 validation_failed` with a `fields` object keyed by the form field names.

## In the console

The Alert setup page (Channels tab) generates each channel's form from `GET /api/alerting/channel-types`, so a new type needs no UI
code. Stored secrets are never shown; leaving a secret field empty keeps it. If you change where the channel sends (the address,
the server, any other setting), the form asks for every kept secret again before it saves, matching what the API enforces. The *message look* section
edits the field list (rows to add, remove, reorder, show beside the others or leave out when empty), the title emoji and the thumbnails; the form shows the
public-URL notice while links are left out, and *Preview with an alert* renders the form's settings for a real alert.
