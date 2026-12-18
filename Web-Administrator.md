# Web Administrator

As of version 2.8.0, every Simple Channel History feature is available in the OIE web administrator with full parity to the Swing Administrator. Both administrators read and write the same history data, so revisions captured in one are immediately visible in the other, and permissions and audit events behave identically.

The web administrator UI was contributed by Chris Gibson, who also built the OIE web administrator itself and designed the extension framework that plugins like this one build on.

## Requirements

- OIE web administrator 4.6 or later
- A [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin/releases) release for your OIE version, installed on the engine

Nothing extra is installed on the web administrator side. The engine serves the plugin's web UI to any connected web administrator once the plugin is installed and the server restarted. Without a web administrator, the plugin works exactly as before from the Swing Administrator.

## Viewing History

Right-click a channel or code template, or use its tasks pane, and select **View History**. The revision table lists revision, user, and date, newest first.

- Double-click a revision to compare it with the previous one
- Ctrl/Cmd-click two revisions, then **Show Diff**, to compare any two versions
- Select a single older revision and click **Revert to Selected** to restore it
- Right-click a revision for the prune option, which deletes the history rows older than it

## Comparing Versions

Channel comparisons use the same decomposed component view as the Swing client: a navigable tree of channel scripts, source and destination connectors, filter/transformer/response transformer steps, connector plugins, and destination order, with color-coded change indicators, "(steps reordered)" hints, a Show Changed Only filter, and a raw XML toggle.

The side-by-side panes render in the web administrator's Monaco diff viewer with inline highlighting. Script components are displayed with JavaScript syntax highlighting; everything else as XML. Code templates compare as a raw side-by-side diff.

## Channel History Settings Tab

**Settings** > **Channel History** has three sub-tabs, as in the Swing Administrator: **Deleted Items**, **Snapshots** and **Prune**. A role sees only the sub-tabs it has permission to use.

- **Deleted Items** is the final-snapshot browser: filter by type, search by name, sort by any column, and view, diff, download, or purge a snapshot. Select two items of the same type to compare them. Select several rows to purge them together. See [Deleted Items](Deleted-Items).
- **Snapshots** records the current state of the channels and code templates you select. See [Snapshots](Snapshots).
- **Prune** deletes old history rows from many items at once by a rule. See [Managing Storage](Managing-Storage).

The Snapshots and Prune screens in the web administrator are built on Chris Gibson's Web Support plugin.

<img src="images/web-snapshots.png" alt="Snapshots sub-tab in the web administrator" width="800">

<img src="images/web-prune.png" alt="Prune sub-tab in the web administrator" width="800">

<img src="images/web-deleted-items.png" alt="Deleted Items sub-tab in the web administrator with two rows selected" width="800">

---
[← Getting Started](Getting-Started) | [Next: Comparing Versions →](Comparing-Versions)
