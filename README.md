# StorePal Skill

Let the AI building your app prepare and publish its privacy policy and terms of service. StorePal hosts each page and gives you a stable URL. The Skill also adds feedback entries and update prompts to Android, iOS and macOS apps.

## Install it in your project’s AI

```sh
npx skills add xiao99xiao/storepal-skills
```

Use an AI that can run project commands and load Agent Skills. You can ask that AI to run the install command for you.

## Then tell your AI

> This app needs a privacy policy and terms of service. Show me the full text first. After I confirm, publish them and give me each page’s URL.

Your AI checks the project, helps you sign in or create a free StorePal account, asks for missing facts, and prepares the requested pages. After your confirmation it publishes each page and returns its URL. You do not need to create an app in the dashboard first. These requests are examples: once the Skill is loaded, describe the result you want in your own words. You do not need to name StorePal each time.

The Skill uses StorePal CLI 0.1.3 or newer. Skill installation is free, you use your existing AI, and Free includes all features for up to five apps. Pro only adds unlimited apps. The CLI signs in through your browser; native SDK integration uses a separate app-scoped runtime key.

When creating your app, the AI looks for its existing project icon and uploads it too. If the intended icon is unclear, it asks; you can continue without one. You can also ask it to add or replace the icon later. PNG, JPG and WebP icons up to 2 MB work on Free and Pro; other icon formats need to be exported to PNG first. Existing app icons are preserved unless a change is requested or missing branding is being completed.

## Keep using the same AI

- “We added accounts. Check and update this app’s privacy policy too.”
- “Prepare this app’s terms of service and a URL. Show me the text first.”
- “Read the log attached to the latest feedback and tell me what failed.”
- “Add a Japanese version of the FAQ and a Brazilian Portuguese version of the terms.”
- “Add a feedback option in the app’s settings so users can send me a message.”
- “Add native feedback and an update prompt to my Android app. Keep its existing Kotlin or Java UI.”
- “Show users what changed the first time they open the app after an update.”

For the feedback request, your AI adds an app entry that opens the hosted contact form. This works on Free. Messages arrive in your StorePal inbox. The AI checks the app entry and the form separately. StorePal does not run a background AI or automatically submit anything to an app store.

Terms are a separate page, available on Free. Your AI checks existing content and the app's actual usage conditions, prepares the text, follows your publishing instructions, and returns the verified terms URL.

For updates, your AI prepares the version's content and adds the in-app prompt to your project. Users see what changed when they open the app after upgrading. Publishing release content and reading it from a running app are both included on Free. Your AI checks publishing and app behavior separately; a public release-history URL alone does not complete the in-app prompt.

For native feedback or update prompts, the AI uses the [Kotlin SDK for Android](https://github.com/xiao99xiao/StorePalAndroid) or the [Swift SDK for iOS and macOS](https://github.com/xiao99xiao/StorePalFeedback). Android 6.0+ apps can use Compose or open the SDK from existing Java/View screens. The Android SDK includes all nine StorePal languages. Its public Maven downloads need no GitHub token. See the [SDK integration guide](https://storepal.app/native-sdk) and the Skill's [Android reference](skills/storepal/references/android.md).

[Privacy-policy example](https://storepal.app/examples/privacy) · [Terms example](https://storepal.app/examples/terms) · [Installation help](https://storepal.app/docs/cli) · [StorePal](https://storepal.app)

For a command-level reference, see the [Skill](skills/storepal/SKILL.md). The [sample Markdown files](examples/launch-kit) are for disposable demo apps.
