# Swift App Architecture

[![skills.sh](https://skills.sh/b/tonykambo/swift-app-architecture)](https://skills.sh/tonykambo/swift-app-architecture)

An [Agent Skill](https://agentskills.io/) for feature-first MVVM in SwiftUI
iOS apps. It defines what belongs in a view, view model, service, or shared
module, and how to wire dependencies, navigation, and tests. The
[Accounts example](skills/swift-app-architecture/references/accounts-example.md)
shows the boundaries in a small banking feature.

## Install

From your app repository, with Node.js 22.20 or later:

```bash
npx skills add tonykambo/swift-app-architecture --skill swift-app-architecture
```

Select your coding agent when prompted. The install is project-local by
default; add `-g` for a user-wide install. This skill requires no third-party
Swift packages and does not change your app's deployment target.

## Use

- "Add a Transactions feature. Keep networking out of the view and test the view model."
- "Accounts and Payments both need account data. Where should the endpoint service live?"
- "Review this feature's navigation and dependency injection boundaries."

This skill complements `swiftui-pro` and `swift-concurrency-pro`, but neither
is a prerequisite. It is not a mandate to reorganise an existing app. The
Accounts snippets were checked with Xcode 27 and Swift 6.4 against an iOS 26
deployment target; follow your own project's settings.

## License

[MIT](LICENSE)
