# Managing History Storage

## Understanding Storage Impact

Simple Channel History stores complete XML representations of each channel and code template revision. Storage consumption depends on:

- **Configuration complexity**: Larger channels with more connectors, filters, and transformers consume more storage per revision
- **Change frequency**: Channels modified frequently accumulate more revisions
- **Number of channels**: Organizations with many channels accumulate history faster
- **Retention period**: Longer retention of old revisions increases total storage

As a general guideline, a typical channel revision requires 10-100 KB of database storage. Organizations with hundreds of channels and frequent changes may accumulate gigabytes of history data over time.

## Pruning Old Revisions

The prune function removes old revisions to reclaim database storage while preserving recent history. You can prune one item from its history list, or many channels and code templates at once by a rule.

### Pruning One Item

**Procedure:**

1. Open the History Dialog for the channel or code template.

2. Identify the oldest revision you wish to keep.

3. Right-click on that revision to open the context menu.

4. Select **Prune older revisions**.

<img src="images/prune-one-menu.png" alt="Prune context menu in the history list" width="600">

5. A confirmation dialog appears indicating the number of history rows that will be deleted, for example "Delete 4 history rows older than Rev 6?":

   <img src="images/prune-one-confirm.png" alt="Prune confirmation dialog" width="300">

6. Click **Yes** to proceed with the prune, or **No** to cancel.

7. If confirmed, the system deletes all history rows older than the selected revision.

8. A confirmation message displays the number of rows deleted.

9. The History Dialog refreshes to show the remaining revisions.

The history list doesn't offer the prune menu item on an item's oldest row, since nothing is older. Pruning one item from its history list needs the manage channels or manage code templates permission.

**Important:** Pruning is irreversible. Deleted revisions cannot be recovered except from database backups.

### Pruning Many Items by a Rule

The **Prune** sub-tab prunes many channels and code templates at once.

1. Open **Settings** > **Channel History** > **Prune**. It lists the same channels and code templates as the Snapshots sub-tab.

2. Select the items to prune.

3. Pick a rule: **Keep the newest N revisions**, or **Delete revisions older than** a date.

4. Click **Prune**. The plugin counts the history rows the rule would delete, shows the count, and deletes nothing until you confirm.

<img src="images/prune-by-rule.png" alt="The Swing Administrator's Prune sub-tab with four items selected and Keep the newest 3 revisions" width="800">

<img src="images/web-prune.png" alt="The web administrator's Prune sub-tab with the same four items selected and Keep the newest 3 revisions" width="800">

<img src="images/prune-by-rule-confirm.png" alt="Prune confirmation counting history rows across channels and code templates" width="410">

N counts revision numbers, so several rows with the same revision count as one. The **Delete revisions older than** rule deletes every history row created before the date, snapshots included, whatever its revision number. Neither rule deletes an item's newest history row.

The list shows each item's **History rows**, the count a prune reduces, and its **Revisions**, the count the **Keep the newest N revisions** rule uses. See [Snapshots](Snapshots) for an example.

Pruning by rule needs the **Prune History** permission when an authorization plugin such as Role-Based Access Control is installed. The lists also need manage channels or manage code templates. Each prune by rule writes an event; see [Administration](Administration).

### Pruning a Large History

On a large history, for example 100 channels with 512 revisions each and about 66,000 characters of XML per revision, pruning completes on every database, but it is slow on SQL Server, MySQL and Derby, and slowest on SQL Server. PostgreSQL and Oracle are much faster. On SQL Server, most of the time is the database deleting the stored XML. While a prune runs, channel saves wait on every database, because the prune keeps the engine lock each save needs. Saves go through when the prune finishes. With histories that large, prune a few channels at a time, or prune when nobody needs to save channels.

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

Deleted item snapshots can be purged one at a time, or several together, from the **Deleted Items** sub-tab under **Settings** > **Channel History**. See [Deleted Items](Deleted-Items) for details.

---
[← Reverting](Reverting) | [Next: Snapshots →](Snapshots)
