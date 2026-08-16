# Go Channels

## What is a Channel?

Channel is used for **communication between goroutines**.

- We can **send** and **receive** data in a channel
- `receive` will **wait** for `send` until data is sent to the channel
- Channels are **bidirectional** by default
- Data sent to and from a channel is always of the **same type**

---

## Syntax

```go
// Declaration
var ch chan int

// Using make (preferred)
ch := make(chan int)
```

---

## Types of Channels

### 1. Receive-Only Channel

A channel where you can **only receive** data, not send.

```go
func receiveOnlyChannel(ch <-chan int) {
    value := <-ch              // ✅ Can receive
    fmt.Println("Received:", value)

    // ch <- 10               // ❌ ERROR: Cannot send to receive-only channel
}
```

**Where are receive-only channels used?**
- Restricting access in functions to only receiving data
- Worker pools, where workers only receive tasks
- Goroutine communication, where only one part of the code can send data

---

## Unbuffered vs Buffered Channels

---

### 1️⃣ Unbuffered Channel (capacity = 0)

```go
ch := make(chan int)
```

- Has **no storage**
- Send and receive must happen **at the same time**
- Provides **synchronous communication**

**Rules:**
- Sender **waits** until receiver is ready
- Receiver **waits** until sender sends

**Example:**
```go
ch := make(chan int)

go func() {
    ch <- 10
}()

value := <-ch
fmt.Println(value)
```

**What happens internally:**
```
Sender ----(10)----> Receiver
  wait                wait
```
- If receiver is not ready → **sender blocks**
- If sender is not ready → **receiver blocks**

---

### 2️⃣ Buffered Channel

```go
ch := make(chan int, 3)   // 3 = buffer size
```

- Has **memory storage** (buffer)
- Sender and receiver are **decoupled**

**Rules:**
- Sender blocks **ONLY when buffer is full**
- Receiver blocks **ONLY when buffer is empty**

**Example:**
```go
ch := make(chan int, 2)

ch <- 1
ch <- 2

fmt.Println(<-ch)  // 1
fmt.Println(<-ch)  // 2
```

**What happens internally:**
```
Buffer: [1][2]
```
Sender can send without receiver being ready — until buffer fills.

---

## Visual Difference

**Unbuffered:**
```
Sender -----> Receiver
     (must meet at same time)
```

**Buffered:**
```
Sender -----> [Buffer] -----> Receiver
       (Buffer acts as temporary storage)
```

---

## Blocking Behaviour

| Situation               | Unbuffered        | Buffered                    |
|-------------------------|-------------------|-----------------------------|
| Send when no receiver   | ❌ blocks         | ✅ works (if buffer not full)|
| Receive when no sender  | ❌ blocks         | ❌ blocks (if empty)         |
| Acts like queue         | ❌                | ✅                           |

---

## Deadlock Examples

**Unbuffered → Deadlock:**
```go
ch := make(chan int)

ch <- 10   // blocks forever — no receiver → DEADLOCK
```

**Buffered → Works:**
```go
ch := make(chan int, 1)

ch <- 10           // stored in buffer
fmt.Println(<-ch)  // receives from buffer
```

---

## Real World Analogy

| Channel Type | Analogy         | Explanation                                   |
|--------------|-----------------|-----------------------------------------------|
| Unbuffered   | 📞 Phone call   | Sender and receiver must be present at same time |
| Buffered     | 📬 Mailbox      | Sender drops message → receiver picks later   |

---

## When To Use Which

### Use **Unbuffered** When:
You want **synchronization** between goroutines.

Examples: worker completion, signal passing, goroutine coordination

```go
done := make(chan bool)

go func() {
    fmt.Println("Work done")
    done <- true
}()

<-done  // wait for goroutine to finish
```

### Use **Buffered** When:
You want **queue behavior** / decouple sender from receiver.

Examples: worker pool, job queue, producer-consumer

```go
jobs := make(chan int, 5)
```

---

## ⚠️ Important: Buffered Channels Eventually Block Too

Even buffered channels block when the buffer is **full**.

```go
ch := make(chan int, 2)

ch <- 1
ch <- 2
ch <- 3   // ❌ BLOCKS — buffer is full
```

---

## Interview Statement 🎯

> **"Unbuffered channels provide synchronization between goroutines because send blocks until a receiver is ready. Buffered channels decouple sender and receiver by allowing messages to be stored temporarily in the buffer."**

---

## Summary Diagram

**Unbuffered:**
```
Goroutine A  -----> Goroutine B
       (sync communication)
```

**Buffered:**
```
Goroutine A  -----> [Buffer] -----> Goroutine B
```

---

## Common Interview Traps ⚠️

1. **Buffered channels can cause hidden deadlocks** — if all goroutines are blocked and buffer is full
2. **Closing channels incorrectly crashes programs** — sending to a closed channel causes panic
3. **Nil channel blocking trick** — a nil channel blocks forever (used in production for select-case disabling)

---

## Zero Values on Closed Channels & Broadcast Signals

