# Simple Channel and Code Template History

**Version 2.5.0** | **For Open Integration Engine 4.5.2 and Later**

Simple Channel History is a plugin for Open Integration Engine (OIE) that provides automatic version control and history tracking for Channels and Code Templates. The plugin captures every saved version of your integration configurations, enabling you to review changes over time, compare different versions side-by-side, and restore previous versions when needed.

This capability addresses a critical need in integration environments where configuration changes must be tracked for compliance, debugging, and operational continuity. By maintaining a complete revision history within the OIE database, Simple Channel History eliminates the need for external version control systems while providing immediate access to historical configurations.

## Key Features

- **Automatic Version Capture**: Every channel and code template save operation automatically creates a new revision in the history database. No manual action is required to preserve versions.

- **Decomposed Component View**: Channel diffs are broken down into individual components — channel scripts, connector configurations, filter/transformer steps, and plugin properties — displayed in a navigable tree with color-coded change indicators.

- **Side-by-Side Comparison**: A built-in diff viewer displays two versions simultaneously with color-coded highlighting, including word-level inline highlighting to pinpoint exact changes within modified lines.

- **One-Click Revert**: Restore any channel or code template to a previous version with a single action. The system preserves the current version in history before applying the revert.

- **Storage Management**: Prune old revisions to manage database storage while retaining recent history according to your retention requirements.

- **Database-Backed Storage**: All history data resides in the OIE database, ensuring that revision history is included in standard database backup procedures.

## Version Information

| Attribute | Value |
|-----------|-------|
| Plugin Version | 2.5.0 |
| Minimum OIE Version | 4.5.2 |
| Minimum Java Version | 17 |
| Original Author | Kiran Ayyagari |
| Current Maintainer | Diridium Technologies Inc. |

## License

Simple Channel History is released under the Apache License, Version 2.0. You may obtain a copy of the license at:

http://www.apache.org/licenses/LICENSE-2.0

---
[Next: System Requirements →](System-Requirements)
