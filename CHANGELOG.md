# Changelog

## 0.19.0

Always allow and Always block reach Blocky (BLO-026).

### Fixed

- **Always allow and Always block had no effect** unless you had wired the lists into Blocky by hand: the
  block to paste and Apply now only wrote the lists of the three levels, so `allow_default` and
  `deny_default` were stored and served but never fetched by Blocky.

### Changed

- The block to paste and Apply now also define the list groups `deny_default` and `allow_default`
  and add both to every Restricted client line. Apply now appends them to the lists of your client
  group `default` (append only; nothing is removed or created; your other client lines are never
  changed). When you paste the block yourself, a comment in it says where to add them.
- The names `allow_default` and `deny_default` can no longer be used as standard list groups.
- The setup is shown as waiting (one change) until Blocky has fetched all five lists with the
  current revision, so an upgrade asks for one apply. The Setup check lists the two shared lists too.
- Apply now refuses (nothing is changed) when a standard list group is not defined in the app's
  `denylists` or `allowlists`; such a name, for example the client group `default`, gave a
  Restricted client no block list at all.

## 0.18.0

Hidden clients (BLO-024).

### Added

- **Hidden clients:** a list of exact IPv4/IPv6 addresses (at most 50) in the Settings tab, saved with the
  other options. The Dashboard and the Query log leave these clients out, for example a router that only sends
  online checks; the Dashboard footer says how many are hidden, and the Query log has a "Show hidden clients"
  toggle while any are hidden. Only the card is filtered: the sensors, the counters, the notifications and the
  new-domain requests still include a hidden client, so a hidden device still raises its alerts. The diagnostics
  show the number, never the addresses.

## 0.17.1

Faster dashboard statements (BLO-022).

### Changed

- **Faster Dashboard tab on MariaDB:** the dashboard statements group on short keys
  (the first 45 characters of a client address, 127 of a domain name, 32 of a response type)
  instead of the long text columns, which made the database build slow temporary tables on
  disk, and the per-row sums are gone. Each top list is now one grouped statement that is
  folded in the integration; if it has more than 20000 groups, it falls back to two bounded
  statements: the rank, then the queries per category for the ranked names only. Domain names are cut to 127
  characters for grouping, so the unique-domain count and the top lists treat two names that
  share their first 127 characters as one. The result the card receives is unchanged.

## 0.17.0

Apply now, a tidier Settings tab and timing for the slow dashboard (BLO-021).

### Added

- **Apply now (opt-in):** the switch "Let HA-Blocky change Blocky's configuration"
  (off by default, administrators only, asks before it is turned on) lets the integration
  write its list groups and client lines into the options of the Blocky app through the
  Home Assistant Supervisor, validate them, and restart Blocky. If Blocky does not answer
  again within 90 seconds, the previous options are written back. Only for the Blocky app
  without Custom Config Mode; one run at a time, at least 60 seconds apart. The options pass
  through memory only and are never logged or shown. New commands `ha_blocky/set_auto_apply`
  and `ha_blocky/apply_now` (no entity, no action); the levels answer carries `auto_apply`,
  `apply_available` and `last_apply`. The Setup check shows the last automatic apply.
- **Timing:** every query-log statement and every dashboard round logs one DEBUG line (a
  fixed label, milliseconds, row count; never the statement or its values). The diagnostics
  list the indexes and the estimated row count of the log table (MariaDB).

### Changed

- **Faster Dashboard tab:** a round needs 6 statements instead of 10: the totals per
  category come from the hourly query, and each top list is one statement that ranks and
  counts per category at the same time. Answers stay fresh for 30 seconds (Today, 24 hours) or
  5 minutes (7 and 30 days); for up to an hour an older answer is shown at once, marked
  stale, while one refresh runs in the background, and the card asks again after a few
  seconds (at most 5 times) and redraws. The card shows the last answer of a period (kept in memory only)
  immediately while the new one loads.
- **Settings tab:** the format switch of the block to paste wraps its labels and stacks in a
  narrow card instead of overlapping; Copy block sits with the block it copies; the Setup
  check is the last part of the "Applying changes to Blocky" card.
- `hassio` is an optional dependency (`after_dependencies`); without a Supervisor
  everything works as before and Apply now is not offered.

## 0.16.0

Query log on the narrowest cards and the Telegram blueprint (BLO-020).

### Changed

