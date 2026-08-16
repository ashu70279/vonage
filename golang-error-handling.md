# Go — Error Handling Best Practices

---

## 1. The Basics — How Go Handles Errors

Go does **not** have exceptions. Errors are just values returned from functions:

```go
// Functions return (result, error)
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Always check the error
result, err := divide(10, 0)
if err != nil {
    log.Println("Error:", err)
    return
}
fmt.Println(result)
```

**The `error` interface:**

```go
type error interface {
    Error() string
}
```

Any type that implements `Error() string` is an error.

---

## 2. Creating Errors

### `errors.New` — Simple string error

```go
import "errors"

err := errors.New("something went wrong")
```

### `fmt.Errorf` — Formatted error message

```go
import "fmt"

name := "Alice"
err := fmt.Errorf("user %s not found", name)
```

### `fmt.Errorf` with `%w` — Wrapping errors (Go 1.13+)

```go
originalErr := errors.New("connection refused")
wrappedErr := fmt.Errorf("fetching user: %w", originalErr)

fmt.Println(wrappedErr)
// fetching user: connection refused

// Unwrap to get original
fmt.Println(errors.Is(wrappedErr, originalErr))  // true
```

---

## 3. Sentinel Errors — Predefined Error Values

Define errors as package-level variables for comparison:

```go
package store

import "errors"

var (
    ErrNotFound   = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrDuplicate  = errors.New("duplicate entry")
)

func GetUser(id int) (*User, error) {
    if id <= 0 {
        return nil, ErrNotFound
    }
    // ...
}
```

**Checking sentinel errors:**

```go
user, err := store.GetUser(0)
if errors.Is(err, store.ErrNotFound) {
    http.Error(w, "user not found", http.StatusNotFound)
    return
}
```

---

## 4. Custom Error Types

When you need to carry extra data with the error:

```go
// Define custom error type
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error on field %q: %s", e.Field, e.Message)
}

// Return it
func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{Field: "age", Message: "must be non-negative"}
    }
    return nil
}

// Extract it with errors.As
err := validateAge(-1)
var ve *ValidationError
if errors.As(err, &ve) {
    fmt.Println("Field:", ve.Field)     // age
    fmt.Println("Message:", ve.Message) // must be non-negative
}
```

---

## 5. `errors.Is` vs `errors.As`

### `errors.Is` — Check if error matches a specific value

```go
// Use for: sentinel errors, comparing error identity
if errors.Is(err, ErrNotFound) {
    // handle not found
}

// Works through wrapped errors too!
wrapped := fmt.Errorf("db query: %w", ErrNotFound)
errors.Is(wrapped, ErrNotFound)  // true ✅
```

### `errors.As` — Extract error of specific type

```go
// Use for: custom error types, extracting error data
var ve *ValidationError
if errors.As(err, &ve) {
    fmt.Println("Field with error:", ve.Field)
}

// Also works through wrapped errors
wrapped := fmt.Errorf("creating user: %w", &ValidationError{Field: "email"})
var ve *ValidationError
errors.As(wrapped, &ve)  // true ✅ — extracts the ValidationError
```

### `errors.Is` vs `errors.As` — When to Use

| | `errors.Is` | `errors.As` |
|-|------------|-------------|
| Use for | Sentinel/value comparison | Custom error types |
| Checks | Identity / equality | Type match |
| Extracts data | ❌ No | ✅ Yes |
| Example | `errors.Is(err, ErrNotFound)` | `errors.As(err, &myErr)` |

---

## 6. Error Wrapping — The Right Way

Always wrap errors with context as they propagate up the call stack:

```go
// ✅ GOOD — adds context at each layer
func (r *UserRepo) GetUser(id int) (*User, error) {
    row := db.QueryRow("SELECT * FROM users WHERE id = $1", id)
    if err := row.Scan(&user); err != nil {
        return nil, fmt.Errorf("repository.GetUser id=%d: %w", id, err)
    }
    return &user, nil
}

func (s *UserService) GetUser(id int) (*User, error) {
    user, err := s.repo.GetUser(id)
    if err != nil {
        return nil, fmt.Errorf("service.GetUser: %w", err)
    }
    return user, nil
}

func handler(w http.ResponseWriter, r *http.Request) {
    user, err := service.GetUser(42)
    if err != nil {
        log.Println("Error:", err)
        // Error: service.GetUser: repository.GetUser id=42: sql: no rows in result set
        // ↑ full context of where it failed!
    }
}
```

---

## 7. Don't Lose Errors — Common Mistakes

```go
// ❌ Swallowing error (never do this)
result, _ := someFunc()

// ❌ Printing error but not returning it
func process() error {
    err := db.Connect()
    if err != nil {
        fmt.Println(err)   // logged but caller doesn't know!
        return nil         // ← WRONG
    }
    return nil
}

// ❌ Wrapping without %w (loses unwrappability)
err := fmt.Errorf("failed: %v", originalErr)   // %v breaks errors.Is/As
err := fmt.Errorf("failed: %w", originalErr)   // %w preserves chain ✅

// ❌ Handling error twice — log AND return
func process() error {
    err := doSomething()
    if err != nil {
        log.Println(err)    // logged here
        return err          // AND returned — caller may log again → duplicate logs
    }
    return nil
}
// Rule: either log OR return, not both
```

