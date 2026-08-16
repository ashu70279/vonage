# Go — Panic Handling & Profiling

---

## Part 1: Panic Handling

---

### What is a Panic?

A panic is Go's way of saying **"something went catastrophically wrong"** — the program stops executing normally and unwinds the call stack.

```go
panic("something went wrong")   // manual panic
```

---

### What Triggers a Panic Automatically?

| Situation | Example |
|-----------|---------|
| Index out of bounds | `s[10]` on slice of length 3 |
| Nil pointer dereference | `var p *int; *p = 5` |
| Send to closed channel | `ch <- 1` after `close(ch)` |
| Close nil channel | `close(nil)` |
| Type assertion failure | `x.(string)` when x is not string |
| Divide by zero (int) | `x := 1 / 0` |
| Close already-closed channel | `close(ch)` twice |

---

### How to Recover From a Panic

Use `recover()` inside a `defer` — **only works inside defer**:

```go
func safeRun() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered from panic:", r)
        }
    }()

    panic("oops!")  // recover() catches this
}

func main() {
    safeRun()
    fmt.Println("Program continues normally")
}
```

**Output:**
```
Recovered from panic: oops!
Program continues normally
```

---

### Best Practices

#### ✅ 1. Always Recover at Goroutine Boundaries

A panic in a goroutine **kills the entire program** unless recovered inside that goroutine.

```go
// ❌ BAD — panic in goroutine crashes everything
go func() {
    panic("goroutine crashed")
}()

// ✅ GOOD — recover inside every goroutine
go func() {
    defer func() {
        if r := recover(); r != nil {
            log.Println("goroutine panic recovered:", r)
        }
    }()
    // risky work
}()
```

---

#### ✅ 2. Use a Safe Goroutine Wrapper

```go
func safeGo(fn func()) {
    go func() {
        defer func() {
            if r := recover(); r != nil {
                log.Printf("recovered: %v\n%s", r, debug.Stack())
            }
        }()
        fn()
    }()
}

// Usage
safeGo(func() {
    // risky work here
})
```

---

#### ✅ 3. Always Log the Stack Trace

```go
import (
    "log"
    "runtime/debug"
)

defer func() {
    if r := recover(); r != nil {
        log.Printf("panic: %v\n%s", r, debug.Stack())
        // debug.Stack() prints full call stack — essential for debugging
    }
}()
```

---

#### ✅ 4. Convert Panic to Error in Library Code

Don't let panics escape from libraries — convert them to errors:

```go
func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    return a / b, nil
}

result, err := safeDiv(10, 0)
// err = "panic: runtime error: integer divide by zero"
```

---

#### ✅ 5. HTTP Server — Recovery Middleware

```go
func recoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                log.Printf("panic in handler: %v\n%s", rec, debug.Stack())
                http.Error(w, "Internal Server Error", 500)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

---

### When to Use `panic` vs `error`

| Use `panic` | Use `error` |
|------------|-------------|
| Programmer bug (nil that should never be nil) | File not found |
| Breaking internal invariants | DB timeout, network error |
| `init()` — fatal setup failure | Input validation failure |
| Truly unrecoverable state | Any normal business logic failure |

```go
// ❌ WRONG — panic for a normal error
func readFile(path string) string {
    data, err := os.ReadFile(path)
    if err != nil {
        panic(err)  // file not found is a normal error!
    }
    return string(data)
}

// ✅ CORRECT — return error, let caller decide
func readFile(path string) (string, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return "", err
    }
    return string(data), nil
}
```

---

### 3 Key Rules

1. **`recover()` only works inside `defer`** — anywhere else it returns `nil`
2. **Panic in a goroutine kills the whole program** — always recover at goroutine entry
3. **Don't panic for normal errors** — use `error` return values; panic is for programmer mistakes

---

### Quick Cheat Sheet

```go
// Safe goroutine
go func() {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("recovered: %v\n%s", r, debug.Stack())
        }
    }()
    // work
}()

// Convert panic to error
func safe(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("%v", r)
        }
    }()
    fn()
    return nil
}
```

---

---

## Part 2: Profiling in Go

---

### What is Profiling?

Profiling = **measuring where your program spends time or memory**.

Without profiling → you guess what's slow.
With profiling → you **know exactly** what's slow and fix the right thing.

> "Don't optimize blindly. Profile first."

---

### Types of Profiles in Go

| Profile Type | What It Measures | When to Use |
|---|---|---|
| **CPU** | Which functions use the most CPU time | Program is slow |
| **Memory (heap)** | Which code allocates the most memory | High memory usage / GC pressure |
| **Goroutine** | How many goroutines are running and where | Goroutine leak |
| **Block** | Where goroutines spend time waiting (channels, mutex) | Contention issues |
| **Mutex** | Lock contention — where mutexes are held longest | Race conditions, slow mutex |
| **Trace** | Full timeline of goroutine execution | Complex concurrency debugging |

---

### How Each Profile Type Collects Data (Internals)

#### CPU Profile — Sampling Every 10ms

```
Your app runs normally
        │
        │   ← CPU sampling is OFF (zero overhead)
        │
YOU HIT: /debug/pprof/profile?seconds=30
        │
        ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Every 10ms, Go runtime:                                            │
│                                                                     │
│  1. PAUSES all goroutines (for ~microseconds)                       │
│  2. Snapshots current call stack of each goroutine                  │
│  3. Records: "at this moment, THESE functions were running"         │
│  4. RESUMES all goroutines                                          │
│                                                                     │
│  After 30s → ~3000 samples                                          │
│  Function appears in MORE samples = used MORE CPU time              │
└─────────────────────────────────────────────────────────────────────┘
        │
        ▼
CPU sampling = OFF again (zero overhead)
```

> **Analogy:** Check what a person is doing every 10 minutes for a day.
> If they appear "writing code" in 70% of checks → they spent 70% of time writing code.
> You never watched them continuously — you just **sampled**.

---

#### Memory (Heap) Profile — Tagged on Every Allocation

```
Your code:   make([]byte, 1024)
                    │
                    ▼
