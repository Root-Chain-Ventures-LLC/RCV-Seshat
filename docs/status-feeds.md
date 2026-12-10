# Status feeds

A status feed is an external JSON status document that the server reads on a schedule and turns into events and metric series. The first format is `nisc-outage-map`, the `summary.json` an outage map publishes: how many customers are served, how many are out, per area, and the open outages.

Seshat only reads. It sends one `GET` per fetch, with no credential, to the address you configure, and nothing in the feed path runs when an event is received.

## Set one up

Settings, Status feeds (administrators, and operators an administrator gave the `feeds` area; the area is in no preset). Or by the API:

    PUT /api/feeds/example-feed
    {
      "name": "Example Feed",
      "enabled": true,
      "url": "https://status.example.com/outage/summary.json",
      "format": "nisc-outage-map",
      "interval_seconds": 300,
      "site": "example-site-a"
    }

`POST /api/feeds/test` fetches the document in the body once, saved or not, and reports what it holds; it keeps nothing and makes no event. `POST /api/feeds/{id}/fetch` fetches a saved, enabled feed now. `GET /api/feeds` lists the feeds with the result of their last fetch; `GET /api/feeds/formats` lists the formats and the limits.

| Setting | Default | Meaning |
|---|---|---|
| `name` | | Required, and unique among the feeds (case and surrounding space do not count). It is the device name of the feed's events and what the series are listed under. |
| `url` | | `https://` only, no user name or password in it, and not an address the server must not dial (loopback, link-local, metadata addresses). |
| `format` | | `nisc-outage-map`. |
| `data_set` | first | The id of the region data set the areas are read from. Empty: the first data set of the first document read is chosen and remembered, so a document that later gains a data set does not change the area ids. A data set without an id is named `#<position>`. |
| `interval_seconds` | 60 | Time between fetches, 60 to 86400. |
| `timeout_seconds` | 20 | How long one fetch may take. |
| `failure_threshold` | 5 | Failed fetches in a row before the feed is reported unavailable. |
| `site` | none | Stamped on every event and series of the feed. |
| `user_agent` | the product's | Sent with the request. |

At most 50 feeds. A response over 2 MiB (after decompression) is refused, not cut. A document with more than 1000 areas in the data set read, more than 2000 outages or more than 100 data sets is refused; the body is read as a stream and stops at the bound, so nothing past it is decoded.

Egress: the server dials the feed's host directly on 443 (no HTTP proxy is used) and follows redirects only within the same host. An edge is not involved, so no edge upgrade is needed.

## What a fetch makes

Each fetch is compared with the state kept from the last one. The state is the areas that are out, the open outages and the data set read, held in the database.

Events, dataset `seshat.feed`, `event.action`:

| Action | When |
|---|---|
| `area-outage-started` | An area that had no customers out has some. |
| `area-outage-changed` | The customers out of an area changed. |
| `area-outage-restored` | An area that was out has none, or is no longer in the document. |
| `outage-created` | An outage appeared. |
| `outage-updated` | An open outage's customer count, crew status or planned flag changed. |
| `outage-closed` | An open outage is no longer listed. |
| `feed-unavailable` | The feed failed `failure_threshold` fetches in a row. Sent once. |
| `feed-recovered` | The first success after `feed-unavailable`. |

Example (synthetic):

    Example Area 1: customers out changed from 12 to 30 of 1000 (3%)

`host.name` and `seshat.device.name` are the feed's name; the area is in `seshat.feed.area.*` and the outage in `seshat.feed.outage.*`. The fields are in [`schema/fields.md`](schema/fields.md). An alert rule on dataset `seshat.feed` can match them, and the `area` label keys one alert per area.

Series, dataset `seshat.metric`, owned by `feed:<name>` (the feed's name behind the fixed prefix `feed:`) and the feed's site, so they appear in the metric views as their own entry and never share a series list or a series budget with a device that has the same name as the feed:

| Path | Label | Value |
|---|---|---|
| `feed/total/customers-out` | | Customers out in the whole document. |
| `feed/total/customers-served` | | Customers served. |
| `feed/area/customers-out` | `area` | Customers out in one area. |
| `feed/area/customers-served` | `area` | Customers served in one area. |

## Areas and their sites

A feed can say which sites sit in each area of its document, so that a correlation rule following the feed can gather the incidents of an area that is out
(see [Feed areas](alerting.md#feed-areas-one-incident-for-an-area-in-outage)). In Settings, Status feeds, each feed has an "Areas and their sites" box: an area id
(the region id of the document; the list offers the ids seen in the last test and the areas now out) and the site names under it, one per line. It is saved on its own with
`PUT /api/feeds/{id}/area-sites` (`{"area_sites": {"<area id>": ["<site>", ...]}}`; an empty map clears it, same role area as the feed), not with the feed's other settings, and
editing it keeps the feed's state. An id that the last test did not list is flagged "not in the document".

- A site name matches the name of a site exactly, except that case and spaces at the ends do not count. A site may be listed under several areas.
- Bounds: 500 sites per area, 20,000 site/area pairs in all, 64 characters per name.
- **Fresh.** A feed's areas count only while its last good fetch is no older than the longer of three intervals and five minutes. After that nothing is gathered or held back from it.
- `GET /api/feeds` shows the areas that are out now (`out_areas`), and a test (`POST /api/feeds/test`) lists every area of the document (`areas`).
- The areas carry no crew or start time: the document gives those for the whole feed only.

## Choices worth knowing

- The area id is the region's `id` alone, always. Only one data set is read (see `data_set`); if the one chosen is missing from a later document, that document is invalid: nothing changes and the status shows the error.
- The first fetch of a feed has nothing to compare with. What is out then is reported as events marked `seshat.feed.initial: true`, so it is not mistaken for an outage that just began.
- An area that disappears from the document is reported restored only if it was out. A document that leaves out the list of areas (or of outages) altogether leaves that part of the state as it was. A document whose data set lists no regions at all while some areas are out is not believed at once: it is applied only when the next fetch says the same (the status says "waiting for confirmation" meanwhile). Regions listed with 0 customers out are restored at once.
- A series is written on every successful fetch that returns the document, even when nothing changed, so a graph has no gaps. A fetch answered `304 Not Modified` (the feed's `ETag` and `Last-Modified` are sent back to it) writes no series and no event, and counts as a success.
- A failed fetch, or a document that does not parse, changes no state. Only the threshold above makes an event of it.
- Nothing is repeated: the state is saved before the events are sent. If the server stops between the two, the events of that one fetch in flight can be lost; the state is not.
- With several servers on one database, one fetch per interval is made: only the leader fetches, and a claim in the database keeps two from fetching the same feed.
- One fetch can make at most 2 x (1000 + 2000) = 6000 events (an area or an outage of the old state and one of the new document each make one at most): that is the cap, so nothing within the bounds is dropped and nothing is carried to the next fetch.
- Text taken from the document is cut to 160 characters and loses control, format and separator characters. Negative counts are read as 0, a count is cut to 1,000,000,000, and the totals are made from the rows kept (a repeated outage counts once). A document time or an outage start before 2000-01-01 or more than ten years ahead is left out.
- An ETag or Last-Modified longer than 256 bytes or with other than printable ASCII is not stored. A conditional request answered 4xx drops the stored validators, so the next fetch is unconditional.
