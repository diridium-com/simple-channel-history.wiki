# System Requirements

## Open Integration Engine Version

Simple Channel History requires Open Integration Engine version 4.6.0 or later. The plugin utilizes APIs and extension points that may not be available in earlier versions.

Running OIE 4.5.2? Use [v2.6.2](https://github.com/diridium-com/simple-channel-history/releases/tag/v2.6.2) — the last release supporting 4.5.2.

To verify your OIE version:

1. Open OIE Administrator
2. Select **Help** from the menu bar
3. Select **About Mirth Connect** or **About Open Integration Engine**
4. Note the version number displayed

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
