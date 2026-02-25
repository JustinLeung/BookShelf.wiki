# Services

All services are Swift **actors** for thread safety.

## GoogleBooksService

Direct client for the [Google Books API](https://developers.google.com/books/docs/v1/using).

**Base URL**: `https://www.googleapis.com/books/v1/volumes`

### Methods

| Method | Description |
|--------|-------------|
| `searchBooks(query:)` | General search |
| `searchBooks(title:author:)` | Targeted search with `intitle:` / `inauthor:` operators |
| `searchByISBN(_:)` | Exact `isbn:` lookup |

### Details
- Prefers ISBN-13 over ISBN-10 from response identifiers
- Builds cover URLs from `imageLinks`, upgrading HTTP to HTTPS
- Requests larger images via `zoom=2` parameter
- Custom error type: `GoogleBooksError`

## BookAPIService

Orchestration layer that combines multiple search backends with relevance scoring.

### `smartSearch(query:author:)`

Executes up to 6 search strategies in sequence, collecting and deduplicating results:

1. Google Books `intitle:` + `inauthor:` (if author provided)
2. Google Books combined query
3. Google Books author-only
4. Google Books `intitle:` only
5. Google Books generic query
6. **Open Library fallback** (if < 3 Google results)

### Relevance Scoring

Results are ranked by a point system:

| Criterion | Points |
|-----------|--------|
| Full query match in title | +50 |
| Individual word match (exact) | +10 |
| Individual word match (partial) | +5 |
| All query words found | +15 |
| Repeated word pattern | +10 each |
| Author word match | +8 each |
| Exact title match | +20 |

### Open Library Integration

- `fetchBook(isbn:)` — ISBN lookup
- `searchBooksOpenLibrary(query:)` — Title/author search
- Fetches author names and work descriptions asynchronously
- `fetchCoverImage(url:)` — Generic image download

## ImageCacheService

Two-tier cache for book cover images.

### Memory Cache
- In-memory dictionary with ordered keys
- Max 50 entries, FIFO eviction
- Fast access for visible books

### Disk Cache
- Location: `Caches/BookCovers/{isbn}.jpg`
- Persists across app launches
- `cacheSize()` returns total bytes on disk
- `clearCache()` removes all cached files

### `CachedAsyncImage` View

SwiftUI component that handles the full image loading lifecycle:
1. Check memory cache
2. Check disk cache
3. Download from URL
4. Cache in both tiers
5. Display with placeholder fallback
