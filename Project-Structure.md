# Project Structure

```
BookShelf/
├── BookShelf/                        # App source
│   ├── BookShelfApp.swift            # Entry point, SwiftData schema config
│   ├── ContentView.swift             # Root view with onboarding + streak reminder
│   ├── Info.plist                    # Camera usage description
│   │
│   ├── Models/
│   │   ├── Book.swift                # Book, ReadStatus, BookSearchResult
│   │   ├── ReadingProgressEntry.swift # Reading session history
│   │   └── ReadingGoal.swift         # Daily/weekly page goals
│   │
│   ├── Views/
│   │   ├── BookshelfView.swift       # Library grid with stats card
│   │   ├── BookDetailView.swift      # Book detail sheet (tabbed)
│   │   ├── AddBookView.swift         # Combined search & scan sheet
│   │   ├── OnboardingView.swift      # Four-screen onboarding flow
│   │   ├── ScannerView.swift         # Barcode & OCR scanning
│   │   ├── StatsSummaryCard.swift    # Compact stats card on bookshelf
│   │   ├── StatsView.swift           # Full stats: streaks, goals, reminders
│   │   ├── GoalSettingView.swift     # Daily/weekly goal setting sheet
│   │   ├── BookCoverView.swift       # Async cover image decoding
│   │   ├── StarRatingView.swift      # Interactive 1-5 star rating
│   │   ├── CircularProgressRing.swift # Animated circular progress ring
│   │   ├── ReadingProgressBar.swift  # Thin progress bar for grid items
│   │   └── ProgressUpdateView.swift  # Page/percentage update sheet
│   │
│   ├── ViewModels/
│   │   └── BookshelfViewModel.swift  # State management + stats/goal methods
│   │
│   ├── Services/
│   │   ├── GoogleBooksService.swift  # Google Books API
│   │   ├── BookAPIService.swift      # Search orchestration
│   │   ├── ImageCacheService.swift   # Cover image caching
│   │   └── NotificationService.swift # Daily + streak reminder scheduling
│   │
│   ├── Assets.xcassets/              # Icons & colors
│   └── LaunchScreen.storyboard       # Launch screen
│
├── BookShelfTests/
│   └── BookShelfTests.swift          # 84 unit tests
│
├── docs/feature-plans/               # Future feature design documents
│
├── .github/workflows/
│   └── build.yml                     # CI pipeline
│
├── .swiftlint.yml                    # Lint rules
└── README.md
```
