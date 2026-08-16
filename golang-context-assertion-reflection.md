# Go — Context, Type Assertion & Reflection

---

## Part 1: `context` Package

---

### What is Context?

`context` carries **deadlines, cancellation signals, and request-scoped values** across goroutines and API boundaries.

> Think of it as a "control signal" passed through your entire call chain — when a request is cancelled, everything downstream cancels too.

---

### Why Context Matters

```
HTTP Request
    ↓
Handler (ctx)
    ↓
Service (ctx)
    ↓
Repository (ctx)
    ↓
DB Query ← context cancelled here → all of the above stop
```

Without context: DB query keeps running even after client disconnected.
With context: DB query is cancelled automatically → no wasted resources.

---

### The Four Context Constructors

```go
import "context"

// 1. Background — root context, never cancelled
//    Use at: main(), init(), tests, top of request chain
ctx := context.Background()

// 2. TODO — placeholder when you're not sure which context to use
//    Use at: in progress code, planning to add proper context later
ctx := context.TODO()

// 3. WithCancel — manually cancellable
ctx, cancel := context.WithCancel(parentCtx)
defer cancel()   // ← ALWAYS call cancel to free resources

// 4. WithTimeout — auto-cancels after duration
ctx, cancel := context.WithTimeout(parentCtx, 5*time.Second)
defer cancel()

// 5. WithDeadline — auto-cancels at a specific time
deadline := time.Now().Add(5 * time.Second)
ctx, cancel := context.WithDeadline(parentCtx, deadline)
defer cancel()

// 6. WithValue — attach key-value data to context
ctx := context.WithValue(parentCtx, "userID", "123")
```

---

### `context.WithCancel` — Manual Cancellation

```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    go worker(ctx)

    time.Sleep(2 * time.Second)
    cancel()   // signal worker to stop
    time.Sleep(100 * time.Millisecond)
    fmt.Println("main: done")
}

func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("worker: cancelled:", ctx.Err())
            return
        default:
            fmt.Println("worker: working...")
            time.Sleep(500 * time.Millisecond)
        }
    }
}
```

---

### `context.WithTimeout` — Auto-Cancel After Duration

```go
func fetchData(url string) ([]byte, error) {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()   // ← always defer, even if timeout fires

    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        // If timeout: err will be context.DeadlineExceeded
        return nil, err
    }
    defer resp.Body.Close()
    return io.ReadAll(resp.Body)
}
```

---

### `context.WithDeadline` — Cancel at Specific Time

```go
// Cancel at midnight
midnight := time.Now().Truncate(24*time.Hour).Add(24 * time.Hour)
ctx, cancel := context.WithDeadline(context.Background(), midnight)
defer cancel()
```

---

### `ctx.Done()` — The Cancellation Channel

```go
// ctx.Done() returns a channel that is CLOSED when context is cancelled
select {
case <-ctx.Done():
    return ctx.Err()   // context.Canceled or context.DeadlineExceeded
default:
    // keep working
}
```

**`ctx.Err()` values:**

| Value | Meaning |
|-------|---------|
| `nil` | Context not cancelled yet |
| `context.Canceled` | `cancel()` was called |
| `context.DeadlineExceeded` | Timeout/deadline reached |

---

### `context.WithValue` — Pass Data Through Call Chain

```go
// Custom key type — prevents collisions with other packages
type contextKey string
const userIDKey contextKey = "userID"

// Middleware — set value
func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        userID := extractUserIDFromToken(r)
        ctx := context.WithValue(r.Context(), userIDKey, userID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Handler — get value
func getProfile(w http.ResponseWriter, r *http.Request) {
    userID, ok := r.Context().Value(userIDKey).(string)
    if !ok {
        http.Error(w, "unauthorized", 401)
        return
    }
    fmt.Fprintln(w, "Profile for:", userID)
}
```

