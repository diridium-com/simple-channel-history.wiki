# Administration

## Database Storage Details

Simple Channel History creates two tables in the OIE database:

**channel_history Table:**

Stores revision history for channels. Each row represents one saved revision of one channel.

**code_template_history Table:**

Stores revision history for code templates. Each row represents one saved revision of one code template.

Both tables include indexes on the identifier columns (channel_id, code_template_id) to ensure efficient retrieval of history for specific items.

**Storage Location:**

History data resides in the same database as other OIE data. No separate database configuration is required.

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

---
[← Managing Storage](Managing-Storage) | [Next: Troubleshooting →](Troubleshooting)
