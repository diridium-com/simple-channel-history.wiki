# Frequently Asked Questions

**Q: Does Simple Channel History capture history for channels that existed before the plugin was installed?**

A: No. History capture begins when the plugin is installed and the server is restarted. Existing channels will begin accumulating history with their next save operation. To create an initial history entry for existing channels, open each channel and save it (even without changes). Note that the first captured revision for pre-existing channels will typically show as Rev 2 (or higher), since OIE has already incremented the channel's internal revision number before the plugin was installed.

---

**Q: Can I restore a deleted channel from history?**

A: No. Simple Channel History tracks revisions of existing channels but does not provide a mechanism to restore channels that have been deleted from OIE. Consider using OIE's channel export feature to maintain backups of critical channels.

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
[← Troubleshooting](Troubleshooting) | [Next: Quick Reference →](Quick-Reference)
