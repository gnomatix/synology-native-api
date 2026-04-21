# Entity Mapping: SYNO.Contacts

## 1. Contact CRUD (SYNO.Contacts.Contact)
*   **Endpoint**: `/webapi/entry.cgi`
*   **Version**: `2`

### Create Contact
*   **Method**: `create`
*   **Parameters**:
    - `addressbook_id`: (Integer) Target address book.
    - `data`: (Stringified vCard/JSON) The contact data object.

### List Contacts
*   **Method**: `list`
*   **Parameters**:
    - `offset`: (Integer) Pagination offset.
    - `limit`: (Integer) Records per page.

## 2. Address Book Management (SYNO.Contacts.Addressbook)
*   **Version**: `1`
*   **Methods**: `list`, `create`, `delete`, `share_addressbook`.
