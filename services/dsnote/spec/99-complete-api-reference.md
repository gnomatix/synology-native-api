# Synology DS Note: Complete API Reference

## 1. Note Engine (SYNO.NoteStation.Note)
- `list`: Search and list notes (supports complex filters).
- `get`: Fetch full note content (HTML/JSON).
- `create`: Initialize new note.
- `set`: Update note body and metadata.
- `delete`: Move to trash or permanent delete.
- `copy` / `move`: Hierarchy management.
- `import` / `export`: Handle .nsx and .enex files.
- `version_list`: List historical revisions.
- `version_restore`: Roll back to a specific version.

## 2. Notebooks & Shelves (SYNO.NoteStation.Notebook)
- `list`: Fetch all shelves and notebooks.
- `create`: New notebook creation.
- `set`: Rename or move notebooks.
- `delete`: Remove entire notebook.

## 3. Todo & Task Management (SYNO.NoteStation.Todo)
- `list`: Comprehensive task retrieval.
- `get`: Specific task details.
- `create`: New task with priority, due date, and sub-task support.
- `set`: Batch update tasks (completion, priority, star).
- `delete`: Batch deletion.
- `list_count`: Statistics for unread/overdue tasks.
- `clean_complete`: Purge finished tasks.

## 4. Organizational Tools
- `SYNO.NoteStation.Tag`: Create, list, and delete tags.
- `SYNO.NoteStation.Shortcut`: Management of pinned items.
- `SYNO.NoteStation.Smart`: Definition of smart filtering notebooks.
- `SYNO.NoteStation.Share`: Native collaboration and permission control.
