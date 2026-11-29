# iOS Interview Questions — Study Guide with Answers

Model answers for each topic in the iOS interview question list. Every answer is
short enough to say aloud in an interview, with a code sample where code makes
the point clearer. Depth is expected to scale with the job level: juniors should
know the "what", seniors the "why" and the trade-offs.

---

## 1. Security

### Security breaches (common mobile risks)
Use the **OWASP Mobile Top 10** as the frame:
- **Insecure data storage**: tokens or PII in `UserDefaults`, plist files, logs or caches. Store secrets in the **Keychain** and use Data Protection classes (`.completeFileProtection`).
- **Insecure communication**: plain HTTP or weak TLS. Keep **App Transport Security (ATS)** on, and use **certificate/public-key pinning** for high-risk apps.
- **Insufficient authentication and authorization**: checks done only on the client. The server must enforce every rule.
- **Reverse engineering and tampering**: hardcoded API keys in the binary, no jailbreak detection. Never ship secrets in the app; obfuscate where it matters; detect jailbreaks for banking-grade apps.
- **Injection**: unsanitised input passed to SQL, web views or URL schemes. Use parameterised queries and validate deep links.
- **Data leakage**: screenshots in the app switcher, the pasteboard, keyboard caches. Blur the screen in `sceneWillResignActive`, mark secure text fields, and clear the pasteboard.

### Protocols, frameworks and utilities
- **Keychain Services**: encrypted storage for credentials, scoped by access group and accessibility (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`).
- **CryptoKit**: SHA-256, HMAC, AES-GCM, Curve25519 and P-256 keys; **Secure Enclave** keys for hardware-backed signing.
- **LocalAuthentication**: Face ID and Touch ID through `LAContext`, ideally guarding a Keychain item with `SecAccessControl` instead of a simple yes/no.
- **TLS 1.2+/1.3, ATS, OAuth 2.0 + PKCE, OpenID Connect, JWT**.
- **App Attest / DeviceCheck**: prove requests come from a genuine copy of the app.
- **Sign in with Apple, Passkeys (WebAuthn)**: passwordless, phishing-resistant login.

```swift
// Save a token to the Keychain
let query: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrAccount as String: "authToken",
    kSecValueData as String: Data(token.utf8),
    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
]
SecItemDelete(query as CFDictionary)
let status = SecItemAdd(query as CFDictionary, nil)
```

---

## 2. Test Automation

### Test methodologies
- **Test pyramid**: many fast **unit** tests, fewer **integration** tests, a small number of **UI/end-to-end** tests.
- **Black-box** testing checks behaviour through the public interface; **white-box** testing uses knowledge of the internals.
- Also: regression, smoke, snapshot, performance (`measure {}`) and accessibility testing.

### Testing patterns
- **Arrange–Act–Assert** (Given–When–Then).
- **Test doubles**: *dummy* (fills a parameter), *stub* (returns canned data), *spy* (records calls), *mock* (verifies expectations), *fake* (a working lightweight version, such as an in-memory database).
- **Dependency injection through protocols**, so real services can be swapped for doubles.
- **Page Object pattern** for UI tests: one object per screen hides the element queries.

### Testing frameworks
- **XCTest**: unit, performance and async tests (`XCTestExpectation`, `async` test methods).
- **Swift Testing** (Xcode 16+): `@Test`, `#expect`, `#require`, parameterised tests, traits.
- **XCUITest**: UI automation through accessibility identifiers.
- Third-party: Quick/Nimble (BDD style), swift-snapshot-testing, OHHTTPStubs.

```swift
import Testing

@Test("Login succeeds with valid credentials")
func loginSuccess() async throws {
    let api = StubAuthAPI(result: .success(User(id: 1)))
    let vm = LoginViewModel(api: api)
    try await vm.login(email: "a@b.com", password: "secret")
    #expect(vm.state == .loggedIn)
}
```

