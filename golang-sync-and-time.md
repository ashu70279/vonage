# Go — `sync` and `time` Package — Everything You Need to Know

---

## Part 1: `sync` Package

The `sync` package provides **synchronization primitives** for safe concurrent access to shared data.

---

### 1. `sync.Mutex` — Mutual Exclusion Lock

Prevents multiple goroutines from accessing the same resource at the same time.

```go
import "sync"

var (
    counter int
    mu      sync.Mutex
)

func increment() {
    mu.Lock()
    defer mu.Unlock()   // ← always use defer — ensures unlock even on panic
    counter++
}
```

**Rules:**
- `Lock()` — blocks until the mutex is available
- `Unlock()` — releases the lock
- Always use `defer mu.Unlock()` right after `mu.Lock()`
- Never copy a Mutex after first use

**Deadlock trap:**
```go
// ❌ Deadlock — locking twice
mu.Lock()
mu.Lock()   // blocks forever — same goroutine can't lock twice!
```

---

### 2. `sync.RWMutex` — Read-Write Mutex

Multiple readers can read at the same time, but only one writer at a time.

```go
var (
    cache map[string]string
    mu    sync.RWMutex
)

// Read — multiple goroutines can do this simultaneously
func get(key string) string {
    mu.RLock()
    defer mu.RUnlock()
    return cache[key]
}

// Write — exclusive access
func set(key, value string) {
    mu.Lock()
    defer mu.Unlock()
    cache[key] = value
}
```

**When to use RWMutex vs Mutex:**
| | `sync.Mutex` | `sync.RWMutex` |
|-|-------------|----------------|
| Multiple readers at once | ❌ One at a time | ✅ Concurrent reads |
| Write performance | Same | Same (exclusive) |
| Use when | Write-heavy | Read-heavy (caches, config) |

---

### 3. `sync.WaitGroup` — Wait for Goroutines to Finish

#### How It Works — Counter Principle

```
wg.Add(1)  → counter = 1
wg.Add(1)  → counter = 2
wg.Add(1)  → counter = 3

wg.Wait()  → BLOCKS until counter = 0

wg.Done()  → counter = 2  (goroutine 1 finished)
wg.Done()  → counter = 1  (goroutine 2 finished)
wg.Done()  → counter = 0  (goroutine 3 finished)
              UNBLOCKS wg.Wait() ✅
```

Only 3 things:
- `wg.Add(n)` — **increase** counter by n (call BEFORE goroutine starts)
- `wg.Done()` — **decrease** counter by 1 (call inside goroutine when done)
- `wg.Wait()` — **block** until counter reaches 0

```go
var wg sync.WaitGroup

for i := 0; i < 5; i++ {
    wg.Add(1)             // increment counter BEFORE starting goroutine
    go func(id int) {
        defer wg.Done()   // decrement counter when goroutine finishes
        fmt.Printf("Worker %d done\n", id)
    }(i)
}

wg.Wait()   // blocks until counter reaches 0
fmt.Println("All workers done")
```

---

#### ✅ Rule 1: Always Pass WaitGroup by Pointer

```go
// ❌ WRONG — passing by value creates a COPY
// goroutine operates on a different WaitGroup than the caller!
func worker(wg sync.WaitGroup) {
    defer wg.Done()   // decrements a COPY — original wg never decremented
}

// ✅ CORRECT — pass pointer so goroutine and caller share the same WaitGroup
func worker(wg *sync.WaitGroup) {
    defer wg.Done()   // decrements the original ✅
}

// Usage
var wg sync.WaitGroup
wg.Add(1)
go worker(&wg)   // pass address
wg.Wait()
```

---

#### ✅ Rule 2: Always Use `defer wg.Done()` at the Top

```go
// ❌ WRONG — Done() at bottom can be missed on panic or early return
func worker(wg *sync.WaitGroup) {
    data, err := fetchData()
    if err != nil {
        return   // ← wg.Done() never called → wg.Wait() blocks forever!
    }
    process(data)
    wg.Done()
}

// ✅ CORRECT — defer guarantees Done() is always called, even on panic/return
func worker(wg *sync.WaitGroup) {
    defer wg.Done()   // ← first line, guaranteed to run no matter what

    data, err := fetchData()
    if err != nil {
        return   // Done() still called via defer ✅
    }
    process(data)
}
```

---

#### Complete Safe Pattern

```go
func main() {
    var wg sync.WaitGroup

    for i := 0; i < 5; i++ {
        wg.Add(1)                 // ← BEFORE goroutine
        go func(id int, wg *sync.WaitGroup) {
            defer wg.Done()       // ← FIRST line, pointer receiver
            fmt.Printf("Worker %d done\n", id)
        }(i, &wg)                 // ← pass &wg (pointer)
    }

    wg.Wait()
    fmt.Println("All workers done")
}
```

---

**Common Mistakes:**

```go
// ❌ WRONG 1 — Add inside goroutine (race condition)
for i := 0; i < 5; i++ {
    go func() {
        wg.Add(1)       // too late! Wait() may have already returned
        defer wg.Done()
    }()
}

// ❌ WRONG 2 — forgetting Done() causes Wait() to block forever
go func() {
    wg.Add(1)
    // forgot defer wg.Done()!
}()
wg.Wait()  // blocks forever

// ❌ WRONG 3 — passing WaitGroup by value (copy — Done never reaches original)
go worker(wg)     // copy!
// ✅ pass by pointer
go worker(&wg)
```

---

### 4. `sync.Once` — Run Something Exactly Once

Guarantees a function runs only once, even with concurrent calls. Perfect for **lazy initialization**.

```go
var (
    instance *Database
    once     sync.Once
)

func GetDB() *Database {
    once.Do(func() {
        instance = &Database{} // runs only once
        instance.Connect()
    })
    return instance
}

// Safe to call from many goroutines — only one will init
go GetDB()
go GetDB()
go GetDB()
// instance initialized exactly once ✅
```

**Use cases:**
- Singleton pattern
- One-time configuration loading
- One-time connection setup

---

### Can `sync.Once` Be Reset?

**`sync.Once` has no `Reset()` method** — it is intentionally designed to fire exactly once for the lifetime of that variable.

```go
// Internally: once a uint32 flag is set to 1, it never goes back to 0
// There is NO once.Reset() in Go's stdlib
```

---

#### Workaround 1: Replace the Entire `sync.Once` Variable

```go
var (
    instance *Database
    once     sync.Once
    mu       sync.Mutex
)

func GetDB() *Database {
    once.Do(func() {
        instance = &Database{}
        instance.Connect()
    })
    return instance
}

// Reset — allows once.Do to fire again
func ResetDB() {
    mu.Lock()
    defer mu.Unlock()

    instance = nil
    once = sync.Once{}   // ← replace with fresh zero-value sync.Once
}

// Now:
GetDB()    // initializes
ResetDB()  // resets
GetDB()    // initializes again ✅
```

> Always protect the reset with a `sync.Mutex` — goroutines calling `GetDB()` during reset cause a race condition.

---

#### Workaround 2: `sync.Mutex` + Bool Flag (Most Practical)

If you need repeatable "initialize once, then reset" behavior:

