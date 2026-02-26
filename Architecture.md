# Architecture

BookShelf follows the **MVVM** (Model-View-ViewModel) pattern with **actor-based services** for thread safety.

## Layer Diagram

```
┌─────────────────────────────────────────────┐
│                   Views                      │
│  ContentView · OnboardingView                │
│  BookshelfView · ScannerView                 │
│  BookDetailView · ManualSearchView           │
├─────────────────────────────────────────────┤
│               ViewModel                      │
│           BookshelfViewModel                 │
│         (@Observable, @MainActor)            │
├─────────────────────────────────────────────┤
│                Services                      │
│  BookAPIService · GoogleBooksService         │
│  ImageCacheService  (all actors)             │
├─────────────────────────────────────────────┤
│                 Models                       │
│   Book (@Model) · ReadStatus · SearchResult  │
├─────────────────────────────────────────────┤
│              SwiftData                       │
│          On-device SQLite storage            │
└─────────────────────────────────────────────┘
```

## Key Patterns

### Observable ViewModel
`BookshelfViewModel` uses `@Observable` (iOS 17+) for reactive state. Views bind directly to its properties and get automatic updates.

### Actor Services
All three services (`GoogleBooksService`, `BookAPIService`, `ImageCacheService`) are Swift actors. This guarantees thread-safe access without manual locking — any call from any context is safe.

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

### UIKit Bridging
`DataScannerRepresentable` and `CameraCaptureView` wrap UIKit components (`DataScannerViewController`, `AVCaptureSession`) for use in SwiftUI via `UIViewControllerRepresentable`.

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
```
