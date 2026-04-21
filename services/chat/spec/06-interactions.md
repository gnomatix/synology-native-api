# Message Interactions: Reactions

Emoji reactions to individual messages via the `SYNO.Chat.Post.Reaction` sub-namespace. For **pins**, **stars**, and **stickies** (which live on the parent `SYNO.Chat.Post` namespace) see [03-posts.md](03-posts.md).

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

## Add Reaction

> Add an emoji reaction to a post.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Reaction` method=`set` version=`1`

### Parameters

Reactions can target a sticker either by **ID** (for built-in sticker packs) or by **name** (for emoji-shortcode style):

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |
| `sticker_id` | Integer | conditional | Required when reacting with a numeric sticker ID. Mutually exclusive with `sticker_name`. |
| `sticker_name` | String | conditional | Required when reacting with a named emoji (e.g., `thumbsup`). Mutually exclusive with `sticker_id`. |

### Example — by name

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post.Reaction' \
  --data-urlencode 'method=set' \
  --data-urlencode 'version=1' \
  --data-urlencode 'post_id=17043876542000001' \
  --data-urlencode 'sticker_name=thumbsup'
```

### Response — `BasicVo`

```json
{ "success": true }
```

The reaction appears on the post's `reactions[]` array in the next `post_changed` event and in subsequent `Post.list` responses.

> **Source:** `WebApiService.java:360` `setPostReaction(..., sticker_id)` and `:364` `setPostReaction(..., sticker_name)`. Both overloads send the same `api`/`method`/`version` triple.

## Remove Reaction

> Remove an emoji reaction previously added by the authenticated user.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post.Reaction` method=`delete` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |
| `sticker_id` | Integer | conditional | Target reaction by ID. |
| `sticker_name` | String | conditional | Target reaction by name. |

### Response — `BasicVo`

```json
{ "success": true }
```

Only reactions authored by the authenticated user can be removed via this method.

> **Source:** `WebApiService.java:134` `deletePostReaction(..., sticker_id)` and `:138` `deletePostReaction(..., sticker_name)`.