```go
type DBManager struct {
    instance    *Database
    mu          sync.Mutex
    initialized bool
}

func (d *DBManager) Get() *Database {
    d.mu.Lock()
    defer d.mu.Unlock()
    if !d.initialized {
        d.instance = &Database{}
        d.instance.Connect()
        d.initialized = true
    }
    return d.instance
}

func (d *DBManager) Reset() {
    d.mu.Lock()
    defer d.mu.Unlock()
    d.instance.Close()
    d.instance = nil
    d.initialized = false   // allows re-initialization ✅
}
```

---

#### When to Use Which

| Scenario | Solution |
|----------|---------|
| True singleton, never reset | `sync.Once` — simplest, safest |
| Need to reset (e.g., DB reconnect on failure) | `Mutex + bool` flag |
| Simple single-goroutine reset | Replace `once = sync.Once{}` |

> **Rule:** Reserve `sync.Once` for true one-time-forever initialization (config load, logger setup). Use `Mutex + bool` when reset is needed.

---

### 5. `sync.Map` — Concurrent-Safe Map

Go's built-in `map` is **NOT safe** for concurrent use. `sync.Map` is:

```go
var m sync.Map

// Store
m.Store("key", "value")

// Load
val, ok := m.Load("key")
if ok {
    fmt.Println(val.(string))
}

// LoadOrStore — store if not exists, return existing if already there
actual, loaded := m.LoadOrStore("key", "new-value")
// loaded = true  → key already existed, actual = existing value
// loaded = false → key was stored, actual = new-value

// Delete
m.Delete("key")

// Range — iterate over all keys
m.Range(func(key, value interface{}) bool {
    fmt.Println(key, value)
    return true  // return false to stop iteration
})
```

**`sync.Map` vs `map + RWMutex`:**
| | `sync.Map` | `map + RWMutex` |
|-|-----------|----------------|
| Read performance | ✅ Faster (lock-free reads for stable keys) | Good |
| Write performance | Slower | Good |
| Best for | Read-heavy, mostly stable keys | General purpose |
| Type safety | ❌ `interface{}` | ✅ typed |

**Prefer `map + RWMutex` for most cases** — `sync.Map` only shines for very read-heavy scenarios with rare writes.

---

### 6. `sync.Pool` — Reuse Objects, Reduce GC Pressure

Temporarily stores objects for reuse instead of allocating new ones each time:

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return &bytes.Buffer{}
    },
}

func processRequest(data string) string {
    buf := bufPool.Get().(*bytes.Buffer)  // get from pool (or create new)
    buf.Reset()                            // clear before use!
    defer bufPool.Put(buf)                 // return to pool when done

    buf.WriteString(data)
    buf.WriteString(" processed")
    return buf.String()
}
```

**Key points:**
- Objects in pool may be **garbage collected** at any time (between GC cycles)
- Always `Reset()` objects before using them — they may be dirty from previous use
- Great for `bytes.Buffer`, JSON encoders, large structs created frequently

---

### Real-Life `sync.Pool` Examples

---

#### Example 1: HTTP Handler — JSON Response Builder

Every request builds a JSON response. Without pool → thousands of `bytes.Buffer` allocations per second → GC pressure.

```go
var jsonBufPool = sync.Pool{
    New: func() interface{} {
        return bytes.NewBuffer(make([]byte, 0, 1024))  // pre-allocate 1KB
    },
}

func userHandler(w http.ResponseWriter, r *http.Request) {
    // Get buffer from pool instead of allocating
    buf := jsonBufPool.Get().(*bytes.Buffer)
    buf.Reset()                  // clear any leftover data from previous use
    defer jsonBufPool.Put(buf)   // return to pool when handler exits

    user := User{ID: 1, Name: "Alice"}
    json.NewEncoder(buf).Encode(user)

    w.Header().Set("Content-Type", "application/json")
    w.Write(buf.Bytes())
}

// Without pool: each request → new(bytes.Buffer) → GC cleans up
// With pool:    each request → reuse existing buffer → near-zero allocations
```

---

#### Example 2: Log Entry Formatter

A high-throughput service logging millions of entries per second. Each log line builds a formatted string.

```go
type LogEntry struct {
    Builder strings.Builder
}

var logEntryPool = sync.Pool{
    New: func() interface{} {
        return &LogEntry{}
    },
}

func formatLog(level, message string, fields map[string]string) string {
    entry := logEntryPool.Get().(*LogEntry)
    entry.Builder.Reset()           // clear previous log content
    defer logEntryPool.Put(entry)   // return to pool

    entry.Builder.WriteString(level)
    entry.Builder.WriteString(" ")
    entry.Builder.WriteString(message)
    for k, v := range fields {
        entry.Builder.WriteString(" ")
        entry.Builder.WriteString(k)
        entry.Builder.WriteString("=")
        entry.Builder.WriteString(v)
    }
    return entry.Builder.String()
}

// Called 1M times/sec → without pool → 1M allocations/sec
// With pool → reuses ~goroutine-count objects repeatedly
```

---

#### Example 3: Database Row Scanner

Scanning DB results creates temporary structs. For high-read APIs, this adds up fast.

```go
type ScanBuffer struct {
    ID    int
    Name  string
    Email string
}

var scanPool = sync.Pool{
    New: func() interface{} {
        return &ScanBuffer{}
    },
}

func scanUsers(rows *sql.Rows) ([]User, error) {
    var users []User

    for rows.Next() {
        buf := scanPool.Get().(*ScanBuffer)

        // Scan into reused buffer
        if err := rows.Scan(&buf.ID, &buf.Name, &buf.Email); err != nil {
            scanPool.Put(buf)
            return nil, err
        }

        // Copy to permanent struct
        users = append(users, User{
            ID:    buf.ID,
            Name:  buf.Name,
            Email: buf.Email,
        })

        scanPool.Put(buf)  // return immediately — don't defer (loop reuse)
    }
    return users, nil
}
```

---

#### Without Pool vs With Pool — Memory Impact

```
Scenario: HTTP API, 10,000 requests/second, each allocates a 512-byte buffer

Without sync.Pool:
  10,000 req/s × 512 bytes = 5 MB/s of new allocations
  GC must collect 5 MB/s → frequent GC cycles → latency spikes

With sync.Pool:
  Same 10,000 req/s → reuse ~100-500 buffers (one per goroutine approximately)
  Allocations: near zero → GC has almost nothing to collect → smooth latency

Real impact: Cloudflare, Uber, and Go standard library (net/http) use
             sync.Pool extensively for exactly this reason.
```

---

#### When NOT to Use `sync.Pool`

```go
// ❌ Don't use if objects hold important state you need to keep
// Pool objects can be GC'd at any time — don't store long-lived data in them

// ❌ Don't store pointers to pooled objects beyond the current goroutine's work
buf := pool.Get().(*bytes.Buffer)
go func() {
    use(buf)         // ← buf may be returned to pool before this goroutine runs!
}()
pool.Put(buf)        // race condition!

