# Snapshots

## Overview

History starts with the first save after the plugin is installed. Channels and code templates that already exist have no history until someone saves them. That first row already contains the edited version, so you cannot compare or revert the first change.

A snapshot writes an item's current state to its history as a new row. Take a snapshot of everything right after installing or upgrading the plugin.

## Taking a Snapshot

1. Open **Settings** > **Channel History** and select the **Snapshots** sub-tab. It lists every channel and code template with the date of its newest history row, or "None", and its **History rows** and **Revisions** counts.

2. Select the items, using Ctrl+Click (Cmd+Click on macOS), or click **Select All**.

3. Click **Snapshot**.

<img src="images/snapshots.png" alt="The Swing Administrator's Snapshots sub-tab listing channels and code templates" width="800">

<img src="images/web-snapshots.png" alt="The web administrator's Snapshots sub-tab listing the same channels and code templates" width="800">

The plugin skips an item whose history already has a row for its current revision, unless you tick **Include unchanged items**.

The same sub-tab is available in the web administrator.

## What a Snapshot Contains

A snapshot copies the item's XML from the engine's own table into its history. The row records the user who clicked **Snapshot** and the time of the click.

A snapshot of an unchanged item repeats the revision number of the row before it, and the history list shows it as, for example, "Rev 5 (snapshot)".

## History Rows and Revisions

**History rows** counts every row in an item's history, snapshots included. This is the count a prune reduces. **Revisions** counts the different revision numbers among those rows. For example, a channel with 9 saved revisions and 3 snapshots taken while it was unchanged has 12 history rows and 9 revisions. Hovering over a column heading explains its count. See [Managing Storage](Managing-Storage) for how pruning uses the two counts.

## Permissions

Snapshotting channels needs the manage channels permission. Snapshotting code templates needs the manage code templates permission. For a user whose role restricts which channels they can see, the list leaves out channels outside the restrictions, and the plugin refuses the whole request if it names any of them.

Each snapshot request writes one event; see [Administration](Administration).

---
[← Managing Storage](Managing-Storage) | [Next: Deleted Items →](Deleted-Items)
