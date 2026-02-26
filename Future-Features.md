# Future Features

Planned enhancements for BookShelf. Detailed design documents are in `docs/feature-plans/`.

## Planned

| # | Feature | Complexity |
|---|---------|------------|
| 01 | Home Screen Widgets | High |
| 02 | Goodreads CSV Import | High |
| 03 | Custom Shelves / Collections | Medium |
| 04 | Quote Scanner (OCR) | High |
| 05 | Reading Timer | Medium |
| 06 | Affiliate Links | Low |

---

### 01 — Home Screen Widgets
WidgetKit integration for iOS home screen widgets:

- **Currently Reading** (small/medium) — Cover, title, progress ring
- **Challenge Progress** (small) — Books read / goal with progress arc
- **Reading Stats** (medium) — Streak, pages this week, books this month

Requires shared App Group container for SwiftData access from widget extension. Deep links back to relevant app screens.

### 02 — Goodreads CSV Import
Multi-step import flow for migrating from Goodreads:

1. File picker for CSV selection
2. Parse and preview mapped data (shelf → status, dates, ratings)
3. Deduplication check against existing library
4. Import with background cover fetching

Handles Goodreads CSV format: `Title`, `Author`, `ISBN13`, `My Rating`, `Date Read`, `Exclusive Shelf`, `Number of Pages`.

### 03 — Custom Shelves / Collections
User-created, non-exclusive collections alongside reading status (e.g., "Favorites", "Audiobooks", "Signed Copies", "Book Club"). Many-to-many relationship between books and shelves.

- New `Shelf` SwiftData model with name, icon, color
- Filter chip UI on bookshelf for quick filtering
- Books can belong to multiple custom shelves
- Default shelves cannot be deleted

### 04 — Quote Scanner (OCR)
Extend existing Vision/OCR infrastructure to scan and save book quotes:

- Point camera at a book page to capture text
- Select/crop the quote region
- Auto-associate with current book and page number
- Edit, tag, and share quotes as formatted cards
- Manual text entry fallback
- New `Quote` SwiftData model

### 05 — Reading Timer
Track reading session duration alongside page progress:

- Start/stop timer on reading sessions
- Record pages read per session for speed calculations (pages/hour)
- Estimated finish time based on reading speed
- Session history with duration and pages
- Background execution handling (timer continues when app backgrounded)
- Optional "session complete" local notification

### 06 — Affiliate Links
Convert existing Amazon and Audible purchase links to affiliate links:

- Append Amazon Associates tag to existing URLs (`?tag=bookshelf-20`)
- FTC-required disclosure text in settings
- Optional user opt-out toggle in settings
- No functional change — links already exist, just add tracking parameter

---

## Previously Implemented

The following features have been completed and are no longer tracked here:

- Currently Reading Status
- Reading Progress Tracking
- Date Tracking (Start & Finish)
- Reading Stats Dashboard
- Annual Reading Challenge

Design documents for all features (implemented and planned) are in `docs/feature-plans/`.