// ✅ Use only within a single goroutine's request/operation scope
buf := pool.Get().(*bytes.Buffer)
defer pool.Put(buf)  // returned only when THIS goroutine is done
```

---

### `sync.Pool` — Deep Dive: Internals, Mechanics & Real Use Cases

---

#### How Many Items Can You Put Into the Pool?

**There is no limit.** `sync.Pool` has no fixed capacity — you can `Put()` as many objects as you want. The Go runtime manages capacity automatically, organized **per-P (processor/CPU core)**:

```
sync.Pool Internal Structure
─────────────────────────────────────────────────────────────
                        sync.Pool
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
    P0 local pool     P1 local pool     P2 local pool
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │ hot slot    │   │ hot slot    │   │ hot slot    │
    │ (1 object)  │   │ (1 object)  │   │ (1 object)  │
    ├─────────────┤   ├─────────────┤   ├─────────────┤
    │ victim cache│   │ victim cache│   │ victim cache│
    │ (N objects) │   │ (N objects) │   │ (N objects) │
    └─────────────┘   └─────────────┘   └─────────────┘
          │
          ▼
    GC cycle → victim cache cleared → objects collected
─────────────────────────────────────────────────────────────
```

- Each CPU core (P) has **one "hot" slot** + a **victim cache** (objects from previous GC cycle)
- If you `Put()` 10,000 objects, the runtime keeps what it can — the rest are **eligible for GC**
- **You cannot set a max size** — it is intentionally unbounded and GC-managed

---

#### How to Put and Get — Can You Get by Name?

**No, you cannot get by name.** `sync.Pool` is a **typed-but-unnamed** pool — it stores one type of object and returns *any available* object. It is not a key-value store.

```go
// ✅ How to PUT — no name, no key
pool.Put(obj)

// ✅ How to GET — returns interface{}, type-assert to your type
obj := pool.Get()                      // returns interface{}
obj := pool.Get().(*bytes.Buffer)      // type-assert to concrete type
```

**One pool = one type of object.** For different types, create separate pool variables:

```go
// ✅ The "name" is which pool variable you call .Get() on
var bufPool  = sync.Pool{New: func() interface{} { return &bytes.Buffer{} }}
var logPool  = sync.Pool{New: func() interface{} { return &LogEntry{} }}
var scanPool = sync.Pool{New: func() interface{} { return &ScanBuffer{} }}

buf  := bufPool.Get().(*bytes.Buffer)   // get a buffer
log  := logPool.Get().(*LogEntry)       // get a log entry
scan := scanPool.Get().(*ScanBuffer)    // get a scan buffer
```

---

#### Get() Internal Decision Flow

```
pool.Get() called
        │
        ▼
Check THIS goroutine's P local hot slot
        │
   found? ──YES──► return it ✅
        │
       NO
        ▼
Check THIS P's victim cache
        │
   found? ──YES──► return it ✅
        │
       NO
        ▼
Steal from another P's pool
        │
   found? ──YES──► return it ✅
        │
       NO
        ▼
Pool completely empty
        │
   New defined? ──YES──► call New() → create fresh object ✅
        │
       NO
        ▼
   return nil  ← you must handle this case!
```

```go
// If you define New — auto-creates when pool is empty ✅
var pool = sync.Pool{
    New: func() interface{} {
        return &bytes.Buffer{}   // called automatically when pool is empty
    },
}
obj := pool.Get().(*bytes.Buffer)   // never nil

// If you do NOT define New — returns nil when pool is empty ⚠️
var pool = sync.Pool{}
obj := pool.Get()
if obj == nil {
    obj = &bytes.Buffer{}   // you must create manually
}
buf := obj.(*bytes.Buffer)
```

---

#### 10K Parallel API Hits — Accurate sync.Pool Behavior

> ⚠️ **Common Misconception:** "sync.Pool means only 8 allocations for 10,000 requests." This is **wrong** for I/O-heavy workloads like DB scanning.

**The critical constraint:** a goroutine holds the buffer **across I/O** (network call to DB, row iteration). During that wait, a context switch can happen — the pool is empty for the next goroutine.

```
10,000 requests arrive simultaneously
              │
              ▼
Go scheduler: runs GOMAXPROCS goroutines at a time (e.g. 8 on 8-core machine)
              │
              ▼
┌──────────────────────────────────────────────────────────────────────┐
│  t=0ms: 8 goroutines scheduled                                       │
│    → pool.Get() × 8 → pool empty → New() × 8 → 8 buffers created    │
│    → ALL 8 goroutines now BLOCKED on DB I/O (still holding buffers!) │
│    → Pool is EMPTY — no buffer has been Put() back yet               │
├──────────────────────────────────────────────────────────────────────┤
│  t=0.5ms: context switch → next 8 goroutines scheduled               │
│    → pool.Get() × 8 → pool EMPTY → New() × 8 → NEW ALLOCATIONS ❌   │
│    → these goroutines also block on DB I/O (holding their buffers)   │
├──────────────────────────────────────────────────────────────────────┤
│  t=1ms: original 8 goroutines resume, finish scanning                │
│    → pool.Put() × 8 → 8 buffers returned to pool                    │
│    → NEXT batch of goroutines can now REUSE them ✅                  │
├──────────────────────────────────────────────────────────────────────┤
│  t=Nms: steady state under sustained load                            │
│    → peak concurrent goroutines holding buffers = actual allocations │
│    → reuse happens when a goroutine finishes before the next arrives  │
└──────────────────────────────────────────────────────────────────────┘
              │
              ▼
Total allocations ≈ max(concurrent goroutines holding buffer at the same time)
NOT a fixed small number like 8!
```

**Real allocation count depends on:**
```
If each goroutine holds buffer for ~10ms and 1000 requests/ms arrive:
  → ~10,000 goroutines holding buffers simultaneously
  → ~10,000 allocations at peak

If each goroutine holds buffer for ~0.1ms and 10 requests/ms arrive:
  → ~1 goroutine holding buffer at a time
  → ~1-2 allocations total (true reuse!)
```

**Additional caveat — GC clears the pool:**
```
Sustained load:  pool fills → GC fires → pool WIPED → next burst re-allocates
Bursty traffic:  burst → 10,000 allocs → GC → pool cleared → next burst = 10,000 allocs again
                 ↑ no reuse benefit at all for bursty patterns
```

**What sync.Pool actually saves (I/O workloads):**

| Without Pool | With Pool |
|---|---|
| 10,000 allocs → 10,000 GC objects | 10,000 allocs at peak... |
| All become garbage immediately | ...but reused across GC cycles under sustained load |
| GC collects all 10,000 | Reduced GC **pressure over time**, not fewer total allocs |

**Sequence showing context-switch impact:**

```
Request 1 ──► Get() → pool empty → New() → Buffer#1 (HELD, doing DB I/O)
Request 2 ──► Get() → pool empty → New() → Buffer#2 (HELD, doing DB I/O)
              ↑ context switch, R1 and R2 haven't Put() yet
