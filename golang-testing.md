# Go — Testing, Unit Tests & Popular Libraries

---

## Part 1: Built-in Testing (`testing` package)

---

### Basic Unit Test Structure

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}
```

```go
// math_test.go  ← must end in _test.go
package math

import "testing"

func TestAdd(t *testing.T) {         // must start with Test
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2,3) = %d; want 5", result)
    }
}
```

```bash
go test ./...          # run all tests
go test -v ./...       # verbose — shows each test name
go test -run TestAdd   # run specific test
```

---

### `t` Methods — What You Need to Know

| Method | When to Use |
|--------|-------------|
| `t.Errorf("msg", args...)` | Fail test, continue running |
| `t.Fatalf("msg", args...)` | Fail test, stop immediately |
| `t.Error("msg")` | Fail test, continue |
| `t.Fatal("msg")` | Fail test, stop |
| `t.Log("msg")` | Print only when test fails or `-v` |
| `t.Skip("reason")` | Skip this test |
| `t.Helper()` | Marks function as test helper (better error lines) |

---

### Table-Driven Tests (Go Idiomatic Pattern)

Write one test function for many cases:

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive numbers", 2, 3, 5},
        {"negative numbers", -1, -2, -3},
        {"zero", 0, 0, 0},
        {"mixed", -1, 5, 4},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d,%d) = %d; want %d", tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

```bash
go test -run TestAdd/positive   # run only "positive numbers" subtest
go test -run TestAdd            # run all subtests
```

---

### Testing Errors

```go
func Divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

func TestDivide(t *testing.T) {
    // Test success case
    result, err := Divide(10, 2)
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if result != 5 {
        t.Errorf("got %d; want 5", result)
    }

    // Test error case
    _, err = Divide(10, 0)
    if err == nil {
        t.Error("expected error, got nil")
    }
}
```

---

### Setup & Teardown — `TestMain`

Runs once before/after ALL tests in a package:

```go
func TestMain(m *testing.M) {
    // Setup — runs once before all tests
    setupDatabase()

    code := m.Run()  // run all tests

    // Teardown — runs once after all tests
    teardownDatabase()

    os.Exit(code)
}
```

Per-test setup with `t.Cleanup`:

```go
func TestSomething(t *testing.T) {
    db := setupTestDB(t)
    t.Cleanup(func() {
        db.Close()  // runs after THIS test finishes
    })

    // test code...
}
```

---

### Parallel Tests

```go
func TestSomething(t *testing.T) {
    t.Parallel()  // this test can run in parallel with others
    // test code
}
```

---

### Benchmarks

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {   // b.N is auto-tuned by Go
        Add(100, 200)
    }
}
```

```bash
go test -bench=.            # run all benchmarks
go test -bench=BenchmarkAdd -benchmem   # with memory stats

# Output:
# BenchmarkAdd-8   1000000000   0.25 ns/op   0 B/op   0 allocs/op
#                      ↑           ↑            ↑           ↑
#                  iterations   time/call  bytes/call  allocs/call
```

---

### Testing HTTP Handlers

```go
import (
    "net/http"
    "net/http/httptest"
    "testing"
)

func TestMyHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/hello", nil)
    w := httptest.NewRecorder()

    MyHandler(w, req)

    resp := w.Result()
    if resp.StatusCode != http.StatusOK {
        t.Errorf("status = %d; want 200", resp.StatusCode)
    }
}
```

---

### Coverage

```bash
go test -cover ./...                         # show % coverage
go test -coverprofile=coverage.out ./...     # save coverage data
go tool cover -html=coverage.out             # open in browser (shows which lines covered)
```

---

---

## Part 2: Popular Third-Party Testing Libraries

---

### 1. `testify` — Most Used Go Testing Library

**Install:**
```bash
go get github.com/stretchr/testify
```

**Why use it:** Cleaner assertions, better error messages, mocking.

#### `assert` — continues on failure

```go
import "github.com/stretchr/testify/assert"

func TestAdd(t *testing.T) {
    result := Add(2, 3)

    assert.Equal(t, 5, result)                    // equal
    assert.NotEqual(t, 0, result)                 // not equal
    assert.Nil(t, err)                            // nil check
    assert.NotNil(t, result)                      // not nil
    assert.True(t, result > 0)                    // boolean
    assert.Error(t, err)                          // error is not nil
    assert.NoError(t, err)                        // error is nil
    assert.Contains(t, "hello world", "hello")   // string contains
    assert.Len(t, slice, 3)                       // length check
    assert.ElementsMatch(t, []int{1,2,3}, result) // same elements, any order
}
```

#### `require` — stops on failure (like `t.Fatal`)

```go
import "github.com/stretchr/testify/require"

func TestDB(t *testing.T) {
    db, err := connectDB()
    require.NoError(t, err)  // STOP if error — no point continuing
    require.NotNil(t, db)

    result, err := db.Query("SELECT 1")
    assert.NoError(t, err)   // continue even if this fails
}
```

#### `mock` — mocking interfaces

