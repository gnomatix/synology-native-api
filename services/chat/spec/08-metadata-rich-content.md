# Metadata & Rich Content: Hashtags, Stickers, Attachments

Sub-namespaces covering message-level hashtag metadata, the server's sticker catalogue, and bot-driven attachment triggers.

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

## Hashtags — `SYNO.Chat.Post.Hashtag`

Attach or remove a hashtag from a specific message. Hashtags are indexed for search; `Post.list` results include each post's hashtags in `hashtags[]`.

### Set Hashtag

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Hashtag` method=`set` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |
| `hashtag` | String | yes | Tag text **without** the leading `#`. |

#### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post.Hashtag' \
  --data-urlencode 'method=set' \
  --data-urlencode 'version=1' \
  --data-urlencode 'post_id=17043876542000001' \
  --data-urlencode 'hashtag=release'
```

> **Source:** `WebApiService.java:356` `setPostHashtag()`.

### Delete Hashtag

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Hashtag` method=`delete` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |
| `hashtag` | String | yes | Tag text to remove. |

> **Source:** `WebApiService.java:130` `deletePostHashtag()`.

---

## Stickers — `SYNO.Chat.Sticker`

Retrieve the globally-available sticker catalogue. Stickers are used both for reactions ([06-interactions.md](06-interactions.md)) and as inline content in messages.

### List Stickers

`POST /webapi/entry.cgi` — `SYNO.Chat.Sticker` method=`list` version=`1`

#### Parameters

None beyond the standard routing triple.

#### Response — `StickersVo`

```jsonc
{
  "success": true,
  "data": {
    "sticker_sets": [
      {
        "set_id": 1,
        "name": "Emoji",
        "stickers": [
          { "sticker_id": 101, "sticker_name": "thumbsup", "url": "/sc/stickers/101/large" },
          { "sticker_id": 102, "sticker_name": "heart", "url": "/sc/stickers/102/large" }
        ]
      }
    ]
  }
}
```

Field names above are derived from client usage (`StickersVo`, sticker-image route at `GET /sc/stickers/{sticker_id}/{size}` — see `StreamService.java:30`). The exact JSON key names for `sticker_sets` and inner fields are **partially inferred**; confirm against live traffic if your client is sensitive to casing.

> **Source:** `WebApiService.java:291` `listSticker()` (response type `StickersVo`). Image retrieval via `StreamService.java:30` `getSticker()`.

---

## Bot Attachments — `SYNO.Chat.Post.Attachment`

Triggers an interactive attachment action — used when a message contains a chatbot-rendered attachment block with buttons or interactive elements. The client sends the user's action back to the bot via this endpoint; the bot receives the payload and responds with a new message or modifies the existing one.

### Trigger Attachment

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Attachment` method=`trigger` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | The post carrying the attachment the user interacted with. |
| `payload` | String | yes | Stringified JSON payload identifying the action (typically the `value` field from the button the user pressed). |

> **Source:** `WebApiService.java:411` `triggerChatBotAttachment()`.