**Rules for `WithValue`:**
- Always use a **custom key type** (not string/int directly) — prevents key collisions
- Only use for **request-scoped data** (user ID, trace ID, request ID)
- Don't use for optional function parameters — use function arguments instead

---

### Context in DB Queries

```go
// Always pass context to DB calls — enables query cancellation
func getUser(ctx context.Context, db *sql.DB, id int) (*User, error) {
    row := db.QueryRowContext(ctx, "SELECT id, name FROM users WHERE id = $1", id)

    var user User
    err := row.Scan(&user.ID, &user.Name)
    if err == sql.ErrNoRows {
        return nil, fmt.Errorf("user %d not found", id)
    }
    return &user, err
}

// If ctx is cancelled mid-query → DB query is cancelled automatically ✅
```

---

### Context Best Practices

| Rule | Reason |
|------|--------|
| Always `defer cancel()` | Prevents goroutine/resource leak |
| Pass `ctx` as first argument | Go convention |
| Never store ctx in structs | Contexts are request-scoped, not long-lived |
| Use `context.Background()` at top | Root of all contexts |
| Use typed keys for `WithValue` | Prevent collisions across packages |
| Don't pass `nil` context | Use `context.Background()` or `context.TODO()` |

---

### Context Propagation — Full Example

```go
// Request comes in → handler creates context → passes down
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()   // HTTP server already provides context with request lifecycle

    user, err := service.GetUser(ctx, 42)  // pass context down
    if err != nil {
        http.Error(w, err.Error(), 500)
        return
    }
    json.NewEncoder(w).Encode(user)
}

func (s *UserService) GetUser(ctx context.Context, id int) (*User, error) {
    return s.repo.GetUser(ctx, id)   // pass context down
}

func (r *UserRepo) GetUser(ctx context.Context, id int) (*User, error) {
    row := r.db.QueryRowContext(ctx, "SELECT * FROM users WHERE id = $1", id)
    // ↑ if client disconnects, query is cancelled automatically
    // ...
}
```

---

---

## Part 2: Type Assertion

---

### What is Type Assertion?

Extract the **underlying concrete value** from an interface:

```go
var i interface{} = "Hello, Go!"

// Safe form (always use this)
str, ok := i.(string)
if ok {
    fmt.Println("String:", str)   // String: Hello, Go!
} else {
    fmt.Println("Not a string")
}

// Unsafe form — PANICS if type doesn't match
str := i.(string)   // ok if i is string
num := i.(int)      // ❌ PANIC: interface conversion failed
```

---

### Type Asserting to Struct / Custom Type

```go
type MyStruct struct {
    Name string
    Age  int
}

var i interface{} = MyStruct{Name: "Alice", Age: 30}

s, ok := i.(MyStruct)
if ok {
    fmt.Println("Name:", s.Name)   // Name: Alice
}
```

---

### `ok` vs `exists` — When to Use Which

#### `ok` — Type Assertion Safety

```go
// Use ok to safely check type
value, ok := someInterface.(string)
if ok {
    fmt.Println("Is string:", value)
} else {
    fmt.Println("Not a string")
}
```

#### `exists` — Map Key Presence

```go
// Use exists to check if key is in map
value, exists := someMap["key"]
if exists {
    fmt.Println("Found:", value)
} else {
    fmt.Println("Key not found")
}
```

#### Combined — Map of Interfaces

```go
// Real example: gin context or JWT claims
if user, ok := c.Keys["user"].(map[string]interface{}); ok {
    if orgID, exists := user["organization_id"]; exists {
        if strOrgID, ok := orgID.(string); ok {
            fmt.Println("Org ID:", strOrgID)
        }
    }
}
```

---

### `ok` vs `exists` — Comparison Table

| Scenario | Use | Returns |
|----------|-----|---------|
| Type assertion | `value, ok := iface.(Type)` | value, bool |
| Map key lookup | `value, exists := m["key"]` | value, bool |
| Channel receive | `value, ok := <-ch` | value, bool (false=closed) |