---

## 8. HTTP Error Handling Pattern

```go
// Define app-level error types
type AppError struct {
    Code    int    // HTTP status code
    Message string // user-facing message
    Err     error  // internal error (not exposed to client)
}

func (e *AppError) Error() string {
    return fmt.Sprintf("code=%d message=%s err=%v", e.Code, e.Message, e.Err)
}

func (e *AppError) Unwrap() error {
    return e.Err
}

// Helper constructors
func NotFound(msg string, err error) *AppError {
    return &AppError{Code: 404, Message: msg, Err: err}
}

func Internal(err error) *AppError {
    return &AppError{Code: 500, Message: "internal server error", Err: err}
}

// Handler
func getUserHandler(w http.ResponseWriter, r *http.Request) {
    user, err := service.GetUser(42)
    if err != nil {
        var appErr *AppError
        if errors.As(err, &appErr) {
            log.Printf("app error: %v", appErr.Err)   // log internal error
            http.Error(w, appErr.Message, appErr.Code) // safe message to client
            return
        }
        // unexpected error
        log.Printf("unexpected error: %v", err)
        http.Error(w, "internal server error", 500)
        return
    }
    json.NewEncoder(w).Encode(user)
}
```

---

## 9. Error Handling in Goroutines

```go
// Pattern 1: Error channel
func processAsync(data []string) <-chan error {
    errCh := make(chan error, 1)
    go func() {
        for _, item := range data {
            if err := process(item); err != nil {
                errCh <- fmt.Errorf("processing %q: %w", item, err)
                return
            }
        }
        close(errCh)
    }()
    return errCh
}

if err := <-processAsync(items); err != nil {
    log.Println("Error:", err)
}

// Pattern 2: errgroup (golang.org/x/sync/errgroup)
import "golang.org/x/sync/errgroup"

g, ctx := errgroup.WithContext(context.Background())

for _, url := range urls {
    url := url  // capture loop variable
    g.Go(func() error {
        return fetch(ctx, url)
    })
}

if err := g.Wait(); err != nil {
    log.Println("One of the goroutines failed:", err)
}
```

---

## 10. The `errors` Package — Full API

```go
import "errors"

// Create
err := errors.New("something failed")

// Unwrap one level
unwrapped := errors.Unwrap(wrappedErr)

// Check entire chain
errors.Is(err, target)    // traverse entire chain looking for target

// Extract type from chain
errors.As(err, &target)   // traverse chain looking for type

// Join multiple errors (Go 1.20+)
err1 := errors.New("first error")
err2 := errors.New("second error")
combined := errors.Join(err1, err2)
fmt.Println(combined)
// first error
// second error
errors.Is(combined, err1)  // true
errors.Is(combined, err2)  // true
```

---

## 11. Structuring Errors in a Package

```go
// errors.go — define all errors in one place
package user

import "errors"

// Sentinel errors
var (
    ErrNotFound     = errors.New("user not found")
    ErrInvalidEmail = errors.New("invalid email")
    ErrDuplicate    = errors.New("user already exists")
)

// Custom typed error
type DBError struct {
    Op  string  // operation: "insert", "query", "update"
    Err error   // underlying DB error
}

func (e *DBError) Error() string {
    return fmt.Sprintf("db %s: %v", e.Op, e.Err)
}

func (e *DBError) Unwrap() error { return e.Err }
```

---

## 12. Best Practices Summary

| Practice | Good | Bad |
|----------|------|-----|
| Check errors immediately | `if err != nil { return }` | `_, _ = fn()` |
| Add context when wrapping | `fmt.Errorf("op: %w", err)` | `fmt.Errorf("op: %v", err)` |
| Compare with `errors.Is` | `errors.Is(err, ErrNotFound)` | `err == ErrNotFound` (breaks with wrapping) |
| Extract with `errors.As` | `errors.As(err, &myErr)` | Manual type assertion on `err` |
| Log OR return, not both | Return error to caller | Log and return (double logging) |
| Don't expose internal errors | Return safe message to client | Return raw DB error to HTTP response |
| Use sentinel errors for known cases | `var ErrNotFound = errors.New(...)` | New error string every time |
| Custom types for rich errors | `type ValidationError struct` | Encoding extra data in error string |

---

## Interview Points 🎯

1. **Error is just an interface** — `Error() string` — any type can be an error
2. **`%w` vs `%v`** — use `%w` to wrap (preserves chain); `%v` loses the chain
3. **`errors.Is`** — compares identity across the whole wrapped chain
4. **`errors.As`** — extracts a typed error from anywhere in the chain
5. **Never swallow errors** — `_, _ = fn()` hides bugs
6. **Log OR return** — logging and returning both causes duplicate log entries
7. **Sentinel errors** — package-level `var ErrX = errors.New(...)` for known error cases
8. **Custom types** — use when you need to attach data (field name, status code, etc.)
9. **Always implement `Unwrap()`** in custom error types to support `errors.Is`/`errors.As`
10. **`errgroup`** — the clean way to collect errors from multiple goroutines
