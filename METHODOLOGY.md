# Synology DSM 7 Reverse-Engineering Methodology

## Overview
This document outlines the proven, repeatable methodologies for reverse-engineering undocumented Synology DSM 7 application APIs (such as Chat, Drive, Photos, etc.). Due to the introduction of encrypted packages in DSM 7, standard network sniffing and basic archive extraction are often insufficient or overly complex.

We utilize two primary avenues for extraction:
1. **Server-Side Definition Extraction (via DSM 7 `.spk` decryption)**
2. **Client-Side Schema Extraction (via Android APK decompilation)**

---

## Method 1: Server-Side Definition Extraction (DSM 7 `.spk`)

Synology packages (`.spk` files) for DSM 7 are encrypted and signed (identified by the 3-byte magic `0xADBEEF`, or `0xBFBAAD` for certain variants). Standard `tar` utilities will fail to read them. The payload uses a MessagePack header + Ed25519 signature, followed by XChaCha20‑Poly1305 encrypted blocks. See synacktiv's Pwn2Own Ireland 2024 writeup for full format details.

### Tools Required
*   **SynoXtract**: A community-built C++ utility that handles the decryption and signature verification of DSM 7 packages. (Requires `libsodium` and `msgpack-cxx`).
    *   *Repo:* `https://github.com/prt1999/SynoXtract`

### Procedure
1. **Locate the Package:** Download the target `.spk` from the Synology Archive (`https://archive.synology.com/download/Package/`).
2. **Decrypt and Extract:**
   ```bash
   ./synoxtract -i Application-x86_64-X.Y.Z.spk -d ./extracted
   ```
3. **Unpack the Core Payload:** The decrypted archive will contain a `package.tgz` file. Extract this to access the raw server code.
   ```bash
   tar -xzf extracted/package.tgz -C ./server_code
   ```
4. **Locate the API Manifest (`.lib` file):**
   Search the extracted server code (typically in the `webapi/` directory) for a `.lib` file (e.g., `SYNO.Chat.lib`, `SYNO.Drive.lib`). 
5. **Parse the Manifest:** The `.lib` file is a plain JSON document masquerading as a binary extension. It defines the canonical list of all API namespaces, methods, required privilege levels, and supported versions.

---

## Method 2: Client-Side Schema Extraction (Android APK)

While the `.lib` file provides the endpoints, it does not detail the exact JSON payload schemas (the expected parameters). Desktop clients (macOS/Windows) often just embed a webview that fetches minified JS from the NAS. Android APKs, however, contain hardcoded, strongly-typed API client logic.

### Tools Required
*   **jadx**: A Dex to Java decompiler.
    *   *Repo:* `https://github.com/skylot/jadx`

### Procedure
1. **Locate the APK:** Download the target Android app (`.apk`) from the Synology Archive (`https://archive.synology.com/download/Mobile/`).
2. **Decompile the APK:**
   ```bash
   jadx -d ./decompiled_source application.apk
   ```
3. **Locate the API Interfaces:** 
   Search the decompiled Java source code for Retrofit interfaces or API service classes (often named `WebApiService.java`, `ApiClient.java`, etc.).
   ```bash
   grep -rn "SYNO." ./decompiled_source
   ```
4. **Extract the Schemas:** The Retrofit `@POST` and `@Field` / `@Query` annotations provide the exact, un-obfuscated schema requirements for every API call, including parameter names, data types, and required headers.

---

## Synthesis
By combining the canonical list of endpoints from the decrypted `.spk` manifest (Method 1) with the exact payload schemas from the decompiled Android APK (Method 2), a complete and accurate native client library can be constructed without relying on brittle browser automation or complex Man-in-the-Middle proxy setups.