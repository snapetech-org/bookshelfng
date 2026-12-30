[BookshelfNG](../README.md) / [Guides](README.md) / Release history and support

# Release history and support

- [Releases](#releases)
- [Documentation](#documentation)
- [Support and contributing](#support-and-contributing)
- [Optional diagnostics](#optional-diagnostics)
- [Upstream and license](#upstream-and-license)

## Releases

[Existing BookshelfNG releases](https://github.com/snapetech-org/bookshelfng/releases)
remain available for reference and recovery. No further BookshelfNG updates
are planned. For maintained downloads, use
[ChaptarrNG releases](https://github.com/snapetech-org/chaptarrng/releases/latest).

BookshelfNG's container naming distinguishes the metadata provider:

- `softcover` and `softcover-v<release-version>` use Readarr-compatible metadata.
- `hardcover`, `latest`, and `hardcover-v<release-version>` use native Hardcover metadata.

Preserve the source provider choice when migrating. Changing an image tag
alone does not convert Goodreads and Hardcover identifiers. See the
[migration instructions](../docs/migrate-from-bookshelfng-to-chaptarrng.md).

## Documentation

- [Migrate to ChaptarrNG: tools, preparation, and rollback](../docs/migrate-from-bookshelfng-to-chaptarrng.md)
- [Documentation index](../docs/README.md)
- [OpenID Connect sign-in: provider setup, callbacks, allow-lists, and recovery](../docs/oidc-authentication.md) · [shared provider catalog](https://github.com/snapetech-org/seerrng/blob/main/docs/maintainers/oidc-provider-catalog.md)
- [Fork feature inventory, upstream comparison, and compatibility boundaries](../docs/capabilities-and-compatibility.md)
- [Import matching and multiple formats](../docs/import-matching-and-formats.md)
- [Search, direct downloads, torrent adoption, and queue workflows](../docs/search-and-downloads.md)
- [Audiobook narrator tags and Audiobookshelf sidecars](../docs/audiobookshelf-metadata.md)
- [BookLore import uploads](../docs/booklore-integration.md)
- [Series pack search](../docs/series-pack-search.md)
- [Optional audiobook M4B merging](../docs/audiobook-m4b-merging.md)
- [Metadata providers and configuration](metadata-and-providers.md#metadata-sources)
- [Moving an existing library to Hardcover](metadata-and-providers.md#moving-an-existing-library-to-hardcover)
- [Author metadata storage, refresh policy, and troubleshooting](../docs/author-metadata-refresh.md)
- [Reporting issues and collecting useful logs](../docs/reporting-issues.md)
- [.NET 11 source builds, including the UI and Linux x86/FreeBSD packages](../docs/dotnet-11-platform-builds.md)
- [Standalone installation and platform support](../docs/standalone-install.md)
- [Release distribution channels and publisher setup](../docs/distribution.md)
- [Optional diagnostics module](../src/Bookshelf.Diagnostics/README.md)
- [Release-note format and preview](../release-notes/README.md)
- [SeerrNG migration metadata source matrix](https://github.com/snapetech-org/seerrng/blob/main/docs/using-seerr/bookshelf-metadata-sources.md)

## Support and contributing

BookshelfNG support has ended. Please direct migration questions, bug reports,
and contributions to [ChaptarrNG](https://github.com/snapetech-org/chaptarrng).
Include the source BookshelfNG version, destination ChaptarrNG version,
installation method, and relevant logs when
[reporting a migration problem](https://github.com/snapetech-org/chaptarrng/issues).
Remove API keys, tokens, and other credentials from logs before posting.

The [pinned announcement](https://github.com/snapetech-org/bookshelfng/issues/247)
explains the transition. BookshelfNG documentation remains available for
existing installations and historical reference.

## Optional diagnostics

The standard BookshelfNG image sends no analytics or exception reports. An
optional module can report aggregated application-start, book-grab, book-import,
and download-failure counts to an OTLP collector you configure. It requires the
module assembly, an explicit enable flag, an HTTPS endpoint, and a bearer token.
It sends no book or author metadata, paths, search terms, log messages,
exception details, or persistent installation identifier. The collector can
still see the source IP address of the HTTPS request. See the
[diagnostics module instructions](../src/Bookshelf.Diagnostics/README.md) for the
data schema and installation steps.

## Upstream and license

BookshelfNG is derived from [Bookshelf](https://github.com/pennydreadful/bookshelf),
a revival of [Readarr](https://github.com/Readarr/Readarr), and
[Prowlarr](https://github.com/Prowlarr/Prowlarr). Those projects are licensed
under GPLv3, and BookshelfNG is distributed under the terms of GPLv3. See
[LICENSE](../LICENSE.md).

The [capability and compatibility guide](../docs/capabilities-and-compatibility.md)
records the features inherited from upstream and the additions developed in
BookshelfNG. [Upstream attribution](../UPSTREAM_ATTRIBUTION.md) credits the source
projects and contributions that informed the fork.

Copyright 2025–2026.

[All guides](README.md) · [Back to BookshelfNG](../README.md)
