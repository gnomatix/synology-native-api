# Synology Contacts: Complete API Reference

Exhaustive inventory — every method across every Contacts namespace. Detail (parameters, response shapes) in [01-namespaces.md](01-namespaces.md).

**Verification tier:** Namespace/method/version data extracted from `SYNO.Contacts.lib` (reliable). Request parameter names and Vo response shapes are **largely UNVERIFIED** — no Android Contacts client was available during the initial research pass. Capture live traffic or run deeper binary analysis of `SYNO.Contacts.so` before building production clients.

## SYNO.Contacts.Contact — v2 (13 methods)

`create`, `delete`, `export`, `get`, `get_photo`, `list`, `list_group`, `list_team_contact`, `set`, `toggle_person`, `toggle_group`, `toggle_member`, `update_usage_frequency`

## SYNO.Contacts.Addressbook — v1 (13 methods)

`create`, `delete`, `get`, `list`, `set`, `set_addressbook_display`, `share_addressbook`, `copy_member`, `move_member`, `list_principal`, `import`, `import_preview`, `export`

## SYNO.Contacts.Label — v2 (7 methods)

`list`, `create`, `set`, `delete`, `export`, `add_member`, `remove_member`

## SYNO.Contacts.ExternalSource — v1 (7 methods)

`create`, `create_carddav`, `set`, `set_carddav`, `get`, `list`, `refresh`

Used for CardDAV and LDAP sync source management.

## SYNO.Contacts.OU — v1 (1 method)

`list`

## SYNO.Contacts.Info — v2 (admin, 2 methods)

`get`, `get_timezone`

Admin-only (`allowUser: admin.local / admin.ldap / admin.domain`).

## SYNO.Contacts.AdminSetting — v1 (admin, 4 methods)

`get`, `set`, `set_sharing`, `migrate`

Admin-only. `set` has `disableSocket: true` — must use HTTP, not the in-app WebSocket transport.

---

**Source of truth:** `/var/packages/Contacts/target/webapi/SYNO.Contacts.lib`.

Binary symbol verification for a subset of methods (from `SYNO.Contacts.so`):

- `contacts::webapi::contact::GetPhoto_v1` → `SYNO.Contacts.Contact.get_photo`
- `contacts::webapi::contact::TogglePerson_v1` → `SYNO.Contacts.Contact.toggle_person`
- `contacts::webapi::addressbook::ShareAddressbook_v1` → `SYNO.Contacts.Addressbook.share_addressbook`
- `contacts::vcard_object::Person` — confirms the person-entity type.
