# Reverting to a Previous Version

## When to Use Revert

The revert function restores a channel or code template to a previously saved state. Common use cases include:

- **Recovering from errors**: Restore a working configuration after an incorrect change
- **Undoing changes**: Return to a previous version when new changes prove problematic
- **Comparing behavior**: Temporarily restore an old version to test behavior differences
- **Disaster recovery**: Quickly restore a known-good configuration during an incident

## Reverting a Channel

**Procedure:**

1. Open the History Dialog for the channel.

2. Review the revision list and select the revision you wish to restore.

3. Click the **Revert to Selected** button.

4. A confirmation dialog appears:

   <img src="images/6.jpg" alt="Revert confirmation dialog" width="400">

5. Click **Yes** to proceed with the revert, or **No** to cancel.

6. If confirmed, the system restores the selected revision.

7. A success message confirms the operation.

8. The History Dialog refreshes to show the updated revision list.

## Reverting a Code Template

The procedure for reverting a code template is identical to reverting a channel:

1. Open the History Dialog for the code template.

2. Select the desired revision.

3. Click **Revert to Selected**.

4. Confirm the operation in the dialog.

5. The code template is restored to the selected revision.

## What Happens During Revert

Understanding the revert process helps set appropriate expectations:

1. **Content Retrieval**: The system retrieves the complete XML configuration from the selected revision.

2. **Metadata Update**: The restored configuration receives updated metadata:
   - The current user is recorded as the person making the change
   - The timestamp reflects the current time
   - The revision number increments (does not reuse the old number)

3. **Description Annotation**: The channel or code template description is updated with a revert history block:

   <img src="images/11.png" alt="Revert history in channel description" width="700">

   **Important:** Do not edit or delete the `--- BEGIN REVERT HISTORY ---` and `--- END REVERT HISTORY ---` tags. The plugin uses these markers to track revert history. You may add your own notes outside of these tags.

4. **Save Operation**: The restored configuration is saved through the normal save process.

5. **History Capture**: Because the revert triggers a standard save, a new revision is automatically captured, preserving the restored state in history.

6. **UI Refresh**: The channel list or code template list refreshes to reflect the restored configuration.

## Important Considerations

**Revert Creates a New Revision:**

Reverting does not remove or modify existing history entries. Instead, it creates a new revision containing the restored content. The original revisions remain available for future reference or comparison.

**Cannot Revert to Current Version:**

The **Revert to Selected** button is disabled when the most recent revision is selected. Reverting to the current version would have no effect.

**Deploy After Revert:**

Reverting a channel configuration does not automatically deploy the restored version. After reverting, review the configuration and deploy the channel if appropriate for your environment.

**Code Template Dependencies:**

When reverting a code template, be aware that channels referencing the code template may be affected. Review dependent channels after reverting a code template to ensure compatibility.

**Concurrent Edit Consideration:**

If another user is editing the same channel or code template, reverting may cause conflicts. Coordinate with team members when performing revert operations on shared configurations.

---
[← Comparing Versions](Comparing-Versions) | [Next: Managing Storage →](Managing-Storage)