Go runtime allocates 1024 bytes on heap
                    │
                    ▼  (built into every malloc — always on)
Runtime also records:
  ┌────────────────────────────────────────────────────┐
  │  size:  1024 bytes                                 │
  │  stack: [handleOrder → buildReceipt → makeSlice]  │
  └────────────────────────────────────────────────────┘
                    │
                    ▼
Stored in a runtime hash map (tiny overhead)

YOU HIT: /debug/pprof/heap
                    │
                    ▼
Runtime returns a SNAPSHOT of current allocations
(no 30s wait — it's instant, data was always tracked)
```

**4 Sample Types you can switch between:**

```
┌─────────────────────────────────────────────────────────────┐
│  Sample Type     │  What it shows                           │
├──────────────────┼──────────────────────────────────────────┤
│  inuse_space     │  Bytes ALIVE right now (not freed yet)   │ ← use for leaks
│  inuse_objects   │  COUNT of live objects right now         │
│  alloc_space     │  ALL bytes allocated since process start │ ← use for GC pressure
│  alloc_objects   │  COUNT of all allocations ever           │
└─────────────────────────────────────────────────────────────┘

go tool pprof -http=:8081 -sample_index=inuse_space  heap.prof
go tool pprof -http=:8081 -sample_index=alloc_space  heap.prof
```

---

#### Goroutine Profile — Runtime Tracks 24/7

```
Your app runs
      │
      │  Runtime maintains a live registry of ALL goroutines at all times
      │  (this is normal Go overhead — goroutines are already tracked)
      │
YOU HIT: /debug/pprof/goroutine?debug=2
      │
      ▼
Runtime dumps the CURRENT state of every goroutine instantly

Output shows:
  49823  goroutines stuck at:          ←←← the count is your signal
  main.processJob
      /app/worker.go:45 +0x68
  created by main.worker
      /app/worker.go:30 +0x44
                                       ← count growing over time = LEAK
  12  goroutines in:
  net/http.(*connReader).Read          ← normal HTTP connections

  3  goroutines in:
  runtime.gopark                       ← normal idle goroutines
```

> **Width in goroutine flame graph = number of goroutines at that location**, not time.
> Growing count = leak; `"chan receive"` piling up = channel nobody sends to / closes.

---

#### Block Profile — Waiting Time on Channels & Mutexes

```
// Must enable BEFORE the block events happen (at startup)
runtime.SetBlockProfileRate(1000)   // record waits >= 1 microsecond
```

```
Your goroutine calls db.Query()
        │
        ▼
db.Query internally acquires a mutex:  sync.(*Mutex).Lock()
        │
        ▼
Mutex is held by another goroutine → YOUR goroutine BLOCKS
        │
        ▼  (because SetBlockProfileRate is enabled)
Runtime records:
  ┌────────────────────────────────────────────────────────┐
  │  wait duration:  450ms                                 │
  │  stack: [handleRequest → db.Query → Mutex.Lock]       │
  └────────────────────────────────────────────────────────┘
        │
        ▼
YOU HIT: /debug/pprof/block
Runtime aggregates all recorded waits → returns profile

Flame graph WIDTH = time spent WAITING (not computing)

High latency + low CPU → check block profile
```

---

#### Mutex Profile — Who Holds Locks Longest

```
// Must enable at startup
runtime.SetMutexProfileFraction(10)   // sample 1 in 10 mutex events
```

```
Goroutine A acquires mutex → does work → releases mutex
                                              │
                                              ▼  (on unlock)
Runtime records:
  ┌────────────────────────────────────────────────────────┐
  │  hold duration:  380ms                                 │
  │  stack: [Allow → RateLimiter.mu.Lock]                 │
  └────────────────────────────────────────────────────────┘

Flame graph WIDTH = time the lock was HELD

Block profile answers: "What is waiting?"
Mutex profile answers: "Who is CAUSING the wait?"
→ Use both together for contention issues
```

---

### How the Flame Graph Works (All Profile Types)

```
go tool pprof -http=:8081 <profile>
```

**The visual rule is the same for ALL profile types:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                     FLAME GRAPH ANATOMY                             │
│                                                                     │
│  TOP    →  Leaf functions (actual CPU/memory work happens here)     │
│  BOTTOM →  Your entry point (handleRequest, main, etc.)             │
│  WIDTH  →  How much of the measured resource this function used     │
│                                                                     │
│  WIDE BAR  = problem is HERE → investigate, optimize                │
│  NARROW BAR = fast/small → ignore                                   │
└─────────────────────────────────────────────────────────────────────┘

Example CPU flame graph for handleOrder():

┌──────────────────────────────────────────────────────────────────────┐
│                      handleOrder (100%)                              │
├──────────┬─────────────────────────────────────┬────────────────────┤
│ fetchUser│         buildReceipt (67%)           │ sendResponse (8%)  │
│   (8%)   ├─────────────────┬───────────────────┤                    │
│          │  formatLine(8%) │  strings.Builder   │                    │
│          │                 │  (59%)  ← WIDE!    │                    │
│          │                 ├──────────┬──────────┤                    │
│          │                 │Grow(30%) │Write(29%)│                    │
│          │                 │makeSlice!│          │                    │
└──────────┴─────────────────┴──────────┴──────────┴────────────────────┘

→ You'd never have guessed buildReceipt was the problem.
→ You would have wasted days optimizing the DB call (fetchUser = only 8%).
```

---

### flat vs cum — The Key Distinction

```go
func handleOrder() {        // cum = 100% (everything it calls)
    buildReceipt()          //   flat = 8%  (its own lines)
    fetchUser()
    sendResponse()
}

func buildReceipt() {       // cum = 67% (itself + what it calls)
    strings.Builder.Grow()  //   flat = 0%  (it only calls others)
    strings.Builder.Write()
}

func makeSlice() {          // cum = 30%  ← leaf: flat ≈ cum
    // actual allocation    //   flat = 30%
}
```

```
RULE:
  flat  = time/bytes spent DIRECTLY in this function
  cum   = time/bytes spent in this function + EVERYTHING IT CALLED

  High flat  → This function IS the bottleneck
  High cum, low flat → This function CALLS the bottleneck → drill into its children
```

---

### All 5 Profile Types — Side-by-Side Summary

```
┌──────────────┬───────────────────────────────┬──────────────────────────────┐
│  Profile     │  How runtime collects data    │  Flame graph WIDTH =         │
├──────────────┼───────────────────────────────┼──────────────────────────────┤
│  CPU         │  Every 10ms: snapshot call    │  CPU time (seconds)          │
│              │  stack of all goroutines      │  Wide = hot function         │
├──────────────┼───────────────────────────────┼──────────────────────────────┤
│  Heap        │  Every malloc: record         │  Bytes allocated (MB)        │
│              │  size + call stack always     │  Wide = memory hog           │
├──────────────┼───────────────────────────────┼──────────────────────────────┤
│  Block       │  Every channel/mutex wait:    │  Wait time (nanoseconds)     │
│              │  record duration + stack      │  Wide = blocking bottleneck  │
│              │  (needs SetBlockProfileRate)  │                              │
├──────────────┼───────────────────────────────┼──────────────────────────────┤
│  Mutex       │  Every mutex unlock:          │  Lock hold time (ns)         │
│              │  record hold time + stack     │  Wide = contention culprit   │
│              │  (needs SetMutexProfileFraction│                             │
├──────────────┼───────────────────────────────┼──────────────────────────────┤
│  Goroutine   │  Runtime tracks all           │  COUNT of goroutines         │
│              │  goroutines at all times      │  Wide = most goroutines      │
│              │  (endpoint dumps current)     │  stuck at that location      │
└──────────────┴───────────────────────────────┴──────────────────────────────┘
```

---

### Memory Leak Detection — Diff Two Snapshots

```
T=0h  →  curl -o heap_t0.prof "localhost:6060/debug/pprof/heap?gc=1"
            [Memory: Cache=50MB, DB pool=20MB, Handlers=30MB]

         // 1 hour of production traffic passes...

T=1h  →  curl -o heap_t1.prof "localhost:6060/debug/pprof/heap?gc=1"
            [Memory: Cache=230MB, DB pool=20MB, Handlers=30MB]

go tool pprof -http=:8081 -diff_base heap_t0.prof heap_t1.prof

DIFF flame graph (shows only WHAT GREW):
┌────────────────────────────────────────────────────────┐
│              +180MB (total growth)                     │
├────────────────────────────────────────────────────────┤
│         Cache.Set()  +180MB  ←←← THIS IS THE LEAK     │
│              └── map.assign  +180MB                    │
│                    └── runtime.mallocgc                │
├──────────────┬─────────────────────────────────────────┤
│  DB pool  0  │   Handlers  0   ← not leaking, ignore  │
└──────────────┴─────────────────────────────────────────┘

Single snapshot = can't tell you what's GROWING
Diff of two snapshots = shows exactly what accumulated
```

---

### Method 1: `pprof` via HTTP (Most Common in Production)

Add this one import to your main app:

```go
import _ "net/http/pprof"

func main() {
    // start pprof server on a separate port
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()

    // your normal app code...
}
```

Now hit these endpoints in browser or `curl`:

```bash
# CPU profile — runs for 30 seconds, saves profile
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Memory (heap) profile
go tool pprof http://localhost:6060/debug/pprof/heap

# Goroutine profile
go tool pprof http://localhost:6060/debug/pprof/goroutine

# Block profile (channel/mutex waits)
go tool pprof http://localhost:6060/debug/pprof/block

# Mutex profile
go tool pprof http://localhost:6060/debug/pprof/mutex

# Download raw profile file
curl http://localhost:6060/debug/pprof/heap > heap.prof
```

---

### Method 2: Profiling in Tests / Benchmarks

```bash
# Run benchmark and save CPU profile
go test -bench=. -cpuprofile=cpu.prof

# Run benchmark and save memory profile
go test -bench=. -memprofile=mem.prof

# Then analyze
go tool pprof cpu.prof
go tool pprof mem.prof
```

---

### Method 3: Manual Profiling in Code

```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // CPU profiling
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // ... your code runs here ...

    // Memory profiling (at end)
    mf, _ := os.Create("mem.prof")
    defer pprof.WriteHeapProfile(mf)
}
```

---

### Analyzing a Profile — `pprof` Commands

```bash
go tool pprof cpu.prof
```

Inside the pprof interactive shell:

| Command | What It Shows |
|---------|--------------|
| `top` | Top 10 functions by CPU time |
| `top 20` | Top 20 functions |
| `list funcName` | Line-by-line breakdown of a function |
| `web` | Opens flame graph in browser (requires graphviz) |
| `tree` | Shows call tree |
| `help` | All commands |

```
(pprof) top
Showing nodes accounting for 2.5s, 83% of 3s total
      flat  flat%   sum%        cum   cum%
     1.5s  50.0%  50.0%      1.5s  50.0%  runtime.mallocgc
     0.5s  16.7%  66.7%      0.5s  16.7%  main.heavyComputation
     0.3s  10.0%  76.7%      0.8s  26.7%  main.processData
```

- **flat** = time spent IN this function
- **cum** = time spent IN this function + everything it called

---

### Flame Graph (Visual — Best for CPU)

```bash
# Generate flame graph in browser
go tool pprof -http=:8080 cpu.prof
```

Opens a web UI with:
- **Flame graph** — wide bars = more CPU time
- **Top** — sorted list of hottest functions
- **Source** — annotated source code
- **Graph** — call graph

**How to read a flame graph:**
```
Wide bar = more CPU time spent here → optimize this!
Narrow bar = fast, not a bottleneck

main
  └── processData (wide — slow!)
        └── json.Marshal (very wide — THIS is the bottleneck)
```

---

### Common Profiling Scenarios

#### Scenario 1: High CPU Usage

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
(pprof) top
# → find which function uses the most CPU
# → look at list <funcname> for line-level detail
```

Common causes: tight loops, string concatenation, JSON marshaling, regex, sorting.

---

#### Scenario 2: High Memory / OOM

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
(pprof) top
# → find which code allocates the most
```

Common causes: large allocations in loops, not reusing buffers, caching without limits.

**Fix patterns:**
```go
// ❌ allocates new buffer every call
func process(data []byte) []byte {
    buf := make([]byte, 1024)  // new allocation every time
    // ...
}

// ✅ reuse via sync.Pool
var bufPool = sync.Pool{
    New: func() interface{} { return make([]byte, 1024) },
}

func process(data []byte) []byte {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf)
    // ...
}
```

---

### Memory (Heap) Profiling — Deep Internals

#### CPU vs Heap — How Collection Differs

```
CPU Profile:   You hit URL → runtime starts sampling → 30s → stops
                              ↑ ON DEMAND, zero overhead normally

Heap Profile:  Runtime tracks EVERY allocation 24/7 from process start
                              ↑ ALWAYS ON (tiny overhead)
               You hit URL → runtime takes a SNAPSHOT of current state
                              ↑ INSTANT — no waiting, no time window needed
```

**How every allocation gets recorded:**

```
Your code:   make([]byte, 4096)
                    │
                    ▼
runtime.mallocgc() runs
                    │
                    ├── allocates 4096 bytes on heap
                    │
                    └── checks: should I sample this?
                        MemProfileRate = 512KB default
                        (roughly 1 record per 512KB allocated)
                        │
                        ▼  YES — records into runtime's internal hash map:
                        {
                          bytes:  4096,
                          count:  1,
                          stack:  [handleOrder → buildResponse → makeSlice],
                        }
```

---

#### Capturing Peak Traffic — 3 Strategies

**Strategy 1: Hit /heap during the actual spike**
```bash
# Monitor → see memory spike → immediately run:
curl -o heap_peak.prof "http://localhost:6060/debug/pprof/heap?gc=1"
# gc=1 forces GC first → shows only LIVE objects (freed ones disappear)
```

**Strategy 2: Use `/allocs` — captures EVERYTHING that ever ran**
```bash
# Unlike /heap (current live objects), /allocs shows what EVER was allocated
# including allocations that were already freed by GC
# → Perfect for understanding peak traffic that already happened
curl http://localhost:6060/debug/pprof/allocs
```

**Strategy 3: Auto-capture when memory threshold crossed**
```go
go func() {
    ticker := time.NewTicker(15 * time.Second)
    for range ticker.C {
        var ms runtime.MemStats
        runtime.ReadMemStats(&ms)

        if ms.HeapInuse > threshold {  // e.g. 80% of container limit
            f, _ := os.Create(fmt.Sprintf("heap_%s.prof", time.Now().Format("150405")))
            runtime.GC()                 // force GC for accurate live-object view
            pprof.WriteHeapProfile(f)
            f.Close()
            log.Printf("Auto-captured heap profile: memory at %dMB", ms.HeapInuse/1024/1024)
        }
    }
}()
```

---

#### What Heap Profiling Actually Tells You

```
┌──────────────────────────────────────────────────────────────────────┐
│  WHAT YOU GET FROM HEAP PROFILING                                    │
├──────────────────────────────────────────────────────────────────────┤
│  ✅  Which FUNCTION allocated the most memory                         │
│  ✅  Which LINE inside the function is the allocation site            │
│  ✅  How many BYTES total were allocated from that site               │
│  ✅  How many TIMES that allocation happened (count)                  │
│  ✅  The full CALL CHAIN that led to the allocation                   │
│                                                                      │
│  ❌  Individual variable values (what data is stored)                │
│  ❌  Per-object sizes (only aggregates by call site)                 │
│  ❌  Memory freed/GC'd (use /allocs for that)                        │
└──────────────────────────────────────────────────────────────────────┘
```

---

#### Complex Real Example — Full Heap Analysis

```go
func (s *Server) handleGetDashboard(w http.ResponseWriter, r *http.Request) {
    userID := getUserID(r)

    user   := s.db.GetUser(userID)        // allocates User struct
    orders := s.db.GetOrders(userID)      // allocates []Order (1000 items)

    report := buildReport(user, orders)   // allocates Report struct
    data, _ := json.Marshal(report)       // allocates []byte
    w.Write(data)
}

func buildReport(user User, orders []Order) Report {
    lines := make([]string, 0, len(orders))   // allocates string slice

    for _, o := range orders {
        // fmt.Sprintf IN A LOOP = MEMORY KILLER
        line := fmt.Sprintf(
            "Order#%d: %s × %d = $%.2f on %s",
            o.ID, o.Item, o.Qty, o.Total, o.Date.Format(time.RFC3339),
        )
        lines = append(lines, line)
    }

    summary := strings.Join(lines, "\n")  // allocates one big string
    return Report{User: user.Name, Summary: summary, Count: len(orders)}
}
```

**Heap flame graph (`alloc_space` view):**

```
go tool pprof -http=:8081 -sample_index=alloc_space \
    "http://localhost:6060/debug/pprof/allocs"

┌──────────────────────────────────────────────────────────────────────────────┐
│                   handleGetDashboard  (1000MB = 100%)                        │
├──────────┬────────────────────────────────────────┬───────────────────────── ┤
│  GetUser │        buildReport  (751MB = 75%)       │  json.Marshal (150MB)   │
│  (50MB)  ├────────────────────────┬───────────────┤                          │
│ GetOrders│  fmt.Sprintf (450MB)   │ strings.Join  │                          │
│  (50MB)  │  ← 45% of ALL memory! │   (301MB)     │                          │
│          ├────────────────────────┤               │                          │
│          │  fmt.(*pp).doPrintf    │               │                          │
│          │  runtime.mallocgc ←leaf│               │                          │
└──────────┴────────────────────────┴───────────────┴──────────────────────────┘
WIDTH = bytes allocated
```

**Top view:**
```
flat     flat%    cum      cum%    function
450MB    45.0%    450MB    45.0%  fmt.(*pp).doPrintf          ← fmt.Sprintf internals
301MB    30.1%    751MB    75.1%  main.buildReport            ← YOUR function
150MB    15.0%    901MB    90.1%  encoding/json.Marshal
 50MB     5.0%    951MB    95.1%  database/sql.(*Rows).Scan
```

**Source view (click `buildReport` → see line-by-line):**
```
main/handler.go
      .        .   52: func buildReport(user User, orders []Order) Report {
    1MB      1MB   53:     lines := make([]string, 0, len(orders))
      .        .   54:
      .        .   55:     for _, o := range orders {
  450MB    450MB   56:         line := fmt.Sprintf(          ← THIS LINE — the culprit
      .        .   57:             "Order#%d: %s × %d = $%.2f on %s",
      .        .   58:             o.ID, o.Item, o.Qty, o.Total, o.Date.Format(...),
      .        .   59:         )
      .        .   60:         lines = append(lines, line)
      .        .   61:     }
  300MB    300MB   62:     summary := strings.Join(lines, "\n")
      .        .   63:     return Report{...}
```

**The fix — eliminate per-loop allocations:**
```go
func buildReport(user User, orders []Order) Report {
    // ✅ strings.Builder — ONE allocation, grow in place
    var sb strings.Builder
    sb.Grow(len(orders) * 60) // pre-allocate estimated capacity

    for i, o := range orders {
        if i > 0 {
            sb.WriteByte('\n')
        }
        // ✅ fmt.Fprintf writes directly — no intermediate string
        fmt.Fprintf(&sb, "Order#%d: %s × %d = $%.2f", o.ID, o.Item, o.Qty, o.Total)
    }

    return Report{User: user.Name, Summary: sb.String(), Count: len(orders)}
}
```

**Result:**
```
Before: fmt.Sprintf loop → 450MB per 1000 requests
After:  strings.Builder  →  30MB per 1000 requests   ← 94% reduction ✅
```

---

#### Scenario 3: Goroutine Leak

```bash
go tool pprof http://localhost:6060/debug/pprof/goroutine
(pprof) top
# → count is growing over time → goroutine leak
(pprof) list main.someFunc
# → shows where goroutines are stuck
```

Common cause: goroutine waiting on channel that never receives data.

```go
// ❌ goroutine leak — nobody closes ch
func leaky() {
    ch := make(chan int)
    go func() {
        v := <-ch  // blocked forever if nobody sends ← LEAK
        fmt.Println(v)
    }()
    // ch never gets a value
}

// ✅ use context or done channel
func safe(ctx context.Context) {
    ch := make(chan int)
    go func() {
        select {
        case v := <-ch:
            fmt.Println(v)
        case <-ctx.Done():
            return  // goroutine exits cleanly
        }
    }()
}
```

---

#### Scenario 4: Mutex Contention

```go
// Enable mutex profiling (off by default)
import "runtime"
runtime.SetMutexProfileFraction(1)  // collect all mutex events
```

```bash
go tool pprof http://localhost:6060/debug/pprof/mutex
(pprof) top
# → shows which mutexes are held longest
```

---

### Benchmarking — Before You Profile

Write benchmarks to measure performance:

```go
// benchmark_test.go
func BenchmarkMyFunc(b *testing.B) {
    for i := 0; i < b.N; i++ {
        myFunc()  // Go automatically picks N to get stable results
    }
}
```

```bash
# Run benchmark
go test -bench=BenchmarkMyFunc -benchmem

# Output:
# BenchmarkMyFunc-8   500000   2345 ns/op   128 B/op   3 allocs/op
#                      ↑         ↑             ↑           ↑
#                   iterations  time/op   bytes/op   allocs/op
```

---

### Escape Analysis — Check What Allocates to Heap

```bash
go build -gcflags="-m" ./...
# or more verbose:
go build -gcflags="-m -m" ./...
```

Output:
```
./main.go:12:6: x escapes to heap    ← this causes GC pressure
./main.go:18:6: y does not escape    ← stack allocation, fast
```

Heap allocations = GC work. Reduce them for better performance.

---

### Profiling Workflow (Step by Step)

```
1. Identify the symptom
   → High CPU? High memory? Slow response times? Goroutine count growing?

2. Enable profiling
   → Add net/http/pprof import OR use -cpuprofile flag

3. Generate load
   → Run your actual workload while profiling

4. Collect the profile
   → curl or go tool pprof <url>

5. Analyze
   → top, list, web (flame graph)

6. Find the bottleneck
   → Wide bar in flame graph = hotspot

7. Fix it
   → Optimize the specific function/line

8. Benchmark before & after
   → Confirm improvement with go test -bench
```

---

### Tools Summary

| Tool | Command | Use For |
|------|---------|---------|
| `pprof` HTTP | `import _ "net/http/pprof"` | Live production profiling |
| `pprof` CLI | `go tool pprof <file>` | Analyze saved profiles |
| Flame graph | `go tool pprof -http=:8080` | Visual CPU analysis |
| Benchmarks | `go test -bench=. -benchmem` | Measure performance |
| Escape analysis | `go build -gcflags="-m"` | Find heap allocations |
| Trace | `go tool trace` | Goroutine timeline |

---

### Interview Points 🎯

1. **pprof is built into Go's standard library** — no external tools needed
2. **CPU profile** = where time is spent; **heap profile** = where memory is allocated
3. **Flame graph** = best way to visually find bottlenecks (wide bar = slow)
4. **`flat` vs `cum`** — flat is time IN the function; cum includes everything it called
5. **Profile under real load** — profiling an idle server tells you nothing
6. **Always benchmark before and after** — prove the optimization actually helped
7. **Goroutine profile** = best way to detect goroutine leaks in production

---

---

## Part 3: Profiling in Production — Deep Dive with Real Examples

---

### The Production Setup Pattern (Complete Boilerplate)

This is what a real production service looks like with profiling wired in correctly:

```go
package main

import (
    "context"
    "fmt"
    "log"
    "net/http"
    _ "net/http/pprof" // registers /debug/pprof/* on DefaultServeMux
    "os"
    "os/signal"
    "runtime"
    "syscall"
    "time"
)

func main() {
    // ✅ Step 1: Enable block + mutex profiling (disabled by default)
    // Only enable during active debugging — they add continuous overhead
    runtime.SetBlockProfileRate(1000)   // record blocks >= 1 microsecond
    runtime.SetMutexProfileFraction(10) // sample 1 in 10 mutex events

    // ✅ Step 2: Start profiling server on localhost ONLY (never public port)
    go func() {
        log.Println("Profiler listening on localhost:6060")
        // nil mux = uses DefaultServeMux, which pprof registered on
        if err := http.ListenAndServe("localhost:6060", nil); err != nil {
            log.Printf("profiler server failed: %v", err)
        }
    }()

    // ✅ Step 3: Start your real application server on a different port
    appMux := http.NewServeMux()
    appMux.HandleFunc("/api/process", processHandler)
    appMux.HandleFunc("/health", healthHandler)

    srv := &http.Server{
        Addr:    ":8080",
        Handler: appMux,
    }

    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)

    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()

    <-quit
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    srv.Shutdown(ctx)
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    // Also expose goroutine count in health — useful for detecting leaks
    fmt.Fprintf(w, `{"status":"ok","goroutines":%d}`, runtime.NumGoroutine())
}

func processHandler(w http.ResponseWriter, r *http.Request) {
    // Real work goes here
    w.Write([]byte("processed"))
}
```

---

### Real Scenario 1: "Our API Latency Jumped From 20ms to 300ms"

#### Symptom
P99 latency went from 20ms to 300ms after a deploy. CPU looks fine (60%). No errors in logs.

#### Step 1 — CPU profile first (it's free and fast)

```bash
# Collect 30s CPU profile WHILE sending real traffic
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/profile?seconds=30"
```

**Flame graph shows:** `encoding/json.Marshal` takes 45% of CPU.

#### Step 2 — Find the code

```go
// ❌ The culprit — marshaling a huge struct on every request
type UserProfile struct {
    ID          int
    Name        string
    Preferences map[string]interface{} // 200+ keys
    History     []Event                // 1000+ items
    Metadata    map[string]string
}

func getProfile(w http.ResponseWriter, r *http.Request) {
    user := fetchUser(r.Context(), getUserID(r))
    
    // This marshals the ENTIRE struct including 1000-item history every time
    json.NewEncoder(w).Encode(user)  // ← hot path bottleneck
}
```

#### Step 3 — Fix and measure

```go
// ✅ Fix 1: Only send what the client needs
type UserProfileResponse struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
    // Omit History — client paginates separately
}

func getProfile(w http.ResponseWriter, r *http.Request) {
    user := fetchUser(r.Context(), getUserID(r))
    resp := UserProfileResponse{ID: user.ID, Name: user.Name}
    json.NewEncoder(w).Encode(resp)
}

// ✅ Fix 2: If you must marshal large objects frequently, use faster JSON
// import "github.com/goccy/go-json"
// json.NewEncoder(w).Encode(resp)  // same API, 3-5x faster
```

**Before:** P99 = 300ms | **After:** P99 = 18ms ✅

---

### Real Scenario 2: "Memory Grows 200MB/Hour and Never Comes Down"

#### Symptom
Service starts at 150MB RSS. After 3 hours under load: 750MB. Restarting fixes it temporarily.

#### Step 1 — Take two heap snapshots, diff them

```bash
# Snapshot 1 — when service is healthy (startup)
curl -o heap_t0.prof "http://localhost:6060/debug/pprof/heap?gc=1"

# Wait 1 hour under production load
sleep 3600

# Snapshot 2 — when memory has grown
curl -o heap_t1.prof "http://localhost:6060/debug/pprof/heap?gc=1"

# DIFF — positive numbers = what grew
go tool pprof -http=:8081 -diff_base heap_t0.prof heap_t1.prof
```

**Top shows:** `main.(*Cache).Set` → `bytes.makeSlice` — 180MB growth

#### Step 2 — Find the leak

```go
// ❌ Unbounded in-memory cache — never evicts
type Cache struct {
    mu    sync.RWMutex
    items map[string][]byte // grows forever
}

func (c *Cache) Set(key string, val []byte) {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    // BUG: no size limit, no TTL, no eviction
    // Every unique key accumulates forever
    c.items[key] = val
}

// The cache is called with user-generated keys:
cache.Set(fmt.Sprintf("user:%d:query:%s", userID, queryString), result)
// → millions of unique keys over time
```

#### Step 3 — Fix with bounded cache + TTL

```go
// ✅ Fix: Use a proper LRU cache with size limit
import "github.com/hashicorp/golang-lru/v2"

type Cache struct {
    lru *lru.Cache[string, []byte]
}

func NewCache(maxEntries int) *Cache {
    c, _ := lru.New[string, []byte](maxEntries)
    return &Cache{lru: c}
}

func (c *Cache) Set(key string, val []byte) {
    c.lru.Add(key, val) // automatically evicts oldest when full
}

func (c *Cache) Get(key string) ([]byte, bool) {
    return c.lru.Get(key)
}

// Initialize with max 10,000 entries (~100MB cap)
var userCache = NewCache(10_000)
```

**Before:** +200MB/hour | **After:** Stable at ~120MB ✅

---

### Real Scenario 3: "Goroutine Count Keeps Growing — Service OOMs After 24h"

#### Symptom
`runtime.NumGoroutine()` is 200 at startup, 50,000 after 24 hours. Eventually OOM.

#### Step 1 — Goroutine dump

```bash
curl "http://localhost:6060/debug/pprof/goroutine?debug=2" > goroutine_dump.txt
```

**Dump shows 49,000 goroutines stuck at:**
```
goroutine 12345 [chan receive, 23 hours]:
main.processJob(0xc000123456)
    /app/worker.go:45 +0x68
```

#### Step 2 — Find the leak pattern

```go
// ❌ Classic goroutine leak — worker goroutine blocks on channel
// when context is cancelled but nobody closes the results channel

func processJob(ctx context.Context, jobID string) {
    results := make(chan Result) // unbuffered channel
    
    // Launch worker goroutine
    go func() {
        result := doHeavyWork(jobID) // takes 30 seconds
        results <- result             // ← BLOCKED HERE if caller already returned
    }()
    
    // Timeout after 5 seconds
    select {
    case r := <-results:
        handleResult(r)
    case <-ctx.Done():
        return // ← function returns, but goroutine is still running!
               // goroutine is stuck at "results <- result" forever
    }
}

// Called thousands of times per hour → thousands of leaked goroutines
```

#### Step 3 — Fix with buffered channel + context propagation

```go
// ✅ Fix 1: Buffered channel so goroutine can always send and exit
func processJob(ctx context.Context, jobID string) {
    results := make(chan Result, 1) // buffered — goroutine won't block
    
    go func() {
        result := doHeavyWork(jobID)
        results <- result // goroutine exits cleanly even if nobody reads
    }()
    
    select {
    case r := <-results:
        handleResult(r)
    case <-ctx.Done():
        return // goroutine will still finish and send, but chan is buffered
    }
}

// ✅ Fix 2: Pass context into the work so it can be cancelled early
func processJob(ctx context.Context, jobID string) {
    results := make(chan Result, 1)
    
    go func() {
        result, err := doHeavyWorkWithContext(ctx, jobID) // respects cancellation
        if err != nil {
            return // context was cancelled, goroutine exits
        }
        select {
        case results <- result:
        case <-ctx.Done():
        }
    }()
    
    select {
    case r := <-results:
        handleResult(r)
    case <-ctx.Done():
        return
    }
}
```

#### Step 4 — Add goroutine count to metrics (prevent recurrence)

```go
// In your metrics collection goroutine (runs every 30s)
go func() {
    ticker := time.NewTicker(30 * time.Second)
    for range ticker.C {
        goroutines := runtime.NumGoroutine()
        
        // Emit to Prometheus / DataDog / whatever you use
        metrics.Gauge("app.goroutines", float64(goroutines))
        
        // Alert if growing dangerously
        if goroutines > 10_000 {
            log.Printf("WARNING: goroutine count is %d — possible leak", goroutines)
        }
    }
}()
```

**Before:** 50,000 goroutines after 24h | **After:** Stable at ~200 ✅

---

### Real Scenario 4: "High Latency But CPU Is Only 30% — Must Be Contention"

#### Symptom
Average latency is 500ms. CPU is at 30%. Adding more CPU doesn't help. `top` in pprof shows nothing obvious.

**This pattern = goroutines are waiting, not computing → block/mutex profile**

#### Step 1 — Block profile (goroutines spending time waiting)

```bash
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/block"
```

**Top shows:** `sync.(*RWMutex).RLock` — 85% of blocking time

#### Step 2 — Mutex profile (who is holding the lock)

```bash
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/mutex"
```

**Top shows:** `main.(*RateLimiter).Allow` is holding the write lock during every request

#### Step 3 — Find the code

```go
// ❌ Global RWMutex protecting a token bucket — every request acquires write lock
type RateLimiter struct {
    mu     sync.RWMutex
    tokens map[string]int // userID → remaining tokens
    reset  map[string]time.Time
}

func (rl *RateLimiter) Allow(userID string) bool {
    rl.mu.Lock()   // ← WRITE lock for every request — blocks everything else
    defer rl.mu.Unlock()
    
    // Refill if window expired
    if time.Now().After(rl.reset[userID]) {
        rl.tokens[userID] = 100
        rl.reset[userID] = time.Now().Add(time.Minute)
    }
    
    if rl.tokens[userID] <= 0 {
        return false
    }
    rl.tokens[userID]--
    return true
}

// With 1000 concurrent requests, all 1000 queue up for this one lock
```

#### Step 4 — Fix with sharding

```go
// ✅ Fix: Shard the limiter — 256 independent buckets, 256x less contention
const numShards = 256

type RateLimiterShard struct {
    mu     sync.Mutex
    tokens map[string]int
    reset  map[string]time.Time
}

type RateLimiter struct {
    shards [numShards]RateLimiterShard
}

func shardIndex(userID string) int {
    h := fnv.New32a()
    h.Write([]byte(userID))
    return int(h.Sum32()) % numShards
}

func (rl *RateLimiter) Allow(userID string) bool {
    shard := &rl.shards[shardIndex(userID)]
    
    shard.mu.Lock() // only locks 1/256th of traffic
    defer shard.mu.Unlock()
    
    if time.Now().After(shard.reset[userID]) {
        shard.tokens[userID] = 100
        shard.reset[userID] = time.Now().Add(time.Minute)
    }
    
    if shard.tokens[userID] <= 0 {
        return false
    }
    shard.tokens[userID]--
    return true
}
```

**Before:** 500ms average | **After:** 22ms average ✅

---

### Real Scenario 5: Automated Memory Profile When Nearing OOM

For incidents you can't be online to catch manually:

```go
package autoProfiler

import (
    "bytes"
    "fmt"
    "log"
    "runtime"
    "runtime/pprof"
    "time"
    
    // reads cgroup memory limit (works in Kubernetes pods)
    "github.com/KimMachineGun/automemlimit/memlimit"
)

var memLimit uint64

func init() {
    limit, err := memlimit.FromCgroup()
    if err != nil || limit == 0 {
        memLimit = 2 * 1024 * 1024 * 1024 // default 2GB
    } else {
        memLimit = uint64(limit)
    }
    log.Printf("Auto-profiler: memory limit = %d MB", memLimit/1024/1024)
}

// StartAutoProfiler captures heap profiles automatically when memory
// exceeds 80% of the container's cgroup limit.
func StartAutoProfiler(ctx context.Context, uploadFn func(name string, data []byte)) {
    threshold := float64(memLimit) * 0.80
    
    var (
        lastCapture time.Time
        minInterval = 5 * time.Minute // don't capture more than once per 5 minutes
    )
    
    go func() {
        ticker := time.NewTicker(15 * time.Second)
        defer ticker.Stop()
        
        for {
            select {
            case <-ctx.Done():
                return
            case <-ticker.C:
                var ms runtime.MemStats
                runtime.ReadMemStats(&ms)
                
                inUse := ms.HeapInuse + ms.StackInuse
                
                if float64(inUse) > threshold && time.Since(lastCapture) > minInterval {
                    lastCapture = time.Now()
                    
                    log.Printf("Auto-profiler: memory at %dMB (%.0f%% of limit), capturing heap",
                        inUse/1024/1024,
                        float64(inUse)/float64(memLimit)*100,
                    )
                    
                    // Force GC to get accurate live-object picture
                    runtime.GC()
                    
                    var buf bytes.Buffer
                    if err := pprof.WriteHeapProfile(&buf); err != nil {
                        log.Printf("Auto-profiler: failed to write heap: %v", err)
                        continue
                    }
                    
                    name := fmt.Sprintf("heap_%s.prof", time.Now().Format("20060102_150405"))
                    uploadFn(name, buf.Bytes()) // upload to S3/GCS/etc.
                }
            }
        }
    }()
}
```

**Usage in `main.go`:**
```go
func main() {
    ctx := context.Background()
    
    autoProfiler.StartAutoProfiler(ctx, func(name string, data []byte) {
        // Upload to S3
        s3Client.PutObject(ctx, &s3.PutObjectInput{
            Bucket: aws.String("my-profiling-bucket"),
            Key:    aws.String("profiles/" + name),
            Body:   bytes.NewReader(data),
        })
        log.Printf("Uploaded profile: %s (%d bytes)", name, len(data))
    })
    
    // ... rest of app startup
}
```

---

### The Profiling Decision Tree

```
Service is slow / high memory / high goroutines?
│
├── High CPU usage?
│   └── → CPU profile: go tool pprof -http=:8081 "localhost:6060/debug/pprof/profile?seconds=30"
│       ├── runtime.mallocgc in top? → Fix allocations (sync.Pool, pre-allocate)
│       ├── json.Marshal in top?    → Use faster JSON library
│       ├── gcBgMarkWorker > 15%?   → Tune GOGC / GOMEMLIMIT
│       └── Syscall dominating?     → It's I/O-bound → check block profile
│
├── Memory growing without bound?
│   └── → Heap diff: snapshot at T0 and T1, diff with -diff_base
│       ├── Same call site in multiple diffs?      → That's your leak
│       └── Cache/map growing? → Add size limit (LRU) and TTL
│
├── Goroutine count growing over time?
│   └── → Goroutine dump: curl "localhost:6060/debug/pprof/goroutine?debug=2"
│       ├── "chan receive" entries piling up?  → Channel nobody closes
│       └── Context cancellation not honored? → Pass ctx into goroutine work
│
├── High latency but LOW CPU (< 50%)?
│   ├── → Block profile first (what is waiting)
│   └── → Mutex profile second (who causes the wait)
│       ├── RWMutex.Lock in block profile?   → Shard the data structure
│       ├── DB conn in block profile?        → Pool exhausted → add metrics
│       └── HTTP roundTrip in block profile? → MaxIdleConnsPerHost too low
│
└── Intermittent spikes, nothing in pprof?
    └── → go tool trace (sees sub-millisecond GC pauses & scheduler delays)
        └── Or Go 1.25+ Flight Recorder for post-incident snapshots
```

---

### Quick Commands Reference Card

```bash
# ─── COLLECT ─────────────────────────────────────────────────────────────
# CPU (30s window — always collect under load)
curl -o cpu.prof "http://localhost:6060/debug/pprof/profile?seconds=30"

# Heap (with GC forced first — shows live objects)
curl -o heap.prof "http://localhost:6060/debug/pprof/heap?gc=1"

# Allocs (GC pressure — what allocates, including already-freed)
curl -o allocs.prof "http://localhost:6060/debug/pprof/allocs"

# Goroutine dump (human readable)
curl "http://localhost:6060/debug/pprof/goroutine?debug=2" > goroutines.txt

# Block (must have SetBlockProfileRate enabled)
curl -o block.prof "http://localhost:6060/debug/pprof/block"

# Mutex (must have SetMutexProfileFraction enabled)
curl -o mutex.prof "http://localhost:6060/debug/pprof/mutex"

# Execution trace (5 seconds)
curl -o trace.out "http://localhost:6060/debug/pprof/trace?seconds=5"

# ─── ANALYZE ─────────────────────────────────────────────────────────────
# Open any profile as web flame graph
go tool pprof -http=:8081 cpu.prof

# Open directly from live service
go tool pprof -http=:8081 "http://localhost:6060/debug/pprof/profile?seconds=30"

# Diff two heap profiles (memory leak detection)
go tool pprof -http=:8081 -diff_base heap_t0.prof heap_t1.prof

# Heap with specific sample type
go tool pprof -http=:8081 -sample_index=inuse_space heap.prof

# Analyze execution trace
go tool trace trace.out

# ─── PPROF INTERACTIVE SHELL ─────────────────────────────────────────────
go tool pprof cpu.prof
(pprof) top10              # top 10 by flat time
(pprof) top10 -cum         # top 10 by cumulative time
(pprof) list processData   # line-by-line for function "processData"
(pprof) web                # open SVG call graph
(pprof) tree               # text call tree

# ─── IN TESTS ────────────────────────────────────────────────────────────
go test -bench=. -cpuprofile=cpu.prof -memprofile=mem.prof ./...
go tool pprof -http=:8081 cpu.prof
```

---

### Production Safety Rules (Summary)

| Rule | Why |
|---|---|
| Bind profiler to `localhost:6060` only | Goroutine dump exposes internals; profiling adds load |
| Keep block/mutex profiling OFF by default | They add continuous overhead to every lock/channel op |
| 30-second minimum for CPU profiles | Under 10s the sampling statistics get noisy |
| Always profile under realistic load | Profiling an idle server tells you what an idle server does |
| One change at a time, measure after each | Can't attribute improvement if you change 5 things at once |
| Add `runtime.NumGoroutine()` to your metrics | Goroutine leaks are invisible until they OOM you |
| Use `-diff_base` for memory leaks | Single heap snapshot can't tell you what's growing |
| Profile the production binary | Disabling inlining profiles a different program than prod |
