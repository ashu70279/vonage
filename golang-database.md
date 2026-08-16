# Go — Database (MySQL & MongoDB) — Everything You Need to Know

> Focus: Connection management, drivers, pooling, context, transactions, patterns — not query syntax.

---

## Part 1: MySQL / PostgreSQL — `database/sql`

---

### The `database/sql` Package

Go's standard library `database/sql` provides a **generic database interface**. It does NOT contain any database-specific code — you need a **driver**.

```
Your Code
    ↓
database/sql (interface layer)
    ↓
Driver (database-specific, e.g., go-sql-driver/mysql)
    ↓
Database
```

---

### Popular Drivers

| Database | Driver | Install |
|----------|--------|---------|
| MySQL | `go-sql-driver/mysql` | `go get github.com/go-sql-driver/mysql` |
| PostgreSQL | `lib/pq` | `go get github.com/lib/pq` |
| PostgreSQL | `pgx` (recommended) | `go get github.com/jackc/pgx/v5` |
| SQLite | `mattn/go-sqlite3` | `go get github.com/mattn/go-sqlite3` |

---

### Connecting to MySQL

```go
import (
    "database/sql"
    "fmt"
    _ "github.com/go-sql-driver/mysql"   // blank import — registers the driver
)

func connectMySQL() (*sql.DB, error) {
    // DSN = Data Source Name
    dsn := "user:password@tcp(localhost:3306)/dbname?parseTime=true&charset=utf8mb4"
    //       ↑    ↑         ↑              ↑       ↑
    //      user  pass    host:port       db     options

    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return nil, fmt.Errorf("opening db: %w", err)
    }

    // Verify connection actually works
    if err := db.Ping(); err != nil {
        return nil, fmt.Errorf("pinging db: %w", err)
    }

    return db, nil
}
```

> **Important:** `sql.Open` does NOT create a connection. It just validates the DSN. The first actual connection happens on `db.Ping()` or first query.

---

### Connection Pool Configuration (Critical for Production)

`*sql.DB` is a **connection pool**, not a single connection. Configure it properly:

```go
db, _ := sql.Open("mysql", dsn)

// Maximum number of open connections to the database
db.SetMaxOpenConns(25)

// Maximum number of idle connections in the pool
db.SetMaxIdleConns(25)

// Maximum amount of time a connection may be reused
db.SetConnMaxLifetime(5 * time.Minute)

// Maximum amount of time a connection may be idle before being closed
db.SetConnMaxIdleTime(5 * time.Minute)
```

**Why this matters:**

| Setting | Too Low | Too High |
|---------|---------|---------|
| `MaxOpenConns` | Requests queue up | DB overloaded |
| `MaxIdleConns` | Connections recreated frequently | Memory waste |
| `ConnMaxLifetime` | Connections never recycled | Stale connections |

**Rule of thumb for a web server:**
```
MaxOpenConns = number of cores × 4  (or tune by load testing)
MaxIdleConns = MaxOpenConns / 2
ConnMaxLifetime = 5 minutes
```

---

### Always Use Context

```go
// ✅ Always use context versions — enables cancellation/timeout
db.QueryContext(ctx, query, args...)
db.QueryRowContext(ctx, query, args...)
db.ExecContext(ctx, query, args...)

// ❌ Never use non-context versions in production
db.Query(query)       // no cancellation
db.QueryRow(query)    // no cancellation
db.Exec(query)        // no cancellation
```

---

### `*sql.DB` — Key Methods

| Method | Use For |
|--------|---------|
| `db.QueryContext(ctx, q, args...)` | SELECT — multiple rows |
| `db.QueryRowContext(ctx, q, args...)` | SELECT — single row |
| `db.ExecContext(ctx, q, args...)` | INSERT / UPDATE / DELETE |
| `db.PrepareContext(ctx, q)` | Prepare statement for reuse |
| `db.BeginTx(ctx, opts)` | Start a transaction |
| `db.PingContext(ctx)` | Check connection alive |
| `db.Stats()` | Connection pool stats |
| `db.Close()` | Close all connections (usually never called) |

---

### Scanning Rows — Correct Pattern