- **Query log on a narrow card:** each row has a bar at the left edge in the colour
  of its status. Up to 420 px the status badge is hidden, because the bar tells the
  status, and the domain gets the whole second line.
- **Telegram blueprint:** after a button is pressed, the buttons are removed from
  the message, so it is clear that the command was sent and it cannot be sent twice.
  The confirmation says what was sent (Approved, Rejected or Blocked).

## 0.15.0

Visual redesign of the card: more space, less clutter, one look in light and dark
themes (BLO-019).

### Changed

- **One set of spacing, type and corner sizes** across all five tabs, built on the
  Home Assistant theme variables; fewer borders and aligned columns.
- **Query log on a narrow card** (up to 760 px): each row has two lines, the client
  and the time, then the status and the domain at almost full width. The repeat count
  is lighter. On a wide card the domain column takes all the free width.
- **Status badges and action buttons look different everywhere:** a badge is a plain
  tinted label, a button has an outline and a hover state.
- **The heading is always `HA-Blocky`** unless the card configuration sets a title.

### Fixed

- **Settings:** "Saved. The integration is reloading." gave way to a short "Saved."
  once the reload is over.
- **Query log:** after Block or Allow the rows are read again and show the new state
  at once.

## 0.14.0

Query log filters by IP and name, client names in Settings, and Settings save keeps
you on the HA-Blocky panel (BLO-018).

### Added

- **Query log: separate IP and Name filters.** A complete address matches exactly; a
  fragment matches anywhere in the address. The name filter matches the names the card
  shows (manual names and device tracker names), ignoring case.
- **Query log: "Ignore type" toggle** (on by default, remembered per browser, active
  while grouping is on): rows that differ only by query type merge into one row that
  shows the combined types, for example `A, HTTPS`.
- **Dashboard: a click on a Top clients row** opens the Query log filtered to that
  address.
- **Settings > Clients: names are edited in the list.** The list now also shows a
  client that has a manual name but no recent queries.
- **Settings: a warning** while the base list names were never saved, and the Blocky
  block labels its three parts (`blocking.denylists`, `blocking.allowlists`, client
  groups) so it is clear where each part goes.

### Changed

- **Dashboard chart has a fixed number of slots** per view (Today and 24 h: 24, 7 d: 7,
  30 d: 30); a slot without data stays empty.
- **Block / allow** highlights every visible row of the same domain whose client level
  the chosen list affects, and the list picker preselects the list that fits the
  client's level (for a Lockdown client: the Lockdown allow list).
- **New rows fade in** instead of flashing.
- **Renaming a client from a Query log row is removed;** rename in Settings > Clients.
- The WebSocket command `ha_blocky/query_log` takes `ip` and `name` instead of
  `client`.

### Fixed

- **Saving Settings no longer throws the browser to the default dashboard.** The
  sidebar panel now survives a reload of the integration; it is removed only when the
  entry is removed or disabled, or when "show in sidebar" is turned off.


## 0.13.0

Clients with four protection levels replace zones and free lists (BLO-017).

### Breaking changes

- **Zones and free lists are removed.** The options `zones` and `lists`, the list
  names, the exact-only flag and the three zone modes (filter, learning,
  allowlist-only) no longer exist. A client (one IP address) now has one of four
  levels: Unfiltered, Standard, Restricted or Lockdown. Standard is the absence of a
  setting. The migration below converts what can be converted.
- **Four fixed lists** replace the free lists: `allow_default` (Always allow),
  `deny_default` (Always block), `restricted_deny` and `lockdown_allow`. The `list`
  argument of the actions `allow_domain`, `block_domain`, `remove_domain` and
  `get_list` accepts only these names; `get_list` no longer returns `exact_only`.
  `lockdown_allow` refuses wildcard entries when they are added.
- **Entity ids of the per-zone sensors change to per-level sensors:** "Zone X queries
  (24 h)" and "Zone X blocked queries (24 h)" become "Unfiltered/Restricted/Lockdown
  queries (24 h)" and "... blocked queries (24 h)" (none for Standard). The sensor of a
  free list is gone; the four fixed lists have one each. The problem sensor "Zone leak"
  is now "Lockdown leak" (same unique id, so its entity id is kept).
- **Event payloads:** the field `zone` is now `level` (`unfiltered`, `restricted` or
  `lockdown`) in `ha_blocky_new_domain`, `ha_blocky_unexpected_domain` and
  `ha_blocky_new_domains_summary`. The event `ha_blocky_zone_leak` is now
  `ha_blocky_lockdown_leak`. The Telegram blueprint is updated; copy the new version.
  The requests answer, the known-domains answer and the query log rows carry `level`
  instead of `zone` (and no `mode`).
