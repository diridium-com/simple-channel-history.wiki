# Installation

## Installation via OIE Administrator (Recommended)

The recommended installation method uses the OIE Administrator's built-in extension manager.

**Prerequisites:**
- Administrative access to OIE Administrator
- The Simple Channel History plugin package file (`simple-channel-history-2.10.0.zip`) or the latest version at https://github.com/diridium-com/simple-channel-history/releases

**Procedure:**

1. Open OIE Administrator and connect to your OIE server.

2. Navigate to **Settings** in the left panel.

3. Select the **Extensions** tab (or **Plugins** in some versions).

4. Click the **Install Extension** button (or **Browse** to locate the file).

5. Select the `simple-channel-history-2.10.0.zip` file from your local system.

6. Click **Open** to upload the plugin package.

7. Review the installation confirmation dialog and click **OK** to proceed.

8. When prompted, restart the OIE server to complete installation.

9. After the server restarts, reconnect with OIE Administrator.

## Command Line Installation

Simple Channel History may also be installed via the command line. Consult the Open Integration Engine User Manual for command line installation procedures.

## Upgrading

To upgrade to a new version, install the new plugin package over the existing installation using the same procedure above, then restart the server. Do not uninstall the old version first.

> **Warning:** Uninstalling the plugin through the Extensions panel permanently deletes all stored history, including channel revisions, code template revisions, and deleted item snapshots. Upgrades never touch your data. Always install the new version directly over the old one.

### Snapshot After Installing or Upgrading

After installing or upgrading, take a snapshot of everything, so that every existing channel and code template has a first history row: open **Settings** > **Channel History** > **Snapshots**, click **Select All**, and click **Snapshot**. See [Snapshots](Snapshots).

### Role-Based Access Control

If you use Role-Based Access Control, give the new **Prune History** permission to the roles that should be able to prune by rule. The Snapshots and Prune lists also need the manage channels or manage code templates permission, as does pruning a single item from its history list.

### Upgrading OIE Itself

History is stored in the OIE database, so it survives engine upgrades. After upgrading OIE, the previously installed plugin will not start, because each plugin release is built for a specific OIE version. This is expected and none of your history is lost. Install the plugin version that matches your new OIE version and restart the server.

For example, when moving from OIE 4.6.0 to 4.7.0:

1. Upgrade OIE. The existing plugin v2.8.1 will not start on 4.7.0.
2. Install plugin v2.10.0 and restart the server. Do not uninstall the old version first.

If you use Role-Based Access Control, install its release for 4.7.0 in the same maintenance window: 4.7.0 skips the older rbac release too, and without rbac every user has full access.

If you stand up 4.7.0 as a fresh installation rather than an in-place upgrade, point it at the same database. Your history will be available again as soon as the plugin is installed.

## Verifying Installation

After installation and server restart, verify that Simple Channel History is properly installed:

<img src="images/extensions-2.10.0.png" alt="Extensions page showing Simple Channel History 2.10.0 installed" width="800">

1. Open OIE Administrator and connect to your server.

2. Navigate to **Settings** > **Extensions** (or **Plugins**).

3. Locate "Simple Channel History" in the list of installed extensions.

4. Verify the status shows as **Enabled**.

5. Navigate to the **Channels** view and select any channel.

6. Confirm that **View History** appears in the Channel Tasks panel on the left side.

If "View History" does not appear, verify that the server was restarted after installation.

## First-Time Initialization (Automatic Database Setup)

Simple Channel History automatically creates its required database tables during the first OIE server startup after installation. No manual database configuration is required.

The initialization process:

1. Detects the configured database platform
2. Executes the appropriate schema creation script
3. Creates the `channel_history` table
4. Creates the `code_template_history` table
5. Creates the `deleted_channel` table
6. Creates the `deleted_code_template` table
7. Creates necessary indexes for performance

This process occurs only once. Subsequent server startups detect the existing tables and skip initialization.

## Web Administrator UI

The same ZIP carries the plugin's web administrator UI. No separate installation is needed: after the server restart, a web administrator connected to the engine discovers and loads it automatically, provided the [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin/releases) is installed on the engine. See [Web Administrator](Web-Administrator) for requirements and features. On servers without a web administrator the web UI files are simply never loaded.

---
[← System Requirements](System-Requirements) | [Next: Getting Started →](Getting-Started)
