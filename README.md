# Synology Native API Specification

![GNOSWX Logo](assets/images/gnoswx-logo.png)

## Overview

The **Synology Native API Specification** is a rigorous technical documentation project by **GNOMATIX Skunkworks (GNOSWX)**. This repository provides implementation-ready specifications for the internal REST and WebSocket APIs powering Synology DSM 7 services, derived through independent research and deep analysis of native application packages.

Our objective is to enable the development of high-fidelity, first-class integrations that leverage the full power of the Synology ecosystem—moving beyond the limitations of standard webhooks into native-level interoperability.

## Documentation Standard

Every specification in this repository follows a unified engineering format:
- **CGI Routing**: Canonical entry points for the Synology WebAPI.
- **Method Schemas**: Strongly-typed request parameters derived from native Retrofit interfaces.
- **Response Models**: Documented JSON structures for success and error states.
- **Protocol Logic**: Details on real-time event suppression, cursor-based pagination, and session isolation.

## Specification Index

### Core Services
*   **[Synology Chat](services/chat/spec/)**: Channels, Posts, and Real-time Polling.
*   **[Synology DS note](services/dsnote/spec/)**: Unified Task (Todo) and Note management.
*   **[Synology Drive](services/drive/spec/)**: Advanced file operations and labeling systems.

### Management Services
*   **[Synology Contacts](services/contacts/spec/)**: Robust entity and address book mapping.
*   **[Synology Calendar](services/calendar/spec/)**: Integrated event and scheduling engines.
*   **[DAV Services](services/carddav/spec/)**: Native control for CardDAV and WebDAV servers.

### Authentication
*   **[OIDC & SSO](services/chat/spec/05-oidc-auth.md)**: Native OIDC Authorization Code flow with PKCE support.

## Methodology

This research leverages server-side package decryption (DSM 7 .spk) and client-side mobile application decompilation (.apk). For details on our toolchain and process, see **[METHODOLOGY.md](METHODOLOGY.md)**.

## Disclaimer

This is an independent research project. It is not affiliated with, endorsed by, or supported by Synology Inc. Use these specifications at your own risk.

---

![GNOSWX Badge](assets/images/gnoswx-badge.png)

**Do Be Bionic.**