- **Phase becomes "ask".** The service `set_client_phase` (`learning` / `locked`) is
  replaced by `set_client_ask` with a boolean `ask` (on = the old learning phase:
  a blocked new domain becomes a request; off = the old locked phase: only an
  unexpected-domain event). The `clients` part of `get_requests` and of the `requests`
  command is gone. `approve_request` no longer takes `list`: approving always adds the
  domain to `lockdown_allow`; `block_request` always uses `restricted_deny`.
- **Options dialog:** the steps "List addresses for Blocky", "Zones" and "Zone
  configuration for Blocky" are removed. The dialog keeps the database and the clients
  that may download lists; the list addresses are inside the block shown in the card.
- **Notifications are per level:** Restricted defaults to Off, Lockdown to Each. Off
  fires no new-domain, unexpected-domain or summary event for that level; leaks are
  always reported.

### Added

- **Protection part of the Settings tab** of the card: the clients seen in the query log
  with a level dropdown and, for Lockdown, "Ask me about new domains"; notifications Off
  or Each; the Standard list groups; the Rules (view, add and remove the entries of the
  four lists); "Applying changes to Blocky" with a "N changes waiting" banner, the block to
  paste, a copy button and "Check now"; and a read-only setup check. Every control has a
  short plain-words hint.
- **The block for Blocky**, rendered on the server from validated data only, in the
  format of the Blocky app (robocopklaus 5.3.0) and in plain Blocky YAML. It defines the
  groups `restricted`, `lockdown` and `unfiltered` and one client line per client that is
  not at Standard, and it says to add the entries, not to replace the whole option.
- **Applied marker.** Every list address in the block ends with `?r=<rev>` (the first 8
  hex characters of the SHA-256 of the base groups and the sorted client lines). The list
  endpoint serves the same body whatever `r` is, records `(list, rev, time)` in memory only
  for a valid `r` (exactly 8 lower-case hex characters) on an entitled request, and the
  status is "applied" when Blocky fetched every list with the current rev. Not yet verified
  live: that Blocky fetches the lists again after a restart and keeps the query string.
- **Option `base_groups`:** the ordered list of Blocky list groups that make up the
  Standard level (1 to 16 names, default `default`). A Restricted client line is
  `base_groups` plus `restricted`. Editable in the card; changing it changes the rev.
- **Level comparison, use cases and the steps of applying a change** in the README and in
  the Help tab; a FAQ entry about waiting changes.
- Administrator-only commands for the card: `ha_blocky/levels`, `set_client_level`,
  `set_base_groups`, `set_notify`, `get_block`, `rules`, `rules_add`, `rules_remove`.
  Client addresses are normalised IP addresses, levels and list names come from fixed
  sets, and at most 64 clients can have a level.
- A translation test now also fails on a translation text that nothing uses.

### Changed

- **One-time migration** (entry version 1.1 to 1.2, runs when the entry loads): a zone
  whose networks are all single hosts becomes one client per host, learning to Restricted
  and allowlist-only to Lockdown (a locked client gets "ask" off, a learning one "ask" on);
  the stored per-client state, with its known domains, is kept under the same address.
  `lockdown_allow` receives a copy of the entries of the allow lists linked to the migrated
  allowlist-only zones (the originals stay); `restricted_deny` starts empty. If a learning
  zone was migrated, the Restricted notification is set to Each, which keeps the old
  behaviour. Zones with a wider network, filter zones and malformed zones are dropped, with
  one log line that carries only a count and reason codes. The old options and the registry
  entries of the zone sensors and the free list sensors are removed.
- The query log card shows a client's level instead of its zone; the Requests tab no longer
  has the phase table.

## 0.12.1

### Fixed

- The card showed "Configuration error" on a cold page load (empty cache, a private
  window, a phone). `ha-blocky-card.js` defined its elements as soon as it ran, which
  can be before Home Assistant's own app has installed its scoped custom-element
  registry; an element defined earlier is invisible to `customElements.get()` and
  `whenDefined()` afterwards, so the dashboard treated the card as missing. The card
  and the overview card are now defined only once Home Assistant has defined its
  `home-assistant` element.

## 0.12.0

### Added

