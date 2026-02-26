# Project Structure

```
BookShelf/
├── BookShelf/                        # App source
│   ├── BookShelfApp.swift            # Entry point, SwiftData config
│   ├── ContentView.swift             # Tab navigation
│   ├── Info.plist                    # Camera usage description
│   │
│   ├── Models/
│   │   └── Book.swift                # Book, ReadStatus, BookSearchResult
│   │
│   ├── Views/
│   │   ├── BookshelfView.swift       # Library grid
│   │   ├── BookDetailView.swift      # Book detail modal
│   │   ├── OnboardingView.swift      # First-launch onboarding flow
│   │   ├── ScannerView.swift         # Barcode & OCR scanning
│   │   └── ManualSearchView.swift    # ISBN/title search
│   │
│   ├── ViewModels/
│   │   └── BookshelfViewModel.swift  # State management
│   │
│   ├── Services/
│   │   ├── GoogleBooksService.swift  # Google Books API
│   │   ├── BookAPIService.swift      # Search orchestration
│   │   └── ImageCacheService.swift   # Cover image caching
│   │
│   ├── Assets.xcassets/              # Icons & colors
│   └── LaunchScreen.storyboard       # Launch screen
│
├── BookShelfTests/
│   └── BookShelfTests.swift          # Unit tests
│
├── .github/workflows/
│   └── build.yml                     # CI pipeline
│
├── project.yml                       # XcodeGen project spec
├── .swiftlint.yml                    # Lint rules
└── README.md
```

## Regenerating the Xcode Project

The `.xcodeproj` is generated from `project.yml`. After editing it:

```bash
xcodegen generate
```
