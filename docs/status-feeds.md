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
| `fetcher` | the server | Who fetches the feed: empty (the server itself), `edge:<edge id>` or `group:<edge group id>` ([Fetching through an edge](#fetching-through-an-edge)). |

At most 50 feeds. A response over 2 MiB (after decompression) is refused, not cut. A document with more than 1000 areas in the data set read, more than 2000 outages or more than 100 data sets is refused; the body is read as a stream and stops at the bound, so nothing past it is decoded.

Egress: unless the feed has a `fetcher`, the server dials the feed's host directly on 443 (no HTTP proxy is used) and follows redirects only within the same host. An edge is not involved, so no edge upgrade is needed.

## Fetching through an edge

Where the server has no outbound access and an edge does, the feed can name that edge, or an edge group, as its fetcher: `"fetcher": "edge:<edge id>"` or `"fetcher": "group:<edge group id>"`. Nothing else about the feed changes. The server keeps the schedule (the interval, the one-fetch-per-interval rule across servers, the failure threshold) and everything made from the document (state, events, series). When a fetch is due, the server asks the edge over the edge's control channel to make the conditional GET, sending the stored `ETag` and `Last-Modified`; the edge returns the status, the validators and the body, and the server processes them exactly as for a fetch of its own, including a `304`. The edge keeps no schedule of its own. A group is asked member by member until one answers; the members' rules are their own and need not agree.

**Needs the edge upgraded** to the release that added this. An edge of an earlier release does not know the request: the feed then shows "the edge does not support feed fetch (upgrade the edge)" with the reason `edge_unsupported`, counts the fetch as failed, and asks that edge again only every 10 minutes, not every interval. Upgrade every server node before you give a feed a fetcher: a node of an earlier release does not know the setting, would fetch the feed itself (and fail without outbound access), and drops it when it saves the feed.

**The edge decides what it may fetch**, in its own environment, and the server cannot widen any of it:

| Edge setting | Default | Meaning |
|---|---|---|
| `SESHAT_EDGE_FEED_HOSTS`, `SESHAT_EDGE_FEED_HOSTS_FILE` | none: every fetch refused | Hosts the edge fetches feeds from: an exact host name or `*.suffix` (any host under the domain, not the domain itself; at least two labels after the `*.`). Comma separated, or one per line in the file (`#` comments). `none` refuses everything. Only port 443 of an allowed host is fetched (an address with another port is refused with `feed_host_not_allowed`); an address entry may be written with or without brackets (`[2001:db8::1]`). |
| `SESHAT_EDGE_FEED_MAX_BYTES` | 8388608 (8 MiB) | The largest body taken, at most 10 MiB; a larger one is refused, not cut. A feed can ask for less, never for more. |
| `SESHAT_EDGE_FEED_TIMEOUT` | 30 | Seconds one fetch may take, at most 120. A feed's `timeout_seconds` can shorten it, never lengthen it. |
| `SESHAT_EDGE_FEED_ALLOW_PRIVATE` | off | Lets a feed host resolve to a private, loopback, link-local, carrier-grade NAT or similar address. Off: such a name is refused, and a name that resolves to several addresses is refused when any one is. A cloud metadata address is never allowed. |

**The area polygons go through the same edge.** When a feed has a fetcher, the polygon document and the map's `config.json` of its [area proposals](#placing-sites-in-areas-from-coordinates) are fetched by that edge too, with the same request, the same allow-list, size and time ceilings, port rule and certificate checks; the server makes no connection of its own for them. The hosts of both addresses therefore have to be in the edge's `SESHAT_EDGE_FEED_HOSTS` (the polygons and the feed are often on different hosts), and the polygon document has to fit the edge's `SESHAT_EDGE_FEED_MAX_BYTES` (at most 10 MiB; without a fetcher the limit is 16 MiB). When the edge refuses an address, the polygon status shows an error that names the host and the setting, for instance "polygons: the edge refused host maps.example.com ... add it to the edge's feed host list (SESHAT_EDGE_FEED_HOSTS)", and the document that was last good is kept; the fetch is tried again after 15 minutes, or at once with a refresh once the host is added. Saving the polygon settings of a feed with a fetcher checks only that both addresses are `https` URLs without credentials (the edge judges the rest). **Needs the edge upgraded** to the release that added feed fetching, as for the feed itself: an edge of an earlier release answers that it does not support the request, and the polygon status shows "the edge does not support feed fetch (upgrade the edge)"; the server does not fetch the polygons itself instead. A feed with no fetcher is unchanged.

The rules the edge always applies: `GET` only; `https` only, no credentials in the address; the address of every connection is checked when the connection is made, against the address that is then connected to, so a name that answers differently a second time (DNS rebinding) cannot reach a refused address; a redirect is followed only to the same scheme and host, at most three times; no proxy; the validators the server sends are used only if they are short printable ASCII.

**Shown per feed** (`GET /api/feeds`, and in Settings, Status feeds): `fetcher` and `fetcher_name` (who fetches it; empty for the server), `fetched_by` (the edge that answered the last fetch, which for a group is the member), and `last_reason` with `last_error` (the last refusal or failure and why). The reason codes: `feed_fetch_disabled` (the edge allows no feed host), `feed_host_not_allowed`, `feed_https_only`, `feed_address_refused`, `feed_redirect_refused`, `feed_too_large`, `feed_timeout`, `feed_fetch_failed` (connection, certificate or read failed), `edge_unsupported`, `edge_offline` (no control connection to the edge), `edge_not_found`, and the general control codes `limit_exceeded` (the edge is busy) and `invalid_request`. The address rules for the feed's host are the edge's, so saving a feed with a fetcher checks only that the address is an `https` URL without credentials; `POST /api/feeds/test` makes the fetch through the edge and shows its reason.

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

## Placing sites in areas from coordinates

Instead of listing every site of every area by hand, a feed can propose the area of each site from where the site is. Seshat takes the polygons of the areas from the outage map, projects the site's latitude and longitude into the map's own coordinate system, and finds the polygon that holds the point. The answer is a **proposal**: an operator accepts it, per site or all at once, or sets the area another way. A site that the feed's mapping already lists is never changed by a proposal.

### 1. Where the sites are

Settings, Status feeds, "Site coordinates" (the same role area as the feeds): a site name with a latitude and a longitude in decimal degrees (WGS84; NAD83 is treated as the same, see below). By the API:

| Route | What it does |
|---|---|
| `GET /api/sites` | The sites that have coordinates. |
| `PUT /api/sites/{name}` | `{"latitude": 28.5, "longitude": -98.25}`. A site of the same name, whatever the case, is replaced. |
| `DELETE /api/sites/{name}` | Removes the coordinates (a feed's mapping that lists the site is not touched). |
| `POST /api/sites/import` | Many at once: JSON `{"sites": [{"name", "latitude", "longitude"}]}`, or CSV (`Content-Type: text/csv`) with the columns name, latitude, longitude and an optional header line. All or none: one bad row refuses the import and the answer names the rows. At most 20,000 rows and 4 MiB per import, 50,000 sites in all. |

A site name is the one used on devices and in the areas' mapping: at most 64 characters, no control characters and no `/`, compared without regard to case or spaces at the ends. Coordinates are kept by hand or by import; taking them from an inventory connector is not done yet.

### 2. Where the polygons are

Each feed has its own polygon settings, saved by themselves (`PUT /api/feeds/{id}/geo`, or the "Areas from site coordinates" box of the feed):

| Setting | Meaning |
|---|---|
| `areas_url` | The polygon document of the areas (an outage map publishes it as `region.ServArea.json`). https, no credentials, at most 16 MiB. Required. |
| `config_url` | The map's `config.json`, read for `mapSettings.mapSpatialReference`. Optional. |
| `wkid` | The spatial reference outright (an EPSG or ESRI code). It wins over `config.json` and over the polygon document. |
| `id_field` | The attribute of the polygons that holds the area id. Empty: the attribute whose values match the most area ids of the feed's document. |
| `x_offset`, `y_offset` | Added to a projected point, in the unit of the spatial reference, before it is compared with the polygons. Default 0. |

If the feed has a [fetcher](#fetching-through-an-edge), the polygon document and `config.json` are fetched by that edge, not by the server, and their hosts must be in the edge's feed host list. The polygon document is fetched when the settings are saved, every six hours after that (by the server that leads, like the feed itself; a failed fetch is retried after 15 minutes), and on `POST /api/feeds/{id}/geo/refresh`. It is stored, so every server answers the same, and a failed fetch keeps the document that was good. Nothing here runs when an event is received.

What is assumed of the documents, because the outage map format does not publish a specification:

- The polygons are an Esri-style feature set (`features[].geometry.rings`, outer rings clockwise, holes counter-clockwise) or a GeoJSON feature collection (`Polygon` and `MultiPolygon`), in the map's projected coordinates, not degrees. A feature without a polygon is ignored; several features with one id are one area.
- The spatial reference is, in this order: `wkid`, `mapSettings.mapSpatialReference` of `config.json` (a number, a numeric text or an object with `wkid` or `latestWkid`), the reference the polygon document carries.
- Offsets the map applies to its own coordinates are not read from `config.json` (the keys are not known); if the polygons are shifted, give the shift in `x_offset` and `y_offset`.

### 3. The projection

The projections are written out in the server, not taken from a library: Lambert Conformal Conic with two standard parallels and Transverse Mercator on the GRS 1980 ellipsoid (the State Plane Coordinate System zones, UTM on NAD83 and the county and state systems of the EPSG registry), Web Mercator, and plain longitude and latitude. The zones come from the EPSG registry, by their well-known ids: the NAD83 zones in metres (26929 to 26998, 32100 to 32199), the NAD83(HARN), NSRS2007, NAD83(2011) and CORS96 variants in metres and in US survey and international feet (for example 2222 to 2289 and the 3xxx foot zones), and the ESRI 102xxx ids of the registry. Web Mercator is 3857, 102100, 102113 and 900913; plain degrees 4326 and 4269. Units are metres, US survey feet (exactly 1200/3937 m) and international feet (0.3048 m), with the false easting and northing of the zone.

A reference that is not in the table gives **no proposal**: `no proposal: unsupported spatial reference <id>`. Nothing is guessed. No datum shift is applied: a site's latitude and longitude are taken as NAD83, and WGS84 differs from it by a metre or two over the United States, far less than the width of an area.

### 4. Which polygon holds the point

A point is inside a polygon by ray casting; holes are holes, and an area made of several parts (a multipolygon, or several features with one id) holds a point that is in any part. A point on an edge or a vertex (within a micron of it, in the unit of the system) is inside. If more than one area holds the point (on an edge two areas share, or where polygons overlap) the area with the lowest id is proposed and the others are listed as `alternatives`, so the same point always gets the same answer.

### 5. The proposals

`GET /api/feeds/{id}/area-proposals` lists, for every site that has coordinates and for every site of the feed's mapping that has none:

| Field | Meaning |
|---|---|
| `area`, `alternatives` | The proposed area and the other areas that also hold the point. |
| `reason` | `ok`; `no_coordinates` (the site has none); `outside_areas` (no polygon holds the point, or it cannot be projected); `unsupported_reference` (the spatial reference is not known or not supported; `message` names the id). |
| `mapped` | The areas the feed's mapping already lists the site under. |
| `status` | `new` (a proposal for a site the mapping does not list), `same` (the mapping lists it under the proposed area), `differs` (the mapping lists it under another area: the mapping stays), `none` (no proposal). |

The proposals are worked out when they are asked for, from the polygons and the coordinates as they are then: a new polygon document or a changed coordinate shows in the next answer. `POST /api/feeds/{id}/area-proposals/accept` with `{"all": true}` puts every `new` proposal in the feed's mapping (the "Areas and their sites" list); with `{"sites": [{"site": "example-site-a"}, {"site": "example-site-b", "area": "area-7"}]}` it puts the named sites there, and an `area` given is used instead of the proposed one (it must be an area of the feed: an id of the polygons or of the feed's document, else the site is skipped as `unknown_area`; a site that has no coordinates and is not in the mapping is skipped as `unknown_site`). The proposal is worked out again at that moment, a site the mapping lists is skipped (`hand_set`), and the answer lists what was accepted and what was skipped. An accept stops at the bounds of the mapping (500 sites per area, 20,000 pairs) and lists the rest as skipped (`area_full`, `mapping_full`) instead of failing. An accepted site is then part of the mapping like any other, and stays where it is when its coordinates change later; remove it from the mapping to have it proposed again.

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
