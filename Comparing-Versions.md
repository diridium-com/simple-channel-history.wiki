# Viewing and Comparing Versions

The diff viewer displays two revisions side-by-side, highlighting differences between them. Two methods are available for initiating a comparison.

## Quick Compare (Double-Click Method)

The fastest way to compare a revision with its predecessor:

1. Open the History Dialog.

2. Locate the revision you wish to examine.

3. Double-click the revision row.

4. The diff viewer opens, comparing the selected revision with the immediately preceding revision.

This method is ideal for reviewing what changed in a specific revision.

**Note:** Double-clicking the oldest revision (Rev 1) has no effect, as there is no preceding revision for comparison.

## Manual Selection Method

To compare any two revisions, regardless of their position in the history:

1. Open the History Dialog.

2. Click on the first revision you wish to compare.

3. Hold **Ctrl** (Windows/Linux) or **Cmd** (macOS) and click on the second revision.

4. Both revisions are now highlighted in the table.

5. Click the **Show Diff** button.

6. The diff viewer opens, displaying both selected revisions.

The newer revision appears on the left panel, and the older revision appears on the right panel.

## Understanding the Diff Display

The diff viewer window presents a comprehensive comparison interface.

<img src="images/5.jpg" alt="Diff viewer showing side-by-side comparison with color-coded changes" width="800">

### Color Coding Reference

The diff viewer uses color coding to identify different types of changes:

| Color | Meaning |
|-------|---------|
| Light Green | Line added in the newer version |
| Light Red | Line deleted from the older version |
| Light Yellow | Line modified (shown in left panel - newer version) |
| Light Blue | Line modified (shown in right panel - older version) |
| White | Line unchanged between versions |

### Navigating the Diff Viewer

**Header Section:**

The top of the diff viewer displays metadata for both versions:
- Left side: Newer revision number, user, and timestamp
- Right side: Older revision number, user, and timestamp

**Content Panels:**

- Left panel: Content of the newer (later) revision
- Right panel: Content of the older (earlier) revision
- Both panels display line numbers for reference

**Scrolling:**

The diff viewer features synchronized scrolling:
- Vertical scrolling in either panel scrolls both panels together
- Horizontal scrolling operates independently in each panel
- Use the mouse wheel or scroll bars to navigate

**Closing the Diff Viewer:**

- Click the **X** button in the window title bar
- Press the **Escape** key

---
[← Getting Started](Getting-Started) | [Next: Reverting →](Reverting)
