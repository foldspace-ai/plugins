# Android

Package coordinates: `SKILL.md` → **Package coordinates**. Every value below that
names the package comes from there.

## Detect

- **DSL**: `*.gradle.kts` is Kotlin DSL, `*.gradle` is Groovy.
- **Version catalog**: `gradle/libs.versions.toml` and `libs.` in build files.
- **App module**: the module with `com.android.application` (usually `app/`).
  Its `namespace` (or the manifest `package`) is the app's package.
- **Repositories**: `settings.gradle(.kts)` → `dependencyResolutionManagement`
  (with `FAIL_ON_PROJECT_REPOS`, repositories may only go there); older
  projects: root `build.gradle` → `allprojects { repositories }`.
- **Application class**: `android:name` on `<application>` in the app's
  `AndroidManifest.xml`. Kotlin or Java? Hilt (`@HiltAndroidApp`) counts.
- **UI**: Compose (`buildFeatures { compose = true }`, `@Composable`) or Views.
  Only matters for the screen-name note below.
- **minSdk** of the app module (needs 26).

Already there? Search for an `ai.foldspace:` dependency (or a `:foldspace`
project), `import ai.foldspace.sdk`, `Foldspace.start(`.

## 1. Dependency

| Setup | Add |
|---|---|
| Version catalog | `[versions] foldspace = "<version>"`, `[libraries] foldspace = { module = "<group:artifact>", version.ref = "foldspace" }`; app module: `implementation(libs.foldspace)` (Groovy: `implementation libs.foldspace`) |
| Kotlin DSL | `implementation("<group:artifact:version>")` |
| Groovy | `implementation '<group:artifact:version>'` |

Maven repository: only if the coordinates table gives a URL —
`maven { url = uri("<URL>") }` (Groovy: `maven { url '<URL>' }`) in the
repositories block found above. Never in a module when the settings use
`FAIL_ON_PROJECT_REPOS`.

## 2. Start in `Application.onCreate`

The app has an Application class (Kotlin) → add after `super.onCreate()`:

```kotlin
import ai.foldspace.sdk.Foldspace

Foldspace.start(this, productKey = "<PRODUCT_KEY>", agentName = "<AGENT_NAME>")
```

Development environment only: add `, environment = Foldspace.Environment.DEVELOPMENT`.

No Application class → create `<AppName>Application.kt` in the app's package:

```kotlin
package <app.package>

import android.app.Application
import ai.foldspace.sdk.Foldspace

class AcmeApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Foldspace.start(this, productKey = "<PRODUCT_KEY>", agentName = "<AGENT_NAME>")
    }
}
```

and register it: `android:name=".AcmeApplication"` on `<application>` (name it
after the app, not Acme).

Java Application class: the SDK's API is Kotlin (default arguments, `suspend`
host functions). If the module has Kotlin, add a Kotlin file with
`fun startFoldspace(app: Application)` doing the calls above and call it from
`onCreate`. No Kotlin in the module → stop and ask the developer.

## 3. Microphone and assistant

Nothing to add. The SDK's manifest merges `RECORD_AUDIO` and the SDK asks at
runtime; it publishes the "Ask <App>" launcher shortcut itself. Tell the
developer the mic permission appears in their Play data-safety form. Opting out
of voice: `configuration = Foldspace.Configuration(voice = false)` in `start`.

## Login snippet (print it)

```kotlin
import ai.foldspace.sdk.Foldspace

// After sign-in, and at launch when the user is already signed in
Foldspace.identify(Foldspace.User(id = user.id, email = user.email, name = user.name))

// In Application.onCreate, after start: the token your app already sends to its API (null when signed out)
Foldspace.registerHostFunction("getAuthToken") { session.accessToken() }

// At sign-out
Foldspace.reset()
```

Identity verification (only if their agent uses it): `identify(user) { api.foldspaceToken() }`
returning a fresh JWT from their backend.

Compose apps: the SDK can't see Compose navigation, so screens get generic
names. Optional: `Foldspace.screen("Order details")` in each destination.

## Build

```bash
./gradlew :app:assembleDebug
```

(Use the app module's name.) A manifest merger error on `minSdk` means the app is below 26: report it.
