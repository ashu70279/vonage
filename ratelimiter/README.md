# API Gateway Rate Limiter — Low-Level Design (Go)

An in-memory rate limiter for an API gateway with **pluggable algorithms**
(token bucket, sliding window), **per-client + per-endpoint** limits, and an
extension path to run **correctly across multiple gateway instances** using
Redis as shared state — without changing any calling code.

Language/runtime: **Go**. Concurrency via goroutines + `sync.Mutex`/`sync.Map`,
config via `context.Context`, interfaces satisfied implicitly (no explicit
`implements`), composition via struct embedding instead of inheritance.

---

## 1. Requirements Recap

- Support multiple algorithms (token bucket, sliding window, and future ones)
  interchangeably via a common Go `interface`.
- Limits are scoped per `(clientID, endpoint)` pair, each with its own config
  (limit, window, burst).
- Single-instance mode must work fully in-memory, zero external deps.
- Multi-instance mode must share limiter state via Redis so that N gateway
  replicas enforce **one global limit**, not N independent local limits.
- Adding a new algorithm or a new storage backend must not require touching
  existing code (Open/Closed) — in Go this means: define a new type that
  satisfies the interface, register it in a factory map, done.

---

## 2. Design Patterns Used (Go idiom)

| Pattern | Go realization | Why |
|---|---|---|
| **Strategy** | `Algorithm` interface implemented by `TokenBucket` and `SlidingWindow` structs | Algorithms are interchangeable behaviors selected at runtime per rule. A new algorithm = a new struct satisfying the interface, zero changes elsewhere. |
| **Repository / Port-Adapter** | `Store` interface implemented by `InMemoryStore` and `RedisStore` | Decouples algorithm logic from *where* counters live. Same algorithm code runs against a local `sync.Map` or Redis. |
| **Factory Function** | `NewAlgorithm(kind AlgorithmKind, store Store) (Algorithm, error)` | Centralizes construction so callers never type-switch on concrete algorithm structs. |
| **Facade** | `Limiter` struct exposing `Allow(ctx, clientID, endpoint string) (Decision, error)` | Single entry point hides rule lookup, algorithm selection, and store access from the HTTP layer. |
| **Registry** | `RuleRegistry` struct backed by `sync.RWMutex` + `map[string]Rule` | Resolves the effective `Rule` for a `(clientID, endpoint)` pair (endpoint default → global default fallback). |
| **Adapter** | `RedisStore` adapts `go-redis` `Eval`/`EvalSha` calls to the plain `Store` interface | The rest of the system never imports `go-redis` directly. |
| **Decorator (composition via embedding)** | `CachedRedisStore` embeds `*RedisStore` and adds a local negative-cache | Go has no class inheritance — embedding + method override on the outer struct is the idiomatic decorator. |
| **Functional Options** | `NewLimiter(opts ...Option)` | Idiomatic Go way to configure optional fields (fallback policy, clock, logger) instead of telescoping constructors. |
| **Dependency Injection via constructor params** | Every struct takes its dependencies (`Store`, `clock func() time.Time`) as constructor arguments, never constructs them internally | Matches Go best practice: accept interfaces, return structs; keeps everything mockable in table-driven tests. |
| **Middleware chaining** | `func RateLimitMiddleware(l *Limiter) func(http.Handler) http.Handler` | Standard Go `net/http` middleware signature — fits any router (chi, gin, stdlib) as a wrapped `http.Handler`. |

---

## 3. SOLID Principles Applied

- **Single Responsibility**
  - `Algorithm` implementations only compute allow/deny + next state.
  - `Store` implementations only persist/retrieve counters.
  - `RuleRegistry` only resolves configuration.
  - `Limiter` only orchestrates the above — no HTTP concerns, no storage detail.
- **Open/Closed**
  - New algorithm (e.g. leaky bucket) → new struct satisfying `Algorithm`, registered in the factory's `map[AlgorithmKind]func(Store) Algorithm`. No existing code edited.
  - New backend (e.g. DynamoDB) → new struct satisfying `Store`. `Algorithm` implementations and `Limiter` are untouched.
- **Liskov Substitution**
  - Any `Store` (in-memory or Redis) can replace another behind the interface; any `Algorithm` can replace another — callers depend only on the interface's contract (`Consume(ctx, key, rule, cost) (Decision, error)`).
- **Interface Segregation**
  - `Store` is kept to the minimum method set each algorithm actually needs. If it grows, split into `TokenBucketStore` and `SlidingWindowStore` narrow interfaces and let one concrete type satisfy both (Go interfaces are structural, so this costs nothing).