```go
rows, err := db.QueryContext(ctx, "SELECT id, name, email FROM users WHERE active = ?", true)
if err != nil {
    return nil, fmt.Errorf("querying users: %w", err)
}
defer rows.Close()   // ← ALWAYS defer close

var users []User
for rows.Next() {
    var u User
    if err := rows.Scan(&u.ID, &u.Name, &u.Email); err != nil {
        return nil, fmt.Errorf("scanning user: %w", err)
    }
    users = append(users, u)
}

// Check for errors during iteration
if err := rows.Err(); err != nil {
    return nil, fmt.Errorf("iterating rows: %w", err)
}

return users, nil
```

**Checklist:**
- `defer rows.Close()` — always
- Check `rows.Err()` after the loop — always
- Scan into pointer to the field — always

---

### Single Row

```go
var user User
err := db.QueryRowContext(ctx, "SELECT id, name FROM users WHERE id = ?", id).
    Scan(&user.ID, &user.Name)

if err == sql.ErrNoRows {
    return nil, ErrNotFound   // row doesn't exist
}
if err != nil {
    return nil, fmt.Errorf("querying user: %w", err)
}
return &user, nil
```

---

### Prepared Statements

Reuse the same query template — avoids SQL injection, faster for repeated queries:

```go
stmt, err := db.PrepareContext(ctx, "INSERT INTO users (name, email) VALUES (?, ?)")
if err != nil {
    return fmt.Errorf("preparing statement: %w", err)
}
defer stmt.Close()

// Execute multiple times with different args — efficient
for _, user := range users {
    _, err := stmt.ExecContext(ctx, user.Name, user.Email)
    if err != nil {
        return fmt.Errorf("inserting user %s: %w", user.Name, err)
    }
}
```

---

### Transactions

```go
func transferMoney(ctx context.Context, db *sql.DB, from, to int, amount float64) error {
    tx, err := db.BeginTx(ctx, nil)   // nil = default isolation level
    if err != nil {
        return fmt.Errorf("beginning transaction: %w", err)
    }
    defer tx.Rollback()   // ← always defer Rollback — no-op if Commit succeeds

    // Deduct from sender
    _, err = tx.ExecContext(ctx, "UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, from)
    if err != nil {
        return fmt.Errorf("deducting: %w", err)
    }

    // Add to receiver
    _, err = tx.ExecContext(ctx, "UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, to)
    if err != nil {
        return fmt.Errorf("adding: %w", err)
    }

    // Commit — if this succeeds, Rollback in defer is a no-op
    if err := tx.Commit(); err != nil {
        return fmt.Errorf("committing: %w", err)
    }
    return nil
}
```

**Transaction isolation levels:**
```go
tx, err := db.BeginTx(ctx, &sql.TxOptions{
    Isolation: sql.LevelSerializable,   // or LevelRepeatableRead, LevelReadCommitted
    ReadOnly:  false,
})
```

---

### `sql.NullString`, `sql.NullInt64` — Nullable Fields

```go
type User struct {
    ID        int
    Name      string
    Bio       sql.NullString   // nullable string
    Age       sql.NullInt64    // nullable int
}

var u User
rows.Scan(&u.ID, &u.Name, &u.Bio, &u.Age)

if u.Bio.Valid {
    fmt.Println("Bio:", u.Bio.String)
} else {
    fmt.Println("Bio: not set")
}
```

---

### `sqlx` — Extended `database/sql` (Popular Library)

`sqlx` adds scan-by-name, struct scanning, named params:

```go
go get github.com/jmoiron/sqlx
```

```go
// Scan directly into struct by db tags
type User struct {
    ID    int    `db:"id"`
    Name  string `db:"name"`
    Email string `db:"email"`
}

// Get single row into struct
var user User
err := db.GetContext(ctx, &user, "SELECT * FROM users WHERE id = ?", 1)

// Get multiple rows into slice
var users []User
err := db.SelectContext(ctx, &users, "SELECT * FROM users WHERE active = ?", true)

// Named params
_, err = db.NamedExecContext(ctx,
    "INSERT INTO users (name, email) VALUES (:name, :email)",
    map[string]interface{}{"name": "Alice", "email": "alice@example.com"},
)
```

---

### GORM — Full ORM (Most Popular in Go)

```bash
go get gorm.io/gorm
go get gorm.io/driver/mysql      # MySQL
go get gorm.io/driver/postgres   # PostgreSQL
go get gorm.io/driver/sqlite     # SQLite
```

---

#### Model Definition