### TDD vs unit testing
- **Unit testing** is a *type of test*: it checks one unit in isolation.
- **TDD** is a *development process*: **Red** (write a failing test) → **Green** (write the least code that passes) → **Refactor**. TDD produces unit tests, but you can write unit tests without doing TDD (test-after).
- Gains from TDD: a design that is easy to test, decoupled code, and a living specification. Costs: a slower start, and it is harder for UI and exploratory work.

---

## 3. Architecture

### Design patterns
- **Creational**: Singleton, Factory, Builder.
- **Structural**: Adapter, Decorator, Facade, Composite.
- **Behavioural**: Observer (NotificationCenter, Combine), Delegate, Strategy, Command, Coordinator (navigation).
- In Cocoa itself: MVC, Delegation, Target-Action, KVO, Responder Chain, Singleton (`UIApplication.shared`).

### MVC
- **Model**: data and business logic. **View**: displays data and sends user actions. **Controller**: sits between the two.
- Apple's MVC ties the View and Controller together (`UIViewController`), which tends to produce a **"Massive View Controller"**. Ways out: move logic into services, child view controllers, or MVVM, VIPER or Clean Architecture.

### SOLID principles
- **S — Single Responsibility**: a type has one reason to change (a `NetworkService` does not parse JSON or update the UI).
- **O — Open/Closed**: open to extension, closed to modification (protocols and extensions instead of editing `switch` statements).
- **L — Liskov Substitution**: a subtype must work anywhere its supertype does without surprises.
- **I — Interface Segregation**: several small protocols beat one large one (`UITableViewDataSource` and `UITableViewDelegate` are separate).
- **D — Dependency Inversion**: depend on abstractions (protocols), not concrete types.

### Dependency injection
Give an object its dependencies from outside instead of having it create them.
- **Initializer injection** (preferred), **property injection**, **method injection**.
- Containers: Swinject, Factory, or SwiftUI's `@Environment`.

```swift
protocol UserRepository { func fetchUser() async throws -> User }

final class ProfileViewModel {
    private let repo: UserRepository
    init(repo: UserRepository) { self.repo = repo }   // injected
}
```

### Encapsulation
Bundle data with the methods that act on it, and hide internal state. Swift's access levels from most to least open: `open`, `public`, `package`, `internal` (default), `fileprivate`, `private`. Use `private(set)` for read-only public state.

### Abstraction vs interface
- **Abstraction** is the *concept*: show what something does, hide how.
- An **interface** is a *mechanism* for it. In Swift that is a **protocol**. Swift has no abstract classes; use protocols with **protocol extensions** for default implementations. Unlike classes, protocols work with structs and enums and allow multiple conformance.

### MVVM pattern
- **ViewModel** turns Model data into display-ready state and handles user intents. It does not import UIKit, which makes it easy to test.
- Binding: closures, Combine `@Published`, the `@Observable` macro (iOS 17+), or RxSwift.
- Often paired with a **Coordinator** for navigation (MVVM-C).

```swift
@Observable
final class FeedViewModel {
    private(set) var posts: [Post] = []
    private let service: FeedService
    init(service: FeedService) { self.service = service }
    func load() async { posts = (try? await service.posts()) ?? [] }
}
```

### iOS architecture (system layers)
From top to bottom:
1. **Cocoa Touch**: UIKit, SwiftUI, notifications, gestures.
2. **Media**: Core Graphics, Core Animation, AVFoundation, Metal.
3. **Core Services**: Foundation, Core Data, CloudKit, Core Location.
4. **Core OS**: Security, Bluetooth, the Darwin/XNU kernel.

App-level architectures to know: MVC, MVVM, VIPER, Clean Architecture, and **TCA** (The Composable Architecture).

### Room (and the iOS equivalents)
Room is **Android's** SQLite persistence library (Jetpack). The iOS equivalents:
- **Core Data**: object-graph persistence (`NSManagedObjectContext`, `NSFetchRequest`).
- **SwiftData** (iOS 17+): `@Model` and `@Query` macros built on Core Data.
- **GRDB / SQLite.swift**: direct SQLite. **Realm**: a cross-platform object database.

