---
name: foldspace-mobile
description: Add the Foldspace mobile SDK to a customer's iOS or Android app — the package dependency, Foldspace.start, the iOS microphone Info.plist line and the Siri App Shortcut — then print the identify / getAuthToken / reset snippet for the app's login code. Use when asked to install, set up or integrate Foldspace (the agent) in a native mobile app.
---

# Setting up the Foldspace mobile SDK

You run in the customer's app repo. You make four changes and print one snippet.
Nothing else: no actions, no routes, no refactors.

| Change | iOS | Android |
|---|---|---|
| SDK dependency | Swift package | Gradle dependency |
| `Foldspace.start(...)` at launch | App `init` / `AppDelegate` | `Application.onCreate` |
| Microphone | one `Info.plist` key | nothing (the SDK's manifest adds it) |
| Siri / assistant | `AskAgentIntent` + `AppShortcutsProvider` in the app target | nothing (the SDK adds the launcher shortcut) |
| **Printed, not written** | `identify` / `getAuthToken` / `reset` | same |

## Rules

- **Never add anything twice.** Search before every change (each reference lists
  what to search for). Found → leave it and say so. Found with different values
  (another product key, agent name, mic text) → ask before changing it.
- **Only the app target / app module.** Never extensions, widgets, watch apps,
  test targets or library modules.
- **Edit the source of truth.** XcodeGen → `project.yml`, Tuist → `Project.swift`,
  then regenerate. Never edit a generated `.xcodeproj` or `Info.plist`.
- Several apps or flavors with different apps in the repo → ask which.
- Don't write the login snippet into the code. Where sign-in lives is the
  developer's call; print it and point at the likely file.

## Package coordinates

<!-- PLG-6927: placeholders until the first public release. Change them here only.
     Until they are published the dependency does not resolve. -->

| | Value |
|---|---|
| iOS Swift package URL | `https://github.com/foldspace-apx/foldspace-ios` |
| iOS version | `from: "1.0.0"` |
| iOS package name | `foldspace-ios` |
| iOS product | `Foldspace` (or `FoldspaceCore`, see `references/ios.md` → Siri) |
| Android dependency | `ai.foldspace:foldspace:1.0.0` |
| Android Maven repository | **not published yet** — if this row has no URL, add none and tell the developer the dependency won't resolve until Foldspace publishes it |

Minimums: iOS 15, Android `minSdk` 26. A lower minimum → stop and tell the
developer; don't raise it yourself.

## 1. Collect the inputs

1. **Platform and project type.** Read `references/ios.md` or
   `references/android.md` (both, for a repo with both apps) and run its
   *Detect* step.
2. **Product key and agent name.**
   - Foldspace MCP connected: `list_agents` → pick the agent (ask if there are
     several) → `get_agent_install_snippet`. The product key is the
     `XX-…-1-1` value in the snippet; the agent name is the agent API name it
     returns. Use the key exactly as given (the SDK marks mobile traffic itself).
   - Not connected: ask the developer for both. They are on the agent's
     **Setup** page in Foldspace (iOS / Android tab).
3. **Environment.** Production (the default: pass nothing). Pass the
   development environment only when the developer or Foldspace says the agent
   lives on Foldspace's dev environment. It is one value, not a switch on the
   app's own Debug/Release builds.
4. **Privacy policy link.** Before the agent gets any data, the SDK asks the user
   with its own consent sheet (App Store 5.1.2). Look for the app's privacy policy
   URL: a `privacy` link in settings or about screens, strings, or constants. If you
   find one, pass it in `start` as `configuration: .init(privacyPolicyURL: URL(string: "…"))`
   (iOS) or `configuration = Foldspace.Configuration(privacyPolicyUrl = "…")`
   (Android). It shows as a link in the sheet. If there's none, leave it out and
   say so in the report. Set `consent: .handledByApp` / `Foldspace.Consent.HANDLED_BY_APP`
   only when the developer says the app already asks for this permission itself.

## 2. Make the changes

Follow `references/ios.md` / `references/android.md` in order.

## 3. Print the login snippet

Print the platform's snippet from its reference, with the developer's names
where you can tell them (their session/auth type, user fields). Tell them where
it goes:

- `identify` after sign-in **and** at launch when a user is already signed in.
- `getAuthToken` at launch, next to `start`: it returns the token the app
  already sends to its own API, or `nil`/`null` when signed out. Foldspace
  actions call the customer's API with it.
- `reset` at sign-out.

## 4. Checklist

1. Build the app (command in the reference). Fix what you broke.
2. iOS: Shortcuts app → the app → **Ask the agent** is listed. Running it
   needs a device ("Hey Siri, ask <App>"); the simulator can't run App Shortcuts.
3. Launch the app: the agent's launcher shows.
4. Report: what you added and where, what was already there, the snippet, and
   anything you stopped on. Remind the developer to add a line to their privacy
   policy saying that the in-app assistant sends messages, voice, account details
   and (masked) screen contents to Foldspace and the AI services it uses
   (docs.foldspace.ai/mobile/security/).

## After setup: navigation

The agent navigates with the app's **deep links**: each Foldspace navigation
route is a deep-link template (`myapp://orders/{orderId}`) and the SDK opens it
in the app, with no code. List the app's schemes and handled paths for the
developer. Building routes: `../foldspace-agent-builder/references/navigation.md`,
section **App routes (mobile app)**.
