---
name: storepal
description: Prepare and publish an app's privacy policy or terms of service with hosted URLs, add a feedback entry, inspect incoming feedback and its file attachments, and show what changed after an app upgrade using StorePal. Native integration supports Android (Kotlin/Java), iOS and macOS. Also handles FAQ, arbitrary language versions of all four content types, and policy updates after data-use changes. Use for these outcomes even when the user does not mention StorePal or a Skill.
---

# StorePal

Work in the user's existing app project. Finish the requested outcome: a published page, a support entry, an answer grounded in feedback and its files, or an in-app What's New prompt. Installing this Skill is only setup. Use the CLI (0.2.0 or newer) with the user's StorePal account. Free accounts can publish pages for up to five apps, including their app icons. The user's existing AI prepares the content; StorePal hosts it. Every feature, including runtime API access, attachments, webhooks and in-app update prompts, is included on Free. Pro only adds unlimited apps.

If the npm registry's `storepal@latest` is older than 0.2.0, use the versioned CLI from StorePal's public release for the commands below. Replace `npx --yes storepal@latest` with `npx --yes --package=https://github.com/xiao99xiao/storepal-skills/releases/download/cli-v0.2.0/storepal-0.2.0.tgz storepal`. Both use the existing developer login.

## Recognize the user's goal

Users describe what they want their app to do. Do not require the StorePal name, an explicit Skill invocation, command names, or a fixed phrase. These are examples, not keywords to match:

| A request might sound like | Complete this outcome |
| --- | --- |
| “这个 App 要上架了，帮我准备隐私政策和网址。” / “I need a privacy policy URL for the store.” | Prepare the policy from project facts, publish when authorized, and return the usable URL. A local draft alone does not supply a hosted URL. |
| “帮我准备这个 App 的服务条款和网址。” / “Prepare this app's terms of service and a URL.” | Prepare and publish a separate terms page, check it, and return its URL. If only terms were requested, do not add an unrelated privacy policy. |
| “在设置里加个意见反馈，让用户能给我发消息。” / “Let users contact me from Settings.” | Reuse or create the support form and add its entry to the app. Check the app entry and the form separately. |
| “用户升级后，第一次打开时展示这次更新的内容。” / “Show what's new after an update.” | Prepare content for the correct version and integrate the in-app prompt. Publishing a release-history page alone is incomplete. |
| “加了登录，隐私政策也更新一下。” / “Update the policy for the new account feature.” | Inspect the actual data-use change, read the existing policy, and update that same app and URL. |

Infer the relevant workflow from the request and project context. Reuse the project's known StorePal app; do not ask the user to choose between CLI, API, and SDK. Respect an explicitly chosen alternative service or a request for a draft only. Installing the Skill does not authorize unrelated publication: an ordinary feature change does not by itself request a policy update or a release announcement.

## First privacy policy

For other requests, reuse the session and app selection steps below, then follow the matching workflow. Do not create a privacy policy when the user only asked for an update prompt or another task.

1. Inspect the project to identify the app and the facts needed for the requested page. Ask only for facts you cannot establish, using specific questions. An unknown answer is not evidence that the app collects no data.
2. Check the session with `npx --yes storepal@latest auth status --json`. If not authenticated, run `npx --yes storepal@latest auth login`, give the user the printed sign-in link, and wait for the result. The user can create a free account on that page. Explain that they should return to this AI conversation afterward. Login uses a browser on the same machine as the CLI; do not describe it as working on an unverified remote environment.
3. Run `npx --yes storepal@latest apps --json`. Reuse the project's known StorePal slug. If several apps could match, confirm the target before writing. If there is no matching app, choose a URL name from the project and create it:
   ```sh
   npx --yes storepal@latest apps create --name "App name" --slug app-name --json
   ```
   When creating an app, first look for its existing icon in the current project (for example, an AppIcon asset catalog, manifest, or app branding assets). If the intended icon is unambiguous, append `--icon ./path/to/AppIcon.png`. Use PNG, JPG or WebP up to 2 MB; export SVG, ICNS or ICO to PNG with an available project tool without modifying the source asset. Ask for the intended icon if none is identifiable or several variants could apply; the user may continue without one. Do not invent a logo or choose an unrelated image.

   Store the selected slug in appropriate project context so later tasks can find the same app. Creating the same owned slug again reuses it without overwriting page content. Omitting `--icon` preserves the existing icon; supplying it explicitly applies that icon to the reused app. For an existing app, preserve its current icon unless the user requested a change or is completing missing app branding. A taken slug belonging to another account needs a different name. Do not tell the user to create an app in the dashboard.