---

## 4. Development Practices

### DevOps
A culture of shared ownership between development and operations: automate build, test, release and monitoring, release small changes often, and feed production data back to the team (Crashlytics, MetricKit, analytics).

### CI/CD pipeline
- **CI**: every push runs the build, lint (SwiftLint), unit and UI tests, and code coverage.
- **CD**: signed builds go automatically to TestFlight, then the App Store.
- Tools: Xcode Cloud, GitHub Actions, Bitrise, CircleCI, Jenkins.
- Typical stages: checkout → resolve SPM packages → lint → test → archive → sign → upload → notify.

### Fastlane
Ruby-based tooling that automates iOS and Android release work.
- `match`: shares signing certificates and profiles through a git repo.
- `scan` (run tests), `gym` (build and archive), `pilot` (TestFlight), `deliver` (App Store metadata and screenshots), `snapshot` (localised screenshots).

```ruby
lane :beta do
  match(type: "appstore")
  increment_build_number
  scan
  gym(scheme: "MyApp")
  pilot
end
```

---

## 5. Mobile Development

### Mobile development techniques
- **Native** (Swift/SwiftUI, Kotlin/Compose): best performance and platform fit.
- **Cross-platform**: Flutter, React Native, Kotlin Multiplatform (KMP), .NET MAUI.
- **Hybrid/web**: a web view, a PWA.
- Good practice: offline-first with caching, lazy loading, pagination, image caching, background tasks, accessibility, localisation, battery and network awareness, feature flags.

### Re-using code between iOS, Android and Web
- **Kotlin Multiplatform**: share business logic and networking; keep the UI native.
- **Flutter / React Native**: share the UI as well.
- **A shared backend / BFF** (backend-for-frontend): push the logic onto the server.
- **Server-driven UI**, shared **design tokens**, API contracts from **OpenAPI/GraphQL** code generation, and C/C++ or Rust libraries for core algorithms.

---

## 6. REST

### CRUD operations
| CRUD | HTTP method | Example |
|---|---|---|
| Create | `POST` | `POST /users` |
| Read | `GET` | `GET /users/42` |
| Update | `PUT` (whole) / `PATCH` (partial) | `PATCH /users/42` |
| Delete | `DELETE` | `DELETE /users/42` |

`GET`, `PUT` and `DELETE` are **idempotent** (repeating them has the same effect); `POST` is not.

### HTTP status codes
- **1xx** informational.
- **2xx** success: `200 OK`, `201 Created`, `204 No Content`.
- **3xx** redirection: `301 Moved Permanently`, `304 Not Modified`.
- **4xx** client error: `400 Bad Request`, `401 Unauthorized` (not authenticated), `403 Forbidden` (not allowed), `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`, `429 Too Many Requests`.
- **5xx** server error: `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`.

### JSON structure
Objects `{}`, arrays `[]`, strings, numbers, booleans and `null`. In Swift, decode with `Codable`:

```swift
struct User: Codable {
    let id: Int
    let fullName: String
    let tags: [String]
}
let decoder = JSONDecoder()
decoder.keyDecodingStrategy = .convertFromSnakeCase   // "full_name" -> fullName
let user = try decoder.decode(User.self, from: data)
```

---

## 7. Software Engineering

### Big O notation
How running time or memory grows with input size `n`, in the worst case.
`O(1)` < `O(log n)` < `O(n)` < `O(n log n)` < `O(n²)` < `O(2ⁿ)` < `O(n!)`.
Swift examples: `Array` index access is O(1); `array.contains` is O(n); `Set`/`Dictionary` lookup averages O(1); `sort()` is O(n log n) (introsort).

