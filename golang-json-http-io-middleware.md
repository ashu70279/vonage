# Go — JSON, HTTP Client, I/O, Middleware & Project Structure

---

## Part 1: JSON Marshaling & Unmarshaling

---

### What is Marshaling?

- **Marshal** = Go struct → JSON string (encode)
- **Unmarshal** = JSON string → Go struct (decode)

---

### Struct Tags — Control JSON Field Names

```go
type User struct {
    ID        int    `json:"id"`
    Name      string `json:"name"`
    Email     string `json:"email"`
    Password  string `json:"password,omitempty"`  // omit if empty
    Internal  string `json:"-"`                   // always omit from JSON
    CreatedAt string `json:"created_at"`
}
```

| Tag | Effect |
|-----|--------|
| `json:"name"` | Use "name" in JSON instead of field name |
| `json:"name,omitempty"` | Omit field if it's zero value (0, "", nil, false) |
| `json:"-"` | Never include in JSON output |
| `json:",string"` | Encode number as a JSON string |

---

### Marshal — Struct to JSON

```go
import "encoding/json"

user := User{
    ID:    1,
    Name:  "Alice",
    Email: "alice@example.com",
}

// Marshal to []byte
data, err := json.Marshal(user)
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(data))
// {"id":1,"name":"Alice","email":"alice@example.com"}

// Pretty print (indented)
data, err = json.MarshalIndent(user, "", "  ")
fmt.Println(string(data))
// {
//   "id": 1,
//   "name": "Alice",
//   "email": "alice@example.com"
// }
```

---

### Unmarshal — JSON to Struct

```go
jsonStr := `{"id":1,"name":"Alice","email":"alice@example.com"}`

var user User
err := json.Unmarshal([]byte(jsonStr), &user)  // ← must pass pointer
if err != nil {
    log.Fatal(err)
}
fmt.Println(user.Name)   // Alice
```

---

### Encoding/Decoding with Streams (HTTP bodies, files)

Preferred over Marshal/Unmarshal for HTTP — avoids loading entire body into memory:

```go
// Decode (read JSON from reader)
decoder := json.NewDecoder(r.Body)
var user User
err := decoder.Decode(&user)

// Encode (write JSON to writer)
encoder := json.NewEncoder(w)
err := encoder.Encode(user)
```

---

### Unknown Fields — `map[string]interface{}`

When you don't know the JSON structure:

```go
var result map[string]interface{}
err := json.Unmarshal(data, &result)

name := result["name"].(string)
age := result["age"].(float64)  // JSON numbers → float64 by default
```

---

### Custom Marshaling

Implement `json.Marshaler` / `json.Unmarshaler` interfaces:

```go
type Date struct {
    time.Time
}

func (d Date) MarshalJSON() ([]byte, error) {
    return json.Marshal(d.Format("2006-01-02"))
}

func (d *Date) UnmarshalJSON(data []byte) error {
    var s string
    if err := json.Unmarshal(data, &s); err != nil {
        return err
    }
    t, err := time.Parse("2006-01-02", s)
    d.Time = t
    return err
}
```

---

### JSON Common Pitfalls

```go
// ❌ Unexported fields are IGNORED by json package
type User struct {
    name string  // lowercase → never marshaled
    Name string  // uppercase → marshaled ✅
}

// ❌ Pointer vs value — nil pointer marshals as null
type Response struct {
    User *User `json:"user"`
}
// If User = nil → JSON: {"user":null}

// ✅ Use json.Number for large integers (avoid float64 precision loss)
decoder := json.NewDecoder(r.Body)
decoder.UseNumber()
var data map[string]interface{}
decoder.Decode(&data)
num := data["id"].(json.Number).Int64()
```

---

---

## Part 2: Calling External APIs (HTTP Client)

---

### Basic GET Request

```go
import (
    "encoding/json"
    "fmt"
    "net/http"
    "io"
)

func main() {
    resp, err := http.Get("https://api.example.com/users/1")
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close()   // ← ALWAYS close body

    if resp.StatusCode != http.StatusOK {
        log.Fatalf("unexpected status: %d", resp.StatusCode)
    }

    body, err := io.ReadAll(resp.Body)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(string(body))
}
```

---

### POST Request with JSON Body

```go
func createUser(user User) (*User, error) {
    // Marshal request body
    data, err := json.Marshal(user)
    if err != nil {
        return nil, err
    }

    resp, err := http.Post(
        "https://api.example.com/users",
        "application/json",
        bytes.NewReader(data),
    )
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var created User
    err = json.NewDecoder(resp.Body).Decode(&created)
    return &created, err
}
```

---

### Custom HTTP Client with Timeout (Production Must-Have)

