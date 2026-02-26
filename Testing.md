# Testing

BookShelf uses **XCTest** with `@testable import BookShelf`.

## Test Infrastructure

### SwiftData Test Pattern
Tests reuse `BookShelfApp.sharedModelContainer` (static). The app detects tests via `NSClassFromString("XCTestCase")` and uses in-memory storage with `Color.clear` instead of `ContentView`. Creating additional `ModelContainer` instances for the same `@Model` types would crash SwiftData.

### BookShelfTestCase Base Class
Provides:
- `testContext` — a fresh `ModelContext` per test
- `makeBook(...)` — helper to create and insert a `Book` with all configurable properties
- `tearDown` — deletes all `ReadingProgressEntry`, `ReadingGoal`, and `Book` objects for isolation

## Test File

`BookShelfTests/BookShelfTests.swift` — 84 tests across 14 test classes.

## Test Suites

### ReadStatus (3 tests)

| Test | Validates |
|------|-----------|
| `rawValueRoundTrip` | All cases survive `init(rawValue:)` round-trip |
| `rawValues` | `.wantToRead` → `"want_to_read"`, `.read` → `"read"` |
| `displayName` | Human-readable names: "Want to Read", "Reading", "Read" |

### Book (5 tests)

| Test | Validates |
|------|-----------|
| `authorsDisplayMultiple` | `["Alice", "Bob"]` → `"Alice, Bob"` |
| `authorsDisplayEmpty` | `[]` → `"Unknown Author"` |
| `amazonURL` | Hyphens stripped from ISBN in URL |
| `audibleURL` | Title is percent-encoded in search URL |
| `defaultReadStatus` | New books default to `.wantToRead` |

### ReadingProgress (8 tests)

| Test | Validates |
|------|-----------|
| `calculatedProgressFromPages` | Page/total → correct ratio |
| `calculatedProgressFallback` | Falls back to percentage when no pages |
| `calculatedProgressNil` | Returns nil when no data |
| `calculatedProgressPrefersPages` | Page-based takes priority over percentage |
| `calculatedProgressClamped` | Clamped to 0.0–1.0 range |
| `calculatedProgressZeroPageCount` | Returns nil for zero page count |
| `progressDefaultsToNil` | New books have nil progress |
| `sampleCurrentlyReadingProgress` | Integration check with sample data |

### ReadingProgressEntry (5 tests)

| Test | Validates |
|------|-----------|
| `pagesReadDiff` | Positive page difference computed correctly |
| `pagesReadNilCurrentPage` | Returns nil when current page is nil |
| `pagesReadNoPrevious` | Returns current page when no previous entry |
| `pagesReadNoDiff` | Returns nil for zero or negative differences |
| `defaultTimestamp` | Timestamp set to approximately now |

### ReadingProgressViewModel (5 tests)

| Test | Validates |
|------|-----------|
| `progressClearsOnWantToRead` | Page and percentage reset to nil |
| `progressSetsTo100OnRead` | Page set to total, percentage to 1.0 |
| `updateProgressClampsPage` | Over-max page clamped to page count |
| `updateProgressClampsNegativePage` | Negative page clamped to 0 |
| `updateProgressSetsPercentage` | Percentage-only update works correctly |

### ReadingProgressEntryCreation (3 tests)

| Test | Validates |
|------|-----------|
| `entryCreatedOnUpdate` | Progress update inserts a new entry |
| `multipleEntries` | Multiple updates create multiple entries |
| `entriesClearedOnWantToRead` | Entries deleted when status goes to Want to Read |

### ReadingPace (3 tests)

| Test | Validates |
|------|-----------|
| `paceNilWithFewSessions` | Returns nil with 0 or 1 sessions |
| `paceCalculation` | 100 pages over 10 days → 10.0 pages/day |
| `sessionsNewestFirst` | Entries sorted by timestamp descending |

### BookRating (8 tests)

| Test | Validates |
|------|-----------|
| `defaultRating` | New books have nil rating |
| `initWithRating` | Rating preserved from init |
| `validRange` | Ratings 1–5 all work |
| `nilRating` | Rating can be cleared |
| `ratingDisplayWithRating` | Star display string correct |
| `ratingDisplayWithoutRating` | Empty string for nil rating |
| `ratingDisplayFiveStars` / `OneStar` | Boundary star counts |

### PreviewSampleData (8 tests)

Validates all sample data used in SwiftUI previews (correct statuses, required fields, all statuses covered).

### BookshelfViewModel (4 tests)

| Test | Validates |
|------|-----------|
| `defaultIsInitialized` | Starts as false |
| `isInitializedAfterSetModelContext` | Set to true after context injection |
| `booksEmptyBeforeInit` | Empty array before initialization |
| `fetchBooksLoadsData` | Books loaded after setModelContext |

### Onboarding (3 tests)

| Test | Validates |
|------|-----------|
| `defaultValue` | `hasCompletedOnboarding` defaults to `false` |
| `persistsTrue` | Setting to `true` persists |
| `canReset` | Can be reset back to `false` |

### BookSearchResult (2 tests)

| Test | Validates |
|------|-----------|
| `toBookMapping` | All fields correctly mapped to Book |
| `toBookNoCoverData` | coverImageData is nil when no data passed |

### ReadingStreaks (9 tests)

| Test | Validates |
|------|-----------|
| `noEntriesZeroStreak` | Zero streak with no entries |
| `singleEntryTodayStreakOne` | Single entry today → streak 1 |
| `fiveConsecutiveDays` | 5 consecutive days → streak 5 |
| `gapTwoDaysAgoStreakTwo` | Gap breaks streak correctly |
| `noEntryTodayButYesterdayStartsFromYesterday` | Streak starts from yesterday if no today |
| `longestStreakWithHistoricalData` | Historical max computed correctly |
| `multipleEntriesSameDayCountsAsOne` | Same-day dedup |
| `entriesAcrossMultipleBooksAllCount` | Cross-book entries count |
| `hasReadToday` | Boolean check for today's activity |

### LifetimeStats (7 tests)

| Test | Validates |
|------|-----------|
| `totalBooksReadCountsOnlyReadStatus` | Only `.read` books counted |
| `totalPagesReadSumsPageCount` | Sums page counts of read books |
| `totalPagesReadSkipsNilPageCount` | Nil page counts excluded |
| `averageRatingCorrect` | Mean of all ratings |
| `averageRatingNilWhenNoRatings` | Nil when no ratings exist |
| `averageDaysPerBookCorrect` | Mean of daysToRead |
| `averageDaysPerBookNilWithNoDates` | Nil when no date data |

### TimePeriodStats (4 tests)

| Test | Validates |
|------|-----------|
| `booksFinishedInWeekBoundary` | Week boundary filtering |
| `pagesReadInPeriodComputesDiffs` | Page diffs within date range |
| `entriesOutsideRangeExcluded` | Old entries excluded |
| `booksFinishedExcludesOtherStatuses` | Only `.read` with `dateFinished` |

### ReadingGoal (5 tests)

| Test | Validates |
|------|-----------|
| `saveAndFetchGoal` | Create and retrieve goal |
| `updateExistingGoal` | Singleton update pattern |
| `returnsNilWhenNoGoalExists` | Nil for empty store |
| `dailyGoalProgressNilWhenNoGoal` | Progress nil without goal |
| `weeklyGoalProgressNilWhenNoGoal` | Progress nil without goal |

## Running Tests

### Xcode
Product → Test (Cmd+U)

### Command Line
```bash
xcodebuild test \
  -scheme BookShelf \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.1'
```

## CI

Tests run automatically on every push and PR via GitHub Actions. See [[Build System]] for the full pipeline.
