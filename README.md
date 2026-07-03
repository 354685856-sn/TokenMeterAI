# TokenMeter AI

TokenMeter AI is an iOS utility for bring-your-own-key AI requests, real provider token usage, local usage history, and optional same-Wi-Fi Mac usage sync.

## App Store status

Version `1.0` was submitted to App Review on May 14, 2026.

- Review status: Waiting for Review
- App version: iOS App `1.0`
- Submission ID: `a7cc5a7e-0c87-4cd4-baa2-a5f93987b7bf`

This repository serves as the public product page, App Store metadata archive, support page, and privacy policy page for TokenMeter AI.

## Features

- Send Live Ask requests directly to DeepSeek, OpenAI, Anthropic, or Gemini with your own API key
- View actual input, output, cached, and total token usage when returned by the provider
- Store provider API keys in the iPhone Keychain
- Keep usage history local and avoid storing full prompt/response text by default
- Connect to an optional Token Pulse Mac bridge on the same Wi-Fi for aggregate desktop AI usage
- Run on iPhone, iPad, and Mac Catalyst

TokenMeter AI does not proxy provider API calls through a TokenMeter server. The app does not require a TokenMeter account, analytics SDK, advertising, or tracking.

## Screenshots

| Live Ask | Token Pulse | Settings |
|------|---------------|-------------|
| ![TokenMeter AI Live Ask](./appstore/screenshots/iphone-17-pro-max-live-ask.png) | ![TokenMeter AI Token Pulse](./appstore/screenshots/iphone-17-pro-max-token-pulse.png) | ![TokenMeter AI Settings](./appstore/screenshots/iphone-17-pro-max-settings.png) |

## Product positioning

TokenMeter AI is for people who use AI tools every day and want trustworthy local visibility into provider token usage and desktop AI tool usage.

It is intentionally simple:

- No account
- No TokenMeter proxy server for provider calls
- No tracking
- No ads
- No required network connection except when you run a Live Ask provider request or connect to your own Mac bridge

## App Store Basics

- App name: TokenMeter AI
- Bundle ID: `com.xinyuan.tokenmeterai`
- Mac Catalyst Bundle ID: `maccatalyst.com.xinyuan.tokenmeterai`
- Category: Utilities or Developer Tools where available
- Price target: Apple's lowest paid tier, shown in local currency by region

## App Store metadata

- [App Store metadata](./appstore/metadata.md)
- [Support page](./docs/tokenmeter-support.md)
- [Privacy policy](./docs/tokenmeter-privacy.md)

## Technical notes

The App Store build is maintained separately from this public product repository. The app is implemented as a SwiftUI iOS app with BYOK provider calls, local history, optional LAN bridge support, and a privacy manifest.

Local project highlights:

- SwiftUI interface
- BYOK provider request flow
- Local token usage history
- Optional same-Wi-Fi Mac Token Pulse bridge
- iPhone, iPad, and Mac Catalyst targets
- `PrivacyInfo.xcprivacy`
- No analytics SDK
- No advertising SDK

## Roadmap

- [ ] Add App Store link after version `1.0` is approved.
- [ ] Add a short demo GIF or video.
- [ ] Publish a provider/model coverage note.
- [ ] Add FAQ for provider-returned token usage versus final billing.
- [ ] Add localized metadata after the first release stabilizes.

## Build note

```sh
xcodebuild -project apps/TokenMeterAI/TokenMeterAI.xcodeproj -scheme TokenMeterAI -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

The command above documents the internal build shape. This public repository is currently focused on product documentation rather than source distribution.
