# Managing History Storage

## Understanding Storage Impact

Simple Channel History stores complete XML representations of each channel and code template revision. Storage consumption depends on:

- **Configuration complexity**: Larger channels with more connectors, filters, and transformers consume more storage per revision
- **Change frequency**: Channels modified frequently accumulate more revisions
- **Number of channels**: Organizations with many channels accumulate history faster
- **Retention period**: Longer retention of old revisions increases total storage

As a general guideline, a typical channel revision requires 10-100 KB of database storage. Organizations with hundreds of channels and frequent changes may accumulate gigabytes of history data over time.

## Pruning Old Revisions

The prune function removes old revisions to reclaim database storage while preserving recent history.

**Procedure:**

1. Open the History Dialog for the channel or code template.

2. Identify the oldest revision you wish to keep.

3. Right-click on that revision to open the context menu.

4. Select **Prune older revisions**.

<img src="images/7.jpg" alt="Prune context menu" width="600">

5. A confirmation dialog appears indicating the number of revisions that will be deleted:

   <img src="images/8.jpg" alt="Prune confirmation dialog" width="350">

6. Click **Yes** to proceed with the prune, or **No** to cancel.

7. If confirmed, the system deletes all revisions older than the selected revision.

8. A confirmation message displays the number of revisions deleted.

9. The History Dialog refreshes to show the remaining revisions.

**Important:** Pruning is irreversible. Deleted revisions cannot be recovered except from database backups.

## Pruning Best Practices

**Establish a Retention Policy:**

Define organizational guidelines for how long revision history should be retained. Common approaches include:

- Keep all revisions for the past 90 days
- Keep at least the 10 most recent revisions
- Keep all revisions until a release milestone is reached

**Prune During Maintenance Windows:**

For large-scale pruning operations, consider performing them during scheduled maintenance windows to minimize any potential performance impact.

**Prune Before Database Backups:**

If storage is a concern, prune old revisions before scheduled database backups to reduce backup size and duration.

**Document Pruning Actions:**

Maintain a record of when pruning was performed and what retention threshold was applied. This supports audit and compliance requirements.

**Consider Selective Pruning:**

Rather than pruning all channels uniformly, consider retaining longer history for critical channels while pruning more aggressively on development or test channels.

## Deleted Item Snapshots

In addition to revision history, the plugin stores a final XML snapshot whenever a channel or code template is deleted. These snapshots also consume database storage.

Deleted item snapshots can be individually purged from the **Deleted Items** settings panel. See [Deleted Items](Deleted-Items) for details.

---
[← Reverting](Reverting) | [Next: Deleted Items →](Deleted-Items)
