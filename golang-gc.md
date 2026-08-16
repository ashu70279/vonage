# How Go's Garbage Collector Works

> Extracted from the Go Runtime internals — focused on GC algorithm, concurrency, and performance.

---

## What Problem Does GC Solve?

```
Without GC (C/C++):
  You allocate memory → you MUST free it manually
  Forget to free → memory leak (program grows forever)
  Free too early → use-after-free bug (crash/security hole)

With GC (Go/Java/Python):
  You allocate memory → GC automatically finds and frees unused memory
  You never call free() — GC does it for you
```

---

## Go's GC Algorithm: Tri-Color Mark & Sweep

Go uses a **concurrent, tri-color mark-and-sweep** garbage collector.

### The Three Colors

```
Every object on the heap gets one of three colors:

⬜ WHITE  = "Not yet visited" → candidate for collection (garbage)
🔲 GREY   = "Found, but children not yet scanned"
⬛ BLACK  = "Fully scanned, keep this object"
```

---

### Phase 1: Mark Phase (Find what's alive)

```mermaid
flowchart TD
    A[Start: All objects are WHITE ⬜] --> B[GC finds ROOT objects\nglobal vars, goroutine stacks, registers]
    B --> C[Color roots GREY 🔲]
    C --> D[Pick a GREY object]
    D --> E[Scan its children/references]
    E --> F[Color children GREY 🔲]
    F --> G[Color scanned object BLACK ⬛]
    G --> H{Any GREY objects left?}
    H -->|Yes| D
    H -->|No| I[Mark phase complete]
    I --> J[All WHITE objects = GARBAGE!]
```

---

### Phase 2: Sweep Phase (Free the garbage)

```mermaid
flowchart LR
    A[Sweep through heap] --> B{Object color?}
    B -->|⬛ BLACK| C[Keep it\nReset to WHITE for next cycle]
    B -->|⬜ WHITE| D[FREE this memory\nIt is garbage! ✅]
    C --> E[Next object]
    D --> E
    E --> A
```

---

## Full GC Cycle — Step by Step

```
HEAP at start of GC cycle:

  [A]──►[B]──►[C]        [D]──►[E]
   │
   └────►[F]──►[G]        [H]

  ROOT = [A], [D]   (everything reachable from roots = alive)

STEP 1: Color roots GREY
  [A]🔲  [B]⬜  [C]⬜    [D]🔲  [E]⬜
  [F]⬜  [G]⬜            [H]⬜

STEP 2: Scan A → finds B, F → color GREY, A becomes BLACK
  [A]⬛  [B]🔲  [C]⬜    [D]🔲  [E]⬜
  [F]🔲  [G]⬜            [H]⬜

STEP 3: Scan B → finds C → C becomes GREY, B becomes BLACK
  [A]⬛  [B]⬛  [C]🔲    [D]🔲  [E]⬜
  [F]🔲  [G]⬜            [H]⬜

STEP 4: Scan C → no children → C becomes BLACK
STEP 5: Scan F → finds G → G becomes GREY, F becomes BLACK
STEP 6: Scan G → no children → G becomes BLACK
STEP 7: Scan D → finds E → E becomes GREY, D becomes BLACK
STEP 8: Scan E → no children → E becomes BLACK

FINAL STATE:
  [A]⬛  [B]⬛  [C]⬛    [D]⬛  [E]⬛
  [F]⬛  [G]⬛            [H]⬜ ← GARBAGE! H is WHITE = unreachable

SWEEP: Free [H]'s memory ✅
```

---

## The KEY Innovation: Concurrent GC

Go's GC runs **alongside your program**, not instead of it:

```
Timeline:

Your goroutines: ████████░░████████████░░████████████████
GC goroutine:    ░░░░░░░░██████████████░░░░░░░░░░░░░░░░░░
STW pauses:              ▲            ▲
                     (~100μs)      (~100μs)

STW = Stop-The-World (everything pauses briefly)
██ = running
░░ = paused/idle

Total stop-the-world time: < 1ms per GC cycle
```

**Two tiny STW pauses per cycle:**
1. **STW #1** (~100μs): Enable write barrier, scan goroutine stacks, find roots
2. **STW #2** (~100μs): Finish marking, disable write barrier

Everything else (marking, sweeping) runs concurrently with your code.

```mermaid
sequenceDiagram
    participant App as Your Goroutines
    participant GC as GC Goroutine
    participant STW as Stop-The-World

    App->>STW: STW pause #1 (~100 microseconds)
    Note over STW: Enable write barrier<br/>Scan goroutine stacks<br/>Find root objects
    STW->>App: Resume goroutines

    par Concurrent execution
        App->>App: Running normally (serving requests)
    and
        GC->>GC: Concurrent marking (tri-color algorithm)
    end

    App->>STW: STW pause #2 (~100 microseconds)
    Note over STW: Finish marking<br/>Disable write barrier
    STW->>App: Resume goroutines

    par Concurrent execution
        App->>App: Running normally (serving requests)
    and
        GC->>GC: Concurrent sweep (free WHITE objects)
    end

    Note over App,GC: Total STW time < 1ms per GC cycle
```

---

## Write Barrier — The Safety Mechanism

**Problem:** If GC marks objects while your program runs, your program might create new references that GC misses!

```
GC marks A as BLACK (done scanning A)
Your program then does: A.child = newObject  ← GC already scanned A!
newObject is WHITE → GC thinks it's garbage → WRONG! BUG!
```

