# Synology Drive: Complete API Reference

## 1. File & Folder Operations (SYNO.SynologyDrive.Files)
- `list`: Detailed file listing with metadata.
- `get`: Fetch specific file metadata.
- `create`: Create folders or initialize files.
- `update`: Rename or modify file properties.
- `delete`: Move to trash (recycle) or permanent removal.
- `copy` / `move`: Cross-directory operations.
- `upload`: Multipart file ingestion.
- `download`: File retrieval (supports zip archiving of multiple files).
- `search`: Advanced search by keyword, owner, size, and date.
- `count_files`: Recursive size and count calculation.
- `star`: Add/remove from favorites.
- `label`: Batch apply/remove native labels.

## 2. Shared Spaces & Team Folders
- `SYNO.SynologyDrive.TeamFolders`: Manage shared organizational directories.
- `SYNO.SynologyDrive.Sharing`: Standard permission management.
- `SYNO.SynologyDrive.AdvanceSharing`: Fine-grained ACL and public link control.

## 3. History & Versioning
- `SYNO.SynologyDrive.Revisions`: Access to file version history and restoration.

## 4. Notifications & Users
- `SYNO.SynologyDrive.Notifications`: System alerts and activity streams.
- `SYNO.SynologyDrive.Profiles`: User-specific sync and storage profiles.
