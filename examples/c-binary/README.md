# C Binary Example

Minimal C program packaged as a macOS `.app` bundle for testing `apple-codesign-action`.

## Build

```sh
make
```

This produces `out/CExample.app` for arm64 and x86_64.

## Structure

- `Contents/MacOS/c-example` — the compiled universal binary
- `Contents/MacOS/helper` — a copy signed with the default entitlements
- `Contents/Info.plist` — bundle metadata

CI checks both architectures. Only the main app gets permission to read files the user selects.
