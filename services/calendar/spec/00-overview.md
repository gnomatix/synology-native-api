# Synology Calendar API Overview

## Base API Structure
The Synology Calendar API is served under the `/webapi/` path on the Synology NAS.

## Standard Request Format
Requests are uniformly sent as HTTP POST with `application/x-www-form-urlencoded` payloads.

Every API request requires:
* `api`: The specific API namespace.
* `method`: The action to perform.
* `version`: The API version.