```go
import "gorm.io/gorm"

// gorm.Model embeds: ID uint, CreatedAt, UpdatedAt, DeletedAt (soft delete)
type User struct {
    gorm.Model
    Name     string `gorm:"not null"`
    Email    string `gorm:"uniqueIndex;not null"`
    Age      int
    Role     string `gorm:"default:user"`
    Active   bool   `gorm:"default:true"`
    // Associations
    Orders   []Order `gorm:"foreignKey:UserID"`
}

type Order struct {
    gorm.Model
    UserID    uint    `gorm:"not null;index"`
    Product   string
    Amount    float64
    User      User    // belongs-to
}
```

**Struct tag cheat sheet:**
| Tag | Effect |
|-----|--------|
| `gorm:"column:user_name"` | Custom column name |
| `gorm:"primaryKey"` | Mark as primary key |
| `gorm:"uniqueIndex"` | Unique index |
| `gorm:"index"` | Regular index |
| `gorm:"not null"` | NOT NULL constraint |
| `gorm:"default:val"` | Default value |
| `gorm:"size:255"` | VARCHAR size |
| `gorm:"-"` | Ignore field |
| `gorm:"autoCreateTime"` | Auto-set on create |
| `gorm:"autoUpdateTime"` | Auto-set on update |

---

#### Connect + Configure Pool

```go
import (
    "gorm.io/gorm"
    "gorm.io/gorm/logger"
    "gorm.io/driver/mysql"
    "time"
)

func connectGORM() (*gorm.DB, error) {
    dsn := "user:pass@tcp(localhost:3306)/dbname?parseTime=True&charset=utf8mb4"

    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
        Logger: logger.Default.LogMode(logger.Info), // log all queries
    })
    if err != nil {
        return nil, err
    }

    // Access underlying *sql.DB to configure the pool
    sqlDB, err := db.DB()
    if err != nil {
        return nil, err
    }
    sqlDB.SetMaxOpenConns(25)
    sqlDB.SetMaxIdleConns(10)
    sqlDB.SetConnMaxLifetime(5 * time.Minute)

    return db, nil
}
```

---

#### Auto Migration

```go
// Create / update tables to match current struct definitions
// Safe to run on every startup — never drops columns
db.AutoMigrate(&User{}, &Order{})
```

---

#### CRUD Operations (with Context — always)

```go
// ── CREATE ──────────────────────────────────────────────────────────────────
user := User{Name: "Alice", Email: "alice@example.com", Age: 30}
result := db.WithContext(ctx).Create(&user)
// user.ID is set after Create
fmt.Println("inserted ID:", user.ID)
fmt.Println("rows affected:", result.RowsAffected)
fmt.Println("error:", result.Error)

// Batch insert
users := []User{{Name: "Bob"}, {Name: "Carol"}}
db.WithContext(ctx).Create(&users)

// ── READ ─────────────────────────────────────────────────────────────────────
var user User

// By primary key
db.WithContext(ctx).First(&user, 1)           // ORDER BY id LIMIT 1
db.WithContext(ctx).Last(&user)               // ORDER BY id DESC LIMIT 1
db.WithContext(ctx).Take(&user, 1)            // no ORDER BY

// WHERE clause
db.WithContext(ctx).Where("email = ?", "alice@example.com").First(&user)
db.WithContext(ctx).Where("age > ? AND active = ?", 18, true).Find(&users)
db.WithContext(ctx).Where(&User{Name: "Alice"}).First(&user)  // struct conditions

// Find multiple
var users []User
db.WithContext(ctx).Find(&users)                          // all rows
db.WithContext(ctx).Where("active = ?", true).Find(&users)

// Select specific columns
db.WithContext(ctx).Select("name", "email").Find(&users)

// Order, Limit, Offset (pagination)
db.WithContext(ctx).
    Where("active = ?", true).
    Order("created_at DESC").
    Limit(10).
    Offset(20).
    Find(&users)

// ── UPDATE ───────────────────────────────────────────────────────────────────
// Save — updates ALL fields (use carefully)
user.Name = "Alice Updated"
db.WithContext(ctx).Save(&user)

// Updates — update specific fields only
db.WithContext(ctx).Model(&user).Updates(User{Name: "New Name", Age: 31})
db.WithContext(ctx).Model(&user).Updates(map[string]interface{}{"name": "Bob", "age": 32})

// Update single column
db.WithContext(ctx).Model(&user).Update("name", "Final Name")

// Update by condition (no struct needed)
db.WithContext(ctx).Model(&User{}).
    Where("active = ?", false).
    Update("role", "inactive")

// ── DELETE ───────────────────────────────────────────────────────────────────
// Soft delete (sets DeletedAt, does NOT remove row) — works with gorm.Model
db.WithContext(ctx).Delete(&user, 1)

// Hard delete (permanent)
db.WithContext(ctx).Unscoped().Delete(&user, 1)

// Delete by condition
db.WithContext(ctx).Where("age < ?", 18).Delete(&User{})
```

