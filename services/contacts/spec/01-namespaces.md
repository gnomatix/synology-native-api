# Entity Mapping: SYNO.Contacts

## 1. Contact Management
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Contacts.Contact`
*   **Version**: `2`

### List Contacts
*   **Method**: `list`
*   **Parameters**:
    - `offset`: (Integer) For pagination.
    - `limit`: (Integer) Page size.

### Create Contact
*   **Method**: `create`
*   **Parameters**:
    - `addressbook_id`: (Integer) Target address book.
    - `data`: (Stringified vCard/JSON) The contact payload.

## 2. Address Book Management
*   **API**: `SYNO.Contacts.Addressbook`
*   **Version**: `1`

### List Address Books
*   **Method**: `list`