### Default Zero Value Per Type

When you receive from a **closed, empty channel**, you always get the **zero value** of that channel's type:

| Type | Zero Value |
|------|-----------|
| `chan int` | `0` |
| `chan float64` | `0.0` |
| `chan bool` | `false` |
| `chan string` | `""` |
| `chan *T` | `nil` |
| `chan struct{}` | `struct{}{}` — empty struct, **0 bytes** |
| `chan []int` | `nil` |

---

### Why `struct{}` as a Signal Channel?

```go
struct{}{}
//  ↑       ↑
// type  value (empty struct literal)
```

- `struct{}` = a type with **zero fields**
- `struct{}{}` = the **only possible value** of that type
- Occupies **0 bytes** in memory — no allocation at all

---

### Why Closing `chan struct{}` Works for Broadcast

When a channel is closed:
- **All** goroutines blocked on `<-ch` are **immediately unblocked**
- They each receive the **zero value** of the channel's type
- For `chan struct{}`, zero value = `struct{}{}` — the only value that type can ever have

```go
quit := make(chan struct{})

go func() {
    <-quit           // blocks here...
    fmt.Println("worker 1 stopped")
}()

go func() {
    <-quit           // blocks here...
    fmt.Println("worker 2 stopped")
}()

close(quit)
// ↑ ALL waiting goroutines unblock simultaneously ✅
```

---

### Why NOT `chan bool` for Broadcast?

```go
// chan bool — WRONG for broadcast
done := make(chan bool)
done <- true   // only ONE goroutine unblocks ❌
               // others keep waiting

// chan struct{} with close() — CORRECT for broadcast
quit := make(chan struct{})
close(quit)    // ALL goroutines unblock at once ✅
```

**Key rule:**
- `send` → wakes up **exactly 1** receiver
- `close` → wakes up **ALL** receivers simultaneously

---

### Why `struct{}` Instead of `bool`?

| | `chan bool` | `chan struct{}` |
|-|------------|----------------|
| Memory per message | 1 byte | **0 bytes** |
| Communicates intent | Ambiguous | Signal-only, no data |
| Can be misused | Yes (send `true`/`false`) | No (only one value) |
| Idiomatic Go | ⚠️ | ✅ |

---

### Real-World Example — Graceful Shutdown

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func worker(id int, quit <-chan struct{}, wg *sync.WaitGroup) {
    defer wg.Done()
    for {
        select {
        case <-quit:
            // channel closed → all workers receive struct{}{} instantly
            fmt.Printf("Worker %d: shutdown signal received, stopping\n", id)
            return
        default:
            fmt.Printf("Worker %d: doing work...\n", id)
            time.Sleep(500 * time.Millisecond)
        }
    }
}

func main() {
    quit := make(chan struct{})
    var wg sync.WaitGroup

    // Start 3 workers
    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go worker(i, quit, &wg)
    }

    time.Sleep(2 * time.Second)

    fmt.Println("Main: broadcasting shutdown to ALL workers...")
    close(quit)   // ← all 3 workers unblock simultaneously

    wg.Wait()
    fmt.Println("Main: all workers stopped cleanly")
}
```

**Output:**
```
Worker 1: doing work...
Worker 2: doing work...
Worker 3: doing work...
Main: broadcasting shutdown to ALL workers...
Worker 1: shutdown signal received, stopping
Worker 2: shutdown signal received, stopping
Worker 3: shutdown signal received, stopping
Main: all workers stopped cleanly
```

---

### The `select` Pattern with Quit Channel (Production Standard)

```go
func longRunningWorker(data <-chan int, quit <-chan struct{}) {
    for {
        select {
        case v := <-data:
            fmt.Println("Processing:", v)

        case <-quit:
            // quit channel closed → fires for ALL workers simultaneously
            fmt.Println("Shutting down")
            return
        }
    }
}
```

This pattern is used in:
- **HTTP servers** — graceful shutdown on SIGTERM/SIGINT
- **Worker pools** — stop all workers at once
- **`context.Context`** — `ctx.Done()` returns a `<-chan struct{}` closed on cancellation
- **Kubernetes controllers** — stop reconcile loops

---

### Zero Value / Broadcast — Summary

| Question | Answer |
|----------|--------|
| Zero value of `chan struct{}` | `struct{}{}` — empty struct, 0 bytes |
| Why it works as broadcast signal | `close()` sends zero value to **ALL** receivers at once |
| Why not `chan bool` | `bool` wastes 1 byte; `struct{}` uses 0 bytes |
| Why not `send` instead of `close` | `send` wakes only 1 receiver; `close` wakes ALL |
| Real usage | `context.Done()`, graceful shutdown, worker pool stop signals |

---

## Closing Channels in Go

### Why Do We Close a Channel?

Closing a channel is a **signal from sender to receiver** that:

> "No more data will be sent on this channel."

It is **not about freeing memory** (Go's GC handles that). It is purely a **communication signal**.

---

### When Is Closing Needed?

#### 1. To Signal Completion to Range Loops

```go
ch := make(chan int)

