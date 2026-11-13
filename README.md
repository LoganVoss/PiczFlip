# Picz Flip

SwiftUI macOS project by Logan Voss. The Xcode project and app target are named `PicFlip`.

## Current source

The checked-in app displays a starter view with a globe icon and “Hello, world!” text. Image-flipping functionality is not present in the current source.

## Open in Xcode

1. Clone this repository and open [`PicFlip.xcodeproj`](PicFlip.xcodeproj).
2. Select the `PicFlip` scheme and a Mac run destination.
3. Build and run with **⌘R**. If Xcode requests signing setup, select your own development team in **Signing & Capabilities**.

The project was created with Xcode 16.4 and is configured for macOS 15.5 with Swift 5 language mode. See [`project.pbxproj`](PicFlip.xcodeproj/project.pbxproj) for the build settings.

## Repository guide

- [`PicFlip/PicFlipApp.swift`](PicFlip/PicFlipApp.swift): app entry point and window setup.
- [`PicFlip/ContentView.swift`](PicFlip/ContentView.swift): main view and SwiftUI preview.
- [`PicFlip/Assets.xcassets`](PicFlip/Assets.xcassets): asset catalog.
- [`PicFlip/PicFlip.entitlements`](PicFlip/PicFlip.entitlements): app entitlements.
