# TokenMeter AI

TokenMeter AI is an offline iOS utility for estimating AI token usage and API costs before running a prompt or coding task.

## App Store status

Version `1.0` was submitted to App Review on May 14, 2026.

- Review status: Waiting for Review
- App version: iOS App `1.0`
- Submission ID: `a7cc5a7e-0c87-4cd4-baa2-a5f93987b7bf`

This repository currently serves as the public product page, App Store metadata archive, support page, and privacy policy page for TokenMeter AI.

## Features

- Paste text and estimate input tokens
- Smart-match common AI tools from pasted text
- Estimate text tokens and rough API cost
- Estimate image and video quota for tools that do not expose token billing
- Keep the main screen simple for non-technical users
- Run on iPhone, iPad, and Mac Catalyst

All calculations run on device. The app does not require an account, server, analytics SDK, advertising, or tracking.

## Screenshots

| Home | Text estimate | Image quota |
|------|---------------|-------------|
| ![TokenMeter AI home](./appstore/screenshots/6.5-iphone-home.png) | ![TokenMeter AI text estimate](./appstore/screenshots/6.5-iphone-text-estimate.png) | ![TokenMeter AI image quota](./appstore/screenshots/6.5-iphone-image-quota.png) |

## Product positioning

TokenMeter AI is for people who use AI tools every day and want a quick estimate before spending tokens, credits, or paid generation quota.

It is intentionally simple:

- No account
- No server
- No tracking
- No ads
- No required network connection for core calculations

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

The App Store build is maintained separately from this public product repository. The app is implemented as a SwiftUI iOS app with local-only calculation logic and a privacy manifest.

Local project highlights:

- SwiftUI interface
- On-device token and quota estimation
- iPhone, iPad, and Mac Catalyst targets
- `PrivacyInfo.xcprivacy`
- No analytics SDK
- No advertising SDK

## Roadmap

- [ ] Add App Store link after version `1.0` is approved.
- [ ] Add a short demo GIF or video.
- [ ] Publish a pricing and model coverage note.
- [ ] Add FAQ for token estimates versus provider billing.
- [ ] Add localized metadata after the first release stabilizes.

## Build note

```sh
xcodebuild -project apps/TokenMeterAI/TokenMeterAI.xcodeproj -scheme TokenMeterAI -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

The command above documents the internal build shape. This public repository is currently focused on product documentation rather than source distribution.