go func() {
    for i := 1; i <= 5; i++ {
        ch <- i
    }
    close(ch)  // MUST close, otherwise range blocks forever
}()

for v := range ch {
    fmt.Println(v)  // 1 2 3 4 5
}
```

`range` on a channel **blocks waiting for more values** until the channel is **closed**. Without `close(ch)`, the loop blocks forever → **deadlock**.

---

#### 2. To Signal Multiple Receivers (Broadcast)

```go
quit := make(chan struct{})

go worker1(quit)
go worker2(quit)
go worker3(quit)

close(quit)  // ALL workers receive zero value instantly
```

Closing **broadcasts** to all receivers simultaneously. Sending a value only unblocks **one** receiver.

---

#### 3. To Avoid Goroutine Leaks

Without closing, goroutines waiting on a channel **never exit** → memory leak over time.

---

### What Happens When You Receive From a Closed Channel?

```go
ch := make(chan int, 2)
ch <- 10
ch <- 20
close(ch)

v1 := <-ch   // 10  (real value)
v2 := <-ch   // 20  (real value)
v3 := <-ch   // 0   (zero value — channel closed and empty)
```

Detect if channel is closed using the **comma-ok idiom**:

```go
v, ok := <-ch
// ok = true  → real value received
// ok = false → channel is closed and empty
```

---

### ✅ Correct Ways to Close

#### Rule 1: Only the **Sender** Should Close

```go
// ✅ CORRECT
go func() {
    ch <- 1
    ch <- 2
    close(ch)  // sender closes
}()
```

The sender knows when it's done sending. Receiver should **never** close.

---

#### Rule 2: Use `sync.WaitGroup` + Close After All Senders Done

```go
var wg sync.WaitGroup
ch := make(chan int, 10)

for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        ch <- id
    }(i)
}

go func() {
    wg.Wait()
    close(ch)  // close only after ALL senders finish
}()

for v := range ch {
    fmt.Println(v)
}
```

---

#### Rule 3: Use `defer close(ch)` in Single-Sender Pattern

```go
func produce(ch chan<- int) {
    defer close(ch)   // guaranteed to close when function returns
    for i := 0; i < 5; i++ {
        ch <- i
    }
}
```

---

### ❌ Wrong Ways to Close

#### Wrong 1: Sending to a Closed Channel → **PANIC**

```go
ch := make(chan int)
close(ch)
ch <- 1   // ❌ panic: send on closed channel
```

---

#### Wrong 2: Closing an Already Closed Channel → **PANIC**

```go
ch := make(chan int)
close(ch)
close(ch)   // ❌ panic: close of closed channel
```

---

#### Wrong 3: Receiver Closing While Senders Still Active → **Dangerous**

```go
go func() { ch <- 1 }()
go func() { ch <- 2 }()
close(ch)  // ❌ if any sender sends after close → PANIC
```

---

#### Wrong 4: Closing a Nil Channel → **PANIC**

```go
var ch chan int  // nil channel
close(ch)       // ❌ panic: close of nil channel
```

---

### Do We Need to Close Unbuffered Channels?

**Only if you're using `range` or need to signal completion.**

| Scenario | Need to Close? |
|----------|----------------|
| Simple one-shot send/receive | ❌ No |
| `for range` loop on channel | ✅ Yes — otherwise deadlock |
| Signaling multiple goroutines | ✅ Yes — broadcast close |
| Worker pool with `range` | ✅ Yes |
| Done/quit signal channel | ✅ Yes |

**Unbuffered — close NOT needed (one-shot):**

```go
ch := make(chan int)  // unbuffered

go func() {
    ch <- 42
}()

v := <-ch
fmt.Println(v)
// No close needed — no range, no multiple receivers
```

**Unbuffered — close IS needed (range):**

```go
ch := make(chan int)  // unbuffered

go func() {
    for i := 0; i < 3; i++ {
        ch <- i
    }
    close(ch)  // ✅ must close for range to terminate
}()

for v := range ch {
    fmt.Println(v)
}
```

---

### Summary Diagram

```
Sender                      Receiver
  |                            |
  |--- sends data -----------> |
  |--- sends data -----------> |
  |--- close(ch) ----------->  |  signal: no more data
                               |
                      range loop exits
                      waiting receivers get zero value
                      ok = false in comma-ok idiom
```

---

### Closing Channels — Interview Cheat Sheet 🎯

| Rule | Description |
|------|-------------|
| Only sender closes | Receiver should never close |
| Never send to closed channel | Causes panic |
| Never close twice | Causes panic |
| Never close nil channel | Causes panic |
| Use comma-ok `v, ok := <-ch` | Detect if channel is closed |
| Use `defer close(ch)` | Safe single-sender pattern |
| Use `sync.WaitGroup` | Safe multi-sender close |
| `range` needs close | Otherwise blocks forever |
| Closing broadcasts | All waiting receivers unblock with zero value |
