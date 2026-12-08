# Documentation index

BookshelfNG support has ended, and its features have moved to
[ChaptarrNG](https://github.com/snapetech-org/chaptarrng). Start with the
[migration instructions](migrate-from-bookshelfng-to-chaptarrng.md) or read the
[pinned announcement](https://github.com/snapetech-org/bookshelfng/issues/247).

The guides below describe existing BookshelfNG installations. Use the
[main README](../README.md) for the project overview and metadata-provider reference.

## Migration to ChaptarrNG

| Guide | Covers |
| --- | --- |
| [Migration instructions](migrate-from-bookshelfng-to-chaptarrng.md) | Preparation, tool selection, provider identity, backup, preview, apply, and rollback |
| [Docker migration instructions](migrate-from-bookshelfng-to-chaptarrng.md#docker-migration-helper) | Appdata snapshot and the published image's migration and rollback commands |
| [Standalone migration tool](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md#migrate-with-the-standalone-chaptarrng-console) | Console migration commands for native installations |
| [ChaptarrNG releases](https://github.com/snapetech-org/chaptarrng/releases/latest) | Maintained application downloads |

## Product behavior and library workflows

| Guide | Covers |
| --- | --- |
| [Fork rationale, capabilities, and compatibility](capabilities-and-compatibility.md) | BookshelfNG's standalone and SeerrNG features, upstream comparison, and compatibility |
| [Import matching and formats](import-matching-and-formats.md) | Coexisting ebook and audiobook files, import thresholds, weighted edition terms, and preferred series |
| [Catalog metadata and unmapped files](catalog-metadata-and-unmapped-files.md) | Combining metadata, covers, and author images across catalogs; retrying unmapped files with the UI, API, or CLI |
| [Media storage](media-storage.md) | Initializing new authors' format paths, per-author and bulk moves, previews, API/CLI usage, permissions, and library consolidation |
| [Search and downloads](search-and-downloads.md) | Add-page catalog search, torrent and direct-download indexers, browser-assisted link resolution, torrent adoption, and queue handling |
| [Series pack search](series-pack-search.md) | Searching a series and reviewing multi-book packs in Manual Import |
| [Author metadata refresh](author-metadata-refresh.md) | Stored author metadata, refresh schedule, request limits, and troubleshooting |
| [Encrypted portable backups](encrypted-backups.md) | Passphrase-protected backup export, restore, API routes, and file format |
| [Reporting issues](reporting-issues.md) | Which application and container logs to include for UI and API failures |

## Audiobooks and integrations

| Guide | Covers |
| --- | --- |
| [Audiobook metadata](audiobookshelf-metadata.md) | Narrator fields and tags, plus Audiobookshelf OPF sidecars |
| [Audiobook M4B merging](audiobook-m4b-merging.md) | Combining multi-track downloads into chaptered M4B files |
| [BookLore integration](booklore-integration.md) | Uploading imported files to BookLore BookDrop |

## Authentication and access

| Guide | Covers |
| --- | --- |
| [OpenID Connect sign-in](oidc-authentication.md) | Provider registration, exact callback URLs, verified-email admission, local sessions, Apple setup, recovery, and troubleshooting. |

## Installation and release operations

| Guide | Covers |
| --- | --- |
| [Standalone installation](standalone-install.md) | Native archives, Windows installer, packages, and platform setup |
| [Distribution channels](distribution.md) | Published artifacts, release destinations, and publisher configuration |
| [BookshelfNG .NET 11 source builds (archive)](dotnet-11-platform-builds.md) | Legacy BookshelfNG backend and UI build, including its Linux x86 and FreeBSD runtime packs; these are not ChaptarrNG targets |
| [Release-note fragments](../release-notes/README.md) | User-facing release-note format and preview command |
| [Legacy optional diagnostics module (archive)](https://github.com/snapetech-org/chaptarrng/blob/main/docs/OPTIONAL_DIAGNOSTICS.md) | ChaptarrNG's disabled-by-default replacement, aggregate events, explicit opt-in, and privacy limits |

## Historical development records

These records document the work that preceded BookshelfNG's retirement. They
retain dated implementation and validation details; current migration steps
are linked above.

| Record | Covers |
| --- | --- |
| [Setup experience contract](maintainers/setup-experience-contract.md) | Historical migration and setup design |
| [BookshelfNG feature inventory](maintainers/bookshelfng-parity-roadmap.md) | Features reviewed during consolidation into ChaptarrNG |
| [Consolidation report](maintainers/chaptarr-consolidation.md) | Source inventory, database conversion, and historical validation |

