# Synology Native API Specification

![GNOSWX Header](assets/images/gnoswx-logo.png)

> **"Don't be afraid of computers. They are just the hammers of the mind—and we are the ones who decide where to swing them."**

## Overview

Welcome to the **Synology Native API Specification**, a public documentation project by the **GNOMATIX Skunkworks (GNOSWX)** team mapping the undocumented internal APIs powering the Synology DSM 7 ecosystem.

While the community has historically relied on limited Webhook integrations, we believe in deep interoperability. This repository provides the full REST and WebSocket communication patterns derived through Independent research, enabling the development of first-class native integrations.

## Documentation Index

Each service contains atomic Markdown specifications detailing endpoints, methods, and payload structures.

*   **[Synology Chat](services/chat/spec/)**: Full mapping of Channels, Posts, and Real-time Polling.
*   **[Synology DS note](services/dsnote/spec/)**: High-level task and note management.
*   **[Synology Contacts](services/contacts/spec/)**: Entity mapping for people and address books.
*   **[Synology Calendar](services/calendar/spec/)**: Event management and unified Todo engines.
*   **[CardDAV & WebDAV](services/carddav/spec/)**: Native protocol service control.

## Methodology

Our research follows a clean-room approach, deriving these specifications from publicly available application packages. Read our full **[METHODOLOGY.md](METHODOLOGY.md)** to learn how we perform this analysis.

## Disclaimer

This is an independent research project. It is not affiliated with, endorsed by, or supported by Synology Inc. Use these specifications at your own risk.

---

![Brought to you by GNOMATIX Skunkworks](assets/images/gnoswx-badge.png)

**Do Be Bionic.**
