# Models

All models live in `BookShelf/Models/Book.swift`.

## ReadStatus

```swift
enum ReadStatus: String, Codable, CaseIterable {
    case wantToRead = "want_to_read"
    case read = "read"
}
```

| Case | Raw Value | Display Name |
|------|-----------|-------------|
| `.wantToRead` | `"want_to_read"` | "Want to Read" |
| `.read` | `"read"` | "Read" |

## Book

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

### Computed Properties

| Property | Returns | Description |
|----------|---------|-------------|
| `readStatus` | `ReadStatus` | Get/set wrapper around `readStatusRaw` |
| `authorsDisplay` | `String` | `"Alice, Bob"` or `"Unknown Author"` |
| `amazonURL` | `URL?` | `https://www.amazon.com/dp/{isbn}` (hyphens stripped) |
| `audibleURL` | `URL?` | `https://www.audible.com/search?keywords={title}` |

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
