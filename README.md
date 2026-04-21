# Synology Native API Specification

![GNOSWX Logo](assets/images/gnoswx-logo.png)

## Overview

The **Synology Native API Specification** is a high-fidelity technical reference documenting the internal REST and WebSocket communication patterns used by the Synology DSM 7 ecosystem. This repository is the result of deep reverse-engineering and systematic protocol analysis by the **GNOMATIX Skunkworks (GNOSWX)** team.

While the official community has historically operated within the constraints of standard webhooks, this project provides the specifications required to build first-class native integrations. We move beyond simple "push" alerts into full-featured interoperability—enabling developers to build applications that manage Synology services with the same fidelity as the official mobile and desktop clients.

## Documentation Standard

Every specification in this repository adheres to a rigorous engineering standard:
- **CGI Entry Points**: Precise routing for every API call.
- **Strongly-Typed Request Schemas**: Derived from native Retrofit interfaces, including required status and data types (Long, Boolean, Stringified JSON).
- **Response Model Definitions**: Detailed mapping of JSON return objects.
- **Protocol edge-cases**: Documentation on real-time signal paths, event suppression (via connection-id), and cursor-based synchronization.

## Specification Index

### Collaborative Services
*   **[Synology Chat](services/chat/spec/)**: High-fidelity mapping of Channels, Posts, and Real-time Polling logic.
*   **[Advanced Chat Features](services/chat/spec/06-interactions.md)**: Reactions, Pins, Polls, and Reminders.*   **[Synology DS note](services/dsnote/spec/)**: Full Task (Todo) engine specification including priority and sub-task hierarchies.
*   **[Synology Drive](services/drive/spec/)**: Documentation of native file management and organizational labeling.

### Management & Directory
*   **[Synology Contacts](services/contacts/spec/)**: Entity mapping for people and complex organizations.
*   **[Synology Calendar](services/calendar/spec/)**: Integrated event, scheduling, and task management.
*   **[Identity & SSO](services/chat/spec/05-oidc-auth.md)**: Native OIDC Authorization Code flow with PKCE.

## Methodology

Our research leverages server-side package analysis and client-side application decompilation. This work is performed in a clean-room environment to ensure accurate interoperability data. Details on our research toolchain are available in **[METHODOLOGY.md](METHODOLOGY.md)**.

## Disclaimer

This is an independent research project by GNOMATIX Skunkworks. It is not affiliated with, endorsed by, or supported by Synology Inc. Use these specifications at your own risk.

---

![GNOSWX Badge](assets/images/gnoswx-badge.png)

**Do Be Bionic.**