**Never use `http.DefaultClient` in production** — it has no timeout:

```go
client := &http.Client{
    Timeout: 10 * time.Second,   // ← total request timeout
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   5 * time.Second,   // connection timeout
        }).DialContext,
        TLSHandshakeTimeout:   5 * time.Second,
        ResponseHeaderTimeout: 5 * time.Second,
        MaxIdleConns:          100,
        MaxIdleConnsPerHost:   10,
        IdleConnTimeout:       90 * time.Second,
    },
}
```

---

### Full Request with Headers, Context, and Error Handling

```go
func fetchUser(ctx context.Context, id int) (*User, error) {
    url := fmt.Sprintf("https://api.example.com/users/%d", id)

    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, fmt.Errorf("creating request: %w", err)
    }

    req.Header.Set("Authorization", "Bearer "+token)
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Accept", "application/json")

    resp, err := client.Do(req)
    if err != nil {
        return nil, fmt.Errorf("executing request: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        body, _ := io.ReadAll(resp.Body)
        return nil, fmt.Errorf("API error %d: %s", resp.StatusCode, body)
    }

    var user User
    if err := json.NewDecoder(resp.Body).Decode(&user); err != nil {
        return nil, fmt.Errorf("decoding response: %w", err)
    }
    return &user, nil
}
```

---

### Query Parameters

```go
import "net/url"

base := "https://api.example.com/users"
params := url.Values{}
params.Set("page", "1")
params.Set("limit", "20")
params.Set("search", "alice")

fullURL := base + "?" + params.Encode()
// https://api.example.com/users?limit=20&page=1&search=alice
```

---

### HTTP Client Best Practices

| Rule | Why |
|------|-----|
| Always set timeout | Default client has no timeout → goroutine leak |
| Always `defer resp.Body.Close()` | Prevents connection leak |
| Use `http.NewRequestWithContext` | Cancellable via context |
| Check status code | `200 OK` ≠ success always (check for 4xx/5xx) |
| Reuse `http.Client` | Don't create a new client per request — reuse connection pool |
| Wrap errors with `%w` | Preserves error chain for `errors.Is` / `errors.As` |

---

---

## Part 3: I/O Operations

---

### Reading Files

```go
import (
    "bufio"
    "os"
    "io"
)

// Read entire file at once (small files)
data, err := os.ReadFile("config.json")

// Read file line by line (large files — memory efficient)
file, err := os.Open("large.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

scanner := bufio.NewScanner(file)
for scanner.Scan() {
    line := scanner.Text()
    fmt.Println(line)
}
if err := scanner.Err(); err != nil {
    log.Fatal(err)
}
```

---

### Writing Files

```go
// Write entire file (overwrites)
err := os.WriteFile("output.txt", []byte("hello world"), 0644)

// Write with more control
file, err := os.Create("output.txt")   // creates or truncates
if err != nil {
    log.Fatal(err)
}
defer file.Close()

writer := bufio.NewWriter(file)
fmt.Fprintln(writer, "line 1")
fmt.Fprintln(writer, "line 2")
writer.Flush()   // ← MUST flush buffered writer

// Append to file
file, err = os.OpenFile("log.txt", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
```

---

### File Permissions (Unix)

```go
// 0644 = -rw-r--r--  (owner: read+write, others: read)
// 0755 = -rwxr-xr-x  (owner: all, others: read+execute) — for executables
// 0600 = -rw-------  (owner only) — for secrets/keys
```

---

### Working with Directories

```go
// Create directory
os.Mkdir("logs", 0755)
os.MkdirAll("a/b/c", 0755)   // creates all parent dirs

// List directory
entries, err := os.ReadDir(".")
for _, entry := range entries {
    fmt.Println(entry.Name(), entry.IsDir())
}

// Check if file exists
_, err := os.Stat("config.json")
if os.IsNotExist(err) {
    fmt.Println("file does not exist")
}

// Delete
os.Remove("file.txt")          // delete file
os.RemoveAll("directory/")     // delete dir and contents
```

---

### `io.Reader` and `io.Writer` — The Core Interfaces

Everything in Go I/O is built on these two interfaces:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

**Functions that work with any Reader/Writer:**

```go
// Copy from reader to writer
io.Copy(dst io.Writer, src io.Reader)

// Read all bytes from reader
data, err := io.ReadAll(r)

// Write string to writer
fmt.Fprintln(w, "hello")

// Chain — wrap one reader in another
gz, _ := gzip.NewReader(file)         // decompress while reading
tee := io.TeeReader(r, logWriter)    // read and also write to log
```

---

### `bufio` — Buffered I/O (Performance)

