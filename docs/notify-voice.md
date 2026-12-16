# Voice call notifications (Asterisk ARI)

The `voice` alert channel phones one or more numbers through your own Asterisk PBX when an incident opens, and keeps calling until
someone acknowledges. The PBX reads a short
spoken summary with its own text-to-speech, and the person who answers presses a key (or enters a PIN) to acknowledge the alert
in Seshat. Any Asterisk 16 or later works, plain Asterisk or FreePBX, as long as the Asterisk REST Interface (ARI) is enabled.

Seshat never places a call through anything but your PBX, and it needs no file access to it: it talks to ARI over HTTP and one
WebSocket.

## How a call works

1. Seshat asks ARI to originate a call: the dial string comes from the channel's **Dial string** setting, the call enters the
   dialplan context named in **Dialplan context** (default `seshat-voice`) at extension `s`, and carries these channel variables:

   | Variable | Value |
   |---|---|
   | `SESHAT_MSG` | the spoken message: plain ASCII, no commas, quotes, pipes, semicolons, backslashes or line breaks, at most 300 characters |
   | `SESHAT_TOKEN` | a one-time token for this call (128 random bits) |
   | `SESHAT_KEY` | the acknowledge key (default `1`) |
   | `SESHAT_PINLEN` | the length of the acknowledge PIN, `0` when no PIN is set |
   | `SESHAT_APP` | the Stasis application Seshat listens on for this call |

2. The dialplan context answers, speaks the message, asks for the key and reads the digits, then hands the call to the Stasis
   application `${SESHAT_APP}` with the arguments `result`, the token and the digits.
3. Seshat receives the call on its ARI WebSocket. When the digits are the acknowledge key (or the PIN), the alert is
   acknowledged with the actor `voice:<label>`, the PBX plays a short confirmation and Seshat hangs up. Anything else (a
   wrong key, no key, no answer, busy, a hang-up, or no result within the ring time plus three minutes) is recorded as the call's
   outcome and acknowledges nothing.

Right after the originate Seshat subscribes its application to the new channel, so a busy line, no answer or a hang-up before the
dialplan hands the call over is seen as such.

The result is taken only from the channel Seshat originated (for a `Local/` dial string, also from its second leg, which Seshat
names in the originate as `otherChannelId`): a call's token that arrives on any other channel is ignored and that channel is hung
up. A right key on a node that cannot record the acknowledgement is recorded as `ack_unrecorded`: nothing is acknowledged, no
confirmation is played, and a page goes on to the next call.

The WebSocket is opened when the first call is placed, reconnected with a growing wait (one second, doubling to 30 seconds) if it
drops while a call is in flight, and closed when the channel has had no call for two minutes. The wait only starts again from one
second after a connection that stayed up for 30 seconds, so a PBX that accepts the WebSocket and closes it at once is not redialled
in a loop. Seshat pings the WebSocket every 20 seconds; a connection that brings nothing back (no event, no answer to a ping) for
60 seconds is closed and opened again, so a connection that died silently does not lose the result of a call. In a cluster, only the node that delivers notifications places
calls. Each connection registers its own application name (the **Stasis application prefix**, a dash and a random suffix),
so two nodes or a restart never take each other's calls; that is why the dialplan reads the name from `SESHAT_APP`.

## Paging: who is called, when and how often

A voice channel pages **incidents**: alerts that carry the `incident_kind` label (the switch, site, uplink, flapping and area
incidents of the correlation rules). Plain alerts never ring a phone, and neither do updates, resolves and acknowledgements. Only a
`firing` or `escalated` notification of an incident at or above the channel's **Lowest severity that calls** (`critical` by default,
or `major`) starts a page. An incident that is already being paged on the channel is not paged twice: a later notification only
refreshes the spoken text.

A page calls the numbers in the order they are listed, one call at a time. A **round** calls every number once; when nobody pressed
the acknowledge key, the next round starts after **Minutes between rounds** (default 5). The page ends:

- when someone presses the acknowledge key (or enters the PIN): the incident is acknowledged and nobody else is called;
- when the incident is acknowledged in Seshat, resolved, silenced or put in a maintenance window;
- when the incident becomes part of a larger incident (a switch incident inside a site incident): the larger one is the one paged,
  and an acknowledgement of it ends the pages of the incidents it holds;
- after **Rounds** rounds (default 6) without an acknowledgement.

These are checked before every call and every 15 seconds while a page waits.

**Quiet hours.** **Quiet hours from** and **until** (`HH:MM`) set a daily window in which no call starts; a page that is due inside
it waits until the window ends and then calls, if the incident is still open and unacknowledged. A window whose end is earlier than
its start runs past midnight. **Quiet days** lists the days a window starts on (`mon,tue,wed,thu,fri`; empty = every day), and
**Quiet hours time zone** is an IANA name such as `Europe/Berlin` (default `UTC`). The window keeps its local hours across
daylight-saving changes, so it is an hour shorter or longer that night. **Critical incidents ring in quiet hours** lets a critical
incident through (off by default).

**Calls at once** (default 2) caps how many calls of the channel are in flight at the same time; a page whose call would pass the
cap waits for a running call to end.

**Restarts and clusters.** The pages and every call are kept in the database, so a restart or a change of the node that delivers
notifications carries the paging on. A call is recorded before the PBX is asked to place it, and only one node can record the next
call of a page, so no number is called twice for one attempt. If the node that placed a call goes away before its outcome arrives,
the call is recorded as `lost` once its ring time plus about four minutes has passed, and the page goes on with the next number.
When Seshat cannot reach the PBX at all (the event stream does not open) or the PBX answers the call request with HTTP 500 or 503,
nothing rings: the call is recorded as `not_placed` and the same number is tried again every 30 seconds, without using up a round.
After three such results in a row the next one is recorded `failed` and the page goes on with the next number. A 502 or 504 (which a
proxy in front of the PBX can send after the call was placed) is a failed call.
A page whose round is already past **Rounds** (the setting was lowered while it ran) ends at its next step. A key press whose
acknowledgement could not be recorded is `ack_unrecorded`, and the page goes on with the next number.

