# Getting Started

## Accessing Channel History

Channel history may be accessed from two locations within OIE Administrator.

**Method 1: Channel Tasks Panel**

1. Navigate to the **Channels** view.

2. Select a channel from the channel list.

3. Locate the **Channel Tasks** panel on the left side of the window.

4. Click **View History**.

<img src="images/2.png" alt="Channel Tasks panel showing View History option" width="150">

**Method 2: Context Menu**

1. Navigate to the **Channels** view.

2. Right-click on a channel in the channel list.

3. Select **View History** from the context menu.

<img src="images/3.jpg" alt="Right-click context menu showing View History option" width="350">

## Accessing Code Template History

Code template history follows a similar access pattern.

**Procedure:**

1. Navigate to the **Code Templates** view.

2. Select a code template from the list.

3. Locate **View History** in the action panel or right-click context menu.

4. Click **View History** to open the history dialog.

## Understanding the History Dialog

The History Dialog presents a table of all saved revisions for the selected channel or code template.

<img src="images/4.jpg" alt="History Dialog showing revision table" width="600">

**Dialog Components:**

| Component | Description |
|-----------|-------------|
| Revision Table | Lists all revisions with metadata |
| Show Diff Button | Opens the diff viewer for selected revisions |
| Revert to Selected Button | Restores the selected revision |
| Close Button | Closes the dialog |
| Help Icon | Displays usage instructions |

**Table Columns:**

| Column | Description |
|--------|-------------|
| Revision | The revision identifier (displayed as "Rev N") |
| User | The username of the person who saved this revision |
| Date | The timestamp when this revision was saved |

The revision table is sorted in reverse chronological order, with the most recent revision at the top.

## Understanding Revision Information

Each revision entry represents a complete snapshot of the channel or code template at the time it was saved.

**Revision Numbering:**

Revisions are numbered sequentially starting from 1. The revision number corresponds to OIE's internal revision tracking for the channel or code template. When a channel is reverted, the system creates a new revision (incrementing the revision number) rather than replacing the existing revision.

**Timestamp Display:**

The Date column uses intelligent formatting for readability:

- Recent changes (within the past hour): Displayed as relative time (e.g., "5 minutes ago")
- Older changes: Displayed as absolute timestamp (e.g., "2025-02-03 14:30:45")

**User Attribution:**

The User column displays the username of the OIE user who saved the revision. This information is captured from the authenticated session at the time of the save operation.

---
[← Installation](Installation) | [Next: Comparing Versions →](Comparing-Versions)
