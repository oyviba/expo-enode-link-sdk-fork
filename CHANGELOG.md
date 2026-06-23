# Changelog

## 1.1.0

### 🛠 Breaking changes

- iOS: minimum deployment target is now 14.0, and the vendored `LinkKit.xcframework` has been removed. Apps must now declare the `EnodeLinkKit` pod themselves (recommended via the `extraPods` field of `expo-build-properties` — see the README).

### 🎉 New features

- Bumped Enode Android Link SDK to `io.enode:linkkit:1.0.7`.
- iOS now resolves `EnodeLinkKit 1.0.12` from Enode's official pod source instead of a bundled binary, so future SDK upgrades only require bumping the tag in your app's config.

### 🐛 Bug fixes

### 💡 Others
