# System Requirements

## Open Integration Engine Version

Simple Channel History 2.10.0 requires Open Integration Engine 4.7.0. The engine loads a plugin only on the exact OIE version it was built for, so each OIE release has its own plugin release.

For OIE 4.6.0, use [v2.8.1](https://github.com/diridium-com/simple-channel-history/releases/tag/v2.8.1). For OIE 4.5.2, use [v2.6.2](https://github.com/diridium-com/simple-channel-history/releases/tag/v2.6.2), which is Swing Administrator only: the web administrator UI needs plugin 2.8.0 or later.

To verify your OIE version:

1. Open OIE Administrator
2. Select **Help** from the menu bar
3. Select **About Mirth Connect** or **About Open Integration Engine**
4. Note the version number displayed

## Web Administrator (Optional)

The plugin is safe to install whether or not the OIE web administrator is in use. All history features work as always from the Swing Administrator; the web UI portion of the plugin is simply never loaded until a web administrator is present.

To use the plugin from the web administrator, you need:

- OIE web administrator 4.6 or later
- A [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin/releases) release for your OIE version, installed on the engine, which serves plugin web UIs to the web administrator. Simple Channel History 2.10.0 was tested with Web Support 1.4.0.

## Java Version

The plugin requires Java 17 or later. OIE installations meeting the minimum version requirement typically include a compatible Java runtime.

## Supported Databases

Simple Channel History supports all database platforms supported by OIE:

| Database | Supported Versions |
|----------|-------------------|
| PostgreSQL | 10 and later |
| MySQL | 5.7 and later |
| Oracle | 12c and later |
| Microsoft SQL Server | 2016 and later |
| Apache Derby | Embedded (included with OIE) |

The plugin automatically detects the database platform and applies the appropriate schema during initialization.

---
[← Home](Home) | [Next: Installation →](Installation)
