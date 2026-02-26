# Models

Models live in `BookShelf/Models/`.

## ReadStatus

```swift
enum ReadStatus: String, Codable, CaseIterable {
    case wantToRead = "want_to_read"
    case currentlyReading = "currently_reading"
    case read = "read"
}
```

| Case | Raw Value | Display Name | Icon |
|------|-----------|-------------|------|
| `.wantToRead` | `"want_to_read"` | "Want to Read" | `bookmark.fill` |
| `.currentlyReading` | `"currently_reading"` | "Reading" | `book.fill` |
| `.read` | `"read"` | "Read" | `checkmark.circle.fill` |

## Book

**File**: `BookShelf/Models/Book.swift`

SwiftData `@Model` class — the core persistent entity.

### Stored Properties

| Property | Type | Notes |
|----------|------|-------|
| `isbn` | `String` | Primary identifier |
| `title` | `String` | |
| `authors` | `[String]` | |
| `publisher` | `String?` | |
| `publishDate` | `String?` | |
| `pageCount` | `Int?` | |
| `bookDescription` | `String?` | |
| `coverImageData` | `Data?` | `@Attribute(.externalStorage)` |
| `dateAdded` | `Date` | Defaults to now |
| `readStatusRaw` | `String` | Backing store for `readStatus` |
| `rating` | `Int?` | 1–5 stars, only for `.read` books |
| `dateStarted` | `Date?` | Auto-set on `.currentlyReading` transition |
| `dateFinished` | `Date?` | Auto-set on `.read` transition |
| `currentPage` | `Int?` | Current reading position |
| `progressPercentage` | `Double?` | 0.0–1.0 reading progress |

### Computed Properties

| Property | Returns | Description |
|----------|---------|-------------|
| `readStatus` | `ReadStatus` | Get/set wrapper around `readStatusRaw` |
| `calculatedProgress` | `Double?` | Prefers page-based, falls back to percentage, clamped 0–1 |
| `daysToRead` | `Int?` | Calendar days from `dateStarted` to `dateFinished` |
| `ratingDisplay` | `String` | `"★★★☆☆"` or empty |
| `authorsDisplay` | `String` | `"Alice, Bob"` or `"Unknown Author"` |
| `amazonURL` | `URL?` | `https://www.amazon.com/dp/{isbn}` (hyphens stripped) |
| `audibleURL` | `URL?` | `https://www.audible.com/search?keywords={title}` |

## ReadingProgressEntry

**File**: `BookShelf/Models/ReadingProgressEntry.swift`

SwiftData `@Model` that records each progress update as a timestamped entry.

| Property | Type | Notes |
|----------|------|-------|
| `bookISBN` | `String` | Links to `Book.isbn` |
| `page` | `Int?` | Page number at time of update |
| `percentage` | `Double?` | Progress percentage at time of update |
| `timestamp` | `Date` | Defaults to now |

**Key method**: `pagesRead(since:)` computes the positive page difference between two entries.

## ReadingGoal

**File**: `BookShelf/Models/ReadingGoal.swift`

SwiftData `@Model` for daily and weekly page goals. Singleton pattern — only one instance exists.

| Property | Type | Notes |
|----------|------|-------|
| `dailyPageGoal` | `Int?` | e.g. 30 pages/day; `nil` = no goal |
| `weeklyPageGoal` | `Int?` | e.g. 200 pages/week; `nil` = no goal |
| `dateCreated` | `Date` | |
| `dateModified` | `Date` | Updated on each save |

## BookSearchResult

Lightweight DTO for API responses before conversion to `Book`.

```swift
struct BookSearchResult: Identifiable {
    let id: UUID
    let isbn, title: String
    let authors: [String]
    let publisher, publishDate: String?
    let pageCount: Int?
    let description: String?
    let coverURL: URL?

    func toBook(coverData: Data? = nil) -> Book
}
```

`toBook(coverData:)` maps all fields to a new `Book` instance. Cover image data is passed in separately since it's fetched asynchronously.