---

#### Checking Errors (Important Pattern)

```go
result := db.WithContext(ctx).First(&user, id)
if result.Error != nil {
    if errors.Is(result.Error, gorm.ErrRecordNotFound) {
        return nil, ErrNotFound   // map to your domain error
    }
    return nil, result.Error
}
```

---

#### Transactions in GORM

```go
// Method 1: Transaction helper — auto rollback on error
err := db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
    if err := tx.Create(&User{Name: "Alice"}).Error; err != nil {
        return err  // tx.Rollback() called automatically
    }
    if err := tx.Create(&Order{UserID: 1, Product: "phone"}).Error; err != nil {
        return err
    }
    return nil  // tx.Commit() called automatically
})

// Method 2: Manual (for finer control)
tx := db.WithContext(ctx).Begin()
defer func() {
    if r := recover(); r != nil {
        tx.Rollback()
    }
}()

if err := tx.Create(&user).Error; err != nil {
    tx.Rollback()
    return err
}
if err := tx.Save(&order).Error; err != nil {
    tx.Rollback()
    return err
}
tx.Commit()
```

---

#### Associations & Preloading

```go
// Preload — load associated records (avoids N+1 problem)
var users []User
db.WithContext(ctx).Preload("Orders").Find(&users)
// SQL: SELECT * FROM users; SELECT * FROM orders WHERE user_id IN (1,2,3...)

// Nested preload
db.WithContext(ctx).Preload("Orders.Items").Find(&users)

// Preload with condition
db.WithContext(ctx).
    Preload("Orders", "amount > ?", 100).
    Find(&users)

// Joins (eager loading with JOIN — one query)
db.WithContext(ctx).
    Joins("JOIN orders ON orders.user_id = users.id").
    Where("orders.amount > ?", 100).
    Find(&users)
```

---

#### Hooks (Lifecycle Callbacks)

```go
// BeforeCreate — runs before INSERT
func (u *User) BeforeCreate(tx *gorm.DB) error {
    u.Email = strings.ToLower(u.Email)  // normalize email
    if u.Email == "" {
        return errors.New("email required")
    }
    return nil
}

// AfterCreate — runs after INSERT
func (u *User) AfterCreate(tx *gorm.DB) error {
    // e.g., send welcome email, emit event
    return nil
}

// BeforeUpdate / AfterUpdate / BeforeDelete / AfterDelete — same pattern
```

---

#### Raw SQL with GORM (Escape Hatch)

```go
// Raw query — scan results into struct
var users []User
db.WithContext(ctx).Raw("SELECT * FROM users WHERE age > ?", 18).Scan(&users)

// Exec — for INSERT/UPDATE/DELETE with raw SQL
db.WithContext(ctx).Exec("UPDATE users SET active = ? WHERE id = ?", true, 1)

// Named args
db.WithContext(ctx).
    Raw("SELECT * FROM users WHERE name = @name AND age = @age",
        sql.Named("name", "Alice"), sql.Named("age", 30)).
    Scan(&users)
```

---

#### GORM Scopes — Reusable Query Conditions

```go
// Define a scope function
func ActiveUsers(db *gorm.DB) *gorm.DB {
    return db.Where("active = ?", true)
}

func Paginate(page, pageSize int) func(*gorm.DB) *gorm.DB {
    return func(db *gorm.DB) *gorm.DB {
        offset := (page - 1) * pageSize
        return db.Offset(offset).Limit(pageSize)
    }
}

// Use scopes
db.WithContext(ctx).Scopes(ActiveUsers, Paginate(2, 10)).Find(&users)
```

---

#### GORM Logger (Slow Query Detection)

