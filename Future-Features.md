# Future Features

Planned enhancements for BookShelf. Detailed design documents are in `docs/feature-plans/`. Features marked ✅ have been implemented; the rest are planned.

## Status Overview

| # | Feature | Status | Complexity |
|---|---------|--------|------------|
| 01 | Currently Reading Status | ✅ Implemented | Low |
| 02 | Reading Progress Tracking | ✅ Implemented | Medium |
| 03 | Date Tracking (Start & Finish) | ✅ Implemented | Low |
| 04 | Reading Stats Dashboard | ✅ Partially (stats view, streaks, goals) | Medium |
| 05 | Annual Reading Challenge | Planned | Medium |
| 06 | Home Screen Widgets | Planned | High |
| 07 | Goodreads CSV Import | Planned | High |
| 08 | Custom Shelves / Collections | Planned | Medium |
| 09 | Quote Scanner (OCR) | Planned | High |
| 10 | Reading Timer | Planned | Medium |
| 11 | Affiliate Links | Planned | Low |

---

## ✅ Implemented

### 01 — Currently Reading Status
A third reading status to distinguish books actively being read from those not yet started. Supports toggling between "Want to Read," "Currently Reading," and "Read" with contextual UI updates, auto-set dates, and rating prompts.

### 02 — Reading Progress Tracking
Track current page number or percentage for books marked "Currently Reading." Features circular progress ring, quick-increment buttons with haptics, reading session history via `ReadingProgressEntry`, pace tracking (~pages/day), and estimated completion.

### 03 — Date Tracking
Record when users start and finish reading books with auto-set dates on status transitions and manual override capability. Enables time-to-read calculations (`daysToRead`).

### 04 — Reading Stats (Partial)
Lifetime stats (books, pages, avg rating, pace), current and longest reading streaks, time-based summaries (this week/month/year), daily/weekly page goals with progress bars, and daily + streak protection reminders. Full charts and rating distribution histograms are not yet implemented.

---

## Planned

### 05 — Annual Reading Challenge
Let users set a yearly book count goal (e.g., "Read 24 books in 2026") with progress tracking, schedule indicators (ahead/behind pace), and motivational messaging. New `ReadingChallenge` SwiftData model storing target count and year.

**Key design decisions:**
- Computes progress from books with `dateFinished` in the challenge year
- Shows pace indicator: "3 books ahead of schedule"
- Optional mid-year goal adjustment
- Year-end summary card

### 06 — Home Screen Widgets
WidgetKit integration for iOS home screen widgets:

- **Currently Reading** (small/medium) — Cover, title, progress ring
- **Challenge Progress** (small) — Books read / goal with progress arc
- **Reading Stats** (medium) — Streak, pages this week, books this month

Requires shared App Group container for SwiftData access from widget extension. Deep links back to relevant app screens.

### 07 — Goodreads CSV Import
Multi-step import flow for migrating from Goodreads:

1. File picker for CSV selection
2. Parse and preview mapped data (shelf → status, dates, ratings)
3. Deduplication check against existing library
4. Import with background cover fetching

Handles Goodreads CSV format: `Title`, `Author`, `ISBN13`, `My Rating`, `Date Read`, `Exclusive Shelf`, `Number of Pages`.

### 08 — Custom Shelves / Collections
User-created, non-exclusive collections alongside reading status (e.g., "Favorites", "Audiobooks", "Signed Copies", "Book Club"). Many-to-many relationship between books and shelves.

- New `Shelf` SwiftData model with name, icon, color
- Filter chip UI on bookshelf for quick filtering
- Books can belong to multiple custom shelves
- Default shelves cannot be deleted

### 09 — Quote Scanner (OCR)
Extend existing Vision/OCR infrastructure to scan and save book quotes:

- Point camera at a book page to capture text
- Select/crop the quote region
- Auto-associate with current book and page number
- Edit, tag, and share quotes as formatted cards
- Manual text entry fallback
- New `Quote` SwiftData model

### 10 — Reading Timer
Track reading session duration alongside page progress:

- Start/stop timer on reading sessions
- Record pages read per session for speed calculations (pages/hour)
- Estimated finish time based on reading speed
- Session history with duration and pages
- Background execution handling (timer continues when app backgrounded)
- Optional "session complete" local notification

### 11 — Affiliate Links
Convert existing Amazon and Audible purchase links to affiliate links:

- Append Amazon Associates tag to existing URLs (`?tag=bookshelf-20`)
- FTC-required disclosure text in settings
- Optional user opt-out toggle in settings
- No functional change — links already exist, just add tracking parameter

---

## Design Documents

Full implementation plans with data models, UI mockups, test strategies, and file change lists are in:

```
docs/feature-plans/
├── 01-currently-reading-status.md   ✅
├── 02-reading-progress-tracking.md  ✅
├── 03-date-tracking.md              ✅
├── 04-reading-stats-dashboard.md    ✅ partial
├── 05-annual-reading-challenge.md
├── 06-home-screen-widgets.md
├── 07-goodreads-csv-import.md
├── 08-custom-shelves-collections.md
├── 09-quote-scanner-ocr.md
├── 10-reading-timer.md
└── 11-affiliate-links.md
```
