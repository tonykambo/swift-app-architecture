# Canonical feature example: Accounts

Use this reference for new features and structural reviews. Preserve the
layer responsibilities, substituting the feature's own domain and creating
only the folders it needs.

The example shows one flow: loading a list of accounts with balances from
the accounts API and rendering it.

## Layer responsibilities at a glance

| Layer | Lives in | Knows about | Never contains |
|---|---|---|---|
| Plumbing (`HTTPClient`, keychain, auth, logging) | `Packages/Core` | Transport, tokens, decoding | Any feature's domain types |
| Feature service (`AccountsService`) | `Features/Accounts/Services/` | Endpoint paths, response shapes | `URLSession`, tokens, storage |
| View model | `Features/Accounts/ViewModels/` | Screen state, business rules, the service *protocol* | Concrete service types, SwiftUI layout |
| View | `Features/Accounts/Views/` | Rendering state, forwarding intents | Services, networking, business logic |
| Composition root | `App/` | All concrete types; wires them together | Business logic |

A request flows: View → ViewModel → feature service → Core `HTTPClient` →
network, and back up the same chain as typed state.

## 1. Core plumbing (generic — knows nothing about accounts)

```swift
// Packages/Core/Sources/Core/HTTPClient.swift
public protocol HTTPClient: Sendable {
    func get<T: Decodable>(_ path: String) async throws -> T
}
```

```swift
// Packages/Core/Sources/Core/LiveHTTPClient.swift
import Foundation

public struct LiveHTTPClient: HTTPClient {
    public enum ResponseError: Error {
        case nonHTTPResponse
        case unexpectedStatus(Int)
    }

    private let baseURL: URL
    private let tokenProvider: any TokenProvider

    public init(baseURL: URL, tokenProvider: any TokenProvider) {
        self.baseURL = baseURL
        self.tokenProvider = tokenProvider
    }

    public func get<T: Decodable>(_ path: String) async throws -> T {
        var request = URLRequest(url: baseURL.appending(path: path))
        request.setValue("Bearer \(try await tokenProvider.token())",
                         forHTTPHeaderField: "Authorization")
        let (data, response) = try await URLSession.shared.data(for: request)
        guard let response = response as? HTTPURLResponse else {
            throw ResponseError.nonHTTPResponse
        }
        guard (200..<300).contains(response.statusCode) else {
            throw ResponseError.unexpectedStatus(response.statusCode)
        }
        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

`TokenProvider` is a `Sendable` Core protocol with a `token() async throws
-> String` requirement; its live implementation reads from the keychain.
Request building, authentication, status checks, and decoding are shared
here. If the app needs retries or additional transport error mapping, add
them in Core rather than in feature services.

## 2. Feature model

```swift
// Features/Accounts/Models/Account.swift
import Foundation

nonisolated struct Account: Identifiable, Decodable, Sendable {
    let id: String
    let name: String
    let balance: Decimal
}
```

One type per file. Domain types private to the feature stay in the feature.

## 3. Feature service (endpoints only, built on Core)

```swift
// Features/Accounts/Services/AccountsService.swift
nonisolated protocol AccountsService: Sendable {
    func fetchAccounts() async throws -> [Account]
}
```

```swift
// Features/Accounts/Services/LiveAccountsService.swift
import Core

nonisolated struct LiveAccountsService: AccountsService {
    let client: any HTTPClient

    func fetchAccounts() async throws -> [Account] {
        try await client.get("/v1/accounts")        // knows the path — nothing else
    }
}
```

Protocol first, then the live implementation. The service knows endpoint
paths and response shapes only. If a second feature needs account data,
move the service and the domain types it exposes to a shared domain module
that depends on `Core`. The other feature must not import it from here.

## 4. View model (the testable seam)

```swift
// Features/Accounts/ViewModels/AccountsListViewModel.swift
import Observation

@MainActor @Observable
final class AccountsListViewModel {
    enum State { case loading, loaded([Account]), failed(String) }
    private(set) var state = State.loading
    private let service: any AccountsService

    init(service: any AccountsService) { self.service = service }

    func load() async {
        do {
            let accounts = try await service.fetchAccounts()
            try Task.checkCancellation()
            state = .loaded(accounts)
        } catch is CancellationError {
            return
        } catch {
            guard !Task.isCancelled else { return }
            state = .failed("Couldn't load your accounts.")
        }
    }
}
```

`@MainActor @Observable`, state as a single enum where it fits, dependencies
protocol-typed and injected through the initialiser. Never instantiate a
concrete service inline.

## 5. View (renders state, forwards intents)

```swift
// Features/Accounts/Views/AccountsListView.swift
import SwiftUI

struct AccountsListView: View {
    @State private var viewModel: AccountsListViewModel

    init(service: any AccountsService) {
        _viewModel = State(initialValue: AccountsListViewModel(service: service))
    }

    var body: some View {
        content
            .task { await viewModel.load() }
    }

    @ViewBuilder private var content: some View {
        switch viewModel.state {
        case .loading:            ProgressView()
        case .loaded(let items):  AccountsList(accounts: items)
        case .failed(let message): ErrorView(message: message)
        }
    }
}
```

No service calls, no business logic — not even inside `task()` or
`onAppear()`. Row and section views are separate `View` structs in their own
files (see the `swiftui-pro` skill for view composition rules).

## 6. Composition root (the only place concrete types meet)

```swift
// App/BankApp.swift (or the DI container it owns)
let client  = LiveHTTPClient(baseURL: apiURL, tokenProvider: keychainTokens)
let service = LiveAccountsService(client: client)
AccountsListView(service: service)
```

## 7. Tests (written alongside the view model, not after)

```swift
// Tests/Accounts/AccountsListViewModelTests.swift
import Testing
@testable import BankApp // Use the actual app module name.

private nonisolated struct MockAccountsService: AccountsService {
    let result: [Account]
    func fetchAccounts() async throws -> [Account] { result }
}

@MainActor @Test func loadPopulatesAccounts() async {
    let account = Account(id: "checking", name: "Checking", balance: 42)
    let vm = AccountsListViewModel(service: MockAccountsService(result: [account]))
    await vm.load()
    guard case .loaded(let accounts) = vm.state else {
        Issue.record("Expected loaded state")
        return
    }
    #expect(accounts.map(\.id) == [account.id])
}
```

Every view model with non-trivial logic ships with tests like these — mocked
protocol services, no network, no UI. A change that adds view-model logic
without a matching test is incomplete.
