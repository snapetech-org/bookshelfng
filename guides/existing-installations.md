[BookshelfNG](../README.md) / [Guides](README.md) / Existing installations

# Existing installations

- [One instance for ebooks and audiobooks](#one-instance-for-ebooks-and-audiobooks)
- [Capabilities](#capabilities)
- [Quick start](#quick-start)
- [Standalone app](#standalone-app)
- [Optional audiobook M4B merging](#optional-audiobook-m4b-merging)

## One instance for ebooks and audiobooks

A single BookshelfNG instance and database can track ebooks and audiobooks on
the same author and book records. You do not need separate BookshelfNG
instances just to support both formats. When SeerrNG routes ebook and
audiobook requests separately, both service entries can point to this same
BookshelfNG URL and API key.

Each author keeps the existing `Path` as the default, with optional ebook and
audiobook folder overrides for future imports, upgrades, and renames. Changing
an override alone does not move existing files. In the author editor, use
**Move existing ebooks** or **Move existing audiobooks** to preview and queue a
move for one author. To move one format for several authors, open the author
library, choose **Author Editor**, select authors, then choose **Move selected
media**. Both workflows are also available through the
[API and CLI](../docs/media-storage.md).

A move includes only media files and book sidecars registered in the current
instance. It does not sweep unknown files, move author-wide extras, or merge a
second instance's catalog or database. Bulk previews show each destination,
missing files, conflicts, and estimated copy space; any conflict prevents the
batch from being queued. A queued move runs in the background and is not an
all-or-nothing transaction, so review its progress in **Activity → Queue**.
Move actions require the instance's administrator API key. BookshelfNG has no
separate in-app administrator and regular-user roles.

For a legacy ebook/audiobook setup with two BookshelfNG instances, move each
instance's tracked format from that source instance, then import or rescan the
files in the instance you are keeping. Keep both source databases until the
files have been moved and verified: BookshelfNG does not merge their author,
book, profile, monitoring, or history records. The full
[legacy consolidation runbook](../docs/media-storage.md#consolidating-a-legacy-two-instance-library)
covers destination mounts, backups, the UI/API/CLI steps, and follow-up import.
Quality and metadata profiles have optional ebook and audiobook overrides;
each format falls back to the author's shared profile when its override is
unset. Separate instances remain an option for isolated databases or settings.

## Capabilities

- **Choose how book metadata is served.** The `hardcover` image includes a
  native Hardcover GraphQL provider. Search, author, work, edition, series,
  ISBN, and ASIN lookups go from BookshelfNG directly to Hardcover. There is
  no proxy between them. When you need one, BookshelfNG can use a
  Readarr-compatible metadata endpoint instead, including a service you host
  yourself.
- **Keep old libraries usable.** The `softcover` image retains Goodreads
  compatible IDs and import behavior for existing Readarr/softcover databases.
  You can also choose a compatible metadata endpoint with `METADATA_URL`.
- **Identify ebooks from their own metadata.** BookshelfNG reads identifiers
  embedded in ebook files, strips ISBN formatting, validates ISBN-10 and
  ISBN-13 check digits, and prefers ISBN-13 when an ebook provides multiple
  valid identifiers. ISBN and ASIN are also used for direct metadata searches
  and edition matching.
- **Control catalog search timing.** The Add page waits for you to submit a
  search by default. Enable search-as-you-type when you want results as you
  enter a query; the preference is saved in the current browser.
- **Find and compare likely releases.** Import identification searches by
  ISBN, ASIN, and Goodreads ID before using author and title. If author
  information is missing, it can search by title alone. Candidate editions
  are ranked using identifiers and available edition details; ambiguous
  matches can still need review. Search result ordering is preserved.
- **Keep multiple formats for a book.** Different ebook formats and audiobook
  files can stay attached to the same book. Import and upgrade decisions only
  compare compatible formats; see [import matching and format support](../docs/import-matching-and-formats.md).
- **Import common ebook and audiobook formats.** Recognized ebooks include
  EPUB, KEPUB, MOBI, AZW3, and PDF. Audiobooks include M4B, MP3, FLAC, AAC,
  M4A, OGG, and related formats; see the [complete extension list](../docs/capabilities-and-compatibility.md#supported-file-formats).
- **Tune edition matching and series names.** Metadata profiles can rank
  edition title, format, and publisher terms, and choose preferred series for
  filenames and metadata. See [import matching and format support](../docs/import-matching-and-formats.md).
- **Organize books for Jellyfin.** Jellyfin's Books library expects each book
  in its own folder. Enable **Rename Books** and use a book-title folder in
  **Standard Book Format**; see the [Jellyfin folder layout guide](../docs/import-matching-and-formats.md#folder-layout-for-jellyfin-books-libraries).
- **Import books from the lists you use.** BookshelfNG supports Goodreads
  shelves, owned books, series, and Listopia lists, plus native Hardcover list
  imports. Hardcover imports honor the lists selected in configuration.
- **Search MyAnonamouse directly.** The native MyAnonamouse indexer lets you
  use the tracker without adding Prowlarr as an intermediary.
- **Connect current download clients.** BookshelfNG supports qBittorrent 5.2
  authentication alongside the download clients inherited from Readarr.
- **Build chaptered audiobook files when needed.** Completed downloads with
  multiple tracks for one edition can be merged into a single M4B when
  `BOOKSHELF_M4B_MERGE=true` and an FFmpeg executable is available. This is
  opt-in; the standard Docker image includes FFmpeg.
- **Keep the familiar automation.** Monitor authors and books, watch indexer
  RSS feeds for releases, search for missing monitored books, apply quality
  and metadata profiles, manage download clients, scan and import existing
  files, and rename or upgrade releases automatically. Optionally move
  configured extra files when author renaming moves books to a new folder; see
  [sidecar rename behavior](../docs/capabilities-and-compatibility.md#renamed-book-sidecar-files).
- **Search and recover downloads.** Use interactive release search to choose
  an available release when an indexer supports it. BookshelfNG can search
  again after a failed download; automatic grabs and manually selected grabs
  have separate re-search settings. You can adopt a matching torrent already
  in a download client, and ignore an unmatched queue item without deleting
  the download. For supported ebook sources, add the built-in **Direct
  Download** indexer. It uses an API key when configured and can optionally
  resolve slow links in headless Chromium; its built-in client tracks the
  transfer without another download-client service. Direct search is
  interactive and does not provide RSS. See
  [search and download workflows](../docs/search-and-downloads.md).
- **Use narrator credits to identify audiobooks.** Import matching compares
  narrator tags with edition metadata when both are present. Narrators stay
  separate from authors, appear in book search and filtering, and can be
  written to audio files when audio tag writing is enabled. See
  [audiobook metadata](../docs/audiobookshelf-metadata.md).
- **Send imports to BookLore.** BookLore is an optional supported app. Add it
  as a notification destination to upload imported files to its BookDrop
  review queue; BookshelfNG runs without BookLore. See the
  [BookLore integration guide](../docs/booklore-integration.md). During a
  ChaptarrNG migration, this saved connection remains configured for BookLore;
  it is not automatically rewritten to BookOrbit. See the
  [migration overview](../docs/migrate-from-bookshelfng-to-chaptarrng.md).
- **Connect a Calibre Content Server.** Configure a Calibre library as a root
  folder to add imported books to the library, sync metadata, and convert into
  configured output formats.
- **Keep library activity private.** BookshelfNG removes Servarr's Sentry
  analytics and exception-reporting integration. An independent diagnostics
  module is available for operators who explicitly install and enable it; the
  standard app image contains no reporting module or telemetry SDK.

BookshelfNG retains the Readarr-compatible API and the broader Readarr
library-management workflow. A book can keep multiple ebook formats and
audio files in one instance; import and upgrade checks keep those formats
separate. See [import matching and format support](../docs/import-matching-and-formats.md).

Some capabilities are part of the Bookshelf and Readarr lineage rather than
unique BookshelfNG additions. The [capabilities and compatibility guide](../docs/capabilities-and-compatibility.md)
compares those upstream features with BookshelfNG's additions and
documents provider boundaries, migration limits, and implementation links.

Author and book metadata are persisted in BookshelfNG's application database.
Refreshing a book for an author already in the library reuses that local author
record when the provider IDs match, so a book refresh does not need to fetch the
author's full catalog again. Automatic author validation is age and activity
based; manual refreshes and metadata-profile changes can force an update. See
[Author metadata storage and refresh behavior](../docs/author-metadata-refresh.md)
for the exact rules, Hardcover request caching and rate-limit behavior, failure
handling, troubleshooting logs, and source-code references.

## Quick start

**New installations should use [ChaptarrNG](https://github.com/snapetech-org/chaptarrng).**
The example below is retained as a reference for existing BookshelfNG
installations. The image contains the backend and web UI; a source build is
not required. Save the example as `compose.yaml`.

The web interface listens on port `8787`. Persist `/config`, and mount your
downloads and library paths so BookshelfNG and your download clients can
access them.

```yaml
services:
  bookshelf:
    image: ghcr.io/snapetech/bookshelfng:hardcover
    ports:
      - "127.0.0.1:8787:8787"
    volumes:
      - ./bookshelf-config:/config
      - /path/to/downloads:/downloads
      - /path/to/books:/books
    restart: unless-stopped
```

Run `docker compose pull` and `docker compose up -d`, then open
`http://localhost:8787` to set up your root folder, metadata source, indexers,
and download clients. The
`softcover` image is available for Goodreads-compatible libraries. Both
published Linux images support `amd64` and `arm64` hosts.

## Standalone app

BookshelfNG also runs directly on Windows, macOS, Linux, and FreeBSD. Native
release archives include the .NET runtime and web UI; they do not require
SeerrNG or a container runtime. Start an extracted Linux, macOS, or FreeBSD
archive with:

```sh
./Readarr -nobrowser -data="$HOME/.local/share/bookshelfng"
```

On Windows, run `Readarr.exe` and set a persistent data path under
`%LOCALAPPDATA%`, or use the Windows x64 setup installer attached to each
release. The installer registers BookshelfNG as a service and backs up the
existing Readarr-compatible data before upgrades. Then open
`http://localhost:8787`. The
[standalone installation guide](../docs/standalone-install.md) covers platform
archives, data migration, system services, and package-specific setup.

The [distribution channels guide](../docs/distribution.md) records BookshelfNG's
package formats and installation channels. Use the
[migration instructions](../docs/migrate-from-bookshelfng-to-chaptarrng.md) when
moving an existing service to ChaptarrNG.

## Optional audiobook M4B merging

To combine a multi-track audiobook download into a single chaptered M4B, set
`BOOKSHELF_M4B_MERGE=true`. This applies to completed downloads received from a
download client. BookshelfNG groups approved tracks by book and edition,
orders them using embedded disc and track numbers or filenames, creates a
chapter for each track, and reruns the normal import checks on the merged
file. If FFmpeg is unavailable, a merge fails, or the merged file fails import
checks, BookshelfNG keeps the original tracks and continues the normal import.

The standard Docker image includes FFmpeg. For native installs, provide an
executable named `ffmpeg` on BookshelfNG's `PATH`, or set
`BOOKSHELF_FFMPEG_PATH` to its path. The merge transcodes audio to stereo AAC
at 44.1 kHz and 128 kbps by default.
Set `BOOKSHELF_M4B_AAC_BITRATE_KBPS` to a value from 48 to 320 to choose a
different bitrate. When the merged file imports successfully in move mode,
the original tracks are removed; copy mode and downloads that cannot be moved
retain their source tracks. See the [capabilities and compatibility guide](../docs/capabilities-and-compatibility.md#audiobook-m4b-merging)
for the exact behavior and implementation references.

[All guides](README.md) · [Back to BookshelfNG](../README.md)
