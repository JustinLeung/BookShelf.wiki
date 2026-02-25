# Build System

## XcodeGen

The Xcode project is generated from `project.yml` — the `.xcodeproj` is not manually edited.

### Regenerating

```bash
xcodegen generate
```

Run this after any change to `project.yml`.

### Targets

| Target | Type | Bundle ID |
|--------|------|-----------|
| BookShelf | `application` | `com.justinleung.bookshelf` |
| BookShelfTests | `bundle.unit-test` | `com.justinleung.bookshelf.tests` |

### Key Settings

- **Deployment target**: iOS 17.0
- **Swift version**: 5.0
- **Code signing**: Automatic

## SwiftLint

Configured via `.swiftlint.yml`. Runs as a pre-build script phase (non-blocking if not installed).

### Notable Disabled Rules
- `line_length`, `file_length`, `function_body_length` — relaxed for prototype
- `trailing_whitespace`, `identifier_name` — noise reduction

### Enabled Opt-In Rules
- `empty_count`, `closure_spacing`, `first_where`, `implicit_return`, `toggle_bool`, `sorted_first_last`, and more

### Analyzer Rules
- `unused_import` — flags unused imports during analysis

## GitHub Actions CI

**Workflow**: `.github/workflows/build.yml`

**Triggers**: Push to `main`, PRs to `main`

**Runner**: `macos-15` with Xcode 16.2

### Steps

1. Checkout code
2. Select Xcode 16.2
3. `xcodebuild -downloadPlatform iOS` (install simulator)
4. Build (`xcodebuild build`)
5. Test (`xcodebuild test`)

Both build and test target `iPhone 16` simulator with `CODE_SIGNING_ALLOWED=NO`.