```go
import "gorm.io/gorm/logger"

newLogger := logger.New(
    log.New(os.Stdout, "
", log.LstdFlags),
    logger.Config{
        SlowThreshold:             200 * time.Millisecond, // warn if > 200ms
        LogLevel:                  logger.Warn,
        IgnoreRecordNotFoundError: true,
        Colorful:                  true,
    },
)

db, _ := gorm.Open(mysql.Open(dsn), &gorm.Config{Logger: newLogger})
```

---

#### GORM vs sqlx vs database/sql — When to Use

| | `database/sql` | `sqlx` | `GORM` |
|---|---|---|---|
| Full control | ✅ | ✅ | ❌ |
| Auto struct scan | ❌ | ✅ | ✅ |
| Migrations | ❌ | ❌ | ✅ AutoMigrate |
| Associations | ❌ | ❌ | ✅ |
| Hooks | ❌ | ❌ | ✅ |
| Performance | Fastest | Fast | Slight overhead |
| Learning curve | Low | Low | Medium |
| Best for | Raw control, huge perf needs | Light wrapper, existing schemas | RAD, CRUD-heavy services |

---

---

## Part 2: MongoDB — `mongo-driver`

---

### Official Driver

```bash
go get go.mongodb.org/mongo-driver/mongo
go get go.mongodb.org/mongo-driver/bson
```

---

### Connecting to MongoDB

```go
import (
    "context"
    "go.mongodb.org/mongo-driver/mongo"
    "go.mongodb.org/mongo-driver/mongo/options"
)

func connectMongo(uri string) (*mongo.Client, error) {
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    clientOpts := options.Client().ApplyURI(uri)
    client, err := mongo.Connect(ctx, clientOpts)
    if err != nil {
        return nil, fmt.Errorf("connecting to mongo: %w", err)
    }

    // Verify connection
    if err := client.Ping(ctx, nil); err != nil {
        return nil, fmt.Errorf("pinging mongo: %w", err)
    }

    return client, nil
}

// URI format
uri := "mongodb://user:password@localhost:27017"
uri := "mongodb+srv://user:password@cluster.mongodb.net"  // Atlas
```

---

### Key MongoDB Concepts in Go

```go
client, _ := connectMongo(uri)

// Get database
db := client.Database("myapp")

// Get collection
collection := db.Collection("users")
```

---

### BSON Tags — Struct Mapping

```go
import "go.mongodb.org/mongo-driver/bson/primitive"

type User struct {
    ID        primitive.ObjectID `bson:"_id,omitempty"`   // MongoDB's ObjectID
    Name      string             `bson:"name"`
    Email     string             `bson:"email"`
    CreatedAt time.Time          `bson:"created_at"`
    Active    bool               `bson:"active"`
}
```

| Tag | Effect |
|-----|--------|
| `bson:"name"` | Use "name" as field name in MongoDB |
| `bson:"_id,omitempty"` | Map to `_id`, omit if zero |
| `bson:"-"` | Never store in MongoDB |
| `bson:",omitempty"` | Skip if zero value |

---

### Connection Pool in MongoDB Driver

The MongoDB driver handles connection pooling automatically:

```go
clientOpts := options.Client().
    ApplyURI(uri).
    SetMaxPoolSize(25).           // max connections in pool
    SetMinPoolSize(5).            // min connections to maintain
    SetMaxConnIdleTime(5 * time.Minute).
    SetConnectTimeout(10 * time.Second).
    SetServerSelectionTimeout(5 * time.Second)
```

---

### Always Use Context

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// All operations take context
collection.InsertOne(ctx, doc)
collection.FindOne(ctx, filter)
collection.Find(ctx, filter)
collection.UpdateOne(ctx, filter, update)
collection.DeleteOne(ctx, filter)
```

---

### Key MongoDB Operations Structure

```go
// Filters and updates use bson.D (ordered) or bson.M (map)
import "go.mongodb.org/mongo-driver/bson"

// bson.M — unordered map (most common)
filter := bson.M{"email": "alice@example.com"}
filter := bson.M{"active": true, "age": bson.M{"$gt": 18}}

// bson.D — ordered document (use when order matters)
filter := bson.D{{"email", "alice@example.com"}}