```go
// Buffered reader — reduces system calls
reader := bufio.NewReader(file)
line, err := reader.ReadString('\n')   // read until newline

// Buffered writer — batch writes
writer := bufio.NewWriter(file)
writer.WriteString("hello\n")
writer.Flush()   // MUST flush!

// Scanner — easiest way to read lines
scanner := bufio.NewScanner(os.Stdin)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}
```

---

### Working with `os.Stdin`, `os.Stdout`, `os.Stderr`

```go
// Read from stdin
scanner := bufio.NewScanner(os.Stdin)
scanner.Scan()
input := scanner.Text()

// Write to stdout/stderr
fmt.Fprintln(os.Stdout, "normal output")
fmt.Fprintln(os.Stderr, "error output")

// Using log (writes to stderr with timestamp)
log.Println("server started")
log.Fatalf("fatal error: %v", err)  // logs and exits
```

---

---

## Part 4: Standard Go Project Structure

---

### The Standard Layout (Most Widely Used)

```
myapp/
├── cmd/                    ← main packages (entry points)
│   ├── api/
│   │   └── main.go        ← HTTP API server
│   └── worker/
│       └── main.go        ← background worker
│
├── internal/               ← private packages (can't be imported externally)
│   ├── handler/            ← HTTP handlers
│   │   ├── user.go
│   │   └── user_test.go
│   ├── service/            ← business logic
│   │   ├── user.go
│   │   └── user_test.go
│   ├── repository/         ← database layer
│   │   ├── user.go
│   │   └── user_test.go
│   └── model/              ← domain models / structs
│       └── user.go
│
├── pkg/                    ← public packages (can be imported externally)
│   └── validator/
│       └── validator.go
│
├── config/                 ← configuration files
│   ├── config.go
│   └── config.yaml
│
├── migrations/             ← database migrations
│   ├── 001_create_users.up.sql
│   └── 001_create_users.down.sql
│
├── docker/
│   └── Dockerfile
│
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

---

### Key Rules

| Directory | Purpose | Importable externally? |
|-----------|---------|----------------------|
| `cmd/` | Binary entry points — only `main()` here | N/A |
| `internal/` | Private business logic | ❌ No |
| `pkg/` | Reusable public packages | ✅ Yes |
| `config/` | App config loading | — |
| `migrations/` | SQL migration files | — |

**`internal/` is enforced by the Go compiler** — packages outside your module cannot import anything inside `internal/`.

---

### Typical Layer Architecture

```
HTTP Request
    ↓
Handler (internal/handler/)
    ↓  parse request, validate input, call service
Service (internal/service/)
    ↓  business logic, orchestrate repositories
Repository (internal/repository/)
    ↓  database queries, data access
Database (PostgreSQL / MySQL / Redis)
```

---

### Example: User Handler

```go
// internal/handler/user.go
type UserHandler struct {
    service service.UserService  // ← depend on interface, not concrete
}

func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")   // or mux.Vars(r)["id"]

    user, err := h.service.GetUser(r.Context(), id)
    if err != nil {
        http.Error(w, "user not found", http.StatusNotFound)
        return
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(user)
}
```

---

---

## Part 5: Middleware in Go

---

### What is Middleware?

Middleware wraps HTTP handlers to add cross-cutting behavior:

```
Request → [Auth MW] → [Logging MW] → [Recovery MW] → Handler → Response
```

---

### Basic Middleware Pattern

```go
// Middleware signature: takes Handler, returns Handler
func myMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Before handler
        fmt.Println("Before request")

        next.ServeHTTP(w, r)   // call the actual handler

        // After handler
        fmt.Println("After request")
    })
}

// Apply middleware
http.Handle("/", myMiddleware(myHandler))
```

---

### Logging Middleware

```go
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()

        // Wrap ResponseWriter to capture status code
        rw := &responseWriter{ResponseWriter: w, statusCode: 200}
        next.ServeHTTP(rw, r)

        log.Printf(
            "%s %s %d %v",
            r.Method, r.URL.Path, rw.statusCode, time.Since(start),
        )
    })
}

type responseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}
```

---

### Auth Middleware

```go
func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token == "" {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return  // ← STOP — don't call next
        }

        userID, err := validateToken(token)
        if err != nil {
            http.Error(w, "invalid token", http.StatusUnauthorized)
            return
        }

        // Pass user info to handler via context
        ctx := context.WithValue(r.Context(), "userID", userID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// In handler — get from context
func getHandler(w http.ResponseWriter, r *http.Request) {
    userID := r.Context().Value("userID").(string)
    fmt.Fprintln(w, "Hello", userID)
}
```

---

### Recovery (Panic) Middleware

```go
func recoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                log.Printf("panic: %v\n%s", rec, debug.Stack())
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

---

### CORS Middleware

```go
func corsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Access-Control-Allow-Origin", "*")
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")

        if r.Method == http.MethodOptions {
            w.WriteHeader(http.StatusNoContent)
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

---

### Chaining Middleware

**Manual chaining:**
```go
handler := recoveryMiddleware(
    loggingMiddleware(
        authMiddleware(
            myHandler,
        ),
    ),
)
```

**Using a helper (cleaner):**
```go
func chain(h http.Handler, middlewares ...func(http.Handler) http.Handler) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// Usage
handler := chain(
    myHandler,
    recoveryMiddleware,
    loggingMiddleware,
    authMiddleware,
)
```

**Using popular router libraries** (they handle middleware chaining):
```go
// chi router
r := chi.NewRouter()
r.Use(middleware.Logger)
r.Use(middleware.Recoverer)
r.Use(authMiddleware)

r.Get("/users/{id}", getUser)
```

---

### Popular Router/Middleware Libraries

| Library | Install | Why Use |
|---------|---------|---------|
| **`chi`** | `go get github.com/go-chi/chi/v5` | Lightweight, stdlib-compatible, great middleware |
| **`gorilla/mux`** | `go get github.com/gorilla/mux` | Feature-rich routing, path variables |
| **`gin`** | `go get github.com/gin-gonic/gin` | Fast, batteries-included, popular |
| **`echo`** | `go get github.com/labstack/echo/v4` | Fast, clean API, good middleware |
| **`fiber`** | `go get github.com/gofiber/fiber/v2` | Express-like, very fast |

---

## Part 6: HTTP Server Setup (Putting It All Together)

```go
package main

import (
    "encoding/json"
    "log"
    "net/http"
    "time"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
)

func main() {
    r := chi.NewRouter()

    // Global middleware (applies to all routes)
    r.Use(middleware.RequestID)   // add request ID to context
    r.Use(middleware.RealIP)      // get real IP behind proxy
    r.Use(middleware.Logger)      // log every request
    r.Use(middleware.Recoverer)   // recover from panics

    // Routes
    r.Get("/health", healthHandler)

    r.Route("/api/v1", func(r chi.Router) {
        r.Use(authMiddleware)   // auth only for /api/v1/*

        r.Get("/users/{id}", getUserHandler)
        r.Post("/users", createUserHandler)
        r.Put("/users/{id}", updateUserHandler)
        r.Delete("/users/{id}", deleteUserHandler)
    })

    server := &http.Server{
        Addr:         ":8080",
        Handler:      r,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
    }

    log.Println("Server starting on :8080")
    log.Fatal(server.ListenAndServe())
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
}
```

---

## Part 7: Gin Framework — Key Concepts

---

### Why Gin?

Gin is one of the most popular Go web frameworks — fast, batteries-included, and close to `net/http`.

```bash
go get github.com/gin-gonic/gin
```

---

### Basic Gin Server

```go
import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()   // includes Logger + Recovery middleware

    r.GET("/users/:id", getUser)
    r.POST("/users", createUser)
    r.PUT("/users/:id", updateUser)
    r.DELETE("/users/:id", deleteUser)

    r.Run(":8080")   // listen on port 8080
}
```

---

### Gin Context — `*gin.Context`

Gin wraps `http.Request` and `http.ResponseWriter` into `*gin.Context`:

```go
func getUser(c *gin.Context) {
    // Path params
    id := c.Param("id")               // /users/:id

    // Query params
    page := c.Query("page")           // ?page=1
    limit := c.DefaultQuery("limit", "10")  // default value

    // Headers
    token := c.GetHeader("Authorization")

    // Send response
    c.JSON(200, gin.H{"id": id, "page": page})
    c.JSON(http.StatusOK, user)
    c.String(200, "Hello %s", name)
    c.Status(204)   // no body
    c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})
}
```

---

### ⚠️ The Request Body Read-Once Problem

**This is a critical concept in Gin (and any HTTP framework).**

`r.Body` (or `c.Request.Body`) is an `io.Reader` — **you can only read it once**. After reading, it's exhausted (like draining a pipe).

```go
// ❌ PROBLEM — body read in middleware, empty in handler
func loggingMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        body, _ := io.ReadAll(c.Request.Body)   // reads entire body
        log.Println("Request body:", string(body))
        c.Next()   // handler now gets empty body!
    }
}

func createUser(c *gin.Context) {
    var user User
    c.ShouldBindJSON(&user)   // ❌ body is empty → binding fails!
}
```

---

### ✅ Fix: Restore the Body with `io.NopCloser`

After reading the body, put it back so downstream handlers can read it again:

```go
import (
    "bytes"
    "io"
)

func loggingMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Read the body
        bodyBytes, err := io.ReadAll(c.Request.Body)
        if err != nil {
            c.AbortWithStatusJSON(400, gin.H{"error": "cannot read body"})
            return
        }

        // ✅ Restore the body — create a new reader from the bytes
        c.Request.Body = io.NopCloser(bytes.NewBuffer(bodyBytes))

        // Log it
        log.Println("Request body:", string(bodyBytes))

        c.Next()   // handler can now read body again ✅
    }
}
```

**How it works:**
```
io.ReadAll(body)          → drains the body into []byte
bytes.NewBuffer(bodyBytes) → creates a new in-memory reader from those bytes
io.NopCloser(...)         → wraps it with a no-op Close() to satisfy io.ReadCloser interface
c.Request.Body = ...       → replaces the exhausted body with the fresh one
```

---

### `io.NopCloser` — What It Does

```go
// io.NopCloser wraps an io.Reader to make it an io.ReadCloser
// The Close() method does nothing (no-op)
// Used when you have a []byte or *bytes.Buffer but need an io.ReadCloser

body := io.NopCloser(bytes.NewBufferString(`{"name":"Alice"}`))
// body satisfies io.ReadCloser interface
// body.Close() → does nothing
// body.Read(p) → reads from the buffer
```

---

### Gin Middleware Pattern

```go
// Gin middleware returns gin.HandlerFunc
func authMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        if token == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})
            return   // c.Abort() stops the chain — next handlers NOT called
        }

        userID, err := validateToken(token)
        if err != nil {
            c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"})
            return
        }

        c.Set("userID", userID)   // store in context
        c.Next()                  // continue to handler
    }
}

// In handler — get from context
func getProfile(c *gin.Context) {
    userID, exists := c.Get("userID")
    if !exists {
        c.JSON(401, gin.H{"error": "not authenticated"})
        return
    }
    c.JSON(200, gin.H{"userID": userID})
}
```

**`c.Abort()` vs `return` in Gin:**

| | Effect |
|-|--------|
| `return` alone | Exits the current function, BUT next handlers still run |
| `c.Abort()` | Stops the entire middleware chain — subsequent handlers NOT called |
| `c.AbortWithStatusJSON(code, obj)` | Abort + send JSON response |

---

### Binding Request Data

```go
type CreateUserRequest struct {
    Name  string `json:"name"  binding:"required"`
    Email string `json:"email" binding:"required,email"`
    Age   int    `json:"age"   binding:"min=1,max=120"`
}

func createUser(c *gin.Context) {
    var req CreateUserRequest

    // ShouldBind — returns error (don't abort automatically)
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }

    // Bind — aborts with 400 automatically on error
    if err := c.BindJSON(&req); err != nil {
        return   // already responded with 400
    }

    // Bind from query params
    c.ShouldBindQuery(&req)

    // Bind from form data
    c.ShouldBind(&req)
}
```

**`ShouldBind` vs `Bind`:**
| | On error | Use when |
|-|---------|---------|
| `ShouldBindJSON` | Returns error, you handle it | Most cases ✅ |
| `BindJSON` | Auto-sends 400, aborts | Quick & dirty |

---

### Route Grouping

```go
r := gin.Default()

// Public routes
r.GET("/health", healthHandler)

// API v1 group
v1 := r.Group("/api/v1")
{
    // Public API
    v1.POST("/login", loginHandler)
    v1.POST("/register", registerHandler)

    // Protected routes — apply auth middleware to group
    protected := v1.Group("/")
    protected.Use(authMiddleware())
    {
        protected.GET("/profile", getProfile)
        protected.GET("/users/:id", getUser)
        protected.POST("/users", createUser)
    }
}
```

---

### Gin Mode — Development vs Production

```go
// Development mode — logs colored, verbose
gin.SetMode(gin.DebugMode)

// Production mode — no debug logs, better performance
gin.SetMode(gin.ReleaseMode)

// Or via env variable (preferred)
// GIN_MODE=release ./myapp
```

---

### Error Handling in Gin

```go
// Custom error handler — centralize error responses
func errorHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        // Check errors after handler runs
        if len(c.Errors) > 0 {
            err := c.Errors.Last()
            c.JSON(500, gin.H{"error": err.Error()})
        }
    }
}

// In handler — add error without responding
func getUser(c *gin.Context) {
    user, err := service.GetUser(c.Request.Context(), id)
    if err != nil {
        c.Error(err)   // add to error list, errorHandler middleware handles response
        return
    }
    c.JSON(200, user)
}
```

---

### Gin Built-in Middleware

```go
r := gin.New()   // no default middleware

