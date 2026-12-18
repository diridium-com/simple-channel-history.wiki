# Frequently Asked Questions

**Q: Does Simple Channel History capture history for channels that existed before the plugin was installed?**

A: No. History capture begins when the plugin is installed and the server is restarted. Existing channels will begin accumulating history with their next save operation. To create an initial history entry for existing channels, open each channel and save it (even without changes). Note that the first captured revision for pre-existing channels will typically show as Rev 2 (or higher), since OIE has already incremented the channel's internal revision number before the plugin was installed.

---

**Q: Can I restore a deleted channel from history?**

A: Yes. Starting with version 2.6.0, the plugin automatically saves a final XML snapshot when a channel or code template is deleted. Navigate to **Settings** > **Channel History** > **Deleted Items** to browse deleted items, download their XML, and re-import them into OIE. For versions prior to 2.6.0, deleted channels cannot be recovered from history.

---

**Q: Does the plugin work in the OIE web administrator?**

A: Yes, as of version 2.8.0, with full feature parity. The web UI requires the OIE web administrator 4.6+ and the Web Support plugin on the engine; see [Web Administrator](Web-Administrator). The plugin is safe to install whether or not a web administrator is in use.

---

**Q: Will I lose my history when upgrading the plugin or OIE?**

A: No. History is stored in the OIE database, so it survives both plugin upgrades and OIE engine upgrades. Install the new plugin version directly over the old one. Do not uninstall first: explicitly uninstalling the plugin through the Extensions panel permanently deletes all stored history.

---

**Q: How much storage does history consume?**

A: Storage depends on channel complexity and change frequency. A typical revision requires 10-100 KB. Monitor the channel_history and code_template_history tables to track actual consumption in your environment.

---

**Q: Does reverting a channel affect deployed configurations?**

A: Reverting restores the channel configuration but does not automatically redeploy. After reverting, you must manually deploy the channel for the restored configuration to take effect.

---

**Q: Can I export revision history?**

A: The plugin does not include a built-in export function. Database administrators can query the history tables directly to export revision data if needed.

---

**Q: Is history captured when channels are imported?**

A: Yes. Importing a channel triggers a save operation, which captures a history revision. The revision is attributed to the user performing the import.

---

**Q: Can I disable history capture for specific channels?**

A: No. History capture applies to all channels uniformly. The plugin does not support per-channel configuration.

---

**Q: What happens to history when I rename a channel?**

A: History is associated with the channel's internal identifier (UUID), not its name. Renaming a channel does not affect its history, and all previous revisions remain accessible.

---

**Q: What happens when I rename a destination connector?**

A: Destination components are matched by their internal metaDataId, so renaming a destination shows the actual changes in the diff viewer rather than appearing as a deletion and addition. The tree displays the newer destination name.

---

**Q: How does the plugin handle reordered filter or transformer steps?**

A: When steps are reordered without content changes, the sub-group node displays a "(steps reordered)" hint. Individual steps will still appear as modified due to their changed position, but the hint confirms only the ordering changed.

---

**Q: Can multiple users access history simultaneously?**

A: Yes. Multiple users can view history and diffs concurrently. However, revert and prune operations should be coordinated to avoid conflicts.

---

**Q: Does the plugin work with channel groups?**

A: The plugin tracks individual channels, not channel groups. Each channel within a group maintains its own independent history.

---

**Q: How long are deleted item snapshots kept?**

A: Deleted item snapshots are kept indefinitely until manually purged by an administrator. There is no automatic expiration or retention policy for deleted items.

---

**Q: What happens to revision history when a channel is deleted?**

A: When a channel or code template is deleted, the plugin saves a final XML snapshot in the deleted items table and then removes the item's revision history from the history table. Only the final snapshot is retained.

---

**Q: Can I diff two deleted items?**

A: Yes. In the Deleted Items sub-tab, Ctrl+Click to select exactly two items of the same type (both channels or both code templates), then click **Show Diff**. The older item appears on the left and the newer on the right. Channel diffs use the decomposed component view; code template diffs use a raw XML comparison.

---

**Q: Is there a configuration option to limit the number of revisions kept?**

A: No. The plugin does not have a setting to automatically cap the number of revisions retained. You can prune older revisions by hand. Open the history dialog for a channel or code template, select the oldest revision you want to keep, and use **Prune older revisions** to remove all earlier history rows. To prune many channels and code templates at once, use **Settings** > **Channel History** > **Prune** (Prune by rule): keep the newest N revisions of each item, or delete the revisions older than a date. See [Managing Storage](Managing-Storage).

---
[← Troubleshooting](Troubleshooting) | [Next: Quick Reference →](Quick-Reference)