### Data structures
- **Array**: contiguous memory, O(1) index access, O(n) insert in the middle.
- **Linked list**: nodes with `next` pointers, O(1) insert or remove at a known node, O(n) search.
- **Stack** (LIFO): push and pop, O(1). Used for undo and navigation stacks.
- **Queue** (FIFO): enqueue and dequeue. Use a ring buffer or two stacks for O(1).
- **Tree / BST**: O(log n) search when balanced. Heaps give priority queues.
- **Graph**: nodes and edges, stored as an adjacency list or matrix. Traverse with **BFS** (shortest path when edges are unweighted) or **DFS**.
- **Hash table**: `Dictionary` and `Set`.

```swift
final class Node<T> {
    var value: T
    var next: Node?
    init(_ value: T) { self.value = value }
}

struct Stack<T> {
    private var items: [T] = []
    mutating func push(_ x: T) { items.append(x) }
    mutating func pop() -> T? { items.popLast() }
    var peek: T? { items.last }
}
```

### Algorithms
- **Sorting**: bubble/insertion O(n²); merge sort O(n log n) and stable; quick sort O(n log n) on average, O(n²) at worst; heap sort O(n log n).
- **Searching**: linear O(n); **binary search** O(log n) on sorted data.
- Common techniques: two pointers, sliding window, recursion and memoisation, dynamic programming.

```swift
func binarySearch(_ a: [Int], _ target: Int) -> Int? {
    var lo = 0, hi = a.count - 1
    while lo <= hi {
        let mid = lo + (hi - lo) / 2
        if a[mid] == target { return mid }
        if a[mid] < target { lo = mid + 1 } else { hi = mid - 1 }
    }
    return nil
}
```

---

## 8. App Design

### Signup/Login module
- **Screens**: signup, login, forgot password, OTP/2FA, biometric unlock.
- **Architecture**: `LoginView` → `LoginViewModel` → `AuthService` (protocol) → `APIClient`, plus a `TokenStore` (Keychain) and an `AuthCoordinator` for navigation.
- **Validation**: email format and password strength on the client, always repeated on the server.
- **Security**: HTTPS, never store the password, short-lived access token plus refresh token in the Keychain, OAuth 2.0 + PKCE for third-party login, Sign in with Apple, Passkeys, rate limiting and lockout on the server.
- **UX**: autofill (`textContentType = .username / .password / .oneTimeCode`), loading and error states, accessibility.
- **Session**: refresh the token silently when a request gets `401`; on logout, clear the Keychain and caches.