// Add manually
r.Use(gin.Logger())    // request logging
r.Use(gin.Recovery())  // panic recovery → 500 response
```

---

---

## Part 8: `net/http` vs Gin — Advantages

---

### `net/http` Advantages (Standard Library)

| Advantage | Detail |
|-----------|--------|
| **No dependencies** | Zero external imports — ships with Go |
| **Stable API** | Never breaks — maintained by Go team |
| **Smaller binary** | No extra framework code |
| **Full control** | No hidden behavior, no magic |
| **Compatible with everything** | All middleware libraries work with it |
| **Sufficient for most use cases** | routing, middleware, JSON — all doable |
| **Better for libraries** | Don't force framework on library users |
| **Easier testing** | `httptest.NewRecorder()` works directly |

```go
// net/http — explicit, no magic
mux := http.NewServeMux()
mux.HandleFunc("/users/{id}", getUser)   // Go 1.22+ supports path params

server := &http.Server{
    Addr:         ":8080",
    Handler:      mux,
    ReadTimeout:  15 * time.Second,
    WriteTimeout: 15 * time.Second,
}
```

---

### Gin Advantages

| Advantage | Detail |
|-----------|--------|
| **Faster routing** | Uses httprouter — faster than `net/http` ServeMux |
| **`*gin.Context`** | Combines request+response, helper methods |
| **Built-in binding** | Validates request body with struct tags |
| **`gin.H`** | Quick JSON response helper |
| **Middleware ecosystem** | Lots of ready-made Gin middleware |
| **Route grouping** | Clean API versioning |
| **Less boilerplate** | `c.JSON(200, data)` vs setting headers manually |

---

### When to Choose Which

| Use Case | Use |
|---------|-----|
| Microservice / small API | `net/http` + `chi` |
| Large REST API with many routes | `gin` or `echo` |
| Writing a library | `net/http` — don't lock users into framework |
| Rapid prototyping | `gin` |
| Performance-critical | `fiber` (fasthttp-based) or `gin` |
| Need to stay close to stdlib | `chi` (stdlib-compatible) |

---

### The Body-Read Problem — `net/http` vs Gin

The body-read-once issue is **not Gin-specific** — it's a property of `http.Request.Body` itself. Same issue exists in `net/http`:

```go
// net/http — same problem
func middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        body, _ := io.ReadAll(r.Body)         // drains body
        r.Body = io.NopCloser(bytes.NewBuffer(body))  // restore ✅
        next.ServeHTTP(w, r)
    })
}
```

The fix is identical — `io.NopCloser(bytes.NewBuffer(bodyBytes))`.

---

## Interview Points (Updated) 🎯

**Gin-specific:**
1. `*gin.Context` combines request + response — replaces `(w, r)` pattern
2. **Body can only be read once** — after `io.ReadAll`, body is empty
3. Fix: `c.Request.Body = io.NopCloser(bytes.NewBuffer(bodyBytes))` restores body
4. `c.Abort()` stops the middleware chain; plain `return` does NOT
5. `ShouldBindJSON` vs `BindJSON` — prefer `ShouldBindJSON`, handle error yourself
6. `c.Set("key", val)` + `c.Get("key")` — pass data between middleware and handlers
7. Use `gin.SetMode(gin.ReleaseMode)` in production

**`net/http` advantages:**
1. Zero dependencies — stays within stdlib
2. Middleware signature `func(http.Handler) http.Handler` is universal
3. `http.NewServeMux()` in Go 1.22+ supports `{id}` path params natively
4. All testing via `httptest` works without framework knowledge
5. Best for libraries — don't force Gin on your library users

**`io.NopCloser` — the key concept:**
```
io.ReadAll → []byte (body exhausted)
bytes.NewBuffer(b) → *bytes.Buffer (new reader)
io.NopCloser(r) → io.ReadCloser (satisfies interface)
c.Request.Body = ... → body restored for next handler
```

## Part 9: Uber Zap — High-Performance Logger

---

### Why Zap?

Go's standard `log` package is simple but **slow** — it uses string formatting (allocations) for every log call. Uber's `zap` is designed to be:

- **10x faster** than standard `log`
- **Zero allocation** for common log calls
- **Structured logging** — JSON output for log aggregation (Elasticsearch, Datadog, etc.)

```bash
go get go.uber.org/zap
```

---

### Standard `log` vs `zap` — The Problem

```go
// ❌ Standard log — slow, unstructured, hard to parse
log.Printf("User %s logged in from IP %s at %s", userID, ip, time.Now())
// Output: 2024/08/11 14:30:00 User alice logged in from IP 192.168.1.1 at ...