Request 3 ──► Get() → pool EMPTY → New() → Buffer#3 ← NEW ALLOC (not reuse!)
Request 1 ──► finishes I/O → Put(Buffer#1) → back in pool
Request 4 ──► Get() → Buffer#1 REUSED ✅ (only if R1 finished before R4 started)
```

---

### Reset vs New Object Creation in sync.Pool

When a pooled object is retrieved via `Get()`, it must be reset before use to avoid stale data from the previous request. There are two ways to do this, and the choice matters.

#### Option 1: Full Struct Assignment (Preferred)

```go
ctx := reqCtxPool.Get().(*RequestContext)
*ctx = RequestContext{}   // single memset of entire struct ✅
ctx.StartTime = time.Now()
defer reqCtxPool.Put(ctx)
```

- Compiler generates a single **`memset`** on already-allocated heap memory
- No heap allocator involvement, no GC re-registration
- Impossible to forget to reset a newly added field
- Cost: writing `sizeof(RequestContext)` bytes → ~2–5 ns for a 200-byte struct

#### Option 2: Explicit `Reset()` Method

```go
func (r *RequestContext) Reset() {
    r.ClientID = ""
    r.Tier = ""
    r.TokensUsed = 0
    r.RouteKey = ""
    r.StartTime = time.Time{}
    r.Metadata = [8]string{}
}
```

- Selective — can skip fields that are always overwritten
- ⚠️ **Maintenance trap**: add a new field, forget to update `Reset()` → **stale data bug**
- Old `ClientID` from request 500 leaks into request 501 — a serious security issue in a gateway

**Speed comparison:**

| Operation | What happens | Cost |
|---|---|---|
| `*ctx = RequestContext{}` | Single `memset`, compiler-vectorized | ~2–5 ns |
| `Reset()` with individual assignments | Multiple separate writes | ~3–8 ns |
| `New()` (heap alloc) | Allocator + GC registration | ~30–100 ns |
| `New()` under GC pressure | Allocator + GC pauses | ~100–500 ns |

> Reset is **10–50× cheaper** than a new allocation — this is exactly why `sync.Pool` exists.

---

### Fixed Array vs Slice Fields in Pooled Structs

The field type inside a pooled struct determines whether full struct reset (`*ctx = T{}`) is safe.

#### `[8]string` — Fixed Array (Pool-safe ✅)

```go
Metadata   [8]string   // string headers embedded IN the struct
```

```
RequestContext (on heap, owned by pool):
┌──────────────────────────────────────────┐
│ ClientID  [ptr|len]                      │
│ Tier      [ptr|len]                      │
│ Metadata  [ptr|len]×8  ← embedded inline │
└──────────────────────────────────────────┘
```

`*ctx = RequestContext{}` zeroes all headers in-place. One allocation per pool object, ever.

#### `[]string` — Dynamic Slice (Pool-unsafe with full reset ❌)

```go
Metadata   []string   // slice header: [ptr | len | cap]
```

```
RequestContext (on heap):
┌──────────────────────────────────────────┐
│ Metadata  [ptr | len | cap]              │
└──────────────────────────────────────────┘
          │
          ▼  SEPARATE heap allocation (NOT managed by pool)
    ┌──────────────────────────────────────┐
    │ backing array: [ptr|len][ptr|len]... │
    └──────────────────────────────────────┘
```

`*ctx = RequestContext{}` **zeroes the slice header → abandons the backing array** → GC collects it → next `append` allocates a new one. You've defeated the pool for this field.

**Correct reset for slices:**
```go
// DON'T — abandons backing array, causes re-allocation on next append
*ctx = RequestContext{}

// DO — keeps backing array, resets only length
r.Metadata = r.Metadata[:0]
```

This means with slice fields you **must** use an explicit `Reset()` method:

```go
func (r *RequestContext) Reset() {
    r.ClientID = ""
    r.Tier = ""
    r.TokensUsed = 0
    r.RouteKey = ""
    r.StartTime = time.Time{}
    r.Metadata = r.Metadata[:0]   // ← keep backing array!
}
```

**Summary — which reset approach to use:**

| Field Type | `*ctx = T{}` | `Reset()` with `[:0]` |
|---|---|---|
| `[N]string` / fixed array | ✅ safe, embedded in struct | ✅ also works |
| `[]string` / slice | ❌ abandons backing array → GC + realloc | ✅ required |
| `string`, `int`, `time.Time` | ✅ zeroed in-place | ✅ same |

> **This is exactly why the gateway example uses `[8]string`** — when the max size is known, a fixed array avoids the slice reuse problem entirely and makes full struct reset safe.

---

### Real Production Use Cases for `sync.Pool`

These are situations where `sync.Pool` is the right tool — infrastructure/platform-level code where you are building the layer that libraries sit on.

---

#### Use Case 1: Internal RPC / Protocol Serializer

You're writing an internal SDK for a custom binary protocol used fleet-wide. Every message needs a scratch buffer to serialize into before writing to the TCP connection.

```go
// This runs 50,000 times/second across the fleet
type MessageSerializer struct {
    pool sync.Pool
}

func NewMessageSerializer() *MessageSerializer {
    return &MessageSerializer{
        pool: sync.Pool{
            New: func() interface{} {
                return make([]byte, 0, 4096)   // pre-allocate 4KB
            },
        },
    }
}

func (s *MessageSerializer) Serialize(msg *InternalMessage) ([]byte, error) {
    scratch := s.pool.Get().([]byte)
    scratch = scratch[:0]              // reset length, keep capacity
    defer s.pool.Put(scratch)

    scratch = append(scratch, msg.Version, msg.Type)
    scratch = binary.BigEndian.AppendUint32(scratch, msg.CorrelationID)
    scratch = append(scratch, msg.Payload...)

    // Copy result — caller owns this, pool owns scratch
    result := make([]byte, len(scratch))
    copy(result, scratch)
    return result, nil
}
// You ARE the library — teams consuming your SDK don't manage allocation
```

---

#### Use Case 2: WebSocket Frame Parser

Building a WebSocket server from scratch. Every incoming frame needs a temporary buffer to read into, unmask, and decode. Frames arrive at 20K/sec per connection with 1000 connections = 20M parse ops/sec.

```go
var frameReadPool = sync.Pool{
    New: func() interface{} {
        return &FrameReadBuffer{
            header: make([]byte, 14),       // max WebSocket header size
            mask:   make([]byte, 4),
            data:   make([]byte, 0, 65536), // 64KB initial capacity
        }
    },
}

type FrameReadBuffer struct {
    header []byte
    mask   []byte
    data   []byte
}

func (s *Server) readFrame(conn net.Conn) (*Frame, error) {
    buf := frameReadPool.Get().(*FrameReadBuffer)
    buf.data = buf.data[:0]   // reset data slice, keep capacity
    defer frameReadPool.Put(buf)

    if _, err := io.ReadFull(conn, buf.header[:2]); err != nil {
        return nil, err
    }
    // parse payload length, read mask, unmask data — all using buf

    frame := &Frame{
        Opcode:  buf.header[0] & 0x0F,
        Payload: append([]byte(nil), buf.data...),  // copy out — caller owns this
    }
    return frame, nil
}
// Library exists (gorilla/websocket) but your 20M ops/sec SLA requires custom control
```

---

#### Use Case 3: Log Aggregation Pipeline

Observability team service receiving logs from 500 microservices, parsing and forwarding to storage. 5M log parse ops/sec. Each log line needs a temporary `ParsedLogEntry` for ~50 microseconds.

```go
type ParsedLogEntry struct {
    Timestamp time.Time
    Level     string
    Service   string
    TraceID   string
    Fields    map[string]string   // ← map is the expensive part
    Raw       []byte
}

var logEntryPool = sync.Pool{
    New: func() interface{} {
        return &ParsedLogEntry{
            Fields: make(map[string]string, 16),  // pre-allocate map
        }
    },
}

func (p *Pipeline) processLogLine(raw []byte) error {
    entry := logEntryPool.Get().(*ParsedLogEntry)

    // Reset — critical step
    entry.Timestamp = time.Time{}
    entry.Level = ""
    entry.Service = ""
    entry.TraceID = ""
    for k := range entry.Fields {
        delete(entry.Fields, k)  // clear map WITHOUT deallocating bucket array ✅
    }
    entry.Raw = entry.Raw[:0]

    defer logEntryPool.Put(entry)

    if err := p.parser.Parse(raw, entry); err != nil {
        return err
    }
    return p.forwarder.Forward(entry)
}
// Key trick: delete() in loop keeps map's internal bucket array allocated
// Avoids re-allocating the map on every log line — no generic library can do this
// for your specific struct
```

---

#### Use Case 4: Internal ORM / SQL Row Scanner

Internal data access layer used by 30 services. 50K DB reads/sec. Each read scans into a temporary row buffer before mapping to domain objects.

```go
type UserRowBuffer struct {
    ID        int64
    Name      []byte   // []byte not string — avoids string allocation during scan
    Email     []byte
    CreatedAt int64    // unix timestamp — avoids time.Time allocation
    Status    int8
}

var userRowPool = sync.Pool{
    New: func() interface{} {
        return &UserRowBuffer{
            Name:  make([]byte, 0, 256),
            Email: make([]byte, 0, 256),
        }
    },
}

func (r *UserRepo) GetByIDs(ids []int64) ([]*User, error) {
    rows, err := r.db.Query(queryGetUsersByIDs, pq.Array(ids))
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    users := make([]*User, 0, len(ids))

    for rows.Next() {
        buf := userRowPool.Get().(*UserRowBuffer)
        buf.Name = buf.Name[:0]
        buf.Email = buf.Email[:0]

        err := rows.Scan(&buf.ID, &buf.Name, &buf.Email, &buf.CreatedAt, &buf.Status)
        if err != nil {
            userRowPool.Put(buf)
            return nil, err
        }

        users = append(users, &User{
            ID:        buf.ID,
            Name:      string(buf.Name),          // one allocation here, not in scan
            Email:     string(buf.Email),
            CreatedAt: time.Unix(buf.CreatedAt, 0),
        })

        userRowPool.Put(buf)  // return immediately — don't defer in loop ✅
    }
    return users, nil
}
```

---

#### Use Case 5: API Gateway Request Context

Your team owns the API gateway. Every incoming request needs a `RequestContext` struct to track rate limit state, auth info, and routing decisions — lives for ~2ms then discarded. 100K req/sec.

```go
type RequestContext struct {
    ClientID   string
    Tier       string
    TokensUsed int
    RouteKey   string
    StartTime  time.Time
    Metadata   [8]string   // fixed-size array — no heap alloc
}

var reqCtxPool = sync.Pool{
    New: func() interface{} {
        return &RequestContext{}
    },
}

func (gw *Gateway) Handle(conn net.Conn) {
    ctx := reqCtxPool.Get().(*RequestContext)
    *ctx = RequestContext{}   // single struct assignment resets entire struct ✅
    ctx.StartTime = time.Now()
    defer reqCtxPool.Put(ctx)

    if err := gw.auth.Validate(conn, ctx); err != nil {
        gw.writeError(conn, 401)
        return
    }
    if !gw.rateLimiter.Allow(ctx) {
        gw.writeError(conn, 429)
        return
    }
    gw.router.Forward(conn, ctx)
}
```

---

#### When to Use `sync.Pool` — Decision Checklist

```
Use sync.Pool when ALL of these are true:
─────────────────────────────────────────────────────────────
✅ You are writing infrastructure/platform code (not business logic)
✅ The object is created AND discarded within ONE operation
   (one request, one frame, one log line, one DB row)
✅ You have profiled and confirmed allocations are the bottleneck
✅ No 3rd party library fits — because YOU are building the layer
   those libraries sit on
✅ The object is expensive to allocate (pre-allocated slices,
   maps, or large structs)

Do NOT use sync.Pool for:
─────────────────────────────────────────────────────────────
❌ Objects that live longer than one goroutine's operation
❌ Database connections (use database/sql's built-in pool)
❌ HTTP clients (use http.Client with transport reuse)
❌ Objects shared across goroutines (race condition risk)
❌ Business logic structs (User, Order, etc.)
```

---

### Does Go Handle Allocations Automatically Without `sync.Pool`?

**Short answer:** Go's GC cleans up automatically — but does NOT reuse. Every request gets a fresh allocation.

```
Without sync.Pool:
  Request 1 → allocate Buffer#1 → use → handler returns → Buffer#1 is garbage
  Request 2 → allocate Buffer#2 → use → handler returns → Buffer#2 is garbage
  ...
  10,000 requests → 10,000 allocations → GC runs frequently → latency spikes

With sync.Pool:
  Request 1 → Get() → New() → Buffer#1 created → use → Put() → back in pool
  Request 2 → Get() → Buffer#1 REUSED ✅ → use → Put() → back in pool
  ...
  10,000 requests → ~8 allocations total → near-zero GC pressure
```

#### What Gin and net/http Pool Internally

| What | Pooled? | Who pools it |
|------|---------|-------------|
| `http.Request` parsing buffers | ✅ | `net/http` stdlib |
| `http.ResponseWriter` internal buffers | ✅ | `net/http` stdlib |
| `gin.Context` (the `c` you receive) | ✅ | Gin framework |
| Your `bytes.Buffer` inside handler | ❌ | **You must do it** |
| Your response struct | ❌ | **You must do it** |
| Your JSON encoder | ❌ | **You must do it** |

```go
// Gin internally (gin.go source):
func (engine *Engine) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    c := engine.pool.Get().(*Context)   // ← Gin reuses Context from pool
    c.writermem.reset(w)
    c.Request = req
    c.reset()
    engine.handleHTTPRequest(c)
    engine.pool.Put(c)                  // ← returns Context to pool
}
// Gin pools gin.Context — but NOT your bytes.Buffer inside the handler
```

#### When Do You Actually Need to Care?

```
Traffic level      Do you need sync.Pool?
──────────────────────────────────────────────────────
< 100 req/sec      ❌ No — GC handles it fine
100–1K req/sec     ❌ Probably not
1K–10K req/sec     ⚠️  Profile first, then decide
> 10K req/sec      ✅ Yes — pool your heavy allocations
> 100K req/sec     ✅ Absolutely — every allocation counts
```

> **Rule:** GC is your safety net — it always works. `sync.Pool` is a performance optimization you add only after profiling confirms allocations are the bottleneck.

---

### `sync.Pool` vs Object Pools in Other Languages

Each language approaches object pooling differently:

#### Java — Most Similar, But Heavier

```java
// Java has automatic pools built into JVM:

// 1. String Pool (automatic — JVM interns string literals)
String a = "hello";
String b = "hello";
System.out.println(a == b);  // true — SAME object from pool ✅

// 2. Integer Cache (automatic — JVM caches -128 to 127)
Integer x = 127;
Integer y = 127;
System.out.println(x == y);  // true — REUSED ✅
Integer p = 128;
Integer q = 128;
System.out.println(p == q);  // false — new objects ❌

// 3. Manual pool (Apache Commons Pool2) — like Go's sync.Pool
GenericObjectPool<MyObj> pool = new GenericObjectPool<>(factory, config);
MyObj obj = pool.borrowObject();   // like pool.Get()
try {
    obj.doWork();
} finally {
    pool.returnObject(obj);        // like pool.Put()
}
```

#### Node.js — Built-in Buffer Pool Only

```javascript
// Node.js automatically pools small Buffer allocations < 4KB
const buf1 = Buffer.allocUnsafe(100);  // taken from Node's internal pool
const buf2 = Buffer.allocUnsafe(100);  // taken from same pool

// Large buffers bypass the pool
const big = Buffer.allocUnsafe(5000);  // direct allocation, not pooled

// No general object pool in stdlib — use 'generic-pool' library for custom pools
```

#### Python — No Built-in General Pool

```python
# Python has no built-in general object pool
# multiprocessing.Pool is for worker processes/threads, not object reuse
from multiprocessing.pool import ThreadPool
pool = ThreadPool(processes=8)
results = pool.map(my_function, my_data)
pool.close()
# GIL limits true parallelism — object pooling for performance rarely needed
```

#### Rust — No GC, No Pool Needed

```rust
// Rust has ownership + RAII — objects freed deterministically when out of scope
// No GC pauses → no need to pool objects to avoid GC pressure
// Arena allocators (bumpalo crate) exist for specific high-perf cases
```

#### Language Comparison Table

```
Language    Built-in Pool?         Manual Pool?        Why Needed?
──────────────────────────────────────────────────────────────────────
Go          ✅ sync.Pool (stdlib)  ✅ (it IS the tool)  Non-generational GC
Java        ⚠️  String/Int cache   ✅ Apache Commons     Gen GC helps, still useful
Node.js     ✅ Buffer pool         ✅ generic-pool lib   Single-threaded, V8 gen GC
Python      ❌ None                ✅ multiprocessing    GIL limits parallelism
Rust        ❌ None needed         ✅ arena/bumpalo      No GC — RAII handles it
```

> **Why `sync.Pool` matters MORE in Go than Java/Node:** Go's GC is **not generational** — unlike Java's Eden space, Go has no cheap "young generation" for short-lived objects. Every allocation costs the same to collect. Combined with true parallelism (GOMAXPROCS goroutines), pooling matters more.

---

### Go `sync.Pool` vs Java Pool — Performance Comparison

#### Raw Speed: Go Wins

```
Go sync.Pool Get/Put:    ~10–30 nanoseconds
  Lock-free (CAS atomic operations)
  Per-CPU local slot — no contention between goroutines on different cores

Java Commons Pool Get/Put:  ~100–500 nanoseconds
  Uses synchronized blocks or ReentrantLock internally
  Shared pool — lock contention at high concurrency

Java HikariCP (DB connections):  ~100 nanoseconds
  Uses ConcurrentBag (lock-free for common case)
  Fastest Java DB pool — but specialized for connections only

Raw Get/Put speed:
Go sync.Pool     ████████████████████  ~20ns
Java HikariCP    ████████████          ~100ns
Java Commons     ████                  ~300ns
```

#### GC Stability: Java Wins

```
Go sync.Pool:
  ❌ Objects CAN be wiped by GC at any time
  → After GC: pool is empty → next requests call New() again
  → "Pool warmup spike" after every GC cycle

Java Pool (Commons/HikariCP):
  ✅ Objects STAY in pool until you explicitly destroy them
  → Pool size is stable — GC does not evict pool objects
  → Predictable — you know exactly how many objects exist

Timeline:
Go:   [warm pool] → GC fires → [empty pool] → [warmup spike] → [warm pool]
Java: [stable pool] → GC fires → [stable pool] (GC ignores pool objects)
```

#### Memory Control: Java Wins

```go
// Go: You CANNOT set a max size
var pool = sync.Pool{New: func() interface{} { return &BigStruct{} }}
// If 10,000 goroutines Put() simultaneously → 10,000 objects in pool
// You have zero control over pool size
```

```java
// Java: Precise control
GenericObjectPoolConfig<BigObject> config = new GenericObjectPoolConfig<>();
config.setMaxTotal(100);                    // max 100 objects ever
config.setMaxIdle(20);                      // max 20 sitting idle
config.setMinIdle(5);                       // always keep 5 ready
config.setMaxWait(Duration.ofMillis(500));  // wait up to 500ms before failing
```

#### Concurrency Scaling: Go Wins

```
At 100,000 concurrent goroutines/threads:

Go sync.Pool:
  Each CPU core has its OWN local slot
  No lock contention between cores
  Scales linearly with CPU count ✅

Java Commons Pool:
  Single shared pool with locks
  Lock contention grows with thread count
  Performance degrades under high concurrency ❌

Java HikariCP:
  ConcurrentBag — lock-free for common case
  Scales well, but not as fast as Go's per-CPU design ⚠️
```

#### Full Comparison Table

| Dimension | Go `sync.Pool` | Java Commons Pool | Java HikariCP |
|-----------|---------------|-------------------|---------------|
| **Raw speed** | ✅ ~20ns | ❌ ~300ns | ⚠️ ~100ns |
| **Lock-free** | ✅ Yes (per-CPU) | ❌ No (mutex) | ⚠️ Partial |
| **Concurrency scaling** | ✅ Linear | ❌ Degrades | ⚠️ Good |
| **GC stability** | ❌ Pool wiped by GC | ✅ Stable | ✅ Stable |
| **Size control** | ❌ None | ✅ Full control | ✅ Full control |
| **Ease of use** | ✅ 5 lines, stdlib | ❌ 20+ lines, dependency | ❌ Config heavy |
| **Best for** | Short-lived buffers | Long-lived resources | DB connections |

#### They Solve Different Problems

```
Go sync.Pool  = "reuse scratch paper between calculations"
               Short-lived, one operation, ultra-fast, no config

Java Pool     = "manage a fleet of expensive machines"
               Long-lived resources, validation, min/max guarantees

Use Go sync.Pool for:   scratch buffers, encoders, temp structs (microsecond lifetime)
Use Java Pool for:      DB connections, HTTP clients, thread pools (minute/hour lifetime)
```

---

### 7. `sync.Cond` — Conditional Variable

Lets goroutines wait until a condition becomes true. Less common but important to know.

```go
var (
    mu    sync.Mutex
    cond  = sync.NewCond(&mu)
    ready bool
)

// Waiter goroutine
go func() {
    mu.Lock()
    for !ready {           // always check condition in a loop
        cond.Wait()        // releases lock and waits; re-acquires on wake
    }
    fmt.Println("Condition met!")
    mu.Unlock()
}()

// Signaler goroutine
go func() {
    mu.Lock()
    ready = true
    cond.Signal()    // wake ONE waiting goroutine
    // cond.Broadcast() // wake ALL waiting goroutines
    mu.Unlock()
}()
```

**`Signal` vs `Broadcast`:**
- `Signal()` → wakes exactly **one** waiting goroutine
- `Broadcast()` → wakes **all** waiting goroutines

---

#### Real Example: Bounded Connection Pool

This is the pattern used in database drivers, HTTP client pools, and Redis clients. Workers block when no connections are available and wake up exactly when one is returned — no polling, no channel overhead.

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

type ConnectionPool struct {
    mu          sync.Mutex
    cond        *sync.Cond
    connections []string   // available connections
    maxSize     int
}

func NewConnectionPool(size int) *ConnectionPool {
    p := &ConnectionPool{maxSize: size}
    p.cond = sync.NewCond(&p.mu)

    // Pre-fill pool
    for i := 0; i < size; i++ {
        p.connections = append(p.connections, fmt.Sprintf("conn-%d", i))
    }
    return p
}

// Get blocks until a connection is available — no busy-waiting
func (p *ConnectionPool) Get() string {
    p.mu.Lock()
    defer p.mu.Unlock()

    for len(p.connections) == 0 {   // MUST be a loop, not if
        fmt.Println("  [waiter] no connections, sleeping...")
        p.cond.Wait()               // atomically: releases lock + parks goroutine
        fmt.Println("  [waiter] woken up, checking again...")
    }

    // Pop one connection
    conn := p.connections[len(p.connections)-1]
    p.connections = p.connections[:len(p.connections)-1]
    fmt.Printf("  [acquired] %s (pool size now: %d)\n", conn, len(p.connections))
    return conn
}

// Put returns a connection and wakes ONE waiting goroutine
func (p *ConnectionPool) Put(conn string) {
    p.mu.Lock()
    p.connections = append(p.connections, conn)
    fmt.Printf("  [returned] %s (pool size now: %d)\n", conn, len(p.connections))
    p.cond.Signal()   // wake exactly ONE waiter — only one can use this connection
    p.mu.Unlock()
}

func main() {
    pool := NewConnectionPool(2)   // only 2 connections available

    var wg sync.WaitGroup

    // Launch 5 workers competing for 2 connections
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("Worker %d: requesting connection...\n", id)
            conn := pool.Get()
            fmt.Printf("Worker %d: got %s, working...\n", id, conn)
            time.Sleep(50 * time.Millisecond)   // simulate work
            fmt.Printf("Worker %d: done, returning %s\n", id, conn)
            pool.Put(conn)
        }(i)
    }

    wg.Wait()
}
```

**Sample output:**
```
Worker 1: requesting connection...
  [acquired] conn-1 (pool size now: 1)
Worker 2: requesting connection...
  [acquired] conn-0 (pool size now: 0)
Worker 3: requesting connection...
  [waiter] no connections, sleeping...       ← goroutines park here, zero CPU
Worker 4: requesting connection...
  [waiter] no connections, sleeping...
Worker 5: requesting connection...
  [waiter] no connections, sleeping...
  [returned] conn-1 (pool size now: 1)
  [waiter] woken up, checking again...       ← Signal() wakes exactly ONE
  [acquired] conn-1 (pool size now: 0)
  [returned] conn-0 (pool size now: 1)
  [waiter] woken up, checking again...
  [acquired] conn-0 (pool size now: 0)
```

#### Why the Loop, Not `if`

```go
// ❌ WRONG — spurious wakeups exist; another goroutine may steal the connection
if len(p.connections) == 0 {
    p.cond.Wait()
}

// ✅ CORRECT — re-check condition every time we wake
for len(p.connections) == 0 {
    p.cond.Wait()
}
```

`Wait()` can return spuriously (OS-level), or another goroutine could `Get()` the connection between the `Signal()` call and this goroutine re-acquiring the lock. The loop handles both cases.

#### `Signal` vs `Broadcast` — When to Use Each

| Method | Wakes | Use when |
|---|---|---|
| `cond.Signal()` | One waiter | One resource returned → only one waiter can use it (connection pool ✅) |
| `cond.Broadcast()` | All waiters | State change benefits everyone (server ready, shutdown signal) |

**`Broadcast()` example — server ready gate:**
```go
// All workers wait until server is initialized
for !serverReady {
    cond.Wait()
}
// Once ready, ALL workers should proceed simultaneously
cond.Broadcast()   // not Signal() — every waiter benefits from this state change
```

#### Why Not Use a Channel Here?

```go
// Channel version — workable but awkward for complex conditions
connCh := make(chan string, 2)
conn := <-connCh   // blocks if empty
connCh <- conn     // return it
```

Use `sync.Cond` over channels when:
- The condition is **complex** (e.g., "queue < 80% AND priority > 5" — not just "item available")
- You need **both** `Signal` (wake one) and `Broadcast` (wake all) semantics
- The condition involves **shared mutable state** already protected by a mutex

---

### `sync` Package — Quick Reference

| Type | Purpose | Key Methods |
|------|---------|-------------|
| `sync.Mutex` | Exclusive lock | `Lock()`, `Unlock()` |
| `sync.RWMutex` | Read-write lock | `RLock()`, `RUnlock()`, `Lock()`, `Unlock()` |
| `sync.WaitGroup` | Wait for goroutines | `Add(n)`, `Done()`, `Wait()` |
| `sync.Once` | Run exactly once | `Do(fn)` |
| `sync.Map` | Concurrent map | `Store`, `Load`, `Delete`, `Range` |
| `sync.Pool` | Object reuse pool | `Get()`, `Put()` |
| `sync.Cond` | Condition variable | `Wait()`, `Signal()`, `Broadcast()` |

---

---

## Part 2: `time` Package

---

### 1. Getting Current Time

```go
import "time"

now := time.Now()             // current local time
utc := time.Now().UTC()       // current UTC time

fmt.Println(now)              // 2024-08-11 14:30:00.123456789 +0530 IST
fmt.Println(now.Unix())       // Unix timestamp (seconds)
fmt.Println(now.UnixMilli())  // milliseconds
fmt.Println(now.UnixNano())   // nanoseconds
```

---

### 2. `time.Duration` — Representing Time Intervals

```go
// Duration constants
time.Nanosecond
time.Microsecond
time.Millisecond
time.Second
time.Minute
time.Hour

// Creating durations
d := 5 * time.Second      // 5 seconds
d := 500 * time.Millisecond
d := 2*time.Hour + 30*time.Minute   // 2h30m

// Duration math
d1 := 10 * time.Second
d2 := 3 * time.Second
fmt.Println(d1 - d2)   // 7s
fmt.Println(d1 / d2)   // 3 (int division of durations)
```

---

### 3. `time.Sleep` — Pause Execution

```go
time.Sleep(2 * time.Second)        // pause for 2 seconds
time.Sleep(500 * time.Millisecond) // pause for 500ms
```

**In goroutines:** `time.Sleep` parks the goroutine — the OS thread is freed to run other goroutines (unlike a busy loop).

---

### 4. Formatting and Parsing Time

Go uses a **reference time** for formatting: `Mon Jan 2 15:04:05 MST 2006`

> 🧠 Memory trick: 1-2-3-4-5-6 → Month=1, Day=2, Hour=3(15), Min=4, Sec=5, Year=6

```go
now := time.Now()

// Format
fmt.Println(now.Format("2006-01-02"))               // 2024-08-11
fmt.Println(now.Format("2006-01-02 15:04:05"))      // 2024-08-11 14:30:00
fmt.Println(now.Format("02 Jan 2006"))              // 11 Aug 2024
fmt.Println(now.Format(time.RFC3339))               // 2024-08-11T14:30:00+05:30
fmt.Println(now.Format(time.RFC822))                // 11 Aug 24 14:30 IST

// Parse string → time
t, err := time.Parse("2006-01-02", "2024-08-11")
t, err := time.Parse(time.RFC3339, "2024-08-11T14:30:00Z")

// Parse with timezone
loc, _ := time.LoadLocation("Asia/Kolkata")
t, err := time.ParseInLocation("2006-01-02 15:04:05", "2024-08-11 14:30:00", loc)
```

---

### 5. `time.Timer` — Fire Once After Duration

```go
timer := time.NewTimer(3 * time.Second)

fmt.Println("Waiting...")
<-timer.C    // blocks until timer fires (3 seconds)
fmt.Println("Timer fired!")
```

**Stop a timer (cancel it):**
```go
timer := time.NewTimer(5 * time.Second)

go func() {
    <-timer.C
    fmt.Println("Timer fired")
}()

// Cancel before it fires
stopped := timer.Stop()
if stopped {
    fmt.Println("Timer cancelled")
}
```

**`time.AfterFunc` — run a function after duration:**
```go
time.AfterFunc(2*time.Second, func() {
    fmt.Println("This runs after 2 seconds in a new goroutine")
})
```

---

### 6. `time.Ticker` — Fire Repeatedly at Interval

```go
ticker := time.NewTicker(1 * time.Second)
defer ticker.Stop()   // always stop ticker to prevent goroutine leak

for {
    select {
    case t := <-ticker.C:
        fmt.Println("Tick at", t)
    case <-done:
        return
    }
}
```

**`time.Tick` — simpler but leaks (no way to stop):**
```go
// ❌ Use only in main loop or long-lived processes — cannot be stopped
for t := range time.Tick(1 * time.Second) {
    fmt.Println(t)
}
```

---

### 7. Comparing and Calculating Time

```go
t1 := time.Now()
time.Sleep(2 * time.Second)
t2 := time.Now()

// Difference between two times
diff := t2.Sub(t1)               // returns time.Duration
fmt.Println(diff)                // 2.001234567s
fmt.Println(diff.Seconds())      // 2.001234567
fmt.Println(diff.Milliseconds()) // 2001

// Since / Until
elapsed := time.Since(t1)        // same as time.Now().Sub(t1)
remaining := time.Until(deadline) // same as deadline.Sub(time.Now())

// Add duration to time
future := time.Now().Add(24 * time.Hour)          // tomorrow
past := time.Now().Add(-7 * 24 * time.Hour)       // 7 days ago

// Compare
t1.Before(t2)  // true if t1 is earlier than t2
t1.After(t2)   // true if t1 is later than t2
t1.Equal(t2)   // true if same instant
```

---

### 8. Timezones

```go
// Get location
loc, err := time.LoadLocation("America/New_York")
loc, err := time.LoadLocation("Asia/Kolkata")
loc, err := time.LoadLocation("UTC")

// Convert time to timezone
nyTime := time.Now().In(loc)

// Create time in specific timezone
t := time.Date(2024, time.August, 11, 14, 30, 0, 0, loc)

// Get timezone name and offset
zone, offset := t.Zone()
fmt.Println(zone, offset)   // IST 19800 (seconds from UTC)
```

---

### 9. Measuring Execution Time

```go
start := time.Now()

// ... your code ...

elapsed := time.Since(start)
fmt.Printf("Took: %v\n", elapsed)     // Took: 234.567ms
fmt.Printf("Took: %dms\n", elapsed.Milliseconds())
```

---

### 10. Common Patterns

#### Timeout with Context (Most Important!)

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case result := <-doWork(ctx):
    fmt.Println("Got result:", result)
case <-ctx.Done():
    fmt.Println("Timeout!", ctx.Err())
}
```

#### Retry with Backoff

```go
func retryWithBackoff(fn func() error, maxAttempts int) error {
    for attempt := 0; attempt < maxAttempts; attempt++ {
        if err := fn(); err == nil {
            return nil
        }
        wait := time.Duration(attempt+1) * time.Second
        fmt.Printf("Attempt %d failed, retrying in %v\n", attempt+1, wait)
        time.Sleep(wait)
    }
    return fmt.Errorf("failed after %d attempts", maxAttempts)
}
```

#### Rate Limiter with Ticker

```go
rateLimiter := time.NewTicker(200 * time.Millisecond)  // 5 requests/second
defer rateLimiter.Stop()

