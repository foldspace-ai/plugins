# iOS

Package coordinates: `SKILL.md` → **Package coordinates**. Every value below that
names the package comes from there.

## Detect

| Found | Project type | Where changes go |
|---|---|---|
| `project.yml` (+ generated `*.xcodeproj`) | XcodeGen | `project.yml`, then `xcodegen generate` |
| `Project.swift` / `Tuist/` | Tuist | `Project.swift` (or `Tuist/Package.swift`), then `tuist generate` |
| `*.swiftpm/Package.swift` with `.iOSApplication` | SPM app package | `Package.swift` |
| only `*.xcodeproj` | Xcode project | `project.pbxproj` + source files |

Then find:

- **App target**: the `application` target (not extensions, not tests).
- **Entry point**: `grep -rn "@main\|@UIApplicationMain"`. A `struct …: App` is
  SwiftUI; a `class …: UIApplicationDelegate` is UIKit. A SwiftUI app with
  `@UIApplicationDelegateAdaptor` has both: use the `App` `init`.
- **Info.plist**: XcodeGen `info:` of the app target; else the app target's
  `INFOPLIST_FILE` build setting; else none (`GENERATE_INFOPLIST_FILE = YES`
  only).
- **Deployment target**: `IPHONEOS_DEPLOYMENT_TARGET` / `deploymentTarget`.

Already there? Search for a `Foldspace` package (`foldspace-ios` URL, or a
package or product named `Foldspace` / `FoldspaceCore`), `Foldspace.start(`,
`NSMicrophoneUsageDescription`, `AppShortcutsProvider`, `AskAgentIntent`.

## 1. Swift package

| Type | Add |
|---|---|
| XcodeGen | `packages:` → `Foldspace: { url: <URL>, from: <version> }`; app target `dependencies:` → `- package: Foldspace` (add `product: FoldspaceCore` for that product) |
| Tuist | `packages: [.remote(url: <URL>, requirement: .upToNextMajor(from: <version>))]`, target `dependencies: [.package(product: "Foldspace")]` (Tuist 4 with `Tuist/Package.swift`: the package there, `.external(name: "Foldspace")` in the target) |
| SPM app | `.package(url: <URL>, from: <version>)` in `dependencies`; `.product(name: "Foldspace", package: "foldspace-ios")` in the app target |
| Xcode project | Ask the developer to add it: **File > Add Package Dependencies**, the URL, product **Foldspace** on the app target. Continue with the other steps meanwhile. Edit `project.pbxproj` yourself only if they ask (a package reference, a product dependency, a build file and the frameworks phase entry), then `xcodebuild -resolvePackageDependencies` |

## 2. Start at launch

SwiftUI — in the `App` struct's `init()` (add an `init()` if there is none):

```swift
import Foldspace

init() {
    Foldspace.start(productKey: "<PRODUCT_KEY>", agentName: "<AGENT_NAME>")
}
```

UIKit — first line of `application(_:didFinishLaunchingWithOptions:)`, before
`return true`. Development environment only: add `, environment: .development`.

## 3. Microphone

Key `NSMicrophoneUsageDescription`, value `Talk to the assistant with your voice.`
If the key exists, keep the app's text.

| Info.plist source | Add |
|---|---|
| XcodeGen `info.properties` | `NSMicrophoneUsageDescription: Talk to the assistant with your voice.` |
| An `Info.plist` file | `<key>NSMicrophoneUsageDescription</key>` + `<string>…</string>` |
| Generated only | build setting `INFOPLIST_KEY_NSMicrophoneUsageDescription` on the app target, every configuration |
| Tuist | `infoPlist: .extendingDefault(with: ["NSMicrophoneUsageDescription": "…"])` |
| SPM app | `capabilities: [.microphone(purposeString: "…")]` in `.iOSApplication` |

Without it the SDK hides the voice buttons. It does not crash.

## 4. Siri: "Ask <App>"

Apple reads App Shortcuts only from the app target, and an app has **one**
`AppShortcutsProvider`. The SDK ships `AskAgentIntent` (iOS 17+); the app
declares the phrase.

**No provider in the app** → new file `AppShortcuts.swift` in the app target's
sources:

```swift
import AppIntents
import Foldspace

@available(iOS 17.0, *)
struct AppShortcuts: AppShortcutsProvider {
    static var appShortcuts: [AppShortcut] {
        AppShortcut(intent: AskAgentIntent(), phrases: ["Ask \(.applicationName)"], shortTitle: "Ask the agent", systemImageName: "sparkles")
    }
}
```

If a type named `AppShortcuts` already exists, pick another name.

**The app has a provider** → add only the `AppShortcut(intent: AskAgentIntent(), …)`
line to its `appShortcuts`, and `import Foldspace` to that file. Then:

- `AskAgentIntent` needs iOS 17. If the provider can run on iOS 16 (no
  `@available(iOS 17…)` and a deployment target below 17), stop and ask:
  mark their provider iOS 17+ (their shortcuts disappear on iOS 16), or skip
  Siri for now. Don't use `if #available` inside `appShortcuts`: it needs
  iOS 17.4.
- **Product choice.** The `Foldspace` product also ships a Siri AI tool. On
  iOS 27.3+ any tool intent takes the app's own App Shortcuts out of Siri (they
  stay in Spotlight, Shortcuts and the Action button). Tell the developer and
  ask: `Foldspace` (Siri answers in one step through the agent) or
  `FoldspaceCore` (no tool; their shortcuts stay in Siri). Same `import Foldspace`.

Don't add an `AppIntentsPackage` for Foldspace: with the package linked
statically it stops every App Intent in the app from registering.

## Login snippet (print it)

```swift
import Foldspace

// After sign-in, and at launch when the user is already signed in
Foldspace.identify(user: .init(id: user.id, email: user.email, name: user.name))

// At launch, next to Foldspace.start: the token your app already sends to its API (nil when signed out)
Foldspace.registerHostFunction("getAuthToken") { _ in
    try await session.currentAccessToken()
}

// At sign-out
Foldspace.reset()
```

Identity verification (only if their agent uses it): `identify(user:agentToken:)`
with a closure that returns a fresh JWT from their backend.

## Build

```bash
xcodebuild -scheme <AppScheme> -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

Add `-project` / `-workspace` when there are several. XcodeGen/Tuist: generate first.