- **Dependency Inversion**
  - `Limiter` and each `Algorithm` depend on the `Store` **interface**, passed in via constructor — never a concrete `*InMemoryStore`/`*RedisStore` referenced directly, and never constructed with `New...Store()` inside a consumer.

---

## 4. Class Diagram (Single-Instance, In-Memory)

> Go has no classes — boxes below are `struct` types (fields) and
> `interface` types (method sets); arrows show interface satisfaction,
> composition (struct field/embedding), and usage.

```mermaid
classDiagram
    direction TB

    class Limiter {
        -ruleRegistry *RuleRegistry
        -algoFactory *AlgorithmFactory
        -store Store
        -clock func() time.Time
        +Allow(ctx context.Context, clientID string, endpoint string, cost int) (Decision, error)
    }

    class RuleRegistry {
        -mu sync.RWMutex
        -rulesByEndpoint map[string]Rule
        -defaultRule Rule
        +Resolve(clientID string, endpoint string) Rule
        +Register(endpoint string, rule Rule)
    }

    class Rule {
        <<struct, immutable>>
        +Algorithm AlgorithmKind
        +Limit int
        +Window time.Duration
        +Burst int
    }

    class AlgorithmKind {
        <<type string, iota-style consts>>
        TokenBucket
        SlidingWindow
    }

    class AlgorithmFactory {
        -registry map[AlgorithmKind]func(Store) Algorithm
        +New(kind AlgorithmKind, store Store) (Algorithm, error)
        +Register(kind AlgorithmKind, ctor func(Store) Algorithm)
    }

    class Algorithm {
        <<interface>>
        +Consume(ctx context.Context, key Key, rule Rule, cost int) (Decision, error)
    }

    class TokenBucket {
        -store BucketStore
        -clock func() time.Time
        +Consume(ctx, key, rule, cost) (Decision, error)
    }

    class SlidingWindow {
        -store WindowStore
        -clock func() time.Time
        +Consume(ctx, key, rule, cost) (Decision, error)
    }

    class BucketStore {
        <<interface>>
        +GetBucket(ctx context.Context, key string) (BucketState, error)
        +SaveBucket(ctx context.Context, key string, state BucketState, ttl time.Duration) error
    }

    class WindowStore {
        <<interface>>
        +RecordHit(ctx context.Context, key string, ts time.Time, window time.Duration) (int, error)
    }

    class Store {
        <<interface, embeds BucketStore + WindowStore>>
    }

    class InMemoryStore {
        -mu sync.Mutex
        -buckets map[string]BucketState
        -hitLog map[string][]time.Time
        +GetBucket(ctx, key) (BucketState, error)
        +SaveBucket(ctx, key, state, ttl) error
        +RecordHit(ctx, key, ts, window) (int, error)
    }

    class Key {
        <<struct, value type>>
        +ClientID string
        +Endpoint string
        +String() string
    }

    class BucketState {
        <<struct, value type>>
        +Tokens float64
        +LastRefillAt time.Time
    }

    class Decision {
        <<struct, value type>>
        +Allowed bool
        +Remaining int
        +ResetAt time.Time
    }

    class RateLimitMiddleware {
        <<func returns func(http.Handler) http.Handler>>
        -limiter *Limiter
        +Handle(next http.Handler) http.Handler
    }

    RateLimitMiddleware --> Limiter : calls Allow
    Limiter --> RuleRegistry : field
    Limiter --> AlgorithmFactory : field
    Limiter --> Store : field, interface dep
    AlgorithmFactory --> Algorithm : constructs
    Algorithm <|.. TokenBucket : satisfies
    Algorithm <|.. SlidingWindow : satisfies
    TokenBucket --> BucketStore : field, interface dep
    SlidingWindow --> WindowStore : field, interface dep
    Store --|> BucketStore : embeds
    Store --|> WindowStore : embeds
    Store <|.. InMemoryStore : satisfies
    RuleRegistry --> Rule : returns
    Rule --> AlgorithmKind : field
    TokenBucket --> BucketState : reads/writes
    Limiter --> Key : builds
    Limiter --> Decision : returns
```

**Read this diagram as Strategy (`Algorithm` interface) + Repository
(`Store` interface) composed inside a Facade (`Limiter` struct)**, with the
`AlgorithmFactory` deciding *which* strategy to construct and the
`RuleRegistry` deciding *which* `Rule` applies to a given `(clientID, endpoint)`.

