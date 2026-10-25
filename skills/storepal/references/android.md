# Android native feedback and update notes

Use this reference when adding native StorePal feedback or update prompts to an Android project. The [released SDK README](https://github.com/xiao99xiao/StorePalAndroid/tree/v0.2.0#readme) is the source for full examples and API behavior. Version 0.2.0 supports Android 6.0+ (API 23), Kotlin and Java hosts. Keep a newer installed SDK if the project already uses one; check its matching documentation before changing versions.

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
implementation("app.storepal:storepal-android:0.2.0")
```

Downloads need no GitHub account or token. The artifacts are hosted in the StorePal Maven repository, not Maven Central. For an existing custom UI or a JVM-only client, `app.storepal:storepal-core:0.2.0` provides the suspend API without Compose screens. Do not migrate a Java/View app to Compose just to open the SDK Activity.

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

The native feedback UI includes attachments and conversations. Version 0.2.0 saves private conversation tokens on the device for inbox and unread requests. These checks do not mark threads seen; opening a thread does. New installations never discover conversations from email. For custom UI, save the private token returned on submission and use `listConversations(tokens, page)` and `getUnreadCount(tokens)`; custom `StorePalService` implementations must implement the token-list overload. Never treat an email address as proof of identity.

Existing installations with a previously saved email import history once while the server compatibility window remains open, resuming interrupted imports after restart. Ship the SDK upgrade before the separate cutoff: Android 0.1.0 did not save conversation tokens, and email-only history cannot be recovered automatically after email lookup closes. Already-held tokens continue to work. Cross-device recovery requires verified identity or a privately held support link. Dismiss SDK screens and call `StorePalFeedback.clearUserData()` on sign-out before switching accounts; `rememberConversation(token)` restores an independently held private support link. Keep tokens private. This SDK requires `POST /api/v1/conversations/lookup`; custom servers must implement it before upgrading.

Build the host app and exercise the entry or prompt, not just the SDK sample. The [offline example APK](https://github.com/xiao99xiao/StorePalAndroid/releases/tag/v0.2.0) can demonstrate the SDK without a key; its in-memory demo messages do not verify the host's runtime integration.
