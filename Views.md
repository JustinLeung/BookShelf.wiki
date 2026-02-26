# Views

## OnboardingView

Three-screen onboarding flow presented as a `.fullScreenCover` on first launch.

- **Screen 1 — Welcome**: Introduces the app with three feature bullets (scan, search, track)
- **Screen 2 — Add Books**: Highlights barcode scanning, cover OCR, and manual search
- **Screen 3 — Track Reading**: Highlights read statuses and star ratings

**Navigation**: Swipeable paged `TabView` with dot indicators. "Next" + "Skip" on pages 1–2, "Get Started" on page 3.

**Persistence**: `@AppStorage("hasCompletedOnboarding")` flag ensures onboarding shows only once. Skip and Get Started both set the flag to `true`.

**Helper view**: `OnboardingPageView` is a reusable page component taking an icon, title, subtitle, and feature list.

## ContentView

Root view with a `TabView` providing three tabs:

| Tab | Icon | View |
|-----|------|------|
| Bookshelf | `books.vertical` | `BookshelfView` |
| Scan | `barcode.viewfinder` | `ScannerView` |
| Search | `magnifyingglass` | `ManualSearchView` |

Sets up the `BookshelfViewModel` and injects the SwiftData `ModelContext` on appear. Presents `OnboardingView` as a `.fullScreenCover` when `hasCompletedOnboarding` is `false`.

## BookshelfView

Main library screen showing books in a grid organized by read status.

- **Layout**: `LazyVGrid` with adaptive columns (120–160 pt)
- **Sections**: "Want to Read" and "Read", each with its own grid
- **Book tiles**: Cover image with title overlay (`BookGridItem`)
- **Context menu**: View details, toggle status, Amazon/Audible links, delete
- **Empty state**: Prompt to scan or search for books
- **Pull-to-refresh**: Refreshes book list from SwiftData

## BookDetailView

Full-screen modal presenting comprehensive book information.

- Large cover image (280 pt)
- Title and authors
- Read status toggle buttons
- Purchase links (Amazon, Audible)
- Description section
- Metadata table: ISBN, publisher, publish date, pages, date added

## ScannerView

The most complex view (~1400 lines). Provides three input methods for finding books:

1. **Barcode scanning** — `DataScannerViewController` for real-time barcode detection
2. **Cover photo OCR** — Camera capture + Vision text recognition
3. **Manual ISBN entry** — Fallback text field

See [[Scanning & OCR]] for details on the recognition pipeline.

## ManualSearchView

Text-based search with two modes (segmented picker):

- **ISBN**: Numeric pad for direct ISBN lookup
- **Title**: Text field for title/author search

Results appear in a scrollable list with cover thumbnails, metadata, and an "Add" button. Books already in the shelf are indicated.
