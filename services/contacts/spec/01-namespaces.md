# Contacts Namespaces

Inventory of every method across every Contacts namespace, from the server manifest `SYNO.Contacts.lib` (69 methods total). Parameter lists and response shapes are **largely UNVERIFIED** — no Android Contacts client was available during the initial research pass.

Global conventions (envelope, auth) live in [00-overview.md](00-overview.md).

---

## SYNO.Contacts.Contact

Individual contact CRUD. Max version: `2`. Methods identical across v1/v2.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 2 | Create a new contact |
| `delete` | 2 | Delete a contact |
| `export` | 2 | Export contact(s) (vCard) |
| `get` | 2 | Fetch a single contact |
| `get_photo` | 2 | Fetch contact's photo (binary) |
| `list` | 2 | Paginated contact list |
| `list_group` | 2 | List contact groups |
| `list_team_contact` | 2 | List shared/team contacts |
| `set` | 2 | Update a contact |
| `toggle_person` | 2 | Mark entity as a person |
| `toggle_group` | 2 | Mark entity as a group |
| `toggle_member` | 2 | Add/remove a group member |
| `update_usage_frequency` | 2 | Update the contact's recent-use score (for "frequently used" sorting) |

### Create Contact

`POST /webapi/entry.cgi` — `SYNO.Contacts.Contact` method=`create` version=`2`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `addressbook_id` | Integer | yes | Target address book. Name verified via source binary strings. |
| `data` | String | yes | vCard-formatted string, or stringified JSON following the client's vCard/JSON hybrid schema. **Exact format UNVERIFIED** — capture live traffic. |

#### Response

Standard envelope. Response data shape **UNVERIFIED**.

### List Contacts

`POST /webapi/entry.cgi` — `SYNO.Contacts.Contact` method=`list` version=`2`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `addressbook_id` | Integer | no | Restrict to one address book. |
| `offset` | Integer | no | Pagination offset. |
| `limit` | Integer | no | Page size. |
| `with_photo` | Boolean | no | Include photo URLs/data in the response. Name verified via source strings. |

#### Response

Standard envelope. Item shape **UNVERIFIED**.

### Other Methods

Parameters and response shapes for `delete`, `export`, `get`, `get_photo`, `set`, `list_group`, `list_team_contact`, `toggle_person`, `toggle_group`, `toggle_member`, `update_usage_frequency` are **UNVERIFIED**. Method names and versions are verified in source via C++ symbols (e.g. `contacts::webapi::contact::GetPhoto_v1`, `TogglePerson_v1`).

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.Contact`. Symbol citations from `SYNO.Contacts.so`.

---

## SYNO.Contacts.Addressbook

Address book (collection-of-contacts) management, including sharing. Max version: `1`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 1 | Create an address book |
| `delete` | 1 | Delete an address book |
| `get` | 1 | Fetch one address book |
| `list` | 1 | List accessible address books |
| `set` | 1 | Update address book metadata |
| `set_addressbook_display` | 1 | Control UI display/ordering |
| `share_addressbook` | 1 | Share with another user |
| `copy_member` | 1 | Copy contacts into this book |
| `move_member` | 1 | Move contacts into this book |
| `list_principal` | 1 | List users/groups the book is shared with |
| `import` | 1 | Import vCards |
| `import_preview` | 1 | Preview an import without committing |
| `export` | 1 | Export the address book (vCard) |

Parameters and response shapes are **UNVERIFIED**. `share_addressbook` is confirmed via binary symbol (`ShareAddressbook_v1`).

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.Addressbook`.

---

## SYNO.Contacts.Label

Contact labels/tags. Max version: `2`. Methods identical across v1/v2.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 2 | List labels |
| `create` | 2 | Create label |
| `set` | 2 | Update label |
| `delete` | 2 | Delete label |
| `export` | 2 | Export contacts by label |
| `add_member` | 2 | Apply label to contact |
| `remove_member` | 2 | Remove label from contact |

Parameters and response shapes **UNVERIFIED**.

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.Label`.

---

## SYNO.Contacts.ExternalSource

External synchronization sources — CardDAV servers and LDAP directories. Max version: `1`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 1 | Add an external source |
| `create_carddav` | 1 | Add a CardDAV-specific source |
| `set` | 1 | Update generic source config |
| `set_carddav` | 1 | Update CardDAV-specific config |
| `get` | 1 | Fetch one source |
| `list` | 1 | List configured sources |
| `refresh` | 1 | Trigger an immediate sync |

Parameters and response shapes **UNVERIFIED**.

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.ExternalSource`.

---

## SYNO.Contacts.OU

Organizational units. Max version: `1`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List organizational units |

Parameters and response shape **UNVERIFIED**.

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.OU`.

---

## SYNO.Contacts.Info

**Admin-only.** Server capability and timezone discovery. Max version: `2`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `get` | 2 | Fetch server capabilities |
| `get_timezone` | 2 | Fetch timezone config |

Restricted to admin accounts (`admin.local`, `admin.ldap`, `admin.domain`). Standard user accounts return error 120.

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.Info` with `allowUser: ["admin.*"]`.

---

## SYNO.Contacts.AdminSetting

**Admin-only.** Server-wide Contacts configuration. Max version: `1`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `get` | 1 | Read settings |
| `set` | 1 | Update settings |
| `set_sharing` | 1 | Update sharing defaults |
| `migrate` | 1 | Run server-side data migration |

`set` is marked `disableSocket: true` in the manifest, indicating it can't be called over the Synology app-WebSocket transport — HTTP only.

> **Source:** `SYNO.Contacts.lib` → `SYNO.Contacts.AdminSetting` with `allowUser: ["admin.*"]`.
