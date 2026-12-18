# Simple Channel and Code Template History

**Version 2.10.0** | **For Open Integration Engine 4.7.0**

> **Running an older OIE?** Each release loads only on the OIE version it was built for. For OIE 4.6.0, use [v2.8.1](https://github.com/diridium-com/simple-channel-history/releases/tag/v2.8.1). For OIE 4.5.2, use [v2.6.2](https://github.com/diridium-com/simple-channel-history/releases/tag/v2.6.2), which is Swing Administrator only: the web administrator UI needs plugin 2.8.0 or later.

Simple Channel History is a plugin for Open Integration Engine (OIE) that provides automatic version control and history tracking for Channels and Code Templates. Based on the original [git-ext](https://github.com/kayyagari/git-ext) plugin by Kiran Ayyagari, whose work made this project possible.

The plugin captures every saved version of your integration configurations, enabling you to review changes over time, compare different versions side-by-side, and restore previous versions when needed.

This capability addresses a critical need in integration environments where configuration changes must be tracked for compliance, debugging, and operational continuity. By maintaining a complete revision history within the OIE database, Simple Channel History eliminates the need for external version control systems while providing immediate access to historical configurations.

## Key Features

- **Automatic Version Capture**: Every channel and code template save operation automatically creates a new revision in the history database. No manual action is required to preserve versions.

- **Both Administrators**: All features are available in the classic Swing Administrator and, as of version 2.8.0, in the OIE web administrator with full parity. See [Web Administrator](Web-Administrator) for details and requirements.

- **Decomposed Component View**: Channel diffs are broken down into individual components — channel scripts, connector configurations, filter/transformer steps, and plugin properties — displayed in a navigable tree with color-coded change indicators. Destination components are matched by their internal ID, so renaming a destination shows the actual changes rather than a deletion and addition.

- **Step Reorder Detection**: When filter, transformer, or response transformer steps are reordered without other changes, the tree displays a "(steps reordered)" hint on the affected group node.

- **Destination Order Detection**: A dedicated "Destination Order" component shows changes in the ordering of destination connectors.

- **Side-by-Side Comparison**: A built-in diff viewer displays two versions simultaneously with color-coded highlighting, including word-level inline highlighting to pinpoint exact changes within modified lines.

- **One-Click Revert**: Restore any channel or code template to a previous version with a single action. The system preserves the current version in history before applying the revert.

- **Storage Management**: Prune old revisions to manage database storage while retaining recent history according to your retention requirements. Prune one item from its history list, or many channels and code templates at once by a rule: keep the newest N revisions, or delete revisions older than a date.

- **Snapshots**: Record the current state of the channels and code templates you choose, so that items nobody has saved since the plugin was installed get a first history row. See [Snapshots](Snapshots).

- **Deleted Items Tracking**: When a channel or code template is deleted, a final XML snapshot is automatically saved, enabling recovery of accidentally removed items through the Deleted Items sub-tab under **Settings** > **Channel History**.

- **Database-Backed Storage**: All history data resides in the OIE database, ensuring that revision history is included in standard database backup procedures.

## Version Information

| Attribute | Value |
|-----------|-------|
| Plugin Version | 2.10.0 |
| OIE Version | 4.7.0 |
| Minimum Java Version | 17 |
| Original Author | Kiran Ayyagari |
| Current Maintainer | Diridium Technologies Inc. |

## License

Simple Channel History is released under the Mozilla Public License, Version 2.0 (MPL-2.0). You may obtain a copy of the license at:

https://www.mozilla.org/en-US/MPL/2.0/

---
[Next: System Requirements →](System-Requirements)
