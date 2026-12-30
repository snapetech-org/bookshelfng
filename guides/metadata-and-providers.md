[BookshelfNG](../README.md) / [Guides](README.md) / Metadata and providers

# Metadata and providers

- [Metadata sources](#metadata-sources)
  - [Hardcover: direct API access](#hardcover-direct-api-access)
  - [Selectable runtime catalogs](#selectable-runtime-catalogs)
  - [Goodreads-compatible metadata and proxies](#goodreads-compatible-metadata-and-proxies)
- [Moving an existing library to Hardcover](#moving-an-existing-library-to-hardcover)
- [BookshelfNG with SeerrNG](#bookshelfng-with-seerrng)

## Metadata sources

### Hardcover: direct API access

The `hardcover` image uses BookshelfNG's native Hardcover GraphQL provider by
default. It searches Hardcover for books and authors and maps work, edition,
series, ISBN, and ASIN data into Bookshelf's existing metadata model. This
removes the extra metadata service from the normal request path.

Native access requires a Hardcover API token at runtime:

```env
HARDCOVER=true
HARDCOVER_AUTH=Bearer your-hardcover-api-token
```

`HARDCOVER_API_KEY` is accepted in place of `HARDCOVER_AUTH`. The default API
endpoint is `https://api.hardcover.app`; set `HARDCOVER_API_URL` to use a
compatible endpoint or test service. The Hardcover token can also be entered
in **Settings > Metadata > Primary Metadata Provider**. Environment credentials
take precedence over the saved setting; the settings API never returns the
saved token.

Native mode handles transient request failures and sparse or nullable metadata
responses, maps Hardcover work and edition records into Bookshelf's library
model, and caches responses in the BookshelfNG process for the lifetime of the
instance. Author responses are cached for 30 minutes, work responses for six
hours, and search responses for 10 minutes. These response caches are separate
from the author and book metadata stored in the library database. See the
[Hardcover API getting-started guide](https://github.com/hardcoverapp/hardcover-docs/blob/main/src/content/docs/api/Getting-Started.mdx)
and [Hardcover author schema](https://github.com/hardcoverapp/hardcover-docs/blob/main/src/content/docs/api/GraphQL/Schemas/Authors.mdx)
for Hardcover's API reference. BookshelfNG does not silently switch to another
metadata service after an API error.

When BookshelfNG creates the initial `Standard` metadata profile on a database
with no profiles, `HARDCOVER=true` selects a minimum popularity of 50; other
modes use 350. This lower default can keep more low-popularity catalog books
during refresh. Existing profiles are preserved and can be adjusted in the
metadata profile settings.

Text search fetches Hardcover's result IDs in one batched book query instead
of making a separate detail request for every result. ISBN/ASIN searches and
edition lookups fetch the parent work in the same GraphQL operation. API
requests are paced at one per second. BookshelfNG honors Hardcover's
`Retry-After` and exhausted rate-limit headers; when a limit is reached, it
stops sending further requests from this process until the reported reset and
returns an error for calls made during that cooldown instead of retrying into
the limit.

### Selectable runtime catalogs

Every provider used for runtime book discovery can be turned on or off
independently in **Settings > Metadata > Runtime Catalog Sources**. This
selection controls title, ISBN, ASIN, and import searches. It does not change
how existing library records refresh. Results from an alternate catalog retain
a provider-qualified ID and continue to resolve through that provider. Results
from the configured primary catalog keep its existing ID format so current
libraries continue to match them; older unqualified IDs also keep using the
configured primary provider.

The selectable sources are Hardcover, the configured Readarr-compatible
metadata API, Open Library, Google Books, Library of Congress, Gutendex,
Internet Archive, NDL Search, Europeana, and the Goodreads-compatible Apify
adapter. With no saved source selection, Bookshelf enables LOC, Gutendex, and
the currently configured primary provider. Open Library, Internet Archive,
NDL Search, and Apify are opt-in. Google Books and Europeana are enabled when
their keys are set. Hardcover needs its API token. All sources can be disabled,
including the configured primary provider's catalog search.

Field-level metadata preferences are configured separately from catalog
search. Choose an enabled supplemental catalog for a book's title,
description, publisher, language, release date, page count, cover, genres, or
author image. Edition details require a matching ISBN; work-level metadata
and images can also use an exact title-and-author match.
See [capabilities and compatibility](../docs/capabilities-and-compatibility.md#per-field-metadata-source-preferences).
Use [catalog metadata composition and unmapped-file recovery](../docs/catalog-metadata-and-unmapped-files.md)
to retry old no-match files in the UI, API, or CLI.

`BOOKSHELF_METADATA_SOURCES` accepts `hardcover`, `metadata-api`,
`openlibrary`, `googlebooks`, `loc`, `gutendex`, `internetarchive`, `ndl`,
`europeana`, and `apify-goodreads`. A custom value replaces the saved UI
selection; an empty value disables all runtime catalog searches. The
environment setting remains authoritative and disables catalog selection in
the UI. Saved credentials are stored in the BookshelfNG configuration database
and returned as presence flags only. Non-empty credential environment values
take precedence over saved values.

```env
HARDCOVER=true
HARDCOVER_AUTH=Bearer your-hardcover-api-token
GOOGLE_BOOKS_API_KEY=your-google-books-api-key
EUROPEANA_API_KEY=your-europeana-api-key
```

With these keys, Google Books and Europeana results are also queried alongside
the other selected sources. Library of Congress and Gutendex run without keys. Gutendex covers
Project Gutenberg's literature catalog, including multiple languages, and is
not a current commercial-book catalog. Google Books and Europeana are skipped
when their keys are absent. To search only these public catalogs, set
`BOOKSHELF_METADATA_SOURCES=loc,gutendex,openlibrary`; to disable all catalog
searches, set
`BOOKSHELF_METADATA_SOURCES=`.

Open Library can be enabled in **Settings > Metadata > Runtime Catalog
Sources**. It uses its public Search, Work, Edition, and Author APIs. Requests
identify BookshelfNG with its User-Agent, are paced to one per second, and are
cached for one day. Add a contact email in the same settings page or set
`OPEN_LIBRARY_CONTACT_EMAIL` so Open Library can identify the installation.
Open Library Work IDs and Author IDs stay namespaced in BookshelfNG, and its
edition mapping validates and normalizes ISBN-10 values to ISBN-13. Covers are
loaded from Open Library's Covers API when available. Read Open Library's
[API usage policy](https://openlibrary.org/developers/api),
[Search API](https://openlibrary.org/dev/docs/api/search), and
[Covers API](https://openlibrary.org/dev/docs/api/covers) documentation.

Internet Archive searches its text collection and resolves records by stable
item identifier. Catalog records and edition metadata vary, so treat it as an
optional fallback. NDL Search adds Japanese and partner-library metadata; it
does not provide artwork because NDL ended its thumbnail service on March 31,
2026. It is opt-in because requests are paced to one per second and usage
conditions vary by provider. Operators must show NDL Search API credit and
check the provider's licensing/application requirements, especially for
commercial or continuous use. See NDL's [thumbnail service notice](https://ndlsearch.ndl.go.jp/news/20260401_thumbnail).

To add a Goodreads-compatible Apify Actor:

```env
# Include only the providers you want; use metadata-api instead of hardcover
# when the Readarr-compatible metadata API should be searched.
BOOKSHELF_METADATA_SOURCES=hardcover,googlebooks,loc,gutendex,internetarchive,ndl,europeana,apify-goodreads
HARDCOVER_APIFY_GOODREADS_ACTOR=publisher~goodreads-scraper
HARDCOVER_APIFY_TOKEN=your-apify-token
# Override only when the Actor does not use searchQueries and maxItems:
HARDCOVER_APIFY_GOODREADS_INPUT_TEMPLATE={"searchQueries":[{{query}}],"maxItems":10}
```

Google Books public searches require a Google API key; user OAuth is not
needed. Europeana requires a free key from a registered account and searches
text records with open reuse status. It is a cultural heritage index rather
than a complete current-book catalog, and per-record metadata and cover
availability vary. See Europeana's [Search API documentation](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812/Search+API+Documentation),
[Record API documentation](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385674279/Record+API+Documentation),
and [API key registration](https://pro.europeana.eu/page/get-api). Library of
Congress search is public and rate limited. Requests are paced to one per 3.2
seconds per Bookshelf process and successful responses are cached for one day.
If multiple Bookshelf processes share an outbound IP, set a source list that
avoids querying LOC from every process. The optional Apify adapter runs a
user-selected Actor, whose schema, availability, terms, and pricing are
controlled by its publisher. The default Actor input is
`{"searchQueries":[{{query}}],"maxItems":10}`; a custom JSON template must
include the literal `{{query}}` placeholder, which Bookshelf replaces with a
JSON-escaped search string. Actor output is normalized from common Goodreads
scraper fields, and results missing a title or author are skipped.

Results from alternate providers receive a namespaced foreign ID such as
`hardcover:123`, `metadata-api:123`, `openlibrary:OL...W`,
`googlebooks:volume-id`, `loc:<encoded-record-url>`,
`europeana:<encoded-record-id>`, or `apify-goodreads:<encoded-record-key>`.
Bookshelf uses those same IDs for subsequent book and author metadata lookups;
it does not coerce them into numeric Goodreads IDs. The selected provider
names and credentials must remain
available when the library is refreshed. Search results are cached for 10
minutes; Open Library, Google Books, LOC, and Europeana responses and Apify
result sets are cached for one day. Provider failures are logged independently;
other configured sources continue to return results.

The source checkboxes and optional credentials are managed separately by each
BookshelfNG instance. If you choose to run separate ebook and audiobook
instances, configure each in its own **Settings > Metadata** page.
`HARDCOVER_NATIVE`,
`METADATA_URL`, and `HARDCOVER_API_URL` still select deployment mode or an API
endpoint and remain environment-level settings. SeerrNG's **Settings >
Metadata** page explains this boundary; its TMDB/TVDB selectors control video
metadata, not BookshelfNG catalogs. One-off SeerrNG migration-recovery adapters
also keep their own environment settings because they run outside BookshelfNG's
normal search process.

The source setting applies to the `hardcover` and `softcover` images. It does
not rewrite IDs already stored in the library, and it does not combine remote
catalog records into Hardcover itself.

### Goodreads-compatible metadata and proxies

The `softcover` image is intended for Goodreads-compatible metadata and
existing Readarr/softcover databases. Goodreads and Hardcover use different
foreign author, book, and edition IDs; those IDs cannot be converted by
changing an image tag or metadata URL.

BookshelfNG also supports the Readarr-compatible metadata API through
`METADATA_URL`. Use a hosted service such as rreading-glasses, preserve an
existing proxy or cache, or run your own compatible endpoint. In the
`hardcover` image, set `HARDCOVER_NATIVE=false` to select this compatibility
path instead of direct Hardcover GraphQL access. The choice is explicit, so
you can see which service is handling metadata requests.

`METADATA_URL` is a compatibility boundary, not an automatic multi-provider
aggregator. It can point to a service that itself translates or combines
providers, but BookshelfNG expects that service to return stable IDs and
compatible detail responses. Goodreads work and edition IDs, Hardcover IDs,
Google Books volume IDs, Open Library keys, and LOC identifiers are not
interchangeable. The optional runtime catalogs documented above provide
parallel search results and provider-specific detail lookups; they do not
rewrite IDs already stored in the library or silently replace a failed primary
provider.

## Moving an existing library to Hardcover

This section covers changing metadata providers. To move from BookshelfNG to
ChaptarrNG while retaining the current provider, use the
[ChaptarrNG migration instructions](../docs/migrate-from-bookshelfng-to-chaptarrng.md).

Do not switch an existing Goodreads/softcover database to Hardcover by changing
only the image tag or `METADATA_URL`. The two providers' foreign IDs are not
portable, and a direct switch can leave existing authors, books, and editions
that Hardcover cannot resolve.

Back up the ebook and audiobook configuration directories before migrating.
SeerrNG includes a migration helper that can inventory the source database,
rebuild strict matches against a temporary Hardcover BookshelfNG target, and
optionally use a softcover endpoint to recover metadata for stale IDs. Its
deterministic local database fallback can preserve books that Hardcover still
cannot import. Those fallback entries, such as `local:ebook:1076`, are local
Bookshelf records rather than native Hardcover records.

SeerrNG's migration helper can additionally search Google Books and the
Library of Congress and can optionally call a user-selected Apify Actor that
scrapes Goodreads-compatible catalogs. These sources are used to recover
candidate metadata and attempt strict remapping to Hardcover. Unmatched
metadata can enrich the optional local fallback. This tooling does not add
Google Books, LOC, or Apify results to BookshelfNG's ordinary search/detail
flows. Apify Actors are third-party services with Actor-specific schemas and
potential charges; Goodreads does not issue new public developer API keys.

## BookshelfNG with SeerrNG

SeerrNG can connect to BookshelfNG as a Readarr-compatible ebook or audiobook
service. That integration is optional; BookshelfNG can monitor, download, and
manage a library without SeerrNG.

Use one BookshelfNG instance and its existing database for both SeerrNG service
entries. New installations require Forms authentication for the web interface;
SeerrNG should use an API key in the `X-Api-Key` header. Legacy Readarr clients
that send `?apikey=` remain supported; set `BOOKSHELF_ALLOW_API_KEY_QUERY=false`
to require header credentials. To give SeerrNG a
separate restricted key, set `BOOKSHELF_SEERRNG_API_KEY` from a Docker/Kubernetes
secret. That credential can read library/search/profile/root-folder data and
add or update authors and books, but it cannot change system settings, reset
the administrator key, or run arbitrary commands. Replace the secret and
restart BookshelfNG to rotate it. Existing global API keys continue to work.

BookshelfNG advertises a versioned SeerrNG capability contract and accepts the
format-scoped routes `/readarr/{gr|hc}/ebook/api/v1` and
`/readarr/{gr|hc}/audiobook/api/v1`, where the dialect matches the configured
metadata provider. Both routes use the same BookshelfNG library and
database; a second instance or a database merge is not required. See the
[SeerrNG integration and security guide](../docs/seerrng-integration.md) for
trusted proxy, allowed-origin, API credential, and upgrade details.

For compatible book-add requests, BookshelfNG's
`/api/v1/book/lookup` response includes nested author and edition metadata when
it can resolve the requested book. Use the `softcover` image when retaining a
Readarr-compatible Goodreads database, or use the Hardcover migration process
above when moving to Hardcover metadata.

[All guides](README.md) · [Back to BookshelfNG](../README.md)
