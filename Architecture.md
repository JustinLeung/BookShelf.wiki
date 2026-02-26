# Architecture

BookShelf follows the **MVVM** (Model-View-ViewModel) pattern with **actor-based services** for thread safety.

## Layer Diagram

```
┌─────────────────────────────────────────────┐
│                   Views                      │
│  ContentView · OnboardingView               │
│  BookshelfView · AddBookView · ScannerView  │
│  BookDetailView · StatsView · GoalSetting   │
│  StatsSummaryCard · ProgressUpdateView       │
├─────────────────────────────────────────────┤
│               ViewModel                      │
│           BookshelfViewModel                 │
│         (@Observable, @MainActor)            │
│   Books · Stats · Streaks · Goals · Search   │
├─────────────────────────────────────────────┤
│                Services                      │
│  BookAPIService · GoogleBooksService         │
│  ImageCacheService · NotificationService     │
├─────────────────────────────────────────────┤
│                 Models                       │
│  Book · ReadingProgressEntry · ReadingGoal   │
│  ReadStatus · BookSearchResult               │
├─────────────────────────────────────────────┤
│              SwiftData                       │
│          On-device SQLite storage            │
└─────────────────────────────────────────────┘
```

## Key Patterns

### Observable ViewModel
`BookshelfViewModel` uses `@Observable` (iOS 17+) for reactive state. Views bind directly to its properties and get automatic updates. The ViewModel handles:
- Book CRUD operations
- Reading progress tracking
- Reading streaks (computed from `ReadingProgressEntry` timestamps)
- Lifetime and time-based statistics
- Reading goal management

### Actor Services
`GoogleBooksService`, `BookAPIService`, and `ImageCacheService` are Swift actors. This guarantees thread-safe access without manual locking. `NotificationService` is `@MainActor` since it interacts with UI state.

### Multi-Strategy Search
`BookAPIService` orchestrates searches across multiple backends:

1. Google Books with `intitle:` + `inauthor:` operators
2. Google Books with combined query
3. Google Books with author only
4. Google Books with `intitle:` only
5. Generic Google Books query
6. Open Library fallback (if < 3 results)

Results are scored by relevance and deduplicated before returning.

### Two-Tier Image Cache
`ImageCacheService` caches book covers at two levels:
- **Memory** — LRU cache, max 50 items, fast access
- **Disk** — `Caches/BookCovers/{isbn}.jpg`, persists across launches

### Streak Computation
Reading streaks are computed on-the-fly from `ReadingProgressEntry` timestamps — no separate streak model. The ViewModel extracts unique calendar days with activity and counts consecutive days ending at today (or yesterday if no activity today yet).

### Lightweight Settings
Reminder preferences (`reminderEnabled`, `reminderHour`, etc.) use `@AppStorage` rather than SwiftData since they're simple UI preferences, not relational data.

### UIKit Bridging
`DataScannerRepresentable` wraps `DataScannerViewController` for use in SwiftUI via `UIViewControllerRepresentable`.

## Data Flow

```
User action (scan/search)
  → ViewModel method
    → BookAPIService.smartSearch()
      → GoogleBooksService (primary)
      → Open Library (fallback)
    ← Scored & ranked results
  ← Update @Observable state
→ SwiftUI re-renders

User logs reading progress
  → ViewModel.updateProgress()
    → Insert ReadingProgressEntry
    → Update Book.currentPage / progressPercentage
    → Cancel streak reminder (user just read)
  ← Refresh books, stats auto-update
```
