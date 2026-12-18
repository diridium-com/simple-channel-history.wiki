# REST API Reference

Simple Channel History exposes a REST API for programmatic access. The API is available at:

```
https://<server>:<port>/api/extensions/simple-channel-history
```

## Authentication

All API requests require authentication using OIE credentials. Use HTTP Basic Authentication or session-based authentication consistent with other OIE API calls.

## Endpoints

### Get Channel History

Retrieves revision history for a channel.

```
GET /api/extensions/simple-channel-history/history?channelId={channelId}
```

**Parameters:**
- `channelId` (required): The channel UUID

**Response:** List of revision metadata objects

---

### Get Channel Content at Revision

Retrieves the complete channel XML at a specific revision.

```
GET /api/extensions/simple-channel-history/content?channelId={channelId}&revision={revision}
```

**Parameters:**
- `channelId` (required): The channel UUID
- `revision` (required): The revision number

**Response:** Channel XML string

---

### Revert Channel

Reverts a channel to a specific revision.

```
POST /api/extensions/simple-channel-history/revertChannel?channelId={channelId}&revision={revision}
```

**Parameters:**
- `channelId` (required): The channel UUID
- `revision` (required): The revision number to restore

**Response:** Success confirmation

---

### Prune Channel History

Deletes revisions older than the specified revision.

```
POST /api/extensions/simple-channel-history/pruneChannelHistory?channelId={channelId}&revision={revision}
```

**Parameters:**
- `channelId` (required): The channel UUID
- `revision` (required): Keep this revision and newer; delete older

**Response:** Number of revisions deleted

---

### Get Code Template History

Retrieves revision history for a code template.

```
GET /api/extensions/simple-channel-history/codeTemplateHistory?codeTemplateId={codeTemplateId}
```

**Parameters:**
- `codeTemplateId` (required): The code template UUID

**Response:** List of revision metadata objects

---

### Get Code Template Content at Revision

Retrieves the complete code template XML at a specific revision.

```
GET /api/extensions/simple-channel-history/codeTemplateContent?codeTemplateId={codeTemplateId}&revision={revision}
```

**Parameters:**
- `codeTemplateId` (required): The code template UUID
- `revision` (required): The revision number

**Response:** Code template XML string

---

### Revert Code Template

Reverts a code template to a specific revision.

```
POST /api/extensions/simple-channel-history/revertCodeTemplate?codeTemplateId={codeTemplateId}&revision={revision}
```

**Parameters:**
- `codeTemplateId` (required): The code template UUID
- `revision` (required): The revision number to restore

**Response:** Success confirmation

---

### Prune Code Template History

Deletes code template revisions older than the specified revision.

```
POST /api/extensions/simple-channel-history/pruneCodeTemplateHistory?codeTemplateId={codeTemplateId}&revision={revision}
```

**Parameters:**
- `codeTemplateId` (required): The code template UUID
- `revision` (required): Keep this revision and newer; delete older

**Response:** Number of revisions deleted

## Deleted Items

### Get Deleted Channels

Retrieves a list of all deleted channel snapshots.

```
GET /api/extensions/simple-channel-history/deletedChannels
```

**Parameters:** None

**Response:** List of deleted channel metadata objects

**Permission:** `CHANNELS_MANAGE`

---

### Get Deleted Channel Content

Retrieves the full XML of a deleted channel snapshot.

```
GET /api/extensions/simple-channel-history/deletedChannelContent?id={id}
```

**Parameters:**
- `id` (required): The database row ID of the deleted channel snapshot

**Response:** Channel XML string

**Permission:** `CHANNELS_MANAGE`

---

### Purge Deleted Channel

Permanently removes a deleted channel snapshot.

```
POST /api/extensions/simple-channel-history/purgeDeletedChannel?id={id}
```

**Parameters:**
- `id` (required): The database row ID of the deleted channel snapshot

**Response:** Boolean indicating success

**Permission:** `CHANNELS_MANAGE`

---

### Get Deleted Code Templates

Retrieves a list of all deleted code template snapshots.

```
GET /api/extensions/simple-channel-history/deletedCodeTemplates
```

**Parameters:** None

**Response:** List of deleted code template metadata objects

**Permission:** `CODE_TEMPLATES_MANAGE`

---

### Get Deleted Code Template Content

Retrieves the full XML of a deleted code template snapshot.

```
GET /api/extensions/simple-channel-history/deletedCodeTemplateContent?id={id}
```

**Parameters:**
- `id` (required): The database row ID of the deleted code template snapshot

**Response:** Code template XML string

**Permission:** `CODE_TEMPLATES_MANAGE`

---

### Purge Deleted Code Template

Permanently removes a deleted code template snapshot.

```
POST /api/extensions/simple-channel-history/purgeDeletedCodeTemplate?id={id}
```

**Parameters:**
- `id` (required): The database row ID of the deleted code template snapshot

**Response:** Boolean indicating success

**Permission:** `CODE_TEMPLATES_MANAGE`

## Deleted Items: Purge Several

### Purge Deleted Channels

Permanently removes several deleted channel snapshots in one request.

```
POST /api/extensions/simple-channel-history/purgeDeletedChannels
```

**Parameters:** None

**Request body:** The database row IDs of the deleted channel snapshots, as XML with `Content-Type: application/xml`: `<set><long>12</long><long>15</long></set>`

**Response:** The number of snapshots purged

**Permission:** `CHANNELS_MANAGE`

---

### Purge Deleted Code Templates

Permanently removes several deleted code template snapshots in one request.

```
POST /api/extensions/simple-channel-history/purgeDeletedCodeTemplates
```

**Parameters:** None

