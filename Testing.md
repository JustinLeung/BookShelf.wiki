# Testing

BookShelf uses the **Swift Testing** framework (`import Testing`) with `@testable import BookShelf`.

## Test File

`BookShelfTests/BookShelfTests.swift`

## Test Suites

### ReadStatus (3 tests)

| Test | Validates |
|------|-----------|
| `rawValueRoundTrip` | All cases survive `init(rawValue:)` round-trip |
| `rawValues` | `.wantToRead` → `"want_to_read"`, `.read` → `"read"` |
| `displayName` | Human-readable names: "Want to Read", "Read" |

### Book (5 tests)

| Test | Validates |
|------|-----------|
| `authorsDisplayMultiple` | `["Alice", "Bob"]` → `"Alice, Bob"` |
| `authorsDisplayEmpty` | `[]` → `"Unknown Author"` |
| `amazonURL` | Hyphens stripped from ISBN in URL |
| `audibleURL` | Title is percent-encoded in search URL |
| `defaultReadStatus` | New books default to `.wantToRead` |

### Onboarding (3 tests)

| Test | Validates |
|------|-----------|
| `defaultValue` | `hasCompletedOnboarding` defaults to `false` in fresh `UserDefaults` |
| `persistsTrue` | Setting to `true` persists across reads |
| `canReset` | Can be reset back to `false` after being set to `true` |

Uses isolated `UserDefaults` suites per test for test isolation.

### BookSearchResult (2 tests)

| Test | Validates |
|------|-----------|
| `toBookMapping` | All fields correctly mapped to `Book` |
| `toBookNoCoverData` | `coverImageData` is nil when no data passed |

## Running Tests

### Xcode
Product → Test (Cmd+U)

### Command Line
```bash
xcodebuild test \
  -project BookShelf.xcodeproj \
  -scheme BookShelf \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.1' \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO
```

## CI

Tests run automatically on every push and PR via GitHub Actions. See [[Build System]] for the full pipeline.