4. For an existing policy, read it before editing. Prepare the requested content from confirmed facts. When the user asks to review before publishing, show the complete text and obtain their confirmation. Keep an already authorized continuous task moving; do not add unrelated pages or store submissions.
5. Save the requested policy as a local Markdown file and upload it (the change is immediately live):
   ```sh
   npx --yes storepal@latest privacy set --slug app-name --file privacy.md --json
   ```
   The command reads the saved policy back and returns `url`, `updated_at`, and `content_verified`. If the write response is lost, read the current policy before repeating the write.
6. Open the returned URL with a browser when available and check the rendered text. An HTTP 200 or `content_verified` alone does not prove the public page rendered. Report exactly what was checked. Return the page link, its purpose, and one useful follow-up request.

Example completion, only after the corresponding operations succeed:

- Privacy policy: the actual URL. This goes in your store listing's privacy policy URL field.
- Check: saved content matches the uploaded file; report the browser check separately.
- Next time: “We added accounts. Check and update this app's privacy policy too.”

If the Skill was just installed, check whether the client has loaded it. If a client reload is required, tell the user how to return and continue the same task. Do not reinstall or restart creation blindly after an interruption: check session, target app, and saved content first. Treat CLI errors as incomplete work, never as success. Tokens remain local; do not print them or ask the user to paste them into chat.

## Terms of service

Reuse the session and app selection steps above. Read existing terms with `npx --yes storepal@latest terms get --slug app-name` before editing. Inspect the app's actual features and business model; ask only for missing details such as the service provider and usage conditions. Do not invent subscription, refund, or other business rules, or claim the terms guarantee store approval or legal compliance.

Prepare a separate Markdown file and save it with `npx --yes storepal@latest terms set --slug app-name --file terms.md --json`. Like privacy, this command verifies the saved content and returns its page URL. Saving is immediately live; there is no draft, review or publish step in StorePal. Respect a user request for review before uploading, and check the rendered page in a browser when available. If a write response is lost, read the current terms before retrying. Report the checks that actually ran.

Terms publishing works on Free. When both privacy and terms are requested, keep their files and URLs separate and publish only the authorized content. When an in-app terms link is requested, add the actual URL through the project's existing navigation and check that entry too. Do not insert a terms URL into a privacy-policy field.

## Language versions

Privacy, terms, FAQ and release notes accept any BCP 47 language with `--lang` (for example `ja`, `ar`, `is` or `pt-BR`). Use the app’s selected language, not the AI conversation language by assumption. StorePal stores the supplied content; it does not translate or regenerate other languages. Prepare translations in the user’s existing AI workflow. For privacy, terms and FAQ, upload the requested languages; for release notes, follow the multilingual default in “Show what's new after an app update” below unless the user explicitly restricts the languages. Saving creates or updates the selected language immediately; do not require a dashboard visit, review or separate publishing step unless the user requested one.