- **Dashboard toolbar** (BLO-016): the blocking switch, a "Pause for" select (the
  integration's pause options), two icon buttons that press the existing "Refresh
  lists" and "Flush cache" button entities, and the period buttons are one compact
  toolbar that wraps on narrow screens. Turning the switch off pauses for the chosen
  length (through the existing pause select entity) and the hint under it follows the
  choice. A control whose entity is missing or unavailable is hidden or disabled.
- Legend entries of the chart explain their kind (Resolved, Cached, Local, Blocked,
  Other) on hover and on keyboard focus.
- The read-only command `ha_blocky/config` also names the pause select and the two
  button entities of each instance. No new service, command or endpoint.

### Fixed

- The card sometimes showed a "Configuration error" after a page reload. Home
  Assistant shows an error card when a custom element is not defined within about two
  seconds, and the card was defined only after its whole module graph had loaded.
  `ha-blocky-card.js` is now a small entry file without imports that defines the
  card and the overview card at once and loads the views on demand (with a loading
  note); `setConfig`, `hass`, `getCardSize` and `connectedCallback` no longer throw,
  whatever the order of the calls.
- Times follow the time format and language of the Home Assistant profile (12-hour,
  24-hour, language or system) in the chart axis, the query log, the popovers and the
  tooltips, through one helper; an unusual profile no longer breaks the dashboard.

### Changed

- Query log: "Group repeats" is now "Grouping"; the status is a badge in the colour
  of its kind; Live and Refresh are icon buttons.
- Requests: the known domains of each client are a native collapsible row (arrow,
  name, zone and address, count) instead of a button on the right.
- Settings: the groups are cards in a two-column grid (one column on a phone), inputs
  have a sensible width, and the colour pickers are one clean swatch each. What is
  saved and how is unchanged.
- The "?" buttons of the dashboard sections are a help icon.
- Long domains, client names, zones and addresses are cut with an ellipsis in all tabs
  and keep their full text as the tooltip; toolbars wrap instead of squeezing.

## 0.11.0

### Added

- **Settings tab** (BLO-015) in the card and the sidebar panel.
  - Display preferences, kept by Home Assistant (one store, no reload): the colour
    of each kind of query (`#rrggbb`, validated on the server and again in the card)
    and the default number of rows of the dashboard top lists. A choice made on the
    dashboard in a browser still wins in that browser. The colours reach the card
    and the overview card through one style element whose text is composed only
    from fixed property names and validated colours.
  - Operational options, moved here from Configure (saving reloads the
    integration): the three update intervals, "Report existing history as new",
    "Show in sidebar" and the names of the allow lists, deny lists and lists
    without wildcards. They use the same bounds and checks as before, now in one
    place (`settings.py`).
- WebSocket commands `ha_blocky/settings` (read) and `ha_blocky/set_settings`
  (partial update), administrators only. The write takes only the whitelisted keys,
  validates everything before writing anything and names the refused field and a
  stable code without repeating the value. Both are internal to the card.
- **Live mode** in the Query log tab: reads the first page every 3 seconds, only
  while the page is visible, for at most 10 minutes, and stops when you leave the
  tab. New rows light up. No new server command.
- **Help tab**: a quick start, a short FAQ and three well-known blocklist sources
  (StevenBlack hosts, HaGeZi Pro, OISD big) as plain text with a copy button. They
  are never links and never fetched.

### Fixed

- The sidebar panel is removed only if this integration registered it. A dashboard
  with the URL path `ha-blocky` is no longer taken out of the sidebar, and replaced
  by the HA-Blocky panel, when the integration reloads (for example after saving
  settings).
- Saving a setting to the value it already has (including a default that was never
  written, such as "Show in sidebar" on) no longer changes the options or reloads
  the integration.
- After an update a browser could keep old copies of the card's other JavaScript
  files and fail to load the card ("does not provide an export named ...") until a
  hard refresh. The files are now served under `/ha_blocky/<token>/`, where the
  token is a digest of their contents, so every update (or reinstall) gets new
  addresses for all of them; they are served with cache headers. The old address
  `/ha_blocky/ha-blocky-card.js` no longer exists; the card is registered for
  dashboards automatically.

### Changed

- The Configure menu keeps the database, the clients that may download lists (the
  step "Manual lists" is now "Clients that may download lists"), the list
  addresses and the zones. Update intervals, new-domain requests, the sidebar panel
  and the list names are in the Settings tab.

### Security

- `ha_blocky/set_settings` is the only new write path. It cannot change the
  connection, the database, the list networks or the zones; a colour is exactly
  `#rrggbb` (lower-cased) and nothing else is stored or written into a style sheet.

## 0.10.0

### Added

- **Dashboard tab** (BLO-014): the card (and the sidebar panel) opens on a new
  first tab, "Dashboard", before Query log and Requests. It has:
  - a large blocking switch with a status pill ("Blocking active" / "Blocking
    paused"); it turns the integration's blocking switch on or off, which pauses
    blocking for the usual few minutes (no new pause buttons);
  - a joined button group for the period (Today, 24 h, 7 d, 30 d), remembered by
    the browser;
  - tiles for total queries (with unique domains), blocked (share of all),
    cached (cache rate: cached divided by cached plus resolved) and average
    latency;
  - a stacked bar chart of queries over time (hourly for Today and 24 h, daily
    for 7 d and 30 d, in local time) with a legend and a popover per bar;
  - top clients, top domains and top blocked domains (5, 10 or 20 rows, also
    remembered) with a thin bar split by category and a popover with the counts
    and shares per category, the time last seen and, for blocked domains, the most
    frequent block reason;
  - a short hint and a "?" info panel for every section, and a footer with the
    integration version and the time of the last update;
  - reloading every 60 seconds (`auto_refresh` sets it, 0 turns it off) while the
    tab is shown, the page is visible and the dashboard is not being edited.
- WebSocket command `ha_blocky/dashboard` (administrators only, read-only):
  `period` (`today`, `24h`, `7d`, `30d`) and `rows` (5, 10, 20). The database
  does the counting (GROUP BY within the time window; no log rows are read). One
  answer per entry, period and rows is reused for 30 seconds, so several open
  cards cost one database round. Without a database it answers with the state
  `no_database`. The command is internal to the card.
- The answer of `ha_blocky/config` names the blocking switch entity of each entry
  (`blocking_entity`).
- Colours of the query kinds are the custom properties `--hb-color-resolved`,
  `--hb-color-cached`, `--hb-color-local`, `--hb-color-blocked` and
  `--hb-color-other`; every tile, bar, legend and badge uses them.

### Changed

- The tabs show an icon and a title; a narrow card shows the icons only.
- Allow, Approve, Block, Reject and Dismiss are coloured by what they do (green
  lets something through, red keeps it out or removes it), in the query log, the
  Requests tab, the known domains and the overview card.
- The row an action was done on lights up for about a second and fades out (no
  animation with "reduce motion").
- On a phone (360 px) nothing overflows sideways on any tab: the requests and the
  known domains take several lines per entry in a narrow card.
- The card is listed as "HA-Blocky" in the card picker.

### Security

- The dashboard command is administrators only and takes only enumerated values.
  All statements are SQLAlchemy Core with bound parameters; every text read from
  the log (names, block reasons) is cleaned and cut before it leaves the server and
  is shown with `textContent` only. The card builds charts with SVG elements and
  numeric attributes; the only inline style is the position of the popover (two
  numbers).

## 0.9.0

### Added

- **Overview card** (BLO-012): `custom:ha-blocky-overview-card` shows the top
  domains, top blocked domains and top clients of the last 24 hours with their
  counts, and the requests waiting for a decision, with icon actions (Block on a
  top domain, Allow on a top blocked domain, Approve/Reject or Block/Dismiss on a
  request). Clients are named and renamed as in the query log. It replaces the
  markdown tables over the top-list sensors. It reloads every 60 seconds
  (`auto_refresh`, 0 turns it off) and after each action.
- **Known domains** in the Requests tab: every tracked client has a collapsible
  list of its known domains, loaded when expanded, newest first (up to 200). A
  client of a learning zone gets a Block icon per domain (first deny list of its
  zone). The list of a client of an allowlist-only zone is read-only.
- Query log: "Group repeats" (on by default, not remembered) merges rows of the
  loaded pages with the same client, domain, type and status into one line with
  `×N` and the latest time.
- WebSocket commands `ha_blocky/overview`, `ha_blocky/known_domains` and
  `ha_blocky/block_known` (administrators only). They are internal to the cards.
  The answer of `ha_blocky/requests` has a new `tracked` list.
- README: dashboard snippets for the overview card and for a chart period
  switcher (the `select-options` tile feature is not verified on 2026.10.4; a
  button-card fallback is given).

### Changed

- Allow and Block in the query log are icon buttons (`ha-icon`, keyboard
  focusable, with a hover text) and a row offers one action: Block on an answered
  or cached row, Allow on a blocked row.
- In a narrow card (about 560 px or less) a log entry takes two lines: client and
  domain, then time, status icon and the action icon; Type and ms are hidden.

### Security

- The new commands check their input strictly: a client must be an IP address,
  a domain one exact name (no wildcard), both in canonical form, and
  `block_known` only acts on a tracked client of a learning zone and a domain
  that client already knows. Answers name no log data in errors.
- Icon names come from two fixed tables in the card; no icon, label or hover text
  is taken from data. Values from the server are still shown with `textContent`.

## 0.8.0

### Added

- **Client names** (BLO-011): a client is shown by name. Order: a name you typed
  (click the client in the card; Enter saves, Escape cancels, empty clears;
  stored by Home Assistant, up to 512, keyed by IP address), then the friendly
  name of a `device_tracker` whose `ip` attribute is the address, then none.
  `client_name` is added next to the client in the query log and requests
  answers, in the `get_requests` action answer and in the events
  `ha_blocky_new_domain`, `ha_blocky_unexpected_domain`, `ha_blocky_zone_leak`
  and `ha_blocky_new_domains_summary`.
- **Sidebar panel**: an administrator-only HA-Blocky panel with the card full
  width. Option "Show in sidebar" (on by default).
- WebSocket command `ha_blocky/set_client_name` (administrators only), used by
  the card. It is internal to the card.
- Diagnostics show how long the last new-domain baseline query took.

### Changed

- The card no longer looks at device trackers in the browser; names come from
  the server. The card is split into several JavaScript files served from
  `/ha_blocky/` (the card address `/ha_blocky/ha-blocky-card.js` is unchanged).
- The client cell shows the name (or the address) first, and the zone and the
  address smaller below.

### Security

- Names, from a person or from a device tracker, are checked: stripped, 1 to 64
  characters, no control, format, private-use or unassigned characters, no line
  or paragraph separators. A bad name is refused (typed) or ignored (tracker).
  Names are shown with `textContent` only and are never written to diagnostics
  or logs.

## 0.7.0

### Added

- **New-domain tracking** (BLO-010): the clients of `learning` and
  `allowlist_only` zones are watched through the query log. A new domain fires
  `ha_blocky_new_domain` and creates a request (24 hours, single use) that you
  approve, reject or block. Locked clients of an allowlist-only zone fire
  `ha_blocky_unexpected_domain`; answers for domains on none of a zone's allow
  lists fire `ha_blocky_zone_leak` and drive a problem sensor. Per client at
  most 5 events per 10 minutes, then one `ha_blocky_new_domains_summary`.
  - Actions: `approve_request`, `reject_request`, `block_request`,
    `get_requests`, `set_client_phase`.
  - A pending-requests sensor and a zone leak sensor.
  - Option "Report existing history as new"; by default a new client of a
    learning zone starts with its last 7 days taken as known.
  - A Requests tab in the query log card, with client phases and device names.
  - Example Telegram blueprint in `blueprints/automation/ha_blocky/`.

### Security

- Names read from the log are validated, client addresses must be IP addresses,
  all state is capped and validated again on load, and diagnostics show counts
  only.

## 0.6.0

### Added

- **Zones**: named groups of client addresses or networks, defined under
  Configure → Zones. Each zone has a mode (`filter`, `learning` or
  `allowlist_only`) and linked manual lists. A zone is only a record used to
  tell which policy applies to a client seen in the query log; the
  integration never changes Blocky's configuration.
  - Up to 16 zones with up to 8 networks each. Zones must not overlap,
    because Blocky merges the groups of every match, which would silently
    switch an allowlist-only group off.
  - An `allowlist_only` zone needs at least one linked list, and only allow
    lists marked "exact domains only" are accepted.
  - A manual list that a zone uses cannot be removed or changed in a way
    that breaks the zone.
- **Blocky configuration for zones**: a ready fragment (`denylists`,
  `allowlists`, `clientGroupsBlock`) to copy into the Blocky configuration.
- Two sensors per zone: queries and blocked queries in the last 24 hours.
- The query log card shows the zone of each client.

### Security

- Zone networks never appear in diagnostics, logs or the card's
  configuration data.
- Stored zones are validated again on every read; an invalid one is ignored.

## 0.5.0

### Added

- **Query log card** (`custom:ha-blocky-card`). The integration registers it
  itself; add it from the dashboard card picker as "HA-Blocky query log".
  - Search by domain and by client address, filter by status and period.
  - Click a column header to sort the loaded rows; "Load more" fetches the
    next page.
  - **Allow** and **Block** buttons on each row add the domain to one of the
    manual lists.
  - Options: `title`, `entry_id`, `page_size` (10 to 200, default 50) and
    `auto_refresh` in seconds (off by default, at least 10).
  - English and Ukrainian texts.
- Running totals by kind of answer: **Resolved queries**, **Cached
  queries**, **Locally answered queries** and **Other queries**, next to
  the existing **Blocked queries**. Every query is counted in exactly one
  of the five, so they can be stacked in one bar per period.

### Security

- The card and its two WebSocket commands are for administrators only.
- Values from the log are always shown as plain text and never interpreted
  as markup. The card loads nothing from outside Home Assistant.
- The domain search is literal: `%` and `_` match themselves.

## 0.4.0

### Added

- Manual allow and deny lists, managed from Home Assistant and downloaded by
  Blocky:
  - Define any number of named lists in **Configure → Manual lists**. A list
    can be marked as accepting only exact domain names, without wildcards.
  - Actions `ha_blocky.allow_domain`, `ha_blocky.block_domain`,
    `ha_blocky.remove_domain` and `ha_blocky.get_list`. Blocky is asked to
    reload its lists once, shortly after the last change.
  - **Configure → List addresses for Blocky** shows the address of each list
    to add as a source in Blocky's configuration.
  - A sensor per list with the number of entries.
  - The `ha_blocky_list_changed` event records every change together with
    the user who made it.
- Update intervals in **Configure → Update intervals**: blocking status,
  query counters and top lists.

### Changed

- The **Configure** dialog is now a menu.

### Security

- Lists are served from the integration's only endpoint without a Home
  Assistant login, because Blocky cannot log in. Access needs a 256-bit token
  in the address and a client inside the configured networks; by default only
  Home Assistant apps (add-ons) qualify. The token can be replaced with
  `ha_blocky.rotate_list_token`.
- List entries are limited to domain names and an optional leading `*.`.
  Blocky's regular expressions and entries broader than a domain are refused.
- All list actions are restricted to administrators.

## 0.3.0

### Added

- Optional query log database. In the integration's **Configure** dialog,
  connect to the MySQL or MariaDB database Blocky writes its query log to.
  The account must be read-only: an account that can change data is refused.
- Statistics sensors, available once the database is connected:
  - **Queries** and **Blocked queries**: running totals that work with
    Home Assistant's long-term statistics.
  - For the last 24 hours: **Queries**, **Blocked queries**, **Blocked share**,
    **Clients** and **Average response time**.
  - **Top domains**, **Top blocked domains** and **Top clients**, with the ten
    most frequent entries as attributes. The lists are not written to the
    recorder.
- **Query log database** binary sensor showing whether the database answers.
- Diagnostics download, with addresses, credentials, domain names and client
  addresses left out.

### Notes

- A database outage only affects the statistics sensors. Controlling Blocky
  keeps working.
- The running totals start at zero when the database is first connected; the
  existing log is not added to them.

## 0.2.0

### Added

- A device with six entities:
  - **Blocking** switch. Turning it off pauses blocking for 5 minutes; it never
    disables blocking indefinitely.
  - **Pause blocking** select. Choosing a duration (5, 15 or 30 minutes, 1, 2 or
    4 hours) pauses blocking for that long right away; choosing "Not paused"
    resumes it.
  - **Blocking resumes at** sensor.
  - **Connection** binary sensor, which stays available while Blocky is down so
    an outage is visible.
  - **Refresh lists** and **Flush cache** buttons.
- The `ha_blocky.disable_blocking` action for automations, with a mandatory
  duration (up to 24 hours) and optional groups. Administrators only.
- The `ha_blocky_blocking_disabled_externally` event, fired when blocking is
  disabled or reduced by something other than this integration.

## 0.1.0

### Added

- Set up the integration from the Home Assistant UI by entering the Blocky API
  URL. The connection is verified before the entry is created, and the same
  Blocky instance cannot be added twice.
- English and Ukrainian translations.

This release only connects to Blocky. It does not provide entities or actions
yet.
