# Calendar Namespaces

Inventory of every method in every Calendar namespace, taken from the server-side manifest `SYNO.Cal.lib`. Parameter lists and response shapes are largely **UNVERIFIED** (no Android client was available for this service); they should be confirmed via live traffic capture before building production clients.

Global conventions (envelope, auth) live in [00-overview.md](00-overview.md).

---

## SYNO.Cal.Cal

Calendar containers — create, list, share calendar definitions.

Max version: `5`. Methods identical across v1/v2/v5 for the current set.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 5 | Create a new calendar |
| `set` | 5 | Update calendar metadata |
| `delete` | 5 | Delete a calendar |
| `list` | 5 | List the user's accessible calendars |
| `get` | 5 | Fetch one calendar |
| `create_public_sharing_link` | **1** | Generate a public sharing URL — **v1 only**, not forward-ported to v5. Call with `version=1`. |

### Deprecated (v1-only, removed in later versions)

- `export` — export calendar data (likely iCalendar).
- `import` — import iCalendar data.

### Request/Response

Parameter names and response shapes are **UNVERIFIED**. Inferences from sibling Synology services and iCalendar conventions:

- `create` / `set` likely accept: `title`, `color`, `description`, `timezone`, privacy/sharing flags.
- Response envelope: standard `{success, data}`.

> **Source:** `SYNO.Cal.lib` → `SYNO.Cal.Cal`.

---

## SYNO.Cal.Event

The largest and most-used namespace. Event CRUD, invite management, and ICS interop.

Max version: `6`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 6 | Create an event |
| `set` | 6 | Update an event |
| `delete` | 6 | Delete an event |
| `list` | 6 | List events (date range / calendar filter) |
| `get` | 6 | Fetch a single event |
| `create_from_ics` | 6 | Create events from an iCalendar (`.ics`) payload |
| `subevent_set` | 6 | Modify a specific recurring-event instance (override) |
| `invite_event_set` | 6 | Manage invites on an event |
| `invite_subevent_set` | 6 | Manage invites on a specific occurrence |
| `list_color` | 6 | List available event colors |
| `send_create_mail` | 6 | Send the "new event" notification email |
| `set_exdate` | 6 | Add an exception date to a recurring event |
| `set_personal_property` | 6 | Set per-user properties on a shared event |

### Deprecated (v1-only)

Not available in v6. Do not rely on these:

- `create_by_ics` — replaced by `create_from_ics` in v6.
- `search` — removed.
- `reply` — invite response; moved into `invite_event_set`.
- `create_simple` — removed.

### Request/Response

`create` parameters (partially verified via server binary `strings` extraction):

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `calendar_id` | Integer | yes | Target calendar — **UNVERIFIED** name, inferred. |
| `summary` | String | yes | Event title. Extracted from `SYNO.Cal.Event.so` strings. |
| `dtstart` | Long | yes | Start time. Extracted from strings. Unit likely epoch seconds. |
| `dtend` | Long | yes | End time. Extracted from strings. |
| *(more)* | | | Parameters beyond the above are **UNVERIFIED**. |

Response shape: **UNVERIFIED** — no Android Vo class available.

> **Source:** `SYNO.Cal.lib` → `SYNO.Cal.Event`. Parameters `summary`, `dtstart`, `dtend` from `SYNO.Cal.Event.so` binary strings.

---

## SYNO.Cal.Todo

Calendar-native task engine (independent from DS Note's Todo).

Max version: `6`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 6 | List tasks |
| `get` | 6 | Get single task |
| `create` | 6 | Create task |
| `set` | 6 | Update task |
| `delete` | 6 | Delete task |
| `count_todo` | 6 | Count tasks by status |

### Deprecated (v1-only)

- `search`, `set_order`, `list_count`, `clean_complete` — removed in v6.

### Request/Response

Parameters and response shapes are **UNVERIFIED**. Likely parameters (by convention): `calendar_id`, `summary`, `due` (timestamp), `priority`, `status`.

> **Source:** `SYNO.Cal.lib` → `SYNO.Cal.Todo`.

---

## SYNO.Cal.Proxy

External-integration gateway. Currently used for Jitsi video-conference metadata.

Max version: `5`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `jitsi_list` | 5 | List configured Jitsi providers |
| `jitsi` | 5 | Create a Jitsi meeting link associated with an event |
| `set_config` | 5 | Admin: configure Jitsi integration |
| `get_config` | 5 | Admin: read Jitsi integration config |

### Deprecated (v1-only)

Legacy proxy-based calendar/task bridging — removed in v5:
- `cal_list`, `task_create`, `task_create_ics`, `task_list`, `task_update`.

### Request/Response

Parameters and response shapes are **UNVERIFIED**.

> **Source:** `SYNO.Cal.lib` → `SYNO.Cal.Proxy`.

---

## SYNO.Cal.Setting

User-level and system-level calendar settings.

Max version: `5`. Methods identical across v1/v2/v5.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 5 | List settings |
| `get` | 5 | Get a specific setting |
| `set` | 5 | Update settings |

### Request/Response

Parameters and response shapes are **UNVERIFIED**. Likely follows the pattern used by `SYNO.Core.Setting` (settings exposed as key/value maps).

> **Source:** `SYNO.Cal.lib` → `SYNO.Cal.Setting`.
