# Android native feedback and update notes

Use this reference when adding native StorePal feedback or update prompts to an Android project. The [released SDK README](https://github.com/xiao99xiao/StorePalAndroid/tree/v0.1.0#readme) is the source for full examples and API behavior. Version 0.1.0 supports Android 6.0+ (API 23), Kotlin and Java hosts. Keep a newer installed SDK if the project already uses one; check its matching documentation before changing versions.

## Install

Add the public StorePal Maven repository to the existing repositories in `settings.gradle.kts`; preserve the host's other repositories and repository policy:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://xiao99xiao.github.io/StorePalAndroid/maven")
            content { includeGroup("app.storepal") }
        }
    }
}
```

Add this to the app module's dependencies, using its existing version catalog or Gradle syntax where appropriate:

```kotlin
implementation("app.storepal:storepal-android:0.1.0")
```

Downloads need no GitHub account or token. The artifacts are hosted in the StorePal Maven repository, not Maven Central. For an existing custom UI or a JVM-only client, `app.storepal:storepal-core:0.1.0` provides the suspend API without Compose screens. Do not migrate a Java/View app to Compose just to open the SDK Activity.

## Configure and present

Configure once in the existing `Application.onCreate`, after `super.onCreate()`, using the app-scoped runtime key from the project's configuration:

```kotlin
import app.storepal.android.StorePalFeedback

StorePalFeedback.configure(this, apiKey)
```

Ensure that Application is registered in the manifest. Preserve an existing custom Application and its initialization. Configuring only inside a screen does not support Android restoring the SDK Activity after process recreation. Never use the account's `sp_user_` credential as `apiKey`.

For Compose, use these in the appropriate existing composition after configuration:

```kotlin
import app.storepal.android.FeedbackButton
import app.storepal.android.StorePalWhatsNewOnUpdate

// Feedback action in Settings or another requested screen:
FeedbackButton()

// Once at the app's root for update prompts; it checks when the app resumes:
StorePalWhatsNewOnUpdate()
```

For a Java/View host, open the native screens from a visible Activity's button actions:

```java
import app.storepal.android.StorePalFeedback;
import app.storepal.android.StorePalWhatsNew;

StorePalFeedback.show(this);
StorePalWhatsNew.show(this);
```

For automatic update prompts in an AndroidX `ComponentActivity` or `AppCompatActivity`, call `StorePalWhatsNew.check(this)` in `onResume`, after `super.onResume()`. It requires a `LifecycleOwner`. Choose this or the Compose update helper for the existing architecture. `show` is a manual action; calling it unconditionally on every launch would bypass the upgrade-only behavior.

## Content, language, and verification

Publish notes for the installed variant's **versionName**, including any flavor suffix, using the CLI or dashboard. The SDK skips first install and remembers a version after its content appears. Missing notes and network failures remain eligible on later checks; reuse this behavior instead of adding a second version tracker. Verify an upgrade, a second launch, a first install, and missing or unreachable content when the environment allows.

The SDK follows the host's selected language for UI, locale formatting, and release-note requests. It includes English, Simplified Chinese, Traditional Chinese, Japanese, Korean, French, German, Spanish, and Portuguese. Preserve the host's language configuration and Play language-delivery flow; do not replace its locale list with the SDK's list.

The native feedback UI includes attachments and conversations. For a custom conversation flow, save the private conversation token returned on submission and use token-scoped access. Version 0.1.0's built-in inbox retains legacy email lookup for compatibility; do not introduce new custom email-based inbox discovery or treat an email address as proof of identity.

Build the host app and exercise the entry or prompt, not just the SDK sample. The [offline example APK](https://github.com/xiao99xiao/StorePalAndroid/releases/tag/v0.1.0) can demonstrate the SDK without a key; its in-memory demo messages do not verify the host's runtime integration.
