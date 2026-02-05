# Troubleshooting

## History Not Appearing

**Symptom:** The "View History" option does not appear, or the history dialog shows no revisions.

**Possible Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Plugin not installed | Verify installation per the [Installation](Installation) page |
| Plugin not enabled | Navigate to Settings > Extensions and enable the plugin |
| Server not restarted | Restart OIE server after installation |
| Channel never saved | History begins with the first save after plugin installation; older channels have no history until re-saved |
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
| Oldest revision selected | Select a newer revision; prune deletes revisions older than selected |

---
[← Administration](Administration) | [Next: FAQ →](FAQ)
