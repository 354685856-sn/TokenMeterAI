# TokenMeter AI

TokenMeter AI is an offline iOS utility for estimating AI token usage and API costs before running a prompt or coding task.

## Features

- Paste text and estimate input tokens
- Smart-match common AI tools from pasted text
- Estimate text tokens and rough API cost
- Estimate image and video quota for tools that do not expose token billing
- Keep the main screen simple for non-technical users
- Run on iPhone, iPad, and Mac Catalyst

All calculations run on device. The app does not require an account, server, analytics SDK, advertising, or tracking.

## App Store Basics

- App name: TokenMeter AI
- Bundle ID: `com.xinyuan.tokenmeterai`
- Mac Catalyst Bundle ID: `maccatalyst.com.xinyuan.tokenmeterai`
- Category: Utilities or Developer Tools where available
- Price target: Apple's lowest paid tier, shown in local currency by region

## Build

```sh
xcodebuild -project apps/TokenMeterAI/TokenMeterAI.xcodeproj -scheme TokenMeterAI -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```