**Call history.** `GET /api/alerting/channels/{id}/calls` lists the channel's recent calls (time, recipient label, the last two digits
of the number, outcome, incident) and pages (round, state and why each ended). It needs the same access as reading the channel.

## Channel settings

| Setting | Meaning |
|---|---|
| ARI base URL | the PBX's HTTP server, e.g. `https://pbx.example.net:8089`; without `/ari` |
| ARI user, ARI password | the ARI user for Seshat; the password is stored sealed and shown as `***` |
| Stasis application prefix | default `seshat` |
| Dialplan context | default `seshat-voice` |
| Dial string | default `PJSIP/{number}@{trunk}`; `{number}` is the number as entered (with `+`), `{digits}` the digits only, `{trunk}` the trunk below. FreePBX: `Local/{number}@from-internal` uses your outbound routes |
| Trunk | the trunk name for `{trunk}` |
| Caller ID | e.g. `"Alerts" <+15550100>` |
| Numbers to call | one per line, optionally `label: number`; the label is how an acknowledgement is recorded. The first number gets the test call |
| Acknowledge key | `1` and `3`-`9` (`2` repeats the message) |
| Acknowledge PIN | optional, 4-8 digits, stored sealed; when set the callee enters the PIN instead of one key |
| Ring time | 10-120 seconds, default 30 |
| Skip TLS verification | for a PBX with a self-signed certificate; prefer adding a trusted certificate |
| Lowest severity that calls | `critical` (default) or `major` |
| Minutes between rounds | 1-120, default 5 |
| Rounds | 1-20, default 6 |
| Calls at once | 1-10, default 2 |
| Quiet hours from, until, days, time zone | see Paging; both times empty = no quiet hours |
| Critical incidents ring in quiet hours | default off |

Changing a paging setting (the six rows above) keeps the stored ARI password and PIN; changing where calls go (the URL, the user, the
dial string, the numbers) asks for them again.

Phone numbers are personal data: logs show only their last two digits, metrics are labelled by channel name, and previews show
only the spoken text.

**Test call.** The channel's test places one call to the first number with the text "This is a Seshat test call." and waits up
to 40 seconds for the outcome: pressing the acknowledge key (or the PIN) makes the test succeed; anything else is reported. A
test call never acknowledges an alert.

## PBX setup

Do this once on the PBX.

1. **Enable ARI.** In `http.conf` enable the HTTP server on an address Seshat can reach (TLS recommended, `tlsenable=yes`
   with a certificate), and in `ari.conf` enable ARI and add a user for Seshat that no other application shares:

   ```ini
   ; ari.conf
   [general]
   enabled = yes

   [seshat-ari]
   type = user
   read_only = no
   password = <a long random password>
   ```

   On FreePBX use *Settings → Asterisk REST Interface Users* instead of editing the files.
2. **Outbound path.** Either a trunk whose name you put in **Trunk** (for `PJSIP/{number}@{trunk}`), or on FreePBX an outbound
   route reached through `Local/{number}@from-internal`.
3. **Text-to-speech.** Install a TTS application, for example `app_flite`. The context below uses `Flite`; replace it with
   the application you have.
4. **Dialplan context.** Paste the context into `extensions_custom.conf` (FreePBX) or `extensions.conf`, then run
   `dialplan reload` on the Asterisk console.

   ```
   [seshat-voice]
   exten => s,1,Answer()
    same => n,Wait(1)
    same => n,Set(TRIES=0)
    same => n,Set(LEN=${IF($[${SESHAT_PINLEN} > 0]?${SESHAT_PINLEN}:1)})
    same => n(say),Flite(${SESHAT_MSG})
    same => n,GotoIf($[${SESHAT_PINLEN} > 0]?pin)
    same => n,Flite(Press ${SESHAT_KEY} to acknowledge. Press 2 to hear this again.)
    same => n,Goto(read)
    same => n(pin),Flite(Enter your PIN to acknowledge. Press 2 to hear this again.)
    same => n(read),Read(DIGITS,,${LEN},,1,8)
    same => n,GotoIf($["${DIGITS}" = "2"]?again)
    same => n,Stasis(${SESHAT_APP},result,${SESHAT_TOKEN},${DIGITS})
    same => n,Hangup()
    same => n(again),Set(TRIES=$[${TRIES} + 1])
    same => n,GotoIf($[${TRIES} < 3]?say)
    same => n,Stasis(${SESHAT_APP},result,${SESHAT_TOKEN},)
    same => n,Hangup()
   ```

   The confirmation after an acknowledgement is the stock sound `auth-thankyou`.
5. **Firewall.** Seshat's server must reach the ARI port of the PBX. Do not expose ARI to the internet.

Then create the channel, press **Test**, answer the call and press the acknowledge key.

## Limits

- The spoken text is made safe for a dialplan argument: non-ASCII letters, URLs and the characters `, | ; " ' \` and
  `` ` $ [ ] { } ( ) ^ & < > = ~ * # % `` are removed, IP addresses and numbers of four or more digits are spaced so they are read
  digit by digit, and durations such as `1h2m3s` are read as words.
- Outcome codes for no answer and busy follow the ARI documentation (hang-up causes 17, 18, 19, 16); a PBX or trunk that reports
  other causes shows the call as `failed`.
