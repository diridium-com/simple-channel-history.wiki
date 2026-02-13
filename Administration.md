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

These events are visible in **Settings** > **Events** and include details such as the item name, ID, and the user who performed the action.

---
[← Deleted Items](Deleted-Items) | [Next: Troubleshooting →](Troubleshooting)
