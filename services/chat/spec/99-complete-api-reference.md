# Synology Chat: Complete API Reference

This document provides a comprehensive mapping of every internal API method identified within the native Synology Chat application.

## 1. Global / System APIs

### SYNO.API.Info
Used to query the CGI paths for all other APIs.
- `query`: Retrieves the manifest of available APIs.

### SYNO.API.Auth
Global DSM authentication.
- `login`: (v2-v7) Establish session.
- `logout`: Terminate session.

### SYNO.API.Encryption
- `get_public_key`: Retrieve server public key for encrypted channels.

## 2. Channel Management (SYNO.Chat.Channel)

### Namespaces:
- `SYNO.Chat.Channel`: Core channel operations.
- `SYNO.Chat.Channel.Named`: Public/Private named channels.
- `SYNO.Chat.Channel.Anonymous`: Direct Messages.
- `SYNO.Chat.Channel.Chatbot`: Bot-specific channels.
- `SYNO.Chat.Channel.Member`: Membership management.
- `SYNO.Chat.Channel.Preference`: Notification and display settings.

### Complete Method List:
- `list`: Retrieve all joined channels.
- `get`: Fetch specific channel metadata.
- `create`: Initialize a new channel/DM.
- `join`: Join a public channel.
- `disjoin`: Leave a channel.
- `invite`: Invite users to a private channel.
- `kick`: Remove users.
- `archive`: Archive a channel.
- `unarchive`: Restore a channel.
- `promote`: Convert a DM/Anonymous channel to a Named channel.
- `enter`: Signal that user has opened the channel UI.
- `view`: Update "last read" status.
- `search`: Global search across channels.

## 3. Post & Message Engine (SYNO.Chat.Post)

### Namespaces:
- `SYNO.Chat.Post`: Primary message CRUD.
- `SYNO.Chat.Post.Attachment`: File and link metadata.
- `SYNO.Chat.Post.File`: Native file handling.
- `SYNO.Chat.Post.Hashtag`: Searchable tags.
- `SYNO.Chat.Post.Reaction`: Emoji interactions.
- `SYNO.Chat.Post.Reminder`: Native reminders.
- `SYNO.Chat.Post.Schedule`: Future-dated messages.
- `SYNO.Chat.Post.Subscribe`: Thread subscriptions.
- `SYNO.Chat.Post.Vote`: Native polls.

### Complete Method List:
- `create`: Send message (supports threading and conn_id).
- `set`: Edit existing message.
- `delete`: Remove message.
- `list`: Fetch history (supports cursors and thread filtering).
- `star` / `unstar`: Personal bookmarks.
- `pin` / `unpin`: Channel-level anchoring.
- `stick` / `unstick`: Native "sticking" feature.
- `forward`: Forward message to another channel.
- `trigger`: Execute bot-interactive actions.
- `vote`: Submit a choice to a poll.
- `list_editable`: Fetch history of edits for a post.
- `get_read_status`: Detailed "seen by" list.

## 4. User & Real-time (SYNO.Chat.User)

### Complete Method List:
- `get`: Current user profile.
- `set`: Update profile (avatar, nickname, email).
- `polling`: The core long-polling / WebSocket gateway.
- `update_key`: Exchange encryption keys.
- `notification_badge`: Fetch global unread counts.
- `list_bot`: Retrieve available interactive bots.
- `change_password`: Native password update.