// Update operators
update := bson.M{
    "$set":   bson.M{"name": "Bob"},
    "$inc":   bson.M{"age": 1},
    "$push":  bson.M{"tags": "golang"},
    "$unset": bson.M{"temporary_field": ""},
}
```

---

### Cursor — Iterating Multiple Results

```go
cursor, err := collection.Find(ctx, bson.M{"active": true})
if err != nil {
    return nil, fmt.Errorf("finding users: %w", err)
}
defer cursor.Close(ctx)   // ← always close cursor

var users []User
if err := cursor.All(ctx, &users); err != nil {   // decode all at once
    return nil, fmt.Errorf("decoding users: %w", err)
}

// OR — iterate one by one (memory-efficient for large results)
for cursor.Next(ctx) {
    var user User
    if err := cursor.Decode(&user); err != nil {
        return nil, err
    }
    users = append(users, user)
}
if err := cursor.Err(); err != nil {
    return nil, err
}
```

---

### MongoDB Transactions (Replica Set Required)

```go
func transferWithTransaction(ctx context.Context, client *mongo.Client) error {
    session, err := client.StartSession()
    if err != nil {
        return err
    }
    defer session.EndSession(ctx)

    _, err = session.WithTransaction(ctx, func(sessCtx mongo.SessionContext) (interface{}, error) {
        // Both operations are in the same transaction
        db := client.Database("myapp")

        _, err := db.Collection("accounts").UpdateOne(sessCtx,
            bson.M{"_id": fromID},
            bson.M{"$inc": bson.M{"balance": -amount}},
        )
        if err != nil {
            return nil, err
        }

        _, err = db.Collection("accounts").UpdateOne(sessCtx,
            bson.M{"_id": toID},
            bson.M{"$inc": bson.M{"balance": amount}},
        )
        return nil, err
    })
    return err
}
```

---

### Indexes in Go (Important for Performance)

```go
import "go.mongodb.org/mongo-driver/mongo/indexopt"

// Create index
indexModel := mongo.IndexModel{
    Keys:    bson.D{{"email", 1}},    // 1 = ascending, -1 = descending
    Options: options.Index().SetUnique(true),
}

indexName, err := collection.Indexes().CreateOne(ctx, indexModel)

// Compound index
compoundIndex := mongo.IndexModel{
    Keys: bson.D{
        {"user_id", 1},
        {"created_at", -1},
    },
}
```

---

## Part 3: Common Patterns for Both Databases

---

### Repository Pattern — Clean Architecture

```go
// Define interface — not tied to any specific DB
type UserRepository interface {
    GetByID(ctx context.Context, id string) (*User, error)
    Create(ctx context.Context, user *User) error
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id string) error
    List(ctx context.Context, filter UserFilter) ([]*User, error)
}

// MySQL implementation
type mysqlUserRepo struct {
    db *sql.DB
}

func NewMySQLUserRepo(db *sql.DB) UserRepository {
    return &mysqlUserRepo{db: db}
}

func (r *mysqlUserRepo) GetByID(ctx context.Context, id string) (*User, error) {
    // MySQL-specific implementation
}

// MongoDB implementation
type mongoUserRepo struct {
    col *mongo.Collection
}

func NewMongoUserRepo(col *mongo.Collection) UserRepository {
    return &mongoUserRepo{col: col}
}

func (r *mongoUserRepo) GetByID(ctx context.Context, id string) (*User, error) {
    // MongoDB-specific implementation
}

// Service doesn't know which DB is used
type UserService struct {
    repo UserRepository  // ← interface
}
```

---

### Graceful Shutdown — Closing DB Connections

```go
func main() {
    db, _ := connectMySQL()

    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt, syscall.SIGTERM)

    <-quit
    fmt.Println("Shutting down...")

    // Give in-flight requests time to complete
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    // Close DB
    if err := db.Close(); err != nil {
        log.Println("Error closing DB:", err)
    }
}