**Request body:** The database row IDs of the deleted code template snapshots, as XML with `Content-Type: application/xml`: `<set><long>3</long></set>`

**Response:** The number of snapshots purged

**Permission:** `CODE_TEMPLATES_MANAGE`

## Snapshots

### Get Channel Snapshot List

Returns the current channels, each with the date of its newest history row.

```
GET /api/extensions/simple-channel-history/channelSnapshotList
```

**Parameters:** None

**Response:** List of item objects with `itemId`, `name`, `type`, `lastHistoryDate` (0 when the item has no history), `historyRows` and `revisions`

**Permission:** `CHANNELS_MANAGE`

---

### Snapshot Channels

Writes a history row for each given channel as it is now.

```
POST /api/extensions/simple-channel-history/snapshotChannels?includeUnchanged={includeUnchanged}
```

**Parameters:**
- `includeUnchanged`: if false, a channel whose history already has a row for its current revision is skipped

**Request body:** The channel IDs to snapshot, as XML with `Content-Type: application/xml`: `<set><string>channel-id</string></set>`

**Response:** Result object with `snapshotted` (count), `unchanged` (count skipped) and `failed` (a list of "id: reason" strings, or null when nothing failed)

**Permission:** `CHANNELS_MANAGE`

---

### Get Code Template Snapshot List

Returns the current code templates, each with its library and the date of its newest history row.

```
GET /api/extensions/simple-channel-history/codeTemplateSnapshotList
```

**Parameters:** None

**Response:** List of item objects, as for the channel list, plus `library` (the library holding the code template, or null)

**Permission:** `CODE_TEMPLATES_MANAGE`

---

### Snapshot Code Templates

Writes a history row for each given code template as it is now.

```
POST /api/extensions/simple-channel-history/snapshotCodeTemplates?includeUnchanged={includeUnchanged}
```

**Parameters:**
- `includeUnchanged`: if false, a code template whose history already has a row for its current revision is skipped

**Request body:** The code template IDs to snapshot, as XML with `Content-Type: application/xml`: `<set><string>code-template-id</string></set>`

**Response:** Result object, as for Snapshot Channels

**Permission:** `CODE_TEMPLATES_MANAGE`

## Prune by Rule

A prune takes one of two rules. `keepRevisions` keeps the newest `keep` distinct revision numbers of each item. `olderThan` deletes rows created before `before`. Neither rule deletes an item's newest history row. The plugin refuses any other rule, a `keep` below 1, or a `before` of 0 or less with HTTP 400. The same permission, `Prune History`, covers channels and code templates. A preview writes no event; each prune request writes one.

### Preview a Prune of Channels

Counts the history rows a prune of the given channels would delete. Deletes nothing.

```
POST /api/extensions/simple-channel-history/pruneChannelsPreview?rule={rule}&keep={keep}&before={before}
```

**Parameters:**
- `rule` (required): `keepRevisions` or `olderThan`
- `keep`: for `keepRevisions`, how many of the newest revisions to keep, at least 1
- `before`: for `olderThan`, the date in milliseconds since 1970 that rows must be older than; above 0

**Request body:** The channel IDs to prune, as XML with `Content-Type: application/xml`: `<set><string>channel-id</string></set>`

**Response:** Result object with `rows` (history rows that would be deleted), `items` (items that would lose at least one row) and `failed` (a list of "id: reason" strings, or null when nothing failed)

**Permission:** `Prune History`

---

### Prune Channels

Deletes the history rows the rule selects for each given channel.

```
POST /api/extensions/simple-channel-history/pruneChannels?rule={rule}&keep={keep}&before={before}
```

**Parameters:**
- `rule` (required): `keepRevisions` or `olderThan`
- `keep`: for `keepRevisions`, how many of the newest revisions to keep, at least 1
- `before`: for `olderThan`, the date in milliseconds since 1970 that rows must be older than; above 0

**Request body:** The channel IDs to prune, as XML with `Content-Type: application/xml`: `<set><string>channel-id</string></set>`

**Response:** Result object, as for the preview, with the counts of rows and items actually deleted

**Permission:** `Prune History`

---

### Preview a Prune of Code Templates

Counts the history rows a prune of the given code templates would delete. Deletes nothing.

```
POST /api/extensions/simple-channel-history/pruneCodeTemplatesPreview?rule={rule}&keep={keep}&before={before}
```

**Parameters:**
- `rule` (required): `keepRevisions` or `olderThan`
- `keep`: for `keepRevisions`, how many of the newest revisions to keep, at least 1
- `before`: for `olderThan`, the date in milliseconds since 1970 that rows must be older than; above 0

**Request body:** The code template IDs to prune, as XML with `Content-Type: application/xml`: `<set><string>code-template-id</string></set>`

**Response:** Result object with `rows` (history rows that would be deleted), `items` (items that would lose at least one row) and `failed` (a list of "id: reason" strings, or null when nothing failed)

**Permission:** `Prune History`

---

### Prune Code Templates

Deletes the history rows the rule selects for each given code template.

```
POST /api/extensions/simple-channel-history/pruneCodeTemplates?rule={rule}&keep={keep}&before={before}
```

**Parameters:**
- `rule` (required): `keepRevisions` or `olderThan`
- `keep`: for `keepRevisions`, how many of the newest revisions to keep, at least 1
- `before`: for `olderThan`, the date in milliseconds since 1970 that rows must be older than; above 0

**Request body:** The code template IDs to prune, as XML with `Content-Type: application/xml`: `<set><string>code-template-id</string></set>`

**Response:** Result object, as for the preview, with the counts of rows and items actually deleted

**Permission:** `Prune History`

---
[← Quick Reference](Quick-Reference) | [Home](Home)