`TokenBucket` and `SlidingWindow` are **decoupled from each other** — each
depends only on the narrow interface it needs (`BucketStore` /
`WindowStore`), not on the combined `Store`. `Store` exists only as the
interface a concrete backend (`InMemoryStore`, `RedisStore`) satisfies by
implementing both method sets; `Limiter` wires the right slice of it into
each algorithm at construction time.

---

## 5. Store Interface — Interface Segregation Note

Token bucket needs simple get/save-state semantics; sliding window needs
append-and-count semantics (a log of hit timestamps, pruned by window). These
are unrelated concerns, so instead of one fat interface both algorithms
depend on (which would couple `TokenBucket` and `SlidingWindow` to each
other's storage needs), each gets its own narrow interface:

```go
// TokenBucket depends on this ONLY. It never sees RecordHit.
type BucketStore interface {
	GetBucket(ctx context.Context, key string) (BucketState, error)
	SaveBucket(ctx context.Context, key string, state BucketState, ttl time.Duration) error
}

// SlidingWindow depends on this ONLY. It never sees GetBucket/SaveBucket.
type WindowStore interface {
	RecordHit(ctx context.Context, key string, ts time.Time, window time.Duration) (int, error)
}

// Store is what a concrete backend (InMemoryStore, RedisStore) implements —
// it satisfies both narrow interfaces structurally, no explicit "implements" needed.
type Store interface {
	BucketStore
	WindowStore
}
```

`NewTokenBucket(store BucketStore)` and `NewSlidingWindow(store WindowStore)`
each accept only the slice of `Store` they need — the two algorithms compile
and test independently of each other, and adding a third algorithm never
touches these interfaces. This is ISP applied directly, and it's free in Go
because interface satisfaction is structural.

---

## 6. Extending to Multi-Instance (Redis-Backed)

### Problem with naive in-memory scaling

If the gateway runs behind a load balancer with N replicas, each replica's
`InMemoryStore` (a `map` guarded by `sync.Mutex`, scoped to that process) only
sees its own slice of traffic — a client hitting 3 different instances
effectively gets `limit × 3`. Correctness requires a **single shared
counter**, and the read-modify-write of that counter must be **atomic**
across concurrent requests from all instances — a distributed race condition
otherwise, not just an in-process one, so `sync.Mutex` alone can't fix it.

### Solution

Add a second `Store` implementation — `RedisStore` — that performs the
read-modify-write as a single atomic **Lua script** executed via
`redis.Client.EvalSha(ctx, ...)` (from `github.com/redis/go-redis/v9`), so
there is no window where two instances both read stale state and both decide
"allowed." Nothing above the `Store` interface changes: same `Algorithm`
structs, same `Limiter`, same middleware — this is the Open/Closed principle
and the Strategy/Repository patterns paying off directly.

```mermaid
classDiagram
    direction TB

    class Store {
        <<interface>>
        +GetBucket(ctx context.Context, key string) (BucketState, error)
        +SaveBucket(ctx context.Context, key string, state BucketState, ttl time.Duration) error
        +RecordHit(ctx context.Context, key string, ts time.Time, window time.Duration) (int, error)
    }

    class InMemoryStore {
        -mu sync.Mutex
        -buckets map[string]BucketState
        +GetBucket(ctx, key) (BucketState, error)
        +SaveBucket(ctx, key, state, ttl) error
        +RecordHit(ctx, key, ts, window) (int, error)
    }

    class RedisStore {
        -client *redis.Client
        -tokenBucketSHA string
        -slidingWindowSHA string
        +GetBucket(ctx, key) (BucketState, error)
        +SaveBucket(ctx, key, state, ttl) error
        +RecordHit(ctx, key, ts, window) (int, error)
        -loadScripts(ctx context.Context) error
    }

    class NewRedisClient {
        <<factory func>>
        +NewRedisClient(cfg RedisConfig) *redis.Client
    }

    class CachedRedisStore {
        -RedisStore
        -localNegCache *ristretto.Cache
        +GetBucket(ctx, key) (BucketState, error)
        +SaveBucket(ctx, key, state, ttl) error
        +RecordHit(ctx, key, ts, window) (int, error)
    }

    class NewStore {
        <<factory func>>
        +NewStore(mode DeploymentMode, cfg RedisConfig) (Store, error)
    }

    class DeploymentMode {
        <<type string, consts>>
        SingleInstance
        MultiInstance
    }

    Store <|.. InMemoryStore : satisfies
    Store <|.. RedisStore : satisfies
    Store <|.. CachedRedisStore : satisfies
    CachedRedisStore --> RedisStore : embeds struct
    RedisStore --> NewRedisClient : uses
    NewStore --> Store : returns
    NewStore --> DeploymentMode : reads
```

### Additional patterns introduced at this stage

| Pattern | Go realization | Why |
|---|---|---|
| **Decorator via struct embedding** | `CachedRedisStore` embeds `RedisStore` (not `*RedisStore` pointer-only — embed by value or pointer per lifecycle needs) and overrides `GetBucket`/`RecordHit` to check a local `ristretto` cache first | Go has no inheritance; embedding + method override on the outer type is the idiomatic decorator equivalent. Falls through to the embedded `RedisStore` method when not cached. |
| **Factory function** | `NewStore(mode DeploymentMode, cfg RedisConfig) (Store, error)` | Picks `InMemoryStore` vs `RedisStore` (optionally wrapped in `CachedRedisStore`) based on `DeploymentMode` from validated config, so the rest of the app never branches on deployment topology. |
| **Adapter** | `RedisStore` | Adapts `go-redis`'s `EvalSha`/script-loading model to the plain `Store` interface — callers are unaware Redis is even involved. |

### Atomicity mechanism (why it's actually correct across instances)

- **Token bucket**: one Lua script does refill-calculation + consume in a
  single Redis call — `EVAL`/`EVALSHA` runs atomically on the Redis server,
  so concurrent requests from different gateway instances (each a separate Go
  process/pod) serialize through Redis itself, not through any in-process
  `sync.Mutex`.
- **Sliding window**: implemented as a Redis **sorted set** per
  `(clientID, endpoint)` key — `ZADD` the current timestamp, `ZREMRANGEBYSCORE`
  to prune entries older than the window, `ZCARD` to count, all inside one
  Lua script so prune+count+add is one atomic unit.
- **Key TTL**: every Redis key gets a TTL slightly larger than its window, so
  idle clients don't leak memory in Redis.
- **Failure mode**: if Redis is unreachable, `RedisStore` methods return a
  wrapped `error` (via `fmt.Errorf("redis store: %w", err)`), and `Limiter.Allow`
  applies a configured fallback policy (fail-open vs fail-closed, set via a
  functional option `WithFallbackPolicy(...)`) — never a silent panic, and
  never swallowed.

---

## 7. Config Flow

```mermaid
classDiagram
    class RedisConfig {
        <<struct, immutable>>
        +Host string
        +Port int
        +TLS bool
    }
    class EnvConfig {
        <<loaded once at startup via envconfig/viper + validation>>
        +RateLimitMode DeploymentMode
        +RedisHost string
        +RedisPort int
    }
    EnvConfig --> RedisConfig : builds
    EnvConfig --> DeploymentMode : validates
```

Environment variables are parsed and validated **once at process startup**
(e.g. via `envconfig`, `viper`, or a hand-rolled `LoadConfig() (Config, error)`
in `internal/config`), producing an immutable `Config` struct. `NewStore` and
`NewLimiter` receive this already-validated config — no `os.Getenv` calls
scattered through the rate limiter package.

---

## 8. Package Layout (idiomatic Go module structure)

```
ratelimiter/
  limiter.go              // Limiter (Facade), NewLimiter, functional Options
  rule.go                 // Rule, RuleRegistry
  key.go                  // Key, BucketState, Decision value types
  algorithm/
    algorithm.go          // Algorithm interface, AlgorithmKind, AlgorithmFactory
    token_bucket.go        // TokenBucket struct
    sliding_window.go      // SlidingWindow struct
  store/
    store.go              // Store interface (and narrower Token/SlidingWindow store interfaces)
    memory_store.go        // InMemoryStore
    redis_store.go         // RedisStore
    cached_redis_store.go  // CachedRedisStore (decorator via embedding)
    factory.go             // NewStore
    scripts/
      token_bucket.lua
      sliding_window.lua
  middleware/
    http_middleware.go     // RateLimitMiddleware(l *Limiter) func(http.Handler) http.Handler
  internal/
    config/
      config.go            // Config, LoadConfig() — validated once at startup
```

- Every dependency (`Store`, `clock func() time.Time`) is passed in via
  constructor functions (`NewLimiter(store, opts...)`), never constructed
  internally — this is what makes every type trivially mockable in Go
  table-driven tests (`_test.go` files colocated per package, per standard Go
  convention).
- Interfaces (`Algorithm`, `Store`) are defined **where they're consumed**
  (`algorithm` and `store` packages) rather than centrally, per Go's
  "accept interfaces, return structs" convention — this keeps the packages
  loosely coupled and avoids import cycles.