### Facebook/Instagram feed
- **Client**: `UICollectionView` with compositional layout and diffable data source (or SwiftUI `LazyVStack`), **cursor-based pagination**, prefetching (`UICollectionViewDataSourcePrefetching`), image caching in memory and on disk (`NSCache`, Kingfisher/SDWebImage), downsampling images to display size, video that autoplays only while visible.
- **Data**: a `FeedRepository` combining remote and local (Core Data/SwiftData) sources for offline-first loading; optimistic updates for likes; pull-to-refresh.
- **Backend**: fan-out on write (push posts into followers' feeds) vs fan-out on read (build the feed when asked), a ranking service, a CDN for media.
- **Performance**: cell reuse, no work on the main thread, measuring with Instruments (Time Profiler, Allocations).

---

## 9. General Development

### Create a class with a constructor
```swift
class Person {
    let name: String
    var age: Int

    init(name: String, age: Int) {          // designated initializer
        self.name = name
        self.age = age
    }

    convenience init(name: String) {        // convenience initializer
        self.init(name: name, age: 0)
    }

    deinit { print("\(name) deallocated") }
}
```
Classes need explicit initializers (unless every property has a default value); structs get a free memberwise initializer. Failable `init?` and `required init` are also worth mentioning.

### Retrieve data from 2 databases (tables) using a JOIN
```sql
SELECT u.id, u.name, o.order_id, o.total
FROM users u
INNER JOIN orders o ON o.user_id = u.id
WHERE o.total > 100;
```
- `INNER JOIN`: only rows that match in both tables. `LEFT JOIN`: every left row, with `NULL` where nothing matches. `RIGHT` and `FULL OUTER JOIN` also exist.
- In Core Data there are no SQL joins: use **relationships** and key-path predicates (`NSPredicate(format: "user.name == %@", name)`).
- Across two *separate* databases: fetch from each, then merge in memory (for example, a `Dictionary` keyed by `userId`), or `ATTACH DATABASE` in SQLite.

### API calls and HTTP methods for an app that retrieves information
```swift
struct APIClient {
    func get<T: Decodable>(_ url: URL) async throws -> T {
        var request = URLRequest(url: url)
        request.httpMethod = "GET"
        request.setValue("application/json", forHTTPHeaderField: "Accept")
        let (data, response) = try await URLSession.shared.data(for: request)
        guard let http = response as? HTTPURLResponse,
              (200..<300).contains(http.statusCode) else {
            throw URLError(.badServerResponse)
        }
        return try JSONDecoder().decode(T.self, from: data)
    }
}
```
Use `GET` to retrieve data, `POST` to create, `PUT`/`PATCH` to update, `DELETE` to remove. Also cover caching (`URLCache`, ETag), retries, timeouts and cancellation.

### Memory management in iOS
- **ARC** (Automatic Reference Counting) frees an object when its strong reference count reaches zero. It works at compile time; there is no garbage collector.
- **Retain cycles**: two objects holding strong references to each other are never freed. Break them with `weak` (optional, becomes `nil` automatically) or `unowned` (non-optional, crashes if accessed after the object is freed).
- Typical sources: delegates (declare them `weak var delegate`), closures that capture `self` (use `[weak self]`), timers, NotificationCenter observers.
- Tools: the Xcode **Memory Graph Debugger** and Instruments (**Leaks**, **Allocations**).

```swift
service.fetch { [weak self] result in
    guard let self else { return }
    self.update(result)
}
```

### Singletons
One shared instance for the whole app: `URLSession.shared`, `UserDefaults.standard`.
```swift
final class Analytics {
    static let shared = Analytics()   // lazy and thread-safe by default
    private init() {}
}
```
Downsides: hidden global state, hard to test, tight coupling. Put the singleton behind a protocol and inject it.

### Delegate and KVO
- **Delegate**: a one-to-one protocol callback. Keep the reference `weak` to avoid retain cycles. Examples: `UITableViewDelegate`, `URLSessionDelegate`.
- **KVO** (Key-Value Observing): one-to-many observation of property changes. It needs an `NSObject` and `@objc dynamic` properties.
- Other options: NotificationCenter (one-to-many, loosely coupled), closures, Combine, `@Observable`.

```swift
class Player: NSObject { @objc dynamic var progress = 0.0 }
let token = player.observe(\.progress, options: [.new]) { _, change in
    print(change.newValue ?? 0)
}
```

### Serialise data
Turn objects into a format you can store or send (JSON, plist, binary) and back again.
- `Codable` = `Encodable & Decodable`, used with `JSONEncoder`/`JSONDecoder` and `PropertyListEncoder`.
- Custom keys through `CodingKeys`; custom logic in `init(from:)` and `encode(to:)`.
- Older APIs: `NSCoding`/`NSSecureCoding`, `JSONSerialization`.

### Async tasks
- **GCD**: `DispatchQueue.global().async { }`.
- **OperationQueue**: dependencies, cancellation, a limit on how many run at once.
- **Swift Concurrency** (preferred): `async`/`await`, `Task`, `async let`, `TaskGroup`, `actor`, `@MainActor`, `Sendable`. Cancellation is cooperative.

```swift
func loadDashboard() async throws -> Dashboard {
    async let user = api.user()
    async let feed = api.feed()
    return try await Dashboard(user: user, feed: feed)   // both run in parallel
}
```

### ArraySlice vs Array
- `ArraySlice` is a **view** into an existing array's storage. Creating one is O(1) and copies nothing.
- **Its indices are the original array's indices**, not 0-based: `let s = arr[2...4]; s.startIndex == 2`.
- It keeps the whole original array alive, so convert with `Array(slice)` before storing it long-term.

```swift
let nums = [10, 20, 30, 40, 50]
let slice = nums[1...3]   // [20, 30, 40]
slice[1]                  // 20  (the index belongs to the original array)
let copy = Array(slice)   // copy[0] == 20
```

### Error throwing and re-throwing
```swift
enum NetworkError: Error { case badURL, timeout }

func fetch(_ s: String) throws -> Data {
    guard let url = URL(string: s) else { throw NetworkError.badURL }
    return try Data(contentsOf: url)
}

// rethrows: throws only if the closure passed in throws
func retry<T>(_ times: Int, _ body: () throws -> T) rethrows -> T {
    for _ in 1..<times { if let r = try? body() { return r } }
    return try body()
}

do { let d = try fetch("https://x.com") }
catch NetworkError.badURL { /* handle */ }
catch { print(error) }
```
`try?` turns an error into `nil`; `try!` crashes on error. `Result<Success, Failure>` suits callbacks. Swift 6 adds **typed throws**: `throws(NetworkError)`.

### Re-use TableView cells
Creating a cell is expensive, so `UITableView` keeps a reuse queue and only creates enough cells to fill the screen.
```swift
tableView.register(PostCell.self, forCellReuseIdentifier: "PostCell")

func tableView(_ tv: UITableView, cellForRowAt ip: IndexPath) -> UITableViewCell {
    let cell = tv.dequeueReusableCell(withIdentifier: "PostCell", for: ip) as! PostCell
    cell.configure(with: posts[ip.row])
    return cell
}

// in PostCell
override func prepareForReuse() {
    super.prepareForReuse()
    imageView?.image = nil   // clear stale state, cancel image downloads
}
```

### main vs UIApplicationMain
- In a C or Objective-C app, `main.m` calls `UIApplicationMain(argc, argv, nil, NSStringFromClass(AppDelegate.class))`. That creates the `UIApplication` singleton and the app delegate, loads the storyboard, and starts the main **run loop**.
- In Swift, the **`@main`** attribute (formerly `@UIApplicationMain`) on the AppDelegate, or on a SwiftUI `App`, generates that entry point for you.
- Write your own `main.swift` only for special cases, such as a custom `UIApplication` subclass.

### Closures and GCD
- **Closures** are self-contained blocks of code that capture variables from their surroundings.
  - **Escaping** (`@escaping`): stored and called later (completion handlers). **Non-escaping** (the default): called before the function returns.
  - Capture lists: `[weak self]`, `[unowned self]`, `[x]`.
- **GCD**: the **main** queue (serial, for the UI), **global** queues (concurrent, with QoS: `.userInteractive`, `.userInitiated`, `.utility`, `.background`), and custom serial or concurrent queues.
  - `async` vs `sync` (calling `sync` on the queue you are already on deadlocks), `asyncAfter`, `DispatchGroup`, `DispatchSemaphore`, `DispatchWorkItem`, barriers.

```swift
DispatchQueue.global(qos: .userInitiated).async {
    let image = processImage()
    DispatchQueue.main.async { self.imageView.image = image }
}
```

### Operators
- Arithmetic `+ - * / %`; comparison `== != < >`; logical `&& || !`; ternary `a ? b : c`.
- **Nil-coalescing** `??`; **ranges** `...` and `..<`; identity `===`; overflow operators `&+ &-`.
- **Custom operators** and **operator overloading**:

```swift
struct Vector { var x, y: Double }
extension Vector {
    static func + (l: Vector, r: Vector) -> Vector { Vector(x: l.x + r.x, y: l.y + r.y) }
}
infix operator **: MultiplicationPrecedence
func ** (base: Double, exp: Double) -> Double { pow(base, exp) }
```

### Swift and Objective-C
| | Swift | Objective-C |
|---|---|---|
| Typing | Strong, type inference | Dynamic messaging, weaker typing |
| Nil safety | Optionals | Messages to `nil` silently do nothing |
| Value types | Structs, enums with associated values | Mostly classes |
| Syntax | Concise, modern | Verbose, header and implementation files |
| Dispatch | Static/vtable (faster) | Dynamic (`objc_msgSend`) |

How they work together: a **bridging header** exposes Objective-C to Swift; `@objc` and the generated `-Swift.h` header expose Swift to Objective-C; nullability annotations (`nonnull`, `nullable`) improve the imported Swift types.

### Struct vs Class
| Struct | Class |
|---|---|
| Value type (copied) | Reference type (shared) |
| No inheritance | Inheritance |
| Memberwise init for free | Initializers must be written |
| `mutating` needed to change self | Can change through any reference |
| Usually on the stack, no ARC overhead | Heap and ARC reference counting |
| No `deinit` | `deinit`, identity checks (`===`) |

Default to **structs** (Apple's guidance); use classes for identity, shared mutable state, inheritance, or Objective-C interop.

### Value semantics and reference semantics
- **Value semantics**: each variable has its own independent copy. Changing one does not affect another. Structs, enums, tuples; `Array`, `String` and `Dictionary` too.
- **Reference semantics**: variables point to the same instance.
- **Copy-on-write (COW)**: standard collections copy their storage only when it is mutated while shared, so copying them is cheap. You can build it yourself with `isKnownUniquelyReferenced(&ref)`.

```swift
var a = [1, 2]; var b = a; b.append(3)   // a == [1, 2]   (value)
class Box { var v = 1 }
let x = Box(); let y = x; y.v = 9        // x.v == 9      (reference)
```

### Swift higher-order functions
Functions that take or return other functions.
```swift
let nums = [1, 2, 3, 4, 5]
nums.map { $0 * 2 }                  // [2, 4, 6, 8, 10]
nums.filter { $0.isMultiple(of: 2) } // [2, 4]
nums.reduce(0, +)                    // 15
["1", "x", "3"].compactMap(Int.init) // [1, 3]   (drops nils)
[[1, 2], [3]].flatMap { $0 }         // [1, 2, 3]
nums.sorted(by: >)                   // [5, 4, 3, 2, 1]
nums.forEach { print($0) }
nums.contains { $0 > 4 }             // true
nums.first(where: { $0 > 2 })        // 3
```
Use `lazy` (`nums.lazy.map { }.filter { }`) to avoid building intermediate arrays on large sequences.

### Auto Layout in Swift
Describes position and size as **constraints** (linear equations), so the layout adapts to screen size, orientation and Dynamic Type.
```swift
view.addSubview(button)
button.translatesAutoresizingMaskIntoConstraints = false
NSLayoutConstraint.activate([
    button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    button.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor, constant: -20),
    button.widthAnchor.constraint(equalToConstant: 200),
    button.heightAnchor.constraint(equalToConstant: 44)
])
```
- **Intrinsic content size**, **content hugging** (resists growing) and **compression resistance** (resists shrinking).
- **Priorities** (1–1000) resolve conflicts; read "Unable to simultaneously satisfy constraints" logs to debug them.
- `UIStackView` cuts down the number of constraints; size classes handle adaptive layouts; SwiftUI replaces constraints with stacks and modifiers.

### Threads
- The **main thread** runs the UI and the run loop. **Every UIKit update must happen on the main thread** (`@MainActor` enforces this at compile time).
- Ways to do concurrent work, from low to high level: `Thread`/pthreads → **GCD** → `OperationQueue` → **Swift Concurrency** (tasks run on a cooperative thread pool, not one thread per task).
- **Problems**: race conditions, deadlocks, priority inversion, thread explosion.
- **Synchronisation**: serial queues, barrier blocks, `NSLock`, `os_unfair_lock`, `Mutex` (Swift 6), and **actors**, which isolate mutable state so only one task touches it at a time.
- **Thread Sanitizer** in Xcode finds data races at runtime.

```swift
actor Counter {
    private var value = 0
    func increment() -> Int { value += 1; return value }
}
let c = Counter()
let n = await c.increment()   // safe from any task
```