---

### Type Switch — Check Multiple Types

```go
func describe(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("int: %d\n", v)
    case string:
        fmt.Printf("string: %q\n", v)
    case bool:
        fmt.Printf("bool: %t\n", v)
    case []int:
        fmt.Printf("[]int with %d elements\n", len(v))
    case nil:
        fmt.Println("nil")
    default:
        fmt.Printf("unknown type: %T\n", v)
    }
}

describe(42)        // int: 42
describe("hello")   // string: "hello"
describe(true)      // bool: true
describe(nil)       // nil
```

---

---

## Part 3: Reflection

---

### What is Reflection?

Inspect and manipulate **types and values at runtime** — when the type is not known at compile time.

```go
import "reflect"

var x interface{} = 42

fmt.Println(reflect.TypeOf(x))    // int
fmt.Println(reflect.ValueOf(x))   // 42
```

---

### `reflect.TypeOf` — Get the Type

```go
var x = 3.14
fmt.Println(reflect.TypeOf(x))            // float64
fmt.Println(reflect.TypeOf(x).Kind())     // float64
fmt.Println(reflect.TypeOf(x).Name())     // float64

type User struct{ Name string }
u := User{Name: "Alice"}
fmt.Println(reflect.TypeOf(u))            // main.User
fmt.Println(reflect.TypeOf(u).Kind())     // struct
fmt.Println(reflect.TypeOf(u).Name())     // User
```

---

### `reflect.ValueOf` — Get and Set Values

```go
x := 42
v := reflect.ValueOf(x)
fmt.Println(v.Int())       // 42
fmt.Println(v.Kind())      // int

// Setting a value (must pass pointer)
ptr := reflect.ValueOf(&x).Elem()
ptr.SetInt(100)
fmt.Println(x)   // 100
```

---

### Inspect Struct Fields at Runtime

```go
type User struct {
    Name  string `json:"name" db:"user_name"`
    Email string `json:"email"`
    Age   int    `json:"age"`
}

func inspectStruct(v interface{}) {
    t := reflect.TypeOf(v)
    val := reflect.ValueOf(v)

    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        value := val.Field(i)

        fmt.Printf(
            "Field: %-10s Type: %-10s Value: %-10v JSON tag: %s\n",
            field.Name,
            field.Type,
            value,
            field.Tag.Get("json"),
        )
    }
}

inspectStruct(User{Name: "Alice", Email: "a@b.com", Age: 30})
// Field: Name       Type: string     Value: Alice      JSON tag: name
// Field: Email      Type: string     Value: a@b.com    JSON tag: email
// Field: Age        Type: int        Value: 30         JSON tag: age
```

---

### `reflect.Kind` — The Underlying Category

```go
// Kind is the category of the type (not the name)
reflect.TypeOf(42).Kind()           // int
reflect.TypeOf("hello").Kind()      // string
reflect.TypeOf([]int{}).Kind()      // slice
reflect.TypeOf(map[string]int{}).Kind() // map
reflect.TypeOf(&User{}).Kind()      // ptr
reflect.TypeOf(User{}).Kind()       // struct
reflect.TypeOf(func(){}).Kind()     // func
```

---

### Real-World Reflection Use Cases

```go
// 1. Generic printer — print any struct
func Print(v interface{}) {
    t := reflect.TypeOf(v)
    val := reflect.ValueOf(v)
    if t.Kind() != reflect.Struct {
        fmt.Println(v)
        return
    }
    for i := 0; i < t.NumField(); i++ {
        fmt.Printf("%s: %v\n", t.Field(i).Name, val.Field(i))
    }
}

// 2. Validate required fields (like a simple validator)
func validateRequired(v interface{}) []string {
    var missing []string
    t := reflect.TypeOf(v)
    val := reflect.ValueOf(v)

    for i := 0; i < t.NumField(); i++ {
        tag := t.Field(i).Tag.Get("validate")
        if tag == "required" && val.Field(i).IsZero() {
            missing = append(missing, t.Field(i).Name)
        }
    }
    return missing
}

type Form struct {
    Name  string `validate:"required"`
    Email string `validate:"required"`
    Phone string  // optional
}

missing := validateRequired(Form{Name: "Alice"})
// missing = ["Email"]
```

