# Troubleshooting

## History Not Appearing

**Symptom:** The "View History" option does not appear, or the history dialog shows no revisions.

**Possible Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Plugin not installed | Verify installation per the [Installation](Installation) page |
| Plugin not enabled | Navigate to Settings > Extensions and enable the plugin |
| Server not restarted | Restart OIE server after installation |
| Channel never saved | History begins with the first save after plugin installation; older channels have no history until re-saved. Use **Settings** > **Channel History** > **Snapshots** to give existing items a first history row; see [Snapshots](Snapshots) |
| Database tables not created | Check server logs for migration errors; verify database connectivity |

## Cannot Revert Channel

**Symptom:** The "Revert to Selected" button is disabled or clicking it produces an error.

**Possible Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Most recent revision selected | Select an older revision; cannot revert to current version |
| No revision selected | Select exactly one revision in the table |

## Cannot Prune Revisions

**Symptom:** The "Prune older revisions" context menu item is not available or produces an error.

**Possible Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Only one revision exists | Cannot prune when only one revision exists |
| Oldest revision selected | The history list doesn't offer the menu item on an item's oldest row. Select a newer revision; prune deletes the history rows older than the selected one |

## Prune Takes a Long Time

**Symptom:** A prune of many items takes a long time, and saving a channel waits while it runs.

**Explanation:** On a large history, a prune is slow on SQL Server, MySQL and Derby, and channel saves wait until it finishes. See [Managing Storage](Managing-Storage#pruning-a-large-history) for the details and what to do.

---
[← Administration](Administration) | [Next: FAQ →](FAQ)