```go
import "github.com/stretchr/testify/mock"

// Define the interface
type UserRepository interface {
    GetUser(id int) (*User, error)
}

// Create mock
type MockUserRepo struct {
    mock.Mock
}

func (m *MockUserRepo) GetUser(id int) (*User, error) {
    args := m.Called(id)
    return args.Get(0).(*User), args.Error(1)
}

// Use in test
func TestGetUser(t *testing.T) {
    mockRepo := new(MockUserRepo)
    mockRepo.On("GetUser", 1).Return(&User{Name: "Alice"}, nil)

    service := NewUserService(mockRepo)
    user, err := service.GetUser(1)

    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
    mockRepo.AssertExpectations(t)  // verify mock was called correctly
}
```

---

### 2. `gomock` — Google's Mocking Framework

**Install:**
```bash
go install github.com/golang/mock/mockgen@latest
go get github.com/golang/mock/gomock
```

**Generate mock automatically from interface:**
```bash
mockgen -source=user_repo.go -destination=mocks/mock_user_repo.go
```

**Use in test:**
```go
import (
    "testing"
    "github.com/golang/mock/gomock"
    "yourapp/mocks"
)

func TestGetUser(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    mockRepo := mocks.NewMockUserRepository(ctrl)
    mockRepo.EXPECT().GetUser(1).Return(&User{Name: "Alice"}, nil)

    service := NewUserService(mockRepo)
    user, err := service.GetUser(1)

    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
}
```

**testify/mock vs gomock:**

| | testify/mock | gomock |
|-|-------------|--------|
| Setup | Manual struct | Auto-generated from interface |
| Code gen | ❌ Manual | ✅ `mockgen` |
| Strictness | Flexible | Strict (expects exact calls) |
| Popular for | Simple mocks | Large codebases |

---

### 3. `go-sqlmock` — Mock SQL Database

**Install:**
```bash
go get github.com/DATA-DOG/go-sqlmock
```

Test database code **without a real database**:

```go
import (
    "database/sql"
    "github.com/DATA-DOG/go-sqlmock"
)

func TestGetUser(t *testing.T) {
    db, sqlMock, err := sqlmock.New()
    require.NoError(t, err)
    defer db.Close()

    // Set expectation
    rows := sqlmock.NewRows([]string{"id", "name"}).
        AddRow(1, "Alice")
    sqlMock.ExpectQuery("SELECT .* FROM users WHERE id").
        WithArgs(1).
        WillReturnRows(rows)

    // Run your code
    repo := NewUserRepo(db)
    user, err := repo.GetUser(1)

    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)

    // Verify all expectations were met
    assert.NoError(t, sqlMock.ExpectationsWereMet())
}
```

---

### 4. `httpretty` / `httpmock` — Mock HTTP Clients

**Install:**
```bash
go get github.com/jarcoal/httpmock
```

Test code that calls external APIs **without real HTTP calls**:

```go
import "github.com/jarcoal/httpmock"

func TestCallExternalAPI(t *testing.T) {
    httpmock.Activate()
    defer httpmock.DeactivateAndReset()

    // Register mock response
    httpmock.RegisterResponder("GET", "https://api.example.com/user/1",
        httpmock.NewJsonResponderOrPanic(200, map[string]string{
            "name": "Alice",
        }))

    // Call your function that uses http.Get internally
    user, err := FetchUser(1)

    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
}
```

---

### 5. `faker` — Generate Fake Test Data

**Install:**
```bash
go get github.com/bxcodec/faker/v4
```

```go
import "github.com/bxcodec/faker/v4"

type User struct {
    Name  string `faker:"name"`
    Email string `faker:"email"`
    Phone string `faker:"phone_number"`
    Age   int    `faker:"boundary_start=18, boundary_end=65"`
}

func TestCreateUser(t *testing.T) {
    var user User
    faker.FakeData(&user)
    // user.Name  = "John Smith"
    // user.Email = "john@example.com"
    // user.Age   = 34
}
```

---

### 6. `goleak` — Detect Goroutine Leaks in Tests

**Install:**
```bash
go get go.uber.org/goleak
```

```go
import "go.uber.org/goleak"

func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m)  // fails if goroutines leak during tests
}

// OR per test
func TestMyFunc(t *testing.T) {
    defer goleak.VerifyNone(t)
    // if any goroutine leaks after this test → test fails
}
```

---

## Summary — Which Library for What

| Need | Use |
|------|-----|
| Simple assertions | `testify/assert` + `testify/require` |
| Mocking interfaces (quick) | `testify/mock` |
| Mocking interfaces (generated) | `gomock` + `mockgen` |
| Mocking SQL database | `go-sqlmock` |
| Mocking external HTTP calls | `httpmock` |
| Generating fake test data | `faker` |
| Detecting goroutine leaks | `goleak` |
| HTTP handler testing | `net/http/httptest` (built-in) |

---

## Best Practices 🎯

1. **File naming** — test files must end in `_test.go`
2. **Function naming** — test functions must start with `Test`
3. **Table-driven tests** — preferred Go pattern for multiple cases
4. **Use `require` for setup, `assert` for checks** — stop early if setup fails
5. **Test the behavior, not the implementation** — test what the function does, not how
6. **Mock at the interface boundary** — depend on interfaces, not concrete types
7. **Use `t.Cleanup`** — for teardown tied to a specific test
8. **Keep tests fast** — slow tests get skipped; mock I/O, DB, HTTP
9. **Use `-race` flag** — detects data races: `go test -race ./...`
10. **Aim for 70-80% coverage** — 100% is often overkill and brittle

```bash
# The two commands you'll use most
go test -v -race ./...                      # run with race detector
go test -v -race -cover ./...               # with coverage
```