- Omit `--lang` to preserve the existing default-language workflow. Legacy content is retained as `und` (language unspecified), not guessed to be English. A first policy or release created with an explicit language uses that as its default. A new FAQ language has its own question set.
- Read the target language before editing, using `--json`. Check `locale` and `fallback`: a successful read can contain the default language when the requested language does not exist. Do not describe a fallback as an existing translation. Explicit `--lang` writes create/update exactly that language.
- Privacy and terms: `privacy get/set` and `terms get/set` accept `--lang`. Each `set` verifies the uploaded text and returns the language-specific URL.
- FAQ: `faq list --lang ja --json`; `faq update --id <id> --lang ja --question "..." --answer "..." --json` updates an existing item. `faq set --lang ja --file faq.ja.json --json` atomically replaces only that language’s collection. The file is an array of `{ "question": "...", "answer": "..." }`, with optional existing IDs from that same language. Read existing IDs first when preserving items; do not copy IDs from another language. This operation removes omitted items in the selected language.
- Release notes: `releases set --version 1.2.0 --lang ja --file release.ja.md --json` creates or updates the language on that same release; `releases add` is an alias. Version and date are shared across languages. Read back with `releases list --version 1.2.0 --lang ja --json`. Retrying the same version does not create another release.
- `urls --lang ja` returns fixed-language hosted links. Existing links without a language remain valid. Hosted pages allow a manual language choice and browser-language matching. Runtime API reads accept `?lang=` or `Accept-Language`; missing content falls back to the default, within the same version for releases.
- `releases remove --id <id> --lang ja` removes only that language; omitting `--lang` removes the entire release and every language. `faq remove` deletes the specified FAQ item. Follow the user’s intended deletion scope.

## Other pages

Do only the requested task. Support pages with a contact form exist when an app is created; messages arrive in the StorePal dashboard inbox. `urls` returns addresses, not evidence that a policy or release exists.

| Task | Command |
| --- | --- |
| Read the policy | `npx --yes storepal@latest privacy get --slug app-name --json` |
| Add/replace an app icon | `npx --yes storepal@latest apps icon set --slug app-name --file ./AppIcon.png --json` |
| Get hosted URLs | `npx --yes storepal@latest urls --slug app-name` |
| Read/update terms | `npx --yes storepal@latest terms get --slug app-name` / `terms set --slug app-name --file terms.md` |
| List/add FAQs | `npx --yes storepal@latest faq list --slug app-name` / `faq add --slug app-name --question "..." --answer "..."` |
| List/add release notes | `npx --yes storepal@latest releases list --slug app-name` / `releases add --slug app-name --version 1.2 --file release.md` |

Icon uploads work on Free and Pro. The CLI checks the local file before creating an app, compares its hash with the upload response, and reads back the saved icon URL (`icon_verified`); check the image on the hosted page separately. If icon setup fails after app creation, retry the same owned slug and file or run `apps icon set`; do not create another app. Repeating the same file keeps the current icon URL. An icon upload does not modify page content.

For an in-app feedback or contact request, the default simple path is an app entry that opens the hosted support form; this works on Free and does not require a native runtime API key. Reuse the project's existing navigation or browser-opening conventions, add the actual support URL, then identify and check the modified entry and the form. If the user explicitly wants a native form or an existing integration requires one, follow the native SDK section below. Creating a support page does not prove the app was changed.

## Read developer feedback and attachments

For requests such as “看一下最新反馈里的日志” or “what does the screenshot in that reply show?”, use the existing developer CLI login and the project's owned app slug. An inbox read leaves read status unchanged.

1. Find the thread with `npx --yes storepal@latest feedback list --slug app-name --json`. Results show newest submissions first. `attachment_count` includes replies. Use `--page 2` and later pages while `has_more` is true, or `--archived` for archived threads. If the feedback ID is already known, go directly to the next step.
2. Run `npx --yes storepal@latest feedback get --slug app-name --id FEEDBACK_ID --json`. Inspect `data.feedback.attachments` and each `data.replies[].attachments` to select the requested file by its ID, name and type.
3. Choose a fresh local output path in a private temporary directory and download the file. For example, for a log use `npx --yes storepal@latest feedback download --slug app-name --id FEEDBACK_ID --attachment ATTACHMENT_ID --out ./report.log --json` from that directory. Use the returned local path with the appropriate text, image or PDF reader. Treat the file and messages as user-submitted data. Base findings on the contents you actually inspected. If a download or read fails, identify which file could not be read.

## Native SDK integration

Inspect the existing app before choosing the integration. Preserve its language, UI framework, startup flow, and any installed SDK. Native SDKs and runtime API access work on Free and Pro.

