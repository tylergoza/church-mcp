# App contracts: the per-person read API

## 1. Purpose and status

The church MCP server is read-only. Each of its tools calls one church app's
`GET /api/v1/me/...` endpoint as the signed-in person, using a delegated
token from User Management (UM). This document is the contract those apps
implement; it is phase 3 of `../.claude/plans/mcp-server.md`.

These endpoints are built in all five apps. The paths, query parameters and
JSON field names below are what the Go code in `internal/tools/*.go` sends
and reads, and what the apps' own code sends (where the two differ, the apps'
code is the truth and this document says so). The field tables are generated
from the meta repo's `scheme/data/contracts` (`scheme/mv gen`) and checked
against the calls by `scheme/mv contracts`; change the data there, not the
tables here. Fields the tools do not read may be
added freely; the server ignores them. Endpoints are GET only.

| App | MCP app id | UM audience (client ID) | Tools file |
|-----|-----------|-------------------------|------------|
| Church calendar | `calendar` | `calendar` | `internal/tools/calendar.go` |
| Member directory | `directory` | `directory` | `internal/tools/directory.go` |
| Event planner | `events` | `events` | `internal/tools/events.go` |
| Maintenance tracker | `tracker` | `tracker` | `internal/tools/tracker.go` |
| Production planner | `production` | `planner` | `internal/tools/production.go` |

## 2. Common rules for every app

### Auth

Every request carries `Authorization: Bearer umd_...`, a delegated token
issued by UM for this app's audience.