---

### Type Assertion vs Reflection

| | Type Assertion | Reflection |
|-|---------------|-----------|
| Syntax | `v, ok := i.(Type)` | `reflect.TypeOf(i)` |
| Type known at compile time | ✅ Yes | ❌ No |
| Performance | Fast | Slow (use sparingly) |
| Use case | Extracting known type | Dynamic, unknown types |
| Panic risk | Without ok check | Without nil/kind check |
| Common use | Interface handling | Serialization, validation, ORM |

---

### ⚠️ When NOT to Use Reflection

```go
// ❌ Overusing reflection makes code slow and hard to read
func slowAdd(a, b interface{}) interface{} {
    va := reflect.ValueOf(a)
    vb := reflect.ValueOf(b)
    return va.Int() + vb.Int()
}

// ✅ Just use generics (Go 1.18+) or concrete types
func add(a, b int) int {
    return a + b
}
```

**Use reflection only when:**
1. Writing generic serialization (JSON, YAML, database ORM)
2. Building frameworks/libraries where types are truly unknown
3. Implementing generic validation or mapping

**Avoid reflection when:**
1. You know the type at compile time → use type assertion
2. Performance matters → reflection is 10–100x slower
3. Simple polymorphism → use interfaces instead

---

## Summary — Quick Reference

### Context

| Constructor | Use For |
|-------------|---------|
| `context.Background()` | Root context — `main()`, tests |
| `context.TODO()` | Placeholder during development |
| `WithCancel(ctx)` | Manual cancellation |
| `WithTimeout(ctx, d)` | Auto-cancel after duration |
| `WithDeadline(ctx, t)` | Auto-cancel at specific time |
| `WithValue(ctx, k, v)` | Pass request-scoped data |

### Type Assertion

| Pattern | Use For |
|---------|---------|
| `v, ok := i.(Type)` | Safe: won't panic |
| `v := i.(Type)` | Unsafe: panics on wrong type |
| `switch v := i.(type)` | Multiple type checks |

### Reflection

| Function | Returns |
|----------|---------|
| `reflect.TypeOf(v)` | Type name and kind |
| `reflect.ValueOf(v)` | The actual value |
| `t.Kind()` | Category: struct, slice, ptr, etc. |
| `t.NumField()` | Number of struct fields |
| `t.Field(i)` | Field metadata + tags |
| `val.Field(i)` | Field value |

---

## Interview Points 🎯

**Context:**
1. Always `defer cancel()` — prevents goroutine leak even if timeout fires first
2. `ctx.Done()` is a channel — use it in `select` for cancellation
3. `context.Canceled` = manual cancel; `context.DeadlineExceeded` = timeout
4. Never store context in a struct — pass it as function argument
5. Use typed keys for `WithValue` — prevents collisions between packages
6. Pass context to all DB/HTTP/gRPC calls — enables cancellation propagation

**Type Assertion:**
1. Always use the `v, ok` form — never assert without `ok` unless you're 100% sure
2. Type switch (`switch v := i.(type)`) is cleaner than multiple if-else assertions
3. `ok` = type safety; `exists` = map key presence — different things, same pattern

**Reflection:**
1. Reflection is slow — use it only for frameworks, serialization, dynamic code
2. `reflect.Kind()` = category (struct, slice, ptr); `reflect.Type.Name()` = type name
3. To set a value via reflection, you must pass a **pointer** and call `.Elem()`
4. The `encoding/json` package uses reflection internally — that's why struct tags work
