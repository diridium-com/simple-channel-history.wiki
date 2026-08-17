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

The older revision appears on the left panel, and the newer revision appears on the right panel.

## Channel Diff: Decomposed Component View

When comparing channel revisions, the diff viewer presents a **decomposed component view** that breaks the channel into individual components for targeted review.

<img src="images/5.jpg" alt="Decomposed component diff view with tree navigation and side-by-side comparison" width="800">

### Component Tree

The left side of the diff window displays a navigable tree of all channel components, organized by:

- **Channel Properties** — channel-level configuration (everything outside connectors and scripts)
- **Channel Scripts** — preprocessing, postprocessing, deploy, and undeploy scripts
- **Source Connector** — configuration, scripts, filter steps, transformer steps, and plugin properties
- **Destination Connectors** — each destination with its own configuration, scripts, filter/transformer/response transformer steps, and plugin properties

Each component in the tree displays a colored circle icon indicating its change status:

| Icon Color | Meaning |
|------------|---------|
| Orange | Modified between versions |
| Red | Removed in the newer version |
| Green | Added in the newer version |
| Gray | Unchanged between versions |

Group nodes (e.g., "Source Connector", "Filter") inherit the most significant change status of their children.

### Destination Rename Handling

Destination components are matched by their internal metaDataId, not by name. If you rename a destination connector between versions, the diff viewer shows the actual configuration changes rather than displaying the old name as "removed" and the new name as "added". The tree always displays the newer destination name.

### Step Reorder Detection

When filter, transformer, or response transformer steps are reordered without any content changes, the sub-group node displays a "(steps reordered)" hint. Individual steps will still show as modified (since their position changed), but the hint confirms that no content was added, removed, or altered — only the ordering changed.

### Destination Order

A "Destination Order" component at the top of the tree shows the ordering of destination connectors. If destinations were reordered between versions, this component highlights the change.

### Filtering and Labels

Two checkboxes at the bottom of the tree panel control the display:

- **Show Changed Only** — hides unchanged components, showing only items that differ between versions
- **Show Labels** — appends text labels such as "(changed)", "(added)", or "(removed)" to tree node names

### Viewing Component Diffs

Click any leaf node in the tree to display its side-by-side diff in the right panel. The tree automatically selects the first changed component when the view opens.

A summary line below the tree shows the count of changed components (e.g., "3 of 12 components changed").

### Raw XML View

Click the **Show Raw XML** button at the top of the diff window to switch to a full raw XML diff of the entire channel. Click **Show Component View** to return to the decomposed view.

## Code Template Diff

Code template comparisons display a standard side-by-side diff of the full XML content, as code templates are not decomposed into sub-components.

## Understanding the Diff Display

### Color Coding Reference

The diff viewer uses a git-style two-color scheme:

| Color | Meaning |
|-------|---------|
| Light Green | Line added in the newer version |
| Light Red | Line deleted from the older version |
| Light Green (right panel) | Modified line — new version |
| Light Red (left panel) | Modified line — old version |
| Darker Green highlight | Changed characters within a modified line (new) |
| Darker Red highlight | Changed characters within a modified line (old) |
| White | Line unchanged between versions |

Word-level (character-level) highlighting is applied within modified lines, making it easy to identify exactly what changed without reading the entire line.

### Navigating the Diff Viewer

**Header Section:**

The top of the diff viewer displays metadata for both versions:
- Left side: Older revision number, user, and timestamp
- Right side: Newer revision number, user, and timestamp

**Content Panels:**

- Left panel: Content of the older (earlier) revision
- Right panel: Content of the newer (later) revision
- Both panels display line numbers for reference

**Scrolling:**

The diff viewer features synchronized scrolling:
- Vertical scrolling in either panel scrolls both panels together
- Horizontal scrolling in either panel scrolls both panels together
- Use the mouse wheel or scroll bars to navigate

**Closing the Diff Viewer:**

- Click the **X** button in the window title bar
- Press the **Escape** key

---
[← Web Administrator](Web-Administrator) | [Next: Reverting →](Reverting)