// MongoDB
defer func() {
    if err := client.Disconnect(ctx); err != nil {
        log.Println("Error disconnecting MongoDB:", err)
    }
}()
```

---

### DB Health Check Endpoint

```go
func healthHandler(db *sql.DB, mongoClient *mongo.Client) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        ctx, cancel := context.WithTimeout(r.Context(), 1*time.Second)
        defer cancel()

        status := map[string]string{"status": "ok"}

        if err := db.PingContext(ctx); err != nil {
            status["mysql"] = "unhealthy: " + err.Error()
            w.WriteHeader(http.StatusServiceUnavailable)
        } else {
            status["mysql"] = "healthy"
        }

        if err := mongoClient.Ping(ctx, nil); err != nil {
            status["mongo"] = "unhealthy: " + err.Error()
            w.WriteHeader(http.StatusServiceUnavailable)
        } else {
            status["mongo"] = "healthy"
        }

        json.NewEncoder(w).Encode(status)
    }
}
```

---

### Connection Pool Stats — Monitor in Production

```go
// MySQL / PostgreSQL
stats := db.Stats()
fmt.Printf("Open connections: %d\n", stats.OpenConnections)
fmt.Printf("In use: %d\n", stats.InUse)
fmt.Printf("Idle: %d\n", stats.Idle)
fmt.Printf("Wait count: %d\n", stats.WaitCount)
fmt.Printf("Wait duration: %v\n", stats.WaitDuration)

// Expose as metrics (Prometheus pattern)
prometheus.MustRegister(prometheus.NewGaugeFunc(
    prometheus.GaugeOpts{Name: "db_open_connections"},
    func() float64 { return float64(db.Stats().OpenConnections) },
))
```

---

## Part 4: MySQL vs MongoDB — Go-Specific Comparison

| Aspect | MySQL (`database/sql`) | MongoDB (`mongo-driver`) |
|--------|----------------------|------------------------|
| Driver | `go-sql-driver/mysql` | `mongo-driver` |
| Data format | Rows + columns | BSON documents |
| Struct tags | `db:"name"` (sqlx) or manual scan | `bson:"name"` |
| Null handling | `sql.NullString`, `sql.NullInt64` | Use pointer fields `*string` |
| Connection pool | `db.SetMaxOpenConns()` | `options.Client().SetMaxPoolSize()` |
| Transactions | `db.BeginTx()` | `session.WithTransaction()` (replica set) |
| ORM | GORM, sqlx | Embedded in driver |
| Cursor | `rows.Next()` + `rows.Scan()` | `cursor.Next()` + `cursor.Decode()` |
| Always close | `defer rows.Close()` | `defer cursor.Close(ctx)` |
| Context | `QueryContext`, `ExecContext` | All methods take context |

---

## Interview Points 🎯

**MySQL / `database/sql`:**
1. `sql.Open` does NOT create a connection — `Ping()` does
2. `*sql.DB` is a **connection pool**, not a single connection — configure it!
3. Always use `defer rows.Close()` — prevents connection leak
4. Always check `rows.Err()` after loop — errors during iteration
5. Use `sql.NullString` / `sql.NullInt64` for nullable DB columns
6. `defer tx.Rollback()` is safe after commit — it's a no-op
7. Always use `QueryContext`, `ExecContext` — never non-context versions in production

**MongoDB:**
1. Blank import `_ "github.com/go-sql-driver/mysql"` — registers the driver
2. `client.Ping()` verifies real connection after `mongo.Connect()`
3. Always `defer cursor.Close(ctx)` — same as `rows.Close()` for SQL
4. `bson:"_id,omitempty"` — the `omitempty` prevents sending zero ObjectID
5. MongoDB transactions require a **replica set** — not available on single-node standalone
6. `bson.M` = unordered map; `bson.D` = ordered document — use `bson.M` for most cases
7. Create indexes from Go code with `collection.Indexes().CreateOne()`

**GORM:**
1. `gorm.Model` embeds `ID`, `CreatedAt`, `UpdatedAt`, `DeletedAt` (soft delete built-in)
2. Always use `db.WithContext(ctx)` — never call GORM methods without a context
3. `db.First()` vs `db.Take()` — `First` adds `ORDER BY id`; `Take` does not
4. Check `result.Error` and use `errors.Is(err, gorm.ErrRecordNotFound)` for not-found
5. Preload for associations — avoids N+1 queries (`db.Preload("Orders").Find(&users)`)
6. `db.Transaction(func(tx *gorm.DB) error {...})` auto-commits on `nil`, auto-rollbacks on error
7. `db.Save()` updates ALL fields; `db.Updates()` updates only non-zero fields — know the difference
8. Access underlying `*sql.DB` via `db.DB()` to configure the connection pool

**General:**
1. **Repository pattern** — depend on interface, not concrete DB type
2. **Always pass context** — enables query cancellation, timeout, deadline
3. **Close DB connection gracefully** — wait for in-flight requests first
4. Monitor **connection pool stats** in production — `WaitCount` growing = pool too small
