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

---
[← Quick Reference](Quick-Reference) | [Home](Home)
