# Views

## OnboardingView

Four-screen onboarding flow presented as a `.fullScreenCover` on first launch.

- **Screen 1 — Welcome**: Introduces the app with three feature bullets (scan, search, track)
- **Screen 2 — Add Books**: Highlights barcode scanning, cover OCR, and manual search
- **Screen 3 — Track Reading**: Highlights read statuses and star ratings
- **Screen 4 — Stats & Goals**: Highlights streaks, page goals, and reminders

**Navigation**: Swipeable paged `TabView` with dot indicators. "Next" + "Skip" on pages 1–3, "Get Started" on page 4.

**Persistence**: `@AppStorage("hasCompletedOnboarding")` flag ensures onboarding shows only once. Skip and Get Started both set the flag to `true`.

**Helper view**: `OnboardingPageView` is a reusable page component taking an icon, title, subtitle, and feature list.

## ContentView

Root view that sets up the `BookshelfViewModel` and injects the SwiftData `ModelContext` on appear. Presents `OnboardingView` as a `.fullScreenCover` when `hasCompletedOnboarding` is `false`.

On launch, schedules a streak protection reminder if the user has enabled it via `@AppStorage("streakReminderEnabled")`.

## BookshelfView

Main library screen showing books in a grid organized by read status.

- **Layout**: `LazyVGrid` with adaptive columns (120–160 pt)
- **Sections**: "Reading", "Want to Read", and "Read", each with its own grid
- **Stats summary card**: Compact card at top showing streak, lifetime stats, and daily goal progress (only when there are stats to display). Tapping opens `StatsView`.
- **Toolbar**: Chart button (`chart.bar.fill`) opens `StatsView` as a sheet
- **FAB**: Floating "+" button opens `AddBookView`
- **Book tiles**: Cover image with title, author, progress bar, and rating (`BookGridItem`)
- **Context menu**: View details, change status, Amazon/Audible links, delete
- **Empty state**: Prompt to scan or search for books
- **Pull-to-refresh**: Refreshes book list from SwiftData

## BookDetailView

Sheet presenting comprehensive book information with a tabbed layout.

- **Header**: Shrinking cover image, title, author, status badge (collapses on scroll)
- **Activity tab**: Status-contextual actions:
  - *Want to Read*: "Start Reading" / "Mark as Read" buttons, purchase links
  - *Currently Reading*: "Update Progress" / "Finished" buttons, circular progress ring, reading pace, session history
  - *Read*: "Read Again" button, interactive star rating, reading stats (dates, days to read)
- **About tab**: Description, ISBN, publisher, publish date, page count, dates, rating

## StatsSummaryCard

Compact card shown at the top of `BookshelfView` when there are stats to display.

```
┌──────────────────────────────────────────┐
│  🔥 5-day streak                         │
│  12 books  ·  3,480 pages  ·  18 pg/day │
│  Today: 22/30 pages  [═══════──]         │
└──────────────────────────────────────────┘
```

## StatsView

Full stats screen presented as a sheet. Sections:

1. **Streaks** — Current streak (large number with flame icon), longest streak
2. **Lifetime** — Total books, total pages, avg rating, avg days/book, avg pages/day
3. **This Period** — Pages read + books finished for this week, month, and year
4. **Goals** — Daily/weekly progress bars + "Edit Goals" button → `GoalSettingView`
5. **Reminders** — Daily reminder toggle + time picker, streak protection toggle

Uses `DetailSection` / `DetailRow` patterns from `BookDetailView`.

## GoalSettingView

Sheet for setting reading goals. Follows `ProgressUpdateView` pattern (NavigationStack, Cancel toolbar, Save button).

- Toggle + Stepper for daily page goal (10–100, step 5)
- Toggle + Stepper for weekly page goal (50–500, step 25)
- Helper text with estimated reading time / daily breakdown
- "Clear All Goals" destructive button

## AddBookView

Combined search and scan sheet with two modes (segmented picker):

- **Search**: Text field for title/author search with results list
- **Scan**: Barcode scanning via `ScannerView`

Results appear in a scrollable list with cover thumbnails, metadata, and an "Add" button. Books already in the shelf are indicated.

## ScannerView

Barcode scanning view using `DataScannerViewController` for real-time ISBN barcode detection with camera capture and Vision OCR fallback.

See [[Scanning & OCR]] for details on the recognition pipeline.

## Helper Views

| View | Description |
|------|-------------|
| `BookCoverView` | Async off-main-thread cover image decoding with placeholder |
| `StarRatingView` | Interactive 1–5 star rating with configurable size |
| `CircularProgressRing` | Animated circular progress ring with percentage label |
| `ReadingProgressBar` | Thin horizontal progress bar for grid items |
| `ProgressUpdateView` | Sheet for updating page/percentage with quick-increment buttons |
| `DetailSection` | Reusable card section with accent-colored title bar |
| `DetailRow` | Label/value row for metadata display |