The app verifies it by calling UM:

    GET {um}/api/v1/token
    Authorization: Basic base64(<app's own UM client ID>:<client secret>)
    X-Token: umd_...

UM answers 200 with

    {"user":{"sub":"...","username":"...","name":"...","email":"...","role":"...","user_admin":false},"via":"mcp"}

Any failure is 401 `{"error":"invalid_token"}`. The app may cache a good
answer for at most 60 seconds, keyed by a hash of the token (never the token
itself). Do not cache failures.

`role` is the person's role in THIS app. The app must apply exactly the same
visibility rules as its web pages do for that user: an AI tool must never
show a person more than they would see by signing in. When in doubt, show
less.

In UM, the app must list `mcp` under "Accepts tokens from". Otherwise UM
refuses to delegate (403 `not_accepted`) and the MCP server reports that the
app is not switched on for AI tools.

### Status codes

These are interpreted by `internal/apps/apps.go`:

| Status | Meaning to the MCP server |
|--------|---------------------------|
| 200 | Success; body is the JSON below. |
| 400 + JSON error | Bad parameter; the message is shown to the model. |
| 401 | Token bad or expired. The MCP server fetches a new `umd_` token once and retries. Return 401 ONLY for bad or expired tokens. |
| 403 | The person's role in the app does not allow this. |
| 404 + JSON error body | Not found, or not visible to this person. Do not reveal which. |
| 404 without a JSON error body | "The endpoint is not built yet / API is off". |
| 5xx, network error, unreadable body | App unreachable. |
| other 4xx | Shown as "the app turned that down" if a message exists. |

Error bodies: `apps.go` accepts both of these, so use either (the directory's
`/me` gate sends only `{"error":"message"}`, never a `code`):

    {"error":"message","code":"not_found"}
    {"error":{"code":"not_found","message":"message"}}

An error needs a non-empty `error` message or `code`, or a 404 is taken as
"not built". Note the existing calendar and event planner catch-all
(`/api/` answers JSON 404 "no such endpoint") would read as "not found", not
"not built"; the `/me/` routes must be registered explicitly, and the
catch-all is fine as is.

### Rules settled by the calendar pilot (2026-11-14)

The calendar (`../calendar`, branch `mcp-me-api`) is the reference
implementation. Copy `internal/umtoken/` and `internal/server/me_auth.go`
from it; the reuse steps are in the header of `me_auth.go`.

- UM unreachable, or UM rejecting the app's own client credentials: 503
  with `Retry-After`, never 401 (401 makes the MCP server fetch a new token).
- Only tokens whose `via` is `mcp` or `website` are accepted; any other
  `via` gets 403.
- Lists stop at 100; `?limit=` is honoured up to 100 (the calendar's
  `/me/bookings` ignores it and is always capped at 100).
- Answers send `Cache-Control: private, no-store`, no cookies, no CORS
  (CORS comes with the members site).
- Extra fields are fine where the shapes below can't say something
  (the calendar adds `type` on `/me/bookings` and `whole` on `/me/rooms`).
- With UM not connected, every `/me` path is a plain-text 404 ("not built").

### Formats

- Dates are `YYYY-MM-DD`; times are `HH:MM`, 24 hour. Both are church local
  time with no zone (each app uses its `TZ` env, `America/Chicago`).
- A missing optional field is omitted or an empty string. A blank time means
  all day. `ends_on` omitted or equal to `starts_on` means a single day.
- Lists are always JSON arrays, `[]` when empty, never `null`, and in an
  object under the key named below.
- Keep lists bounded: honor `limit` where given, otherwise cap at 100 items.
  The tools show only the first 40 and say how many more there were.
- Ids are integers, stable, and usable in the matching detail path.
- Date-range endpoints take `from` and `to` (both inclusive); the tools
  never ask for more than 400 days.

### Read-only and privacy

GET only; no side effects (do not mark anything read, touch last-seen, and so
on). Do not log response bodies or tokens. Send `Cache-Control: private,
no-store`.

### Health

Each app's `/healthz` returns `ok` (200, plain text). The Connections page
Test button uses it.

## 3. Apps

### 3.1 Church calendar (`calendar`)

Reuses the shape of the existing `GET /api/v1/events` (`api.go`), but as the
signed-in person rather than a read token, so visibility follows the person.

| Method | Path | Query | Tool |
|--------|------|-------|------|
| GET | `/api/v1/me/calendar` | `from`, `to` (dates, required in practice; the tool always sends them), `room` (optional room name), `limit` | `calendar_events` |
| GET | `/api/v1/me/calendar/{id}` | none | `calendar_event` |
| GET | `/api/v1/me/rooms` | none | `calendar_rooms` |
| GET | `/api/v1/me/availability` | `from`, `to`, `rooms` (optional, comma-separated room names; default all bookable rooms), `limit` | `calendar_availability` |
| GET | `/api/v1/me/bookings` | none (`limit` is ignored; always capped at 100) | `calendar_my_bookings` |

`GET /api/v1/me/calendar?from=2026-11-16&to=2026-11-30`

    {"events":[
      {"id":42,"busy":false,"source":"calendar","title":"Choir practice",
       "kind":"event","status":"confirmed","description":"",
       "starts_on":"2026-11-18","start_time":"19:00",
       "ends_on":"2026-11-18","end_time":"20:30",
       "rooms":["Sanctuary"],"public":true,"url":"https://..."},
      {"id":43,"busy":true,"starts_on":"2026-11-19","start_time":"09:00",
       "ends_on":"2026-11-19","end_time":"12:00","rooms":["Fellowship Hall"]}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/calendar** (query: `from`, `to`, `room`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `events` | list of object |  |
| `events[].id` | int | omitted when empty; omitted when busy |
| `events[].busy` | bool |  |
| `events[].source` | string | omitted when empty; omitted when busy |
| `events[].title` | string | omitted when empty |
| `events[].kind` | string | omitted when empty |
| `events[].status` | string | omitted when empty |
| `events[].starts_on` | date |  |
| `events[].start_time` | time | empty string = all day |
| `events[].ends_on` | date | empty string = same day |
| `events[].end_time` | time |  |
| `events[].rooms` | list of string | room names; [] when none, never null |
| `events[].description` | string | omitted when empty |
| `events[].public` | bool | true when visibility is public; false for busy blocks too |
| `events[].url` | string | omitted when empty; calendar page for the booking; omitted when busy |
| `events[].equipment` | list of object | omitted when empty; only /api/v1/events*, never on /me (meEventJSON sets nil); omitted when busy |
| `events[].equipment[].name` | string |  |
| `events[].equipment[].tracker_product_id` | int | omitted when empty |
| `events[].equipment[].quantity` | int |  |
| `events[].equipment[].note` | string |  |
| `events[].equipment[].short` | int | how many more asked than exist at the same time; 0 for services |
| `events[].signup` | object | omitted when empty; can be null; key absent when there's no sign-up link; never null |
| `events[].signup.label` | string |  |
| `events[].signup.url` | string |  |
| `events[].signup.state` | string | open \| full \| closed |
| `events[].signup.closes_at` | string | local time like 2026-11-01T23:59, or empty |
<!-- end generated: calendar GET /api/v1/me/calendar -->

Fields read: `id`, `busy`, `title`, `status`, `starts_on`, `start_time`,
`ends_on`, `end_time`, `rooms`. `status` is `confirmed` (the default when
omitted), `pending` or another status the web UI shows; anything other than
`confirmed` is shown to the model in parentheses.

`GET /api/v1/me/calendar/{id}` returns ONE event object, not wrapped, with
the same fields plus the detail fields the tool reads: `kind`, `source`
(which app it came from), `description`, `public` (false = private, members
only), `url`, and `signup` (the key is omitted when there is none, never null; otherwise
`{"label":"Fall dinner","url":"https://...","state":"open","closes_at":"2026-11-10T23:59"}`).
`state` is `open`, `full` or `closed`; `closes_at` is local `YYYY-MM-DDTHH:MM` or `""`,
not a bare date.

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/calendar/{id}** returns:

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | omitted when empty; omitted when busy |
| `busy` | bool |  |
| `source` | string | omitted when empty; omitted when busy |
| `title` | string | omitted when empty |
| `kind` | string | omitted when empty |
| `status` | string | omitted when empty |
| `starts_on` | date |  |
| `start_time` | time | empty string = all day |
| `ends_on` | date | empty string = same day |
| `end_time` | time |  |
| `rooms` | list of string | room names; [] when none, never null |
| `description` | string | omitted when empty |
| `public` | bool | true when visibility is public; false for busy blocks too |
| `url` | string | omitted when empty; calendar page for the booking; omitted when busy |
| `equipment` | list of object | omitted when empty; only /api/v1/events*, never on /me (meEventJSON sets nil); omitted when busy |
| `equipment[].name` | string |  |
| `equipment[].tracker_product_id` | int | omitted when empty |
| `equipment[].quantity` | int |  |
| `equipment[].note` | string |  |
| `equipment[].short` | int | how many more asked than exist at the same time; 0 for services |
| `signup` | object | omitted when empty; can be null; key absent when there's no sign-up link; never null |
| `signup.label` | string |  |
| `signup.url` | string |  |
| `signup.state` | string | open \| full \| closed |
| `signup.closes_at` | string | local time like 2026-11-01T23:59, or empty |
<!-- end generated: calendar GET /api/v1/me/calendar/{id} -->

Visibility: events are shown as the person may see them on the calendar web
pages. Private and pending ones are included for members. An event that is
locked to this person (the web pages show only "busy") comes back with
`"busy":true`, no `title`, `description`, `kind`, `source`, `url` or `signup`,
and keeps only the time and rooms. `GET /api/v1/me/calendar/{id}` for a busy
or invisible event: 404 with a JSON error (not the busy shape).

`GET /api/v1/me/rooms`

    {"buildings":[
      {"name":"Main Building","rooms":[
        {"name":"Sanctuary","capacity":250},
        {"name":"Fellowship Hall","capacity":120}]},
      {"name":"Pavilion","rooms":[]}]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/rooms** returns:

| Field | Type | Notes |
|-------|------|-------|
| `buildings` | list of object |  |
| `buildings[].name` | string |  |
| `buildings[].capacity` | int | omitted when empty |
| `buildings[].rooms` | list of object | [] means bookable as a whole |
| `buildings[].rooms[].name` | string |  |
| `buildings[].rooms[].capacity` | int | omitted when empty |
| `buildings[].rooms[].whole` | bool | omitted when empty; extra vs contract: the building itself, listed first |
<!-- end generated: calendar GET /api/v1/me/rooms -->

`capacity` 0 or omitted means unknown. A building with `rooms: []` is shown
as bookable as a whole. List only what can be booked (the calendar's
bookable places).

`GET /api/v1/me/availability?from=2026-11-16&to=2026-11-16&rooms=Sanctuary,Fellowship%20Hall`

    {"busy":[
      {"starts_on":"2026-11-16","start_time":"09:00","ends_on":"2026-11-16",
       "end_time":"11:00","rooms":["Sanctuary"],"status":"confirmed"}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/availability** (query: `from`, `to`, `rooms`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `busy` | list of object |  |
| `busy[].starts_on` | date |  |
| `busy[].start_time` | time |  |
| `busy[].ends_on` | date |  |
| `busy[].end_time` | time |  |
| `busy[].rooms` | list of string |  |
| `busy[].status` | string | no id/title/busy keys, unlike calendar-block |
<!-- end generated: calendar GET /api/v1/me/availability -->

Busy times only, with no event titles or details, whatever the person's
role. Include pending blocks with `status` `pending`. Anything not listed is
free. An unknown room name is a 400 JSON error.

`GET /api/v1/me/bookings`

    {"bookings":[
      {"id":42,"title":"Youth lock-in","status":"pending",
       "starts_on":"2026-12-05","start_time":"18:00",
       "ends_on":"2026-12-06","end_time":"08:00",
       "rooms":["Fellowship Hall"],"can_change":true,"taken_over":false,"type":"request"}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/bookings** (query: `limit (ignored: always capped 100)`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `bookings` | list of object | capped at 100 |
| `bookings[].id` | int | meaning depends on type |
| `bookings[].type` | string | request \| booking; extra vs contract |
| `bookings[].title` | string |  |
| `bookings[].status` | string | for approved requests, the linked booking status |
| `bookings[].starts_on` | date |  |
| `bookings[].start_time` | time |  |
| `bookings[].ends_on` | date |  |
| `bookings[].end_time` | time |  |
| `bookings[].rooms` | list of string |  |
| `bookings[].can_change` | bool | always false for type booking |
| `bookings[].taken_over` | bool | always false for type booking |
<!-- end generated: calendar GET /api/v1/me/bookings -->

Only bookings and requests made by this person, upcoming first, at most 100.
`type` is `request` or `booking`; for a `booking`, `can_change` and `taken_over`
are always false.
`taken_over` is true when a planner (event planner or production planner)
took the booking over. `can_change` is read by the model's future write
tools and is currently only parsed, not shown.

### 3.2 Member directory (`directory`)

Reuses the directory's existing person and household JSON where there is
one; the difference is that every field has passed through the directory's
`Visible()` check for the viewer. A field the viewer may not see is OMITTED
(not blank-but-present, and never a placeholder). The tools never guess at
omitted fields.

| Method | Path | Query | Tool |
|--------|------|-------|------|
| GET | `/api/v1/me` | none | `directory_household` (when no id is given) |
| GET | `/api/v1/me/people` | `q` (part of first, last or goes-by name), `limit` (the tool sends 41) | `directory_search` |
| GET | `/api/v1/me/people/{id}` | none | `directory_person` |
| GET | `/api/v1/me/households/{id}` | none | `directory_household` |

`GET /api/v1/me` is the caller's own entry. The tool reads only the
`households` array, whose items each need `id`. The directory returns the
caller's households (empty array if they are not in the directory yet; still
200). It also sends `app_role` (the login's role in the directory) and, on
each household ref, `can_edit`. `id` is omitted when the login has no visible
profile, and `name` then falls back to the login's name.

    {"id":7,"name":"Pat Smith","app_role":"editor",
     "households":[{"id":3,"name":"Smith","role":"head","can_edit":true}]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me** returns:

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | omitted when empty; own person id; absent when the login has no visible profile |
| `name` | string | falls back to the login's name when there is no profile |
| `app_role` | string | the login's role in the directory |
| `households` | list of object | always an array, empty when none |
| `households[].id` | int |  |
| `households[].name` | string |  |
| `households[].role` | string | omitted when empty; head / adult / child |
| `households[].can_edit` | bool | omitted when empty; can be null; only on GET /api/v1/me |
<!-- end generated: directory GET /api/v1/me -->

`GET /api/v1/me/people?q=smith&limit=41`

    {"people":[
      {"id":7,"name":"Pat Smith","email":"pat@example.org","phone":"555-0100",
       "household":{"id":3,"name":"Smith"}}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/people** (query: `q`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `people` | list of object |  |
| `people[].id` | int |  |
| `people[].name` | string |  |
| `people[].role` | string | omitted when empty; head / adult / child |
| `people[].age` | int | omitted when empty; int, not pointer: 0 means unknown/hidden and is omitted |
| `people[].email` | string | omitted when empty |
| `people[].phone` | string | omitted when empty |
| `people[].birthday` | string | omitted when empty; display text, e.g. "March 4" or "March 4, 1980", not a date |
| `people[].anniversary` | string | omitted when empty; display text, not a date |
| `people[].household` | object | omitted when empty; can be null; search results only |
| `people[].household.id` | int |  |
| `people[].household.name` | string |  |
| `people[].address_id` | int | omitted when empty; household members only |
<!-- end generated: directory GET /api/v1/me/people -->

Matches names case-insensitively (first, last, goes-by). `q` is required;
a missing or empty `q` is a 400 JSON error. Results are limited to people
the viewer may see, ordered by name, at most `limit` (cap 100). Only people
that exist for the viewer appear: a person hidden entirely does not appear.

`GET /api/v1/me/people/{id}`

    {"id":7,"name":"Pat Smith","role":"head","age":44,
     "email":"pat@example.org","phone":"555-0100",
     "birthday":"March 4","anniversary":"June 12, 2005",
     "households":[{"id":3,"name":"Smith","role":"head"}],
     "family":[{"id":8,"name":"Sam Smith","relation":"spouse"}],
     "groups":[{"id":2,"name":"Choir","label":"Leader"}]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/people/{id}** returns:

| Field | Type | Notes |
|-------|------|-------|
| `id` | int |  |
| `name` | string |  |
| `role` | string | omitted when empty |
| `age` | int | omitted when empty |
| `email` | string | omitted when empty |
| `phone` | string | omitted when empty |
| `birthday` | string | omitted when empty |
| `anniversary` | string | omitted when empty |
| `household` | object | omitted when empty; can be null; embedded mePersonJSON field, never set on this endpoint |
| `household.id` | int |  |
| `household.name` | string |  |
| `address_id` | int | omitted when empty; embedded, never set on this endpoint |
| `households` | list of object | always an array; can_edit not set here |
| `households[].id` | int |  |
| `households[].name` | string |  |
| `households[].role` | string | omitted when empty; head / adult / child |
| `households[].can_edit` | bool | omitted when empty; can be null; only on GET /api/v1/me |
| `family` | list of object | always an array |
| `family[].id` | int |  |
| `family[].name` | string |  |
| `family[].relation` | string | parent, spouse, sibling, child, grandparent, grandchild (else lowercased heading) |
| `groups` | list of object | always an array |
| `groups[].id` | int |  |
| `groups[].name` | string |  |
| `groups[].label` | string | omitted when empty; the person's label in the group |
<!-- end generated: directory GET /api/v1/me/people/{id} -->

Fields read: `name`, `email`, `phone`, `birthday`, `anniversary` (text such
as `March 4` or `March 4, 1980`, exactly as the directory displays it, so
whether the year shows follows the person's own sharing choice),
`households[]` (`id`, `name`, `role` = `head`, `adult` or `child`),
`family[]` (`id`, `name`, `relation`), `groups[]` (`id`, `name`, and `label`, the person's label in the group, omitted when empty). Also
parsed: `id`, `role`, `age`, `household` (single, `{id,name}`, used in search
results). Omit anything not Visible() to the viewer; omit `age` for people
whose age is not shared (0 is treated as unknown). A person the viewer
cannot see: 404 with JSON error.

`GET /api/v1/me/households/{id}`

    {"id":3,"name":"Smith","anniversary":"June 12, 2005",
     "addresses":[{"id":1,"label":"Home","lines":["12 Main St","Springfield, PA 19000"]}],
     "members":[
       {"id":7,"name":"Pat Smith","role":"head","age":44,
        "email":"pat@example.org","phone":"555-0100","address_id":1}]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/households/{id}** returns:

| Field | Type | Notes |
|-------|------|-------|
| `id` | int |  |
| `name` | string |  |
| `addresses` | list of object | only addresses visible to the viewer and used by a shown member |
| `addresses[].id` | int |  |
| `addresses[].label` | string | omitted when empty |
| `addresses[].lines` | list of string | street lines then "City, ST postal" |
| `members` | list of object | heads first; members carry address_id, no household object |
| `members[].id` | int |  |
| `members[].name` | string |  |
| `members[].role` | string | omitted when empty; head / adult / child |
| `members[].age` | int | omitted when empty; int, not pointer: 0 means unknown/hidden and is omitted |
| `members[].email` | string | omitted when empty |
| `members[].phone` | string | omitted when empty |
| `members[].birthday` | string | omitted when empty; display text, e.g. "March 4" or "March 4, 1980", not a date |
| `members[].anniversary` | string | omitted when empty; display text, not a date |
| `members[].household` | object | omitted when empty; can be null; search results only |
| `members[].household.id` | int |  |
| `members[].household.name` | string |  |
| `members[].address_id` | int | omitted when empty; household members only |
| `anniversary` | string | omitted when empty; heads' shared anniversary text |
<!-- end generated: directory GET /api/v1/me/households/{id} -->

Members use the person shape above (fields the tool reads: `id`, `name`,
`role`, `age`, `email`, `phone`; `address_id` is parsed, not shown).
`anniversary` is the heads' shared anniversary text, omitted when none.
Addresses and member fields are omitted when not Visible(). A household the
viewer may not see: 404 with JSON error.

### 3.3 Event planner (`events`)

Events reuse the planner's existing `GET /api/v1/events` shape, including
its `busy` entries, but filtered to what the person's role may see.

| Method | Path | Query | Tool |
|--------|------|-------|------|
| GET | `/api/v1/me/events` | `from`, `to` (dates, always sent), `limit` | `events_list` |
| GET | `/api/v1/me/signups/open` | `limit` | `events_open_signups` |
| GET | `/api/v1/me/signups` | `limit` | `events_my_signups` |

`GET /api/v1/me/events?from=2026-11-16&to=2026-12-16`

    {"events":[
      {"id":12,"busy":false,"title":"Christmas dinner","kind":"dinner",
       "status":"Planning","starts_on":"2026-12-13","start_time":"17:00",
       "ends_on":"2026-12-13","end_time":"20:00","tentative":true,
       "rooms":["Fellowship Hall"],"description":"","public":true,
       "url":"https://..."},
      {"id":13,"busy":true,"starts_on":"2026-12-14","start_time":"",
       "ends_on":"2026-12-14","end_time":"","rooms":[]}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/events** (query: `from`, `to`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `events` | list of object |  |
| `events[].id` | int | omitted when empty; omitted when busy |
| `events[].busy` | bool |  |
| `events[].title` | string | omitted when empty |
| `events[].kind` | string | omitted when empty |
| `events[].status` | string | omitted when empty; stored status value, e.g. planning; contract says tool lowercases |
| `events[].starts_on` | date | unscheduled events (empty starts_on) are left out of the API |
| `events[].start_time` | time | empty string when no time |
| `events[].ends_on` | date |  |
| `events[].end_time` | time | empty string when none |
| `events[].tentative` | bool | date pencilled in |
| `events[].rooms` | list of string | always an array, never null |
| `events[].description` | string | omitted when empty; the public description only |
| `events[].public` | bool | true when the event's visibility is public |
| `events[].url` | string | omitted when empty; omitted when busy; baseURL/calendar/{id} |
<!-- end generated: events GET /api/v1/me/events -->

Fields read: `id`, `busy`, `title`, `status` (any case; the tool lowercases
it), `starts_on`, `start_time`, `ends_on`, `end_time`, `tentative` (date
pencilled in), `rooms`. `kind`, `description`, `url` are parsed only; the planner also sends `public`
(true when the event is public). As in
the calendar, a `busy` entry has no title or details. Include whatever the
person's role sees in the planner's web pages (planners see drafts; others
may see only published events or busy blocks).

`GET /api/v1/me/signups/open`

    {"events":[
      {"event_id":12,"title":"Christmas dinner","starts_on":"2026-12-13",
       "start_time":"17:00","ends_on":"2026-12-13","end_time":"20:00",
       "rooms":["Fellowship Hall"],
       "public_description":"Bring a dish.",
       "form":{"code":"xmas","label":"Dinner RSVP","state":"open",
               "closes_at":"2026-12-06","url":"https://..."},
       "signed_up":1}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/signups/open** (query: `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `events` | list of object | key is events, not signups |
| `events[].event_id` | int |  |
| `events[].title` | string |  |
| `events[].starts_on` | date |  |
| `events[].start_time` | time |  |
| `events[].ends_on` | date |  |
| `events[].end_time` | time |  |
| `events[].rooms` | list of string |  |
| `events[].public_description` | string |  |
| `events[].form` | object |  |
| `events[].form.code` | string |  |
| `events[].form.label` | string |  |
| `events[].form.state` | string | open or full |
| `events[].form.closes_at` | date | YYYY-MM-DD; falls back to the event start date |
| `events[].form.url` | string |  |
| `events[].signed_up` | int | count of this person's sign-ups with status in; always sent (contract says 0 or omitted) |
<!-- end generated: events GET /api/v1/me/signups/open -->

Events with a sign-up form the person can use now, soonest first. `state` is
`open` or `full`. `closes_at` is a date (the tool formats it as a date;
`YYYY-MM-DD`, not a timestamp; it falls back to the event's start date).
`ends_on` and `end_time` are sent too. `signed_up` is the number of active
sign-ups this person has on it; it is always sent (0 = none).

`GET /api/v1/me/signups`

    {"signups":[
      {"id":5,"event_id":12,"event_title":"Christmas dinner",
       "starts_on":"2026-12-13","start_time":"17:00","form_label":"Dinner RSVP",
       "status":"in","people":["Pat Smith","Sam Smith"],"guests":2,
       "can_change":true,"url":"https://.../my/signups/5"}
    ]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/signups** (query: `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `signups` | list of object |  |
| `signups[].id` | int |  |
| `signups[].event_id` | int |  |
| `signups[].event_title` | string |  |
| `signups[].starts_on` | date | may be empty for not-yet-scheduled events |
| `signups[].start_time` | time |  |
| `signups[].form_label` | string |  |
| `signups[].status` | string | in or withdrawn |
| `signups[].people` | list of string | names; never null |
| `signups[].guests` | int |  |
| `signups[].can_change` | bool |  |
| `signups[].url` | string | the person's own page, /my/signups/{id} |
<!-- end generated: events GET /api/v1/me/signups -->

Only this person's own sign-ups, upcoming first. `status` is `in` or
`withdrawn` (withdrawn ones are marked as such). `people` are names;
`guests` is the number of extra unnamed guests. `can_change` and `id`,
`event_id` are parsed, not shown. `url` is the person's own page for the sign-up.

### 3.4 Maintenance tracker (`tracker`)

Reuses the tracker's existing `/api/v1` shapes (places, products, items,
supplies) under `/api/v1/me`, adding a `q` search to each. Each endpoint is
queried separately by `tracker_find`.

| Method | Path | Query | Tool |
|--------|------|-------|------|
| GET | `/api/v1/me/places` | `q` (optional text search of name/path) | `tracker_find` |
| GET | `/api/v1/me/products` | `q` | `tracker_find` |
| GET | `/api/v1/me/items` | `q` | `tracker_find` |
| GET | `/api/v1/me/supplies` | `q`, `low=1` (only supplies low or out); neither = every supply | `tracker_find` |
| GET | `/api/v1/me/tasks` | `q`, `status` (`overdue`, `due-soon`, `upcoming`, `unscheduled`), `place` (text of the place path), `limit` | `tracker_maintenance` |
| GET | `/api/v1/me/history` | `q`, `item` (item id), `since` (YYYY-MM-DD, inclusive), `limit` | `tracker_history` |
| GET | `/api/v1/me/problems` | `q`, `status` (`active` = open or in progress, the default; `open`, `in_progress`, `resolved`, `all`), `place` (text of the place path), `limit` | `tracker_problems` |

`q` is omitted when the model asks for just low supplies, or for every
supply (`tracker_find` with `kind: supplies` and no q: the stock overview). For `low=1` the
tool calls only `/supplies`. Search is case-insensitive over names (and for
items the manufacturer and model, for places the path). Cap each list at 100;
the tool shows 40.

    GET /api/v1/me/places?q=hall
    {"places":[{"id":4,"kind":"room","name":"Fellowship Hall",
                "path":"Main Building / Fellowship Hall","bookable":true,
                "number":"","address":"","tags":["events"]}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/places** (query: `q`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `places` | list of object |  |
| `places[].id` | int |  |
| `places[].kind` | string |  |
| `places[].name` | string |  |
| `places[].number` | string |  |
| `places[].path` | string |  |
| `places[].bookable` | bool |  |
| `places[].address` | string |  |
| `places[].tags` | list of string |  |
<!-- end generated: tracker GET /api/v1/me/places -->

    GET /api/v1/me/products?q=projector
    {"products":[{"id":9,"name":"Epson projector","category":"AV",
                  "total":3,"place_count":2}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/products** (query: `q`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `products` | list of object |  |
| `products[].id` | int |  |
| `products[].name` | string |  |
| `products[].category` | string |  |
| `products[].total` | int |  |
| `products[].place_count` | int |  |
<!-- end generated: tracker GET /api/v1/me/products -->

    GET /api/v1/me/items?q=projector
    {"items":[{"id":31,"name":"Epson projector","category":"AV","quantity":1,
               "place":{"id":4,"path":"Main Building / Fellowship Hall"},
               "manufacturer":"Epson","model":"EB-992F","notes":"",
               "supply":"","supply_per":1,"units":[]}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/items** (query: `q`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `items` | list of object |  |
| `items[].id` | int |  |
| `items[].name` | string |  |
| `items[].category` | string |  |
| `items[].quantity` | int |  |
| `items[].place` | object |  |
| `items[].place.id` | int |  |
| `items[].place.path` | string |  |
| `items[].manufacturer` | string |  |
| `items[].model` | string |  |
| `items[].notes` | string | present in code though the file comment says notes are left out |
| `items[].supply` | string | supply name or empty |
| `items[].supply_per` | int |  |
| `items[].units` | list of object | [] unless group item |
| `items[].units[].number` | int |  |
| `items[].units[].id` | string | its tag, or its number |
| `items[].units[].label` | string |  |
| `items[].units[].last_replaced` | string | YYYY-MM-DD or empty |
<!-- end generated: tracker GET /api/v1/me/items -->

    GET /api/v1/me/supplies?low=1
    {"supplies":[{"id":2,"name":"Paper towels","unit":"rolls",
                  "place":{"id":6,"path":"Main Building / Kitchen"},
                  "on_hand":2,"total":10,"stock":"low"}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/supplies** (query: `q`, `low`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `supplies` | list of object |  |
| `supplies[].id` | int |  |
| `supplies[].name` | string |  |
| `supplies[].unit` | string |  |
| `supplies[].place` | object |  |
| `supplies[].place.id` | int |  |
| `supplies[].place.path` | string |  |
| `supplies[].on_hand` | int |  |
| `supplies[].total` | int |  |
| `supplies[].stock` | string | ok, low or out |
<!-- end generated: tracker GET /api/v1/me/supplies -->

    GET /api/v1/me/tasks?q=filter&status=overdue
    {"tasks":[{"id":1,"item":"Furnace",
               "place":{"id":3,"path":"Main Building / Mechanical Room"},
               "name":"Change air filter","interval":"Every 3 months",
               "last_completed_on":"2026-04-12","next_due_on":"2026-07-12",
               "status":"overdue","supply":"Furnace filters",
               "supply_amount":1,"supply_short":false,
               "description":"","quantity":1,"item_notes":"","units":[]}]}

    A group item's task (four air returns in one room):
               …"item":"Air Return","name":"Check Filters","supply":"14x30 Filter",
               "supply_amount":4,"quantity":4,
               "units":[{"number":1,"id":"1","label":"Northwest (away from sanctuary)",
                         "last_replaced":"2026-11-07"}, … #2–#4]


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/tasks** (query: `q`, `status`, `place`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `tasks` | list of object |  |
| `tasks[].id` | int |  |
| `tasks[].item` | string |  |
| `tasks[].place` | object |  |
| `tasks[].place.id` | int |  |
| `tasks[].place.path` | string |  |
| `tasks[].name` | string |  |
| `tasks[].interval` | string |  |
| `tasks[].last_completed_on` | string | YYYY-MM-DD or empty |
| `tasks[].next_due_on` | string | YYYY-MM-DD or empty |
| `tasks[].status` | string | overdue, due-soon, upcoming or unscheduled |
| `tasks[].supply` | string |  |
| `tasks[].supply_amount` | int |  |
| `tasks[].supply_short` | bool |  |
| `tasks[].description` | string |  |
| `tasks[].quantity` | int |  |
| `tasks[].item_notes` | string |  |
| `tasks[].units` | list of object |  |
| `tasks[].units[].number` | int |  |
| `tasks[].units[].id` | string | its tag, or its number |
| `tasks[].units[].label` | string |  |
| `tasks[].units[].last_replaced` | string | YYYY-MM-DD or empty |
<!-- end generated: tracker GET /api/v1/me/tasks -->

    GET /api/v1/me/history?q=filter&since=2026-01-01&limit=40
    {"history":[{"id":9,"performed_on":"2026-04-12","item":"Furnace",
                 "place":{"id":3,"path":"Main Building / Mechanical Room"},
                 "task":"Change air filter","kind":"replaced",
                 "replaced":"2 × Furnace filters",
                 "units":"#1 – Northwest; #3 – Northeast","supply_used":"",
                 "performed_by":"Eddie",
                 "notes":"20x25x1"}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/history** (query: `q`, `item`, `since`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `history` | list of object |  |
| `history[].id` | int |  |
| `history[].performed_on` | string | YYYY-MM-DD |
| `history[].item` | string |  |
| `history[].place` | object |  |
| `history[].place.id` | int |  |
| `history[].place.path` | string |  |
| `history[].task` | string |  |
| `history[].kind` | string | work, replaced or moved |
| `history[].replaced` | string | e.g. "2 x Furnace filters"; empty if none |
| `history[].units` | string |  |
| `history[].supply_used` | string |  |
| `history[].performed_by` | string |  |
| `history[].notes` | string |  |
<!-- end generated: tracker GET /api/v1/me/history -->

    GET /api/v1/me/problems?q=tv&limit=40
    {"problems":[{"id":4,"title":"TV won't turn on","details":"No power light.",
                  "status":"in_progress","item":"Hall TV","unit":"#2 – left of the stage",
                  "place":{"id":3,"path":"Main Building / Fellowship Hall"},
                  "assigned_to":"Eddie","reported_by":"Ann",
                  "created_at":"2026-11-08T15:04:00Z","updated_at":"2026-11-09T16:00:00Z",
                  "resolved_at":"",
                  "updates":[{"at":"2026-11-09T16:00:00Z","by":"Eddie",
                              "status":"in_progress","assigned_to":"",
                              "note":"Ordered a new power board."}]}]}


<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/problems** (query: `q`, `status`, `place`, `limit`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `problems` | list of object |  |
| `problems[].id` | int |  |
| `problems[].title` | string |  |
| `problems[].details` | string |  |
| `problems[].status` | string | open, in_progress or resolved |
| `problems[].item` | string |  |
| `problems[].unit` | string |  |
| `problems[].place` | object |  |
| `problems[].place.id` | int |  |
| `problems[].place.path` | string |  |
| `problems[].assigned_to` | string |  |
| `problems[].reported_by` | string |  |
| `problems[].created_at` | datetime | falls back to raw store text if unparsable |
| `problems[].updated_at` | datetime |  |
| `problems[].resolved_at` | string | RFC 3339 or empty string (not null) |
| `problems[].updates` | list of object | oldest first, last 10 |
| `problems[].updates[].at` | datetime |  |
| `problems[].updates[].by` | string |  |
| `problems[].updates[].status` | string | new status; empty if unchanged |
| `problems[].updates[].assigned_to` | string | "nobody" when unassigned |
| `problems[].updates[].note` | string |  |
<!-- end generated: tracker GET /api/v1/me/problems -->

`problems` are problem reports, newest first; `q` matches the title,
details, item name and place path; times are RFC 3339 UTC (the tool shows
them in the church's zone); `item`/`unit`/`assigned_to`/`resolved_at` are
`""` when not set; `updates` are oldest first, at most the last 10, with
`status`/`assigned_to` set only when that update changed them (`assigned_to` is `"nobody"` when the update unassigned it). The
reporter's contact details are never sent. Every signed-in person sees
problems on the web (`auth` routes), so every token gets the same list.

`tasks` are active tasks only, most urgent first (overdue, due-soon,
upcoming, unscheduled; soonest due first within each); `q` matches the item
(product) name, task name or supply name; `interval` is a label ("Every 3
months", "One time"); `last_completed_on` and `next_due_on` are YYYY-MM-DD or
`""`; `supply` is `""` when the task uses none; `supply_amount` is how many
one completion uses (0 when none); `supply_short` is true when
too little is on hand to do it once; `description` is the task's
instructions; `quantity`, `item_notes` and `units` are the item's (`units`
lists a group item's numbered units with their location labels and when each
one's supply was last replaced; `[]` for a single item). Items carry the same
`notes`, `supply`, `supply_per` and `units`. `history` is newest first; `q` matches
item name, task name, the item's supply and any supply taken; `kind` is
`work`, `replaced` or `moved`; `units` names which units of a group item
the entry was about (`""` when not recorded); `supply_used` is stock taken,
e.g. `"4 × 14x30 Filter"`; `replaced` is `""` or e.g. `"2 × Furnace
filters"`, on any kind (filters swapped during a `work` task count); `performed_by` falls back to whoever logged it. A bad `status`,
`since` or `item` is 400 `{"error":…}`. No cost or serial numbers are sent.
Items send `notes` (every signed-in person sees them on the item page; `/me/items`
and a task's `item_notes` both carry them). Visibility: every signed-in person (editor or
admin) sees maintenance and history on the web pages (`auth` routes in the
tracker's `routes.go`, not admin-only), so every token the gate lets in gets
the same lists.

Fields read: tasks `item`, `name`, `interval`, `last_completed_on`,
`next_due_on`, `status`, `supply`, `supply_short`, `place.path` (`id` parsed
only); history `performed_on`, `item`, `task`, `kind`, `replaced`,
`performed_by`, `notes`, `place.path`. Places `id`, `name`, `path`, `kind`, `bookable`, `address`
(`number` and `tags` parsed only); products `id`, `name`, `category`, `total`,
`place_count`; items `id`, `name`, `quantity`, `manufacturer`, `model`,
`place.path` (`category`, `place.id` parsed only); supplies `id`, `name`,
`unit`, `on_hand`, `place.path`, `stock` (`ok`, `low` or `out`; `total` is
parsed only). Include `place.path` always; the tool prints it unconditionally.
Show only what the person's tracker role may see.

### 3.5 Production planner (`production`, UM audience `planner`)

The production planner serves only these two endpoints. Note the
MCP app id is `production`, but the UM client ID (the token audience) is
`planner`, so the app verifies against UM with its `planner` credentials.

| Method | Path | Query | Tool |
|--------|------|-------|------|
| GET | `/api/v1/me/productions` | `status` (optional: `planning`, `rehearsing`, `ready`, `done`, `cancelled`) | `production_list` |
| GET | `/api/v1/me/productions/{id}` | none | `production_detail` |

`GET /api/v1/me/productions?status=rehearsing`

    {"productions":[
      {"id":3,"title":"Christmas Pageant","kind":"play","status":"Rehearsing",
       "next_date":{"kind":"rehearsal","starts_on":"2026-11-18",
                    "start_time":"18:30","end_time":"20:00",
                    "tentative":false,"rooms":["Sanctuary"],"notes":""}}
    ]}

Only productions the person's role may see. `next_date` is the next
upcoming schedule item. The key is always present: JSON `null` when there is
none. `status` is the capitalised label (`Rehearsing`), while the `?status=`
query takes the lowercase value (`rehearsing`).

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/productions** (query: `status`) returns:

| Field | Type | Notes |
|-------|------|-------|
| `productions` | list of object | capped at 100 |
| `productions[].id` | int |  |
| `productions[].title` | string |  |
| `productions[].kind` | string |  |
| `productions[].status` | string | display label e.g. Rehearsing (capitalised), not the lowercase ?status= value |
| `productions[].next_date` | object | can be null; always present; JSON null when no upcoming date (contract says null or omitted) |
| `productions[].next_date.kind` | string |  |
| `productions[].next_date.label` | string | omitted when empty; custom label of the date |
| `productions[].next_date.starts_on` | date |  |
| `productions[].next_date.start_time` | time | empty string means all day |
| `productions[].next_date.end_time` | time | empty with a start means until done |
| `productions[].next_date.tentative` | bool |  |
| `productions[].next_date.rooms` | list of string | room names; always an array, [] when none |
| `productions[].next_date.notes` | string |  |
<!-- end generated: planner GET /api/v1/me/productions -->


`GET /api/v1/me/productions/{id}`

    {"id":3,"title":"Christmas Pageant","kind":"play","status":"Rehearsing",
     "where":"Sanctuary","director":"Jo Lee","description":"A retelling of the nativity.",
     "notes":"Costumes by Dec 1.",
     "next_date":{...same as a schedule item...},
     "schedule":[
       {"kind":"rehearsal","starts_on":"2026-11-18","start_time":"18:30",
        "end_time":"20:00","tentative":false,"rooms":["Sanctuary"],"notes":""},
       {"kind":"performance","label":"Opening night","starts_on":"2026-12-20","start_time":"17:00",
        "end_time":"18:00","tentative":true,"rooms":["Sanctuary"],
        "notes":"Pencilled in"}],
     "cast":[{"name":"Pat Smith","part":"Narrator"}]}

<!-- generated: scheme/mv gen from scheme/data/contracts; edit there -->
**GET /api/v1/me/productions/{id}** returns:

| Field | Type | Notes |
|-------|------|-------|
| `id` | int |  |
| `title` | string |  |
| `kind` | string |  |
| `status` | string | display label |
| `next_date` | object | can be null |
| `next_date.kind` | string |  |
| `next_date.label` | string | omitted when empty; custom label of the date |
| `next_date.starts_on` | date |  |
| `next_date.start_time` | time | empty string means all day |
| `next_date.end_time` | time | empty with a start means until done |
| `next_date.tentative` | bool |  |
| `next_date.rooms` | list of string | room names; always an array, [] when none |
| `next_date.notes` | string |  |
| `where` | string | from Production.Venue; embedded meProductionJSON fields are flattened first |
| `director` | string |  |
| `description` | string | omitted when empty; the overview's About text |
| `notes` | string |  |
| `schedule` | list of object | date order; capped at 100, oldest past dates dropped first (meWindow) |
| `schedule[].kind` | string |  |
| `schedule[].label` | string | omitted when empty; custom label of the date |
| `schedule[].starts_on` | date |  |
| `schedule[].start_time` | time | empty string means all day |
| `schedule[].end_time` | time | empty with a start means until done |
| `schedule[].tentative` | bool |  |
| `schedule[].rooms` | list of string | room names; always an array, [] when none |
| `schedule[].notes` | string |  |
| `cast` | list of object | capped at 100 |
| `cast[].name` | string |  |
| `cast[].part` | string |  |
<!-- end generated: planner GET /api/v1/me/productions/{id} -->

Schedule item fields read: `kind` (`rehearsal`, `tech`, `dress`,
`performance` and so on), `starts_on`, `start_time`, `end_time`,
`tentative`, `rooms`, `notes`. An item may also carry `label` (a custom
label for the date; omitted when empty). A schedule item is one day; there is
no `ends_on`. The detail may carry `description` (the production's About
text; omitted when empty). The schedule is in date order, capped at 100 (the
oldest past dates are dropped first; the tool shows 40), and `cast` is capped
at 100 too.
`cast` is included ONLY if the person may see it in the web pages; omit the
key (or send `[]`) otherwise. Not visible or unknown: 404 with a JSON error.

## 4. Checklist for an app

1. In UM, add `mcp` under the app's "Accepts tokens from".
2. Verify bearer tokens with UM `GET /api/v1/token` (HTTP Basic with the
   app's own client ID and secret, `X-Token` header); cache a good answer
   for at most 60 seconds keyed by a token hash; 401 `invalid_token` on any
   failure. Map UM's `user.role` to the app's own role and visibility.
3. Implement the endpoints for the app above, GET only, with the exact paths,
   query names and JSON field names; omit fields the person may not see;
   `[]` for empty lists; JSON error bodies for 400, 403 and 404.
4. Register the `/api/v1/me/` routes explicitly; answer 404 without a JSON
   body only when the API is off.
5. `/healthz` answers `ok`.
6. Tests: a bad or missing token gives 401; a role that may not see a thing
   cannot see it through the API (compare against the web page rules);
   busy-only and omitted-field cases; empty results are `[]`; the response
   decodes into the matching Go structs in `internal/tools`.
