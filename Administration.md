# Administration

## Database Storage Details

Simple Channel History creates four tables in the OIE database:

**channel_history Table:**

Stores revision history for channels. Each row represents one saved revision of one channel.

**code_template_history Table:**

Stores revision history for code templates. Each row represents one saved revision of one code template.

**deleted_channel Table:**

Stores final XML snapshots of deleted channels. Each row contains the complete channel configuration at the time of deletion, along with the name, item ID, deleting user, and deletion timestamp.

**deleted_code_template Table:**

Stores final XML snapshots of deleted code templates. Each row contains the complete code template configuration at the time of deletion, along with the name, item ID, deleting user, and deletion timestamp.

The history tables include indexes on the identifier columns (channel_id, code_template_id) to ensure efficient retrieval of history for specific items.

**Storage Location:**

History data resides in the same database as other OIE data. No separate database configuration is required.

**Uninstall Cleanup:**

When the plugin is explicitly uninstalled through OIE Administrator, all four tables (channel_history, code_template_history, deleted_channel, deleted_code_template) are dropped. This does not occur during plugin upgrades — only on explicit uninstall.

## Backup Considerations

**Included in Standard Backups:**

Because history data resides in the OIE database, it is automatically included in database backup procedures. No additional backup configuration is required for Simple Channel History.

**Restore Implications:**

When restoring from a database backup:

- History data is restored to the backup point in time
- Revisions captured after the backup are not available
- The restored history accurately reflects the state at backup time

**Backup Sizing:**

Account for history table growth when planning backup storage. History tables may grow significantly over time, especially in environments with frequent configuration changes.

## Audit Events

Simple Channel History logs the following operations to the OIE Events panel:

| Operation | Description |
|-----------|-------------|
| Revert Channel | A channel was reverted to a previous revision |
| Revert Code Template | A code template was reverted to a previous revision |
| Prune Channel History | Old revisions were pruned from a channel's history |
| Prune Code Template History | Old revisions were pruned from a code template's history |
| Purge Deleted Channel | A deleted channel snapshot was permanently removed |
| Purge Deleted Code Template | A deleted code template snapshot was permanently removed |
| Snapshot Channels, Snapshot Code Templates | A snapshot request. One event per request, with the number of items written ("Channels snapshotted" or "Code templates snapshotted"), whether unchanged items were included, the number skipped as unchanged, the number that failed, and the names of the items written |
| Prune by Rule | A prune by rule. One event per request, with the number of history rows deleted ("Channel history rows pruned" or "Code template history rows pruned"), the rule, the number of items affected, the number that failed, and the names of the items pruned. A preview writes no event |
| Purge Several Deleted Items | Several deleted snapshots purged in one request. One event per request, with the number purged ("Deleted channel snapshots purged" or "Deleted code template snapshots purged") and their names |
| Refused Request | The plugin refused a snapshot, prune by rule or purge of several items because the request named a channel outside the user's restrictions. The event's outcome is FAILURE, and it gives the action, the number of items named and, for channels, the IDs of the channels outside the restrictions |

These events are visible in **Settings** > **Events** and include details such as the item name, ID, and the user who performed the action. A snapshot, prune by rule or purge of several items writes its event with the outcome FAILURE when any item or chunk of the request fails.

The plugin writes its events under the name "Simple Channel History". A request that Role-Based Access Control refuses for a missing permission leaves no event, because the engine writes none of its own for these requests.

---
[← Deleted Items](Deleted-Items) | [Next: Troubleshooting →](Troubleshooting)
