# Synology Calendar: Complete API Reference

Exhaustive inventory of every method in every Calendar namespace, extracted from the server-side manifest `SYNO.Cal.lib`. Detail (parameters, examples, response shapes) lives in [01-namespaces.md](01-namespaces.md).

**Verification tier for Calendar:** Namespace/method/version data is extracted from `SYNO.Cal.lib` JSON (reliable). Request parameter names and response shapes are **largely UNVERIFIED** because no Android Calendar client was available for decompilation during the initial research pass. Confirm via live traffic before shipping dependent clients.

## Current (v5/v6)

### SYNO.Cal.Cal (v5)

| Method | Ver |
| :--- | :---: |
| `create` | 5 |
| `set` | 5 |
| `delete` | 5 |
| `list` | 5 |
| `get` | 5 |
| `create_public_sharing_link` | **1** (v1 only — not in v5) |

### SYNO.Cal.Event (v6)

| Method | Ver |
| :--- | :---: |
| `create` | 6 |
| `set` | 6 |
| `delete` | 6 |
| `list` | 6 |
| `get` | 6 |
| `create_from_ics` | 6 |
| `subevent_set` | 6 |
| `invite_event_set` | 6 |
| `invite_subevent_set` | 6 |
| `list_color` | 6 |
| `send_create_mail` | 6 |
| `set_exdate` | 6 |
| `set_personal_property` | 6 |

### SYNO.Cal.Todo (v6)

| Method | Ver |
| :--- | :---: |
| `list` | 6 |
| `get` | 6 |
| `create` | 6 |
| `set` | 6 |
| `delete` | 6 |
| `count_todo` | 6 |

### SYNO.Cal.Proxy (v5)

| Method | Ver |
| :--- | :---: |
| `jitsi_list` | 5 |
| `jitsi` | 5 |
| `set_config` | 5 (admin) |
| `get_config` | 5 (admin) |

### SYNO.Cal.Setting (v5)

| Method | Ver |
| :--- | :---: |
| `list` | 5 |
| `get` | 5 |
| `set` | 5 |

## Deprecated (v1-only)

These methods appear only in the v1 manifest and are absent from the current v5/v6 namespaces. Do not rely on them for new integrations:

- `SYNO.Cal.Cal` v1: `export`, `import`, `create_public_sharing_link` (only `create_public_sharing_link` is relevant for current use since it is not forward-ported).
- `SYNO.Cal.Event` v1: `create_by_ics` (use v6 `create_from_ics`), `search`, `reply`, `create_simple`.
- `SYNO.Cal.Todo` v1: `search`, `set_order`, `list_count`, `clean_complete`.
- `SYNO.Cal.Proxy` v1: `cal_list`, `task_create`, `task_create_ics`, `task_list`, `task_update`.

---

**Source of truth:** `/var/packages/Calendar/target/webapi/SYNO.Cal.lib` (decrypted and extracted from the Synology Calendar `.spk` server package).
