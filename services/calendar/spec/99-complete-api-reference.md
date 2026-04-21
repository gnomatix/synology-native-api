# Synology Calendar: Complete API Reference

- `SYNO.Cal.Cal` (v1): Calendar CRUD and public sharing link generation (`create_public_sharing_link`).
- `SYNO.Cal.Event` (v6): Full event management. Current methods include `create`, `set`, `delete`, `list`, `create_from_ics`, `subevent_set`.
- `SYNO.Cal.Todo` (v6): Dedicated task engine. Current methods include `list`, `create`, `set`, `delete`, `count_todo`.
- `SYNO.Cal.Proxy` (v5): External integration gateway (`jitsi_list`, `jitsi`).
- `SYNO.Cal.Setting` (v5): User and system configuration (`list`, `set`, `get`).

> **Version note:** Earlier Synology Calendar versions exposed `Event.search`, `Event.reply`, `Event.create_by_ics`, and `Todo.search`/`list_count`/`clean_complete` at v1. These are not present in the current manifest (`SYNO.Cal.lib`, v6) and should not be relied on.