// ✅ zap — fast, structured, machine-readable
logger.Info("user logged in",
    zap.String("user_id", userID),
    zap.String("ip", ip),
)
// Output: {"level":"info","ts":1723369800,"msg":"user logged in","user_id":"alice","ip":"192.168.1.1"}
```

---

### Two Loggers in Zap

#### 1. `zap.Logger` — Zero allocation (production use)

```go
import "go.uber.org/zap"

// Production logger — JSON output, fast
logger, err := zap.NewProduction()
defer logger.Sync()   // flush buffered logs before exit

logger.Info("server started",
    zap.String("addr", ":8080"),
    zap.Int("port", 8080),
    zap.Bool("tls", false),
)

logger.Error("database error",
    zap.Error(err),
    zap.String("query", sql),
    zap.Duration("took", elapsed),
)
```

#### 2. `zap.SugaredLogger` — Convenient, slightly slower

```go
sugar := logger.Sugar()   // get sugared logger from base logger

// Printf-style (convenient but slower — allocations)
sugar.Infof("user %s logged in", userID)
sugar.Errorf("failed to connect: %v", err)

// Structured (still fast)
sugar.Infow("user logged in",
    "user_id", userID,
    "ip", ip,
)
```

**When to use which:**
| | `zap.Logger` | `zap.SugaredLogger` |
|-|-------------|---------------------|
| Performance | ✅ Zero allocation | ⚠️ Some allocation |
| API style | Explicit typed fields | Printf + key-value pairs |
| Use case | Hot path, high throughput | General use, convenience |
| Convert | `logger.Sugar()` → sugar | `sugar.Desugar()` → logger |

---

### Creating Loggers

```go
// Development — human-readable, colored output
logger, _ := zap.NewDevelopment()

// Production — JSON output, warnings + above only
logger, _ := zap.NewProduction()

// Custom config
cfg := zap.Config{
    Level:       zap.NewAtomicLevelAt(zap.InfoLevel),
    Development: false,
    Encoding:    "json",   // or "console"
    OutputPaths: []string{"stdout", "/var/log/app.log"},
    ErrorOutputPaths: []string{"stderr"},
    EncoderConfig: zap.NewProductionEncoderConfig(),
}
logger, _ := cfg.Build()
```

---

### Log Levels

```go
logger.Debug("debug info")    // detailed, usually disabled in prod
logger.Info("info message")   // normal operational messages
logger.Warn("warning")        // something unexpected but not fatal
logger.Error("error occurred", zap.Error(err))  // errors
logger.Fatal("fatal error", zap.Error(err))     // logs then calls os.Exit(1)
logger.Panic("panic!", zap.Error(err))          // logs then panics
```

---

### Typed Fields — All Common Types

```go
logger.Info("request processed",
    zap.String("method", "GET"),
    zap.Int("status", 200),
    zap.Int64("user_id", 12345),
    zap.Float64("latency_ms", 23.5),
    zap.Bool("cached", true),
    zap.Duration("took", 23*time.Millisecond),
    zap.Time("at", time.Now()),
    zap.Error(err),
    zap.Any("metadata", someStruct),     // use for unknown types
    zap.Strings("tags", []string{"a","b"}),
    zap.ByteString("body", bodyBytes),
)
```

---

### Adding Context — `With` Fields (Request Logger Pattern)

Attach common fields to all logs from a logger:

```go
// Create request-scoped logger
func loggingMiddleware(logger *zap.Logger) gin.HandlerFunc {
    return func(c *gin.Context) {
        requestID := c.GetHeader("X-Request-ID")

        // Create child logger with request-scoped fields
        reqLogger := logger.With(
            zap.String("request_id", requestID),
            zap.String("method", c.Request.Method),
            zap.String("path", c.Request.URL.Path),
            zap.String("ip", c.ClientIP()),
        )

        // Store logger in context — handlers use it
        c.Set("logger", reqLogger)

        start := time.Now()
        c.Next()

        reqLogger.Info("request completed",
            zap.Int("status", c.Writer.Status()),
            zap.Duration("took", time.Since(start)),
        )
    }
}

// In handler — get request logger
func getUser(c *gin.Context) {
    logger := c.MustGet("logger").(*zap.Logger)
    logger.Info("fetching user", zap.String("user_id", c.Param("id")))
}
```

---

### Global Logger — Simplest Setup

```go
func main() {
    // Set global logger — use zap.L() anywhere
    logger, _ := zap.NewProduction()
    zap.ReplaceGlobals(logger)
    defer zap.L().Sync()

    // Anywhere in code
    zap.L().Info("server started", zap.String("addr", ":8080"))
    zap.S().Infof("listening on port %d", 8080)  // S() = global sugared logger
}
```

---

### `zapcore` — Custom Output (Write to File + Stdout)

```go
import (
    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "os"
)