**Solution: Write Barrier**

```go
// When your program writes a pointer:
A.child = newObject

// Go runtime secretly inserts a write barrier:
writeBarrier(A, newObject)  // tells GC: "A now points to newObject"
// GC colors newObject GREY → will scan it → won't collect it ✅
```

The write barrier is a tiny piece of code injected at every pointer write. It's the reason concurrent GC is safe.

---

## When Does GC Trigger?

```mermaid
flowchart TD
    A[Program allocates memory] --> B{Heap size doubled\nsince last GC?}
    B -->|No| A
    B -->|Yes| C[Trigger GC cycle]
    C --> D[STW pause #1\n~100 microseconds\nEnable write barrier\nScan goroutine stacks]
    D --> E[Concurrent mark phase\nRuns alongside your goroutines]
    E --> F[STW pause #2\n~100 microseconds\nFinish marking\nDisable write barrier]
    F --> G[Concurrent sweep phase\nRuns alongside your goroutines]
    G --> H[GC complete]
    H --> A
```

**Default trigger:** GC runs when heap doubles in size (`GOGC=100`).

```bash
# Tune GC aggressiveness:
GOGC=100   # default — GC when heap grows 100% from last collection
GOGC=200   # GC less often → more memory used, less CPU for GC
GOGC=50    # GC more often → less memory, more CPU for GC
GOGC=off   # disable GC entirely (dangerous!)
```

---

## Go GC vs Java GC — Performance Comparison

```
JAVA GC (various collectors):
┌─────────────────────────────────────────────────────────┐
│ Serial GC:      Stop-the-world 100ms - 1000ms           │
│ Parallel GC:    Stop-the-world 50ms - 500ms             │
│ G1GC (default): Stop-the-world 10ms - 200ms             │
│ ZGC (Java 15+): Stop-the-world < 1ms (similar to Go)   │
│ Shenandoah:     Stop-the-world < 1ms                    │
└─────────────────────────────────────────────────────────┘

GO GC (since Go 1.14):
┌─────────────────────────────────────────────────────────┐
│ Stop-the-world: < 1ms (typically 100–500 microseconds)  │
│ Concurrent:     YES — runs alongside your goroutines    │
│ Tuning needed:  Minimal (just GOGC env var)             │
│ Predictable:    YES — consistent low latency            │
└─────────────────────────────────────────────────────────┘
```

### Real Pause Time Numbers

```
Go GC pause times (real production data):

p50 (median):    ~100 microseconds  (0.1ms)
p95:             ~300 microseconds  (0.3ms)
p99:             ~500 microseconds  (0.5ms)
p99.9:           ~1 millisecond     (1ms)

For comparison:
Java G1GC p99:   ~10–50ms
Java ZGC p99:    ~1–2ms
Python GC:       ~10–100ms (stop-the-world)
```

---

## Go's GC Optimizations

### 1. Stack Allocation via Escape Analysis

```mermaid
flowchart TD
    A[Go compiler analyzes function] --> B{Does object escape\nthe function?}
    B -->|No - stays local| C[Allocate on STACK]
    B -->|Yes - returned as pointer\nor stored globally| D[Allocate on HEAP]
    C --> E[Freed automatically\nwhen function returns\nZERO GC overhead ✅]
    D --> F[GC must track\nand collect it later]
    style C fill:#90EE90
    style E fill:#90EE90
    style D fill:#FFB6C1
    style F fill:#FFB6C1
```

```go
func foo() *int {
    x := 42
    return &x      // x ESCAPES to heap → GC must manage it
}

func bar() int {
    x := 42
    return x       // x stays on STACK → freed automatically, NO GC needed!
}
```

Go compiler does **escape analysis** — if an object doesn't escape the function, it goes on the **stack** (automatically freed when function returns, zero GC overhead).

---

### 2. Object Pooling to Reduce GC Pressure

```go
// sync.Pool — reuse objects instead of allocating new ones
var pool = sync.Pool{
    New: func() interface{} { return &MyStruct{} },
}

obj := pool.Get().(*MyStruct)  // reuse existing object
// use obj...
pool.Put(obj)  // return to pool instead of letting GC collect it
```

---

### 3. GOGC Tuning for Low Latency

```go
import "runtime/debug"

// For latency-sensitive services (accept more memory, less GC CPU):
debug.SetGCPercent(200)

// For memory-constrained environments (more GC, less memory):
debug.SetGCPercent(50)
```

---

## GC Summary

```mermaid
mindmap
  root((Go GC))
    Algorithm
      Tri-color Mark and Sweep
      WHITE = garbage
      GREY = scanning
      BLACK = alive
    Concurrency
      Runs alongside goroutines
      Only 2 tiny STW pauses
      Each pause less than 100 microseconds
    Performance
      STW pauses less than 1ms
      p99 around 500 microseconds
      Much better than Java G1GC
    Trigger
      Heap doubles in size
      GOGC=100 default
      Tunable via env var
    Safety
      Write barrier
      Prevents missed references
      Concurrent marking safe
    Optimizations
      Escape analysis
      Stack allocation when possible
      sync.Pool for object reuse
```

**Bottom line:** Go's GC is designed for **low-latency servers**. It trades some throughput (CPU spent on GC) for extremely predictable, sub-millisecond pause times — making Go excellent for real-time APIs and network services where consistent response times matter more than raw throughput.
