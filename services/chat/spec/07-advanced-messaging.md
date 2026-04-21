# Advanced Messaging: Scheduled Posts, Polls, Reminders

Three sub-namespaces of `SYNO.Chat.Post` handle time-delayed delivery, interactive polls, and per-message reminders.

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

## Scheduled Posts — `SYNO.Chat.Post.Schedule`

Create a message now that will be delivered to the channel at a future time.

### Create Scheduled Post

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Schedule` method=`create` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Long | yes | Target channel ID. Note: this endpoint takes a **64-bit** Long (unlike `Post.create`, which uses a 32-bit `int`). |
| `message` | String | yes | Message body. |
| `send_at` | Long | yes | Epoch **seconds** when the message should be delivered. |

#### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post.Schedule' \
  --data-urlencode 'method=create' \
  --data-urlencode 'version=1' \
  --data-urlencode 'channel_id=42' \
  --data-urlencode 'message=Deploy is starting now.' \
  --data-urlencode 'send_at=1735689600'
```

#### Response — `CreateSchedulePostVo`

Returns the created schedule entry, including a `cronjob_id` identifier (see Delete below).

> **Source:** `WebApiService.java:110` `createSchedulePost()`.

### List Scheduled Posts

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Schedule` method=`list` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Channel to list scheduled posts for. |

#### Response — `SchedulePostsVo`

> **Source:** `WebApiService.java:287` `listSchedule()`.

### Delete Scheduled Post

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Schedule` method=`delete` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `cronjob_id` | Long | yes | ID of the scheduled job to cancel. **Not `post_id`** — scheduled messages are identified by their cron-job ID until they're delivered. |

> **Source:** `WebApiService.java:146` `deleteSchedulePost()` — uses `@Field(Common.ARG_CRONJOB_ID)`, which resolves to the literal `"cronjob_id"`. Earlier drafts of this spec mis-documented the parameter name; `cronjob_id` is the verified value.

---

## Polls / Votes — `SYNO.Chat.Post.Vote`

Interactive polls attached to a channel post. The poll is created as part of the parent post; vote options are added via a separate call, and voting/closing happens through dedicated methods.

### Create Vote Option

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Vote` method=`create` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Parent poll post. |
| `text` | String | yes | Option text to add. |

> **Source:** `WebApiService.java:118` `createVoteOption()`.

### Cast Vote

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Vote` method=`vote` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Parent poll post. |
| `choice_ids` | String | yes | Comma-separated list of option IDs the user is voting for. Supports multi-select when the poll allows it. |

#### Response — `VoteChoicesVo`

> **Source:** `WebApiService.java:451` `vote()`.

### Edit Vote / Options

Several overloads exist for editing an existing poll (adding options, changing question text, etc.):

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Vote` method=`edit` version=`1`

> **Source:** `WebApiService.java:158` and `:162` `editVote()`. Exact parameter combinations vary; the Retrofit overloads accept mixes of `message`, `choices`, and `options` — see source for specific shapes.

### Close Vote

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Vote` method=`close` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Parent poll post. |

> **Source:** `WebApiService.java:99` `closeVote()`.

---

## Reminders — `SYNO.Chat.Post.Reminder`

Per-message personal reminders. Each reminder fires a notification to the user at a specified time.

### Set Reminder

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Reminder` method=`set` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |
| `remind_at` | Long | yes | Epoch **seconds** when the reminder should fire. |

#### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post.Reminder' \
  --data-urlencode 'method=set' \
  --data-urlencode 'version=1' \
  --data-urlencode 'post_id=17043876542000001' \
  --data-urlencode 'remind_at=1735689600'
```

> **Source:** `WebApiService.java:368` `setReminder()`.

### Get Reminder

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Reminder` method=`get` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

#### Response — `ReminderVo`

> **Source:** `WebApiService.java:211` `getReminder()`.

### Delete Reminder

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Reminder` method=`delete` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

> **Source:** `WebApiService.java:142` `deleteReminder()`.