for _, req := range requests {
    <-rateLimiter.C   // wait for next tick
    go process(req)
}
```

#### Periodic Task (Background Job)

```go
func startBackgroundJob(interval time.Duration, quit <-chan struct{}) {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            cleanupExpiredSessions()   // runs every interval
        case <-quit:
            fmt.Println("Background job stopped")
            return
        }
    }
}

// Usage
quit := make(chan struct{})
go startBackgroundJob(5*time.Minute, quit)

// Stop later
close(quit)
```

---

### Timer vs Ticker vs Sleep — When to Use

| | `time.Sleep` | `time.Timer` | `time.Ticker` |
|-|-------------|-------------|---------------|
| Fires | Once, then continues | Once, on channel | Repeatedly, on channel |
| Cancellable | ❌ No | ✅ `timer.Stop()` | ✅ `ticker.Stop()` |
| Use for | Simple pause | One-time delay | Repeated interval |
| Example | Wait 2s between retries | Request timeout | Health check every 30s |

---

### `time` Package — Quick Reference

| Function/Method | Returns | Use For |
|----------------|---------|---------|
| `time.Now()` | `time.Time` | Current time |
| `time.Since(t)` | `time.Duration` | Elapsed since t |
| `time.Until(t)` | `time.Duration` | Time remaining until t |
| `time.Sleep(d)` | — | Pause goroutine |
| `time.NewTimer(d)` | `*time.Timer` | Fire once after d |
| `time.NewTicker(d)` | `*time.Ticker` | Fire every d |
| `time.AfterFunc(d, fn)` | `*time.Timer` | Run fn after d |
| `t.Add(d)` | `time.Time` | Add duration to time |
| `t.Sub(t2)` | `time.Duration` | Difference between times |
| `t.Format(layout)` | `string` | Format time as string |
| `time.Parse(layout, s)` | `time.Time, error` | Parse string to time |
| `t.In(loc)` | `time.Time` | Convert to timezone |

---

## Interview Points 🎯

**`sync` package:**
1. Always use `defer mu.Unlock()` immediately after `mu.Lock()`
2. `sync.RWMutex` for read-heavy, `sync.Mutex` for write-heavy
3. `sync.WaitGroup.Add()` must be called **before** starting goroutine
4. `sync.Once` for singleton / one-time initialization
5. `sync.Map` is NOT typed — `interface{}` everywhere; prefer `map + RWMutex` for most cases
6. `sync.Pool` objects can be GC'd at any time — `Reset()` before use

**`time` package:**
1. Go's reference time: `Mon Jan 2 15:04:05 MST 2006` (1-2-3-4-5-6)
2. `time.Since(t)` = `time.Now().Sub(t)` — measure elapsed time
3. Always `defer ticker.Stop()` — not stopping causes goroutine leak
4. `time.Tick()` cannot be stopped — use `time.NewTicker()` instead
5. `context.WithTimeout` is preferred over raw `time.Timer` for cancellable operations
6. `time.Sleep` in goroutines is fine — it parks the goroutine, freeing the OS thread
