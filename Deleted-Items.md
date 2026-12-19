# Deleted Items

## Overview

Simple Channel History automatically saves a final XML snapshot whenever a channel or code template is deleted from OIE. This enables recovery of accidentally removed items by downloading the saved XML and re-importing it.

When an item is deleted, the plugin:

1. Captures the complete serialized XML of the channel or code template
2. Stores the snapshot in the deleted items table along with the item name, ID, deleting user, and timestamp
3. Removes the item's revision history from the history table (since the item no longer exists)

## Accessing Deleted Items

Navigate to **Settings** > **Channel History** in OIE Administrator and select the **Deleted Items** sub-tab. The Channel History tab also has the **Snapshots** and **Prune** sub-tabs; see [Snapshots](Snapshots) and [Managing Storage](Managing-Storage).

<img src="images/deleted-items.png" alt="The Swing Administrator's Deleted Items sub-tab with two channels selected for purging" width="800">

<img src="images/web-deleted-items.png" alt="The web administrator's Deleted Items sub-tab with the same two channels selected" width="800">

## The Deleted Items Table

The table displays all saved deleted item snapshots with the following columns:

| Column | Description |
|--------|-------------|
| Type | "Channel" or "Code Template" |
| Name | The item's name at the time of deletion |
| Item ID | The channel or code template UUID |
| Deleted By | The username of the user who deleted the item |
| Date Deleted | When the item was deleted |

Click any column header to sort the table by that column. By default, items are sorted with the most recently deleted first.

**Filtering:**

Use the **Show** dropdown to filter by type: **All**, **Channels**, or **Code Templates**. Use the **Filter** text field to search by item name (case-insensitive). Both filters can be combined.

## Viewing a Deleted Item

To view the XML content of a deleted item:

1. Select a single row in the table.
2. Click **View XML**, or double-click the row.

For deleted channels, the XML is displayed in the decomposed component view, breaking the configuration into individual components (channel scripts, connectors, filter/transformer steps, etc.). For deleted code templates, the raw XML is displayed.

## Comparing Deleted Items

To compare two deleted items side by side:

1. Ctrl+Click (or Cmd+Click on macOS) to select exactly two rows of the **same type** (both channels or both code templates).
2. Click **Show Diff**.

The older item (by deletion date) appears on the left and the newer item on the right. Channel comparisons use the decomposed diff view with color-coded change indicators. Code template comparisons use a raw XML diff.

## Downloading XML

To download a deleted item's XML to a local file:

1. Select a single row in the table.
2. Click **Download XML**.
3. Choose a save location in the file dialog (the default filename is `<item name>.xml`).

The downloaded XML file can be re-imported into OIE using the standard channel or code template import procedure.

## Purging Deleted Items

To permanently remove deleted item snapshots:

1. Select one row, or several rows, in the table.
2. Click **Purge**.
3. Confirm the action in the confirmation dialog.

**Important:** Purging is permanent and irreversible. The snapshot cannot be recovered after purging. Purge operations are logged as audit events in the OIE Events panel. Purging several rows together writes one event for the request.

## Permissions

Access to deleted items requires management-level permissions:

| Item Type | Required Permission |
|-----------|-------------------|
| Deleted Channels | `CHANNELS_MANAGE` |
| Deleted Code Templates | `CODE_TEMPLATES_MANAGE` |

These permissions apply to all deleted item operations: viewing, downloading, diffing, and purging one snapshot or several. For a user whose role restricts which channels they can see, the list leaves out snapshots of channels outside the restrictions. The plugin refuses such a user's purge of several snapshots outright if any of them is outside the restrictions or no longer exists.

## How It Works

The plugin detects deletions through OIE's `ChannelPlugin` and `CodeTemplateServerPlugin` interfaces, which provide callbacks when channels and code templates are removed. When a deletion is detected:

1. The plugin serializes the item to its full XML representation.
2. The XML snapshot is stored in the `deleted_channel` or `deleted_code_template` database table.
3. Any existing revision history for the item in the `channel_history` or `code_template_history` table is removed.

This ensures that the final state of every deleted item is preserved without accumulating orphaned revision history.

---
[← Snapshots](Snapshots) | [Next: Administration →](Administration)
