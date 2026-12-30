# BookshelfNG

> [!IMPORTANT]
> **BookshelfNG support and development has ended.** All BookshelfNG features have been merged into
> [ChaptarrNG](https://github.com/snapetech-org/chaptarrng). No further BookshelfNG
> updates are planned. Existing users should [migrate to ChaptarrNG](#migrate-to-chaptarrng);
> new installations should use ChaptarrNG.
>
> See the [pinned end-of-support announcement](https://github.com/snapetech-org/bookshelfng/issues/247).

[![.NET 11](https://img.shields.io/badge/.NET-11-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/en-us/platform/support/policy)

BookshelfNG is a self-hosted ebook and audiobook library manager descended
from Readarr. Follow authors and books, monitor indexers for new releases,
automatically grab downloads, and organize, rename, and upgrade files in your
library. BookshelfNG is a complete app on its own. It does not require SeerrNG
or a metadata proxy.

BookshelfNG is built on .NET 11.

Support SnapeTech projects on [Ko-fi](https://ko-fi.com/snapetech).

Published containers and native release
archives include the required runtime; source builds require the .NET 11 SDK.

The reference sections below describe BookshelfNG for existing installations.
For current development, downloads, and support, visit
[ChaptarrNG](https://github.com/snapetech-org/chaptarrng).

BookshelfNG is for people who want Readarr-style book automation with a choice
of metadata providers. Goodreads-compatible metadata services and native
Hardcover remain available for primary library refreshes. Runtime catalog
search is independently selectable across those providers, Open Library, and
the other public catalogs. See [Metadata sources](guides/metadata-and-providers.md#metadata-sources) for
provider behavior and settings.

For local MCP access, see the [SnapeTech MCP integration guide](docs/integrations/snapetech-mcp.md).

[Migration guide](docs/migrate-from-bookshelfng-to-chaptarrng.md) · [ChaptarrNG](https://github.com/snapetech-org/chaptarrng) · [Backup guide](docs/encrypted-backups.md) · [Legacy documentation](docs/README.md) · [All guides](guides/README.md)

## Protect the library first

Record your version, metadata provider, database type, root folders and download mappings. Keep a restorable copy of the database, configuration, media and any backup passphrase. Complete a migration preview before allowing the replacement service to write files.

| Existing installation | Next step |
| --- | --- |
| Docker or NAS | [Choose a migration tool](docs/migrate-from-bookshelfng-to-chaptarrng.md) and compare the old and new mounts. |
| Standalone application or service | Follow the [ChaptarrNG instructions](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md) for the operating system. |
| Encrypted backup | Review the [backup format](docs/encrypted-backups.md) and confirm access to the recovery material. |
| SeerrNG integration | Record the existing [routing and format settings](guides/metadata-and-providers.md#bookshelfng-with-seerrng). Check one ebook and one audiobook after migration. |

## Verify the move

Compare author counts and a sample of editions with the old library. Open a previously imported file and check the selected metadata provider. Keep automated downloads paused until you have verified paths and permissions. If the preview reports an unsupported schema, stop there and retain the original installation.

The following guides document the **retired application** for operators who still need to inspect a setting or restore data. Their historical installation commands are for existing deployments.

## Migrate to ChaptarrNG

ChaptarrNG provides migration and rollback tools for existing BookshelfNG
libraries. Start with the [migration instructions](docs/migrate-from-bookshelfng-to-chaptarrng.md),
then choose the tool for your installation:

| Installation or task | Instructions |
| --- | --- |
| Docker or a Docker-based host | [Docker migration instructions](docs/migrate-from-bookshelfng-to-chaptarrng.md#docker-migration-helper) · [snapshot helper](https://github.com/snapetech-org/chaptarrng/blob/main/scripts/bookshelfng-to-chaptarrng.sh) |
| Native Windows, Linux, macOS, or FreeBSD installation | [Standalone ChaptarrNG Console](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md#migrate-with-the-standalone-chaptarrng-console) |
| Manually installed Linux systemd service | [Service migration instructions](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md#one-time-bootstrap-for-a-manually-installed-linux-systemd-service) |
| Restore a portable BookshelfNG backup | [Backup import instructions](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md#restore-a-bookshelfng-backup-archive) |

Stop BookshelfNG before taking the migration snapshot. Back up the complete
appdata directory and deployment settings, run a migration preview with the
correct metadata-provider mode, and review the results before applying the
conversion. Keep the source backup until the migrated library, file paths,
download clients, and integrations have been checked. The appdata snapshot
does not include media or downloads stored outside that directory.

Use a [current ChaptarrNG release](https://github.com/snapetech-org/chaptarrng/releases/latest)
for both preview and migration. Existing BookshelfNG tags and packages should
not be assumed to switch to ChaptarrNG automatically. The
[full migration reference](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md)
covers provider settings, multiple databases, platform-specific setup, and rollback.

## Guides

<a id="capabilities"></a><a id="one-instance-for-ebooks-and-audiobooks"></a><a id="optional-audiobook-m4b-merging"></a><a id="quick-start"></a><a id="standalone-app"></a>

**[Existing installations](guides/existing-installations.md)**

<a id="bookshelfng-with-seerrng"></a><a id="goodreads-compatible-metadata-and-proxies"></a><a id="hardcover-direct-api-access"></a><a id="metadata-sources"></a><a id="moving-an-existing-library-to-hardcover"></a><a id="selectable-runtime-catalogs"></a>

**[Metadata and providers](guides/metadata-and-providers.md)**

<a id="documentation"></a><a id="optional-diagnostics"></a><a id="releases"></a><a id="support-and-contributing"></a><a id="upstream-and-license"></a>

**[Release history and support](guides/release-history-and-support.md)**

[Releases](https://github.com/snapetech-org/bookshelfng/releases) · [Documentation index](docs/README.md) · [Changelog](CHANGELOG.md) · [Report a security issue](SECURITY.md) · [Attribution](UPSTREAM_ATTRIBUTION.md) · [License](LICENSE)
