# BookShelf Wiki

BookShelf is an iOS app that lets you scan book covers and barcodes to build a personal reading list. It uses Apple's Vision framework for OCR, Google Books and Open Library APIs for metadata, and SwiftData for on-device persistence.

## Pages

- [[Architecture]] — MVVM structure, actors, data flow
- [[Project Structure]] — Directory layout and file guide
- [[Models]] — Book, ReadStatus, ReadingProgressEntry, ReadingGoal, BookSearchResult
- [[Views]] — UI components and navigation
- [[Services]] — API clients, search orchestration, image caching, notifications
- [[Scanning & OCR]] — Barcode detection and cover text recognition
- [[Build System]] — Xcode project, SwiftLint, CI/CD
- [[Testing]] — XCTest setup and test suites
- [[Future Features]] — Planned enhancements with implementation details

## Quick Facts

| | |
|---|---|
| **Platform** | iOS 17+ |
| **Language** | Swift 5 |
| **UI** | SwiftUI |
| **Persistence** | SwiftData |
| **Notifications** | UserNotifications |
| **Dependencies** | None (Apple frameworks only) |
| **CI** | GitHub Actions |
| **Tests** | XCTest (84 tests) |
