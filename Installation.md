# Installation

## Installation via OIE Administrator (Recommended)

The recommended installation method uses the OIE Administrator's built-in extension manager.

**Prerequisites:**
- Administrative access to OIE Administrator
- The Simple Channel History plugin package file (`simple-channel-history-2.6.2.zip`) or the latest version at https://github.com/diridium-com/simple-channel-history/releases

**Procedure:**

1. Open OIE Administrator and connect to your OIE server.

2. Navigate to **Settings** in the left panel.

3. Select the **Extensions** tab (or **Plugins** in some versions).

4. Click the **Install Extension** button (or **Browse** to locate the file).

5. Select the `simple-channel-history-2.6.2.zip` file from your local system.

6. Click **Open** to upload the plugin package.

7. Review the installation confirmation dialog and click **OK** to proceed.

8. When prompted, restart the OIE server to complete installation.

9. After the server restarts, reconnect with OIE Administrator.

## Command Line Installation

Simple Channel History may also be installed via the command line. Consult the Open Integration Engine User Manual for command line installation procedures.

## Verifying Installation

After installation and server restart, verify that Simple Channel History is properly installed:

<img src="images/1.jpg" alt="Extensions page showing Simple Channel History installed" width="700">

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

---
[← System Requirements](System-Requirements) | [Next: Getting Started →](Getting-Started)