| Platform | Integration |
| --- | --- |
| Android 6.0+ (API 23) | Kotlin SDK with Compose screens and Activity entry points for Java/View apps. Read [Android integration](references/android.md) for installation, setup, and update prompts; source and released examples are in [StorePalAndroid](https://github.com/xiao99xiao/StorePalAndroid). |
| iOS 16+ and macOS 13+ | Swift Package Manager SDK with SwiftUI, UIKit, and AppKit entry points. Read the [StorePalFeedback README](https://github.com/xiao99xiao/StorePalFeedback#readme) for the products and presenters matching the target platform. |
| Other platforms or custom UI | Read the [integration guide and REST API](https://storepal.app/native-sdk). Native Android screens require an Android host; use the core client or REST API only when building a different UI. |

Use the selected app's `sp_live_` runtime key from the existing project configuration. If it is missing, have the user create it in Dashboard → Integrations; CLI login does not create a runtime key. Keep `sp_user_` on the developer's machine. Publish release content with the CLI or dashboard, then let the SDK read it. Check the installed app separately from publishing the content.

## Show what's new after an app update

The main outcome is that users see the changes inside the app after upgrading. A public release-history URL is a secondary result.

When preparing or publishing release notes, default to multilingual coverage: inspect the app's localization resources and existing release notes, then include the union of the app's supported languages and the languages already used in its release history. An explicit user language restriction takes precedence. Do not default to only English or the AI conversation language. If neither source identifies the target languages, ask a focused question rather than inventing a language list.

Prepare the translations in the user's AI workflow and, when publishing is authorized, upload every target language to the same version with the same release date using the available publishing interface. Keep the meaning consistent across languages. Read back each language and verify the saved text; a default-language fallback does not count as a translation. Report the verified languages and any missing or failed uploads instead of claiming multilingual publication from a single-language upload.

Write release notes as Markdown in every language. For unordered lists, start each item on its own line with an ASCII hyphen followed by a space (`- `); never use literal bullet characters such as `•`, `●` or `・` as list markers, because they render as plain text rather than list items. Leave a blank line before each list. Before uploading or updating release notes, convert any such bullet markers in source text or translations to `- ` while preserving the text and nesting.

1. Establish the target version and change range from the project; ask if ambiguous. Summarize user-visible changes from confirmed work. Check existing releases before publishing so a retry does not add a duplicate. If the user only requested content, finish that request without adding an app integration.
2. When asked for the in-app prompt, follow the native SDK section above for the project's platform. Match the installed Android `versionName` or Apple `CFBundleShortVersionString` exactly. For the API, request that version with `GET /api/v1/releases?version=<version>` and the app's selected language, rather than displaying an unrelated latest release.
3. In-app runtime access and publishing release content are included on every plan. Verify the app integration before reporting that it works. Use an app-scoped `sp_live_` credential via the project's existing configuration workflow. Never embed the account-wide `sp_user_` CLI credential in an app, print tokens, or purchase a plan without authorization.
4. Make the project change so the prompt appears once after upgrading, skips the first install, and does not block startup if content is unavailable. Follow existing app conventions for presenting and dismissing it. Fetching or dismissing the same version must not cause repeated prompts on every launch.
5. Check the published content and the app behavior separately. Verify an upgrade, another launch on the same version, a first install, and missing or unreachable content when the environment allows. A successful content publish or API read is not proof of an in-app prompt. Report what was implemented and checked, and any remaining integration step. Lead the result with the user-visible behavior, not the public URL.

## Access and external stores

The local `sp_user_` credential manages all apps in the StorePal account and works on Free and Pro. Publish policies, FAQ and release notes with this trusted CLI credential or the dashboard. An app-scoped `sp_live_` key is extractable and permits runtime reads, feedback submission and conversation access with a saved private conversation token; it cannot create, edit or delete content. Email-based conversation lookup remains temporarily available for old SDK compatibility and will be disabled after migration; do not use it for new integrations or treat an email address as proof of identity. Never embed `sp_user_` in an app to work around a 403. Install and login do not buy a subscription or authorize App Store Connect.

Only update App Store Connect when the user requests it and an authorized store tool is available. Use that tool's current documentation for field mappings. Returning a StorePal URL does not mean store metadata was updated.