func buildLogger() *zap.Logger {
    // Console encoder for stdout
    consoleEncoder := zapcore.NewConsoleEncoder(zap.NewDevelopmentEncoderConfig())

    // JSON encoder for log file
    fileEncoder := zapcore.NewJSONEncoder(zap.NewProductionEncoderConfig())

    logFile, _ := os.OpenFile("app.log", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)

    core := zapcore.NewTee(
        zapcore.NewCore(consoleEncoder, zapcore.AddSync(os.Stdout), zapcore.DebugLevel),
        zapcore.NewCore(fileEncoder, zapcore.AddSync(logFile), zapcore.InfoLevel),
    )

    return zap.New(core, zap.AddCaller())
}
```

---

### `lumberjack` — Log Rotation with Zap

```bash
go get gopkg.in/natefinish/lumberjack.v2
```

```go
import "gopkg.in/natefinish/lumberjack.v2"

rotatingFile := &lumberjack.Logger{
    Filename:   "/var/log/app.log",
    MaxSize:    100,   // MB before rotation
    MaxBackups: 5,     // number of old files to keep
    MaxAge:     30,    // days
    Compress:   true,  // gzip old files
}

core := zapcore.NewCore(
    zapcore.NewJSONEncoder(zap.NewProductionEncoderConfig()),
    zapcore.AddSync(rotatingFile),
    zapcore.InfoLevel,
)
logger := zap.New(core)
```

---

### Zap vs Other Loggers

| Logger | Performance | Structured | Zero Alloc | Popular |
|--------|------------|-----------|-----------|---------|
| `log` (stdlib) | Slow | ❌ | ❌ | Simple use |
| `logrus` | Medium | ✅ | ❌ | Legacy projects |
| `zap` (Uber) | **Fastest** | ✅ | ✅ | Production Go |
| `zerolog` | Fast | ✅ | ✅ | Alternative to zap |
| `slog` (Go 1.21+) | Fast | ✅ | Partial | Stdlib, modern |

---

### `slog` — Standard Library Structured Logger (Go 1.21+)

If you don't want external dependencies, Go 1.21+ has `log/slog` built-in:

```go
import "log/slog"

// Default — writes to stderr
slog.Info("server started", "addr", ":8080", "port", 8080)

// JSON handler
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("user logged in", "user_id", "alice", "ip", "192.168.1.1")

// With context fields
reqLogger := logger.With("request_id", "abc123", "method", "GET")
reqLogger.Info("processing request")
reqLogger.Error("request failed", "error", err)
```

---

### Zap Best Practices

| Practice | Why |
|----------|-----|
| Use `logger.With(...)` per request | Adds context to all logs automatically |
| `defer logger.Sync()` in main | Flushes buffered logs before exit |
| Use typed fields, not `zap.Any` | Zero allocation, type-safe |
| Pass logger via context or DI | Avoid global state where possible |
| Use `zap.Error(err)` not `zap.String("error", err.Error())` | Preserves error structure |
| `ReleaseMode` + `NewProduction()` | JSON output, correct for log aggregators |
| Avoid `sugar.Printf` in hot paths | Use `logger.Info(msg, fields...)` instead |

---

## Interview Points 🎯

**JSON:**
1. Unexported (lowercase) fields are **never** marshaled
2. `json:",omitempty"` skips zero values — `0`, `""`, `nil`, `false`
3. `json:"-"` always skips the field
4. JSON numbers decode to `float64` by default — use `json.Number` for large ints
5. Use `json.NewDecoder(r.Body).Decode(&v)` for HTTP bodies — streaming, no buffering

**HTTP Client:**
1. **Always set timeout** — `http.DefaultClient` has no timeout
2. **Always `defer resp.Body.Close()`** — prevents connection leak
3. Reuse `http.Client` — it manages a connection pool internally
4. Use `http.NewRequestWithContext` for cancellable requests

**I/O:**
1. `bufio.Scanner` — easiest way to read file line by line
2. `bufio.Writer` — must call `Flush()` or data won't be written
3. `io.ReadAll` — reads everything, use carefully for large data
4. `io.Copy` — stream from reader to writer efficiently

**Project Structure:**
1. `cmd/` — binary entry points only
2. `internal/` — private code; Go compiler blocks external imports
3. `pkg/` — reusable public packages
4. Handler → Service → Repository — the standard 3-layer architecture

**Middleware:**
1. Middleware signature: `func(http.Handler) http.Handler`
2. Call `next.ServeHTTP(w, r)` to pass to next handler
3. **Don't call next** if you return early (auth failure, error)
4. Use `context.WithValue` to pass data from middleware to handlers
5. Apply middleware in order: recovery → logging → auth → handler
