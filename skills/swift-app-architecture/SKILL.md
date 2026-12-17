---
name: swift-app-architecture
description: Defines feature-first MVVM architecture for SwiftUI iOS apps. Use when designing or reviewing feature boundaries, placing views, view models, models, or services, or wiring navigation, dependency injection, and tests.
license: MIT
metadata:
  author: Tony Kambourakis
  version: "1.0"
---

Use pragmatic MVVM with feature-first organisation for projects that adopt
this architecture. In an existing project, follow its established conventions
and ask before proposing a migration. When reporting structural violations,
state the file, the rule violated, and the fix.

This skill governs *where code goes and how layers interact*. `swiftui-pro`
and `swift-concurrency-pro`, when installed, cover SwiftUI implementation
and concurrency correctness. Neither is required to use this skill. Check
each target's build settings and minimum deployment version before choosing
APIs or assuming an actor isolation default.


## Project structure

```
App/                        # App entry point, root navigation, DI composition root
Features/
  <FeatureName>/            # e.g. Accounts, Transactions, Payments
    Views/                  # SwiftUI views for this feature only
    ViewModels/             # @Observable view models for this feature only
    Models/                 # Domain types private to this feature
    Services/               # Endpoint services used only by this feature
Packages/
  Core/                     # Local SPM package: networking, persistence,
                            #   keychain/secure storage, auth, logging, analytics
  DesignSystem/             # Local SPM package: colours, typography, spacing,
                            #   reusable UI components
  <SharedDomain>/           # Optional local SPM package for shared domain code
Tests/                      # Unit tests mirroring Features/, plus package tests
```

- Use the Accounts reference as the template for new features. Create role
  folders only when they have files.
- One type (struct, class, enum, protocol) per Swift file. The file is named
  after the type.
- Never create layer-first folders (a global `Views/` or `ViewModels/` at the
  project root). Code is grouped by feature, then by role within the feature.


## Layer rules

**Views**
- Views render state and forward user intents to their view model. Nothing else.
- Views never call services, perform networking, touch storage, or contain
  business logic — not even "just this once" in `task()` or `onAppear()`.
- Simple, static, or purely presentational views may bind directly to a model
  or take plain values without a view model. Do not create empty pass-through
  view models for ceremony.
- Reusable visual components belong in `DesignSystem`, not in a feature.

**ViewModels**
- `@Observable` classes, marked `@MainActor`, named `<Screen>ViewModel`.
- Own all screen state, validation, and business rules for their screen.
  This is the testable seam of the app: if logic matters, it lives here or
  deeper, never in a view.
- Depend only on protocol-typed services, injected through the initialiser
  (or `@Environment` where composition requires it). Never instantiate a
  concrete service inline (`let api = APIClient()` inside a view model is a
  violation).

**Services**
- Every service is defined as a protocol with at least one production
  implementation. Test targets provide mocks against the protocol.
- Split services into plumbing and endpoints:
  - `Core` owns generic infrastructure — the HTTP client (request building,
    auth token attachment, decoding, retries), persistence, keychain, auth
    session, logging, analytics. `Core` knows nothing about any feature's
    domain.
  - A feature's `Services/` folder is the normal home for that feature's
    domain services — e.g. an API service that knows the feature's endpoint
    paths and response types, built on top of `Core`'s HTTP client. What must
    never appear in a feature service is infrastructure: no `URLSession`,
    token handling, decoding pipelines, or storage code — that is duplication
    of `Core` and a violation.
  - When a second feature needs a domain service, move it and the domain
    types it exposes to a shared domain module. Shared domain modules may
    depend on `Core`, not the other way around. One feature never imports
    another feature's services.
- `Core` types must never import SwiftUI. `DesignSystem` must never import
  `Core`. Features never import other features' internals. Share generic
  infrastructure through `Core`, visual components through `DesignSystem`,
  and business logic and models through a shared domain module.

**Navigation**
- Views do not decide navigation. Each feature exposes a lightweight router
  (an `@Observable` class owning a `NavigationPath` or typed route array);
  views send intents, the router mutates the path.
- Deep links and cross-feature navigation are composed in `App/`, not by one
  feature reaching into another.


## Security and data handling (regulated apps)

Follow the app's data classification and storage policies. For apps adopting
the regulated banking example's boundaries:

- Secrets, API keys, and credentials never appear in the repository or in
  code. Configuration comes from the build system or secure storage.
- Sensitive data (tokens, credentials, personal information) is stored only
  in the keychain via the `Core` secure-storage service — never in
  `UserDefaults`, `@AppStorage`, or files.
- All persistence and network access goes through `Core` services so it can
  be audited in one place.


## Testing

- Every view model with non-trivial logic gets unit tests, written against
  mocked protocol services. This is the primary quality gate for
  AI-generated changes — a change that adds view-model logic without tests
  is incomplete.
- `Core` services get their own unit tests inside the package.
- UI tests are reserved for critical end-to-end flows (login, payments)
  where unit tests cannot cover the behaviour.


## Reference

- `references/accounts-example.md` — the canonical worked example of a
  complete feature (Accounts), showing every layer with code: Core plumbing,
  feature service, view model, view, composition root, and tests. Read this
  before creating a new feature, adding a service, or whenever unsure which
  layer code belongs in. New code must follow the shapes in this file.


## When adding a new feature

1. Create `Features/<Name>/` with the role folders the feature needs.
2. Define service protocols and production implementations in their owning
   layer: feature endpoints in `Features/<Name>/Services/`, generic
   infrastructure in `Core`, and shared domain services in a shared domain
   module. Put mocks in the test target.
3. Build the view model against the protocols; write its tests alongside.
4. Build views last, binding to the view model.
5. Wire navigation through the feature's router and register routes in `App/`.

Do not deviate from this structure without asking first. If a requested
change appears to require breaking a layer rule (for example, a view that
"needs" to call the network directly), stop and ask rather than complying.
