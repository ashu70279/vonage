# Go Design Patterns: Behavioral Patterns in Go

---

## Table of Contents

| # | Pattern | Category | Key Problem Solved |
|---|---|---|---|
| [Part 5](#part-5-the-strategy-pattern-behavioral) | **Strategy** | Behavioral | Eliminate massive switch/if-else by encapsulating swappable algorithms |
| [Part 6](#part-6-the-observer-pattern-behavioral) | **Observer** | Behavioral | Automatic one-to-many notification when subject state changes |
| [Part 7](#part-7-the-command-pattern-behavioral) | **Command** | Behavioral | Encapsulate requests as objects to enable undo/redo, queuing, logging |
| [Part 8](#part-8-the-state-pattern-behavioral) | **State** | Behavioral | Alter object behavior when its internal state changes |

---

## Part 5: The Strategy Pattern (Behavioral)

### Definition

The Strategy pattern defines multiple algorithms, encapsulates their logic in dedicated classes/structs, and enables changing an algorithm's behavior **at runtime**. It's particularly useful when you have multiple ways to perform a task and want to choose the approach dynamically.

### Popular Real-life Examples

| Domain | Context | Strategies |
|---|---|---|
| Courier Service | Shipping Cost Calculation | Discount for Premium, Flat Fee, Distance-based, Weight-based |
| Shopping Cart | Payment Options | CreditCard, PayPal, UPI, Cash |
| Vehicle Manufacturing | Drive Modes | SUVs, EVs, Off-road require different drive modes |

---

### Problems WITHOUT the Strategy Pattern

1. **Massive Conditional Blocks** → Bloated classes with giant `switch`/`if-else` chains
2. **Open/Closed Violation** → Must modify existing code to add new behaviors
3. **Single Responsibility Violation** → One struct handles too many concerns
4. **Code Duplication** → Same algorithm logic copy-pasted across multiple structs
5. **Tight Coupling** → Logic and behavior are inseparable from the struct
6. **Testing Complexity** → Cannot test behaviors in isolation

---

### Core Concepts

#### Why We Need It

- **Eliminates Code Duplication**: If multiple sibling structs share the same specific behavior (e.g., `SportsVehicle` and `OffroadVehicle` both needing "Special Drive"), you don't rewrite the logic twice — you inject it.
- **Runtime Flexibility**: You can swap an object's behavior while the program is running just by swapping the strategy.
- **Open/Closed Principle**: Add new behaviors (e.g., `HoverDriveStrategy`) without touching the existing `Vehicle` code.

#### When to Use

- When you have multiple structs that differ **only in their behavior**.
- When you want to avoid massive `if-else` or `switch` statements inside a method.
- When you need to heavily **reuse specific algorithms** across completely different objects.

---

### How to Implement

| Step | What to Do |
|---|---|
| **1. Strategy Interface** | Create an interface for the behavior (e.g., `DriveStrategy`) |
| **2. Concrete Strategies** | Create structs that implement that interface (e.g., `NormalDriveStrategy`, `SpecialDriveStrategy`) |
| **3. Context (Parent)** | Create your main object (`Vehicle`) with a field of the interface type |
| **4. Execution** | The main object delegates behavior to the injected strategy — it doesn't implement it itself |

---

### Full Go Implementation — Vehicle System

**Scenario**: A base parent vehicle has normal drive. Passenger vehicles use normal drive. Both Sports Vehicles and Off-road Vehicles require "Special Drive" — but we avoid duplicating that logic.

```go
package main

import "fmt"

// --- 1. The Strategy Interface ---
// Extract the behavior into an interface instead of locking it inside the parent.
type DriveStrategy interface {
    Drive()
}

// --- 2. Concrete Strategies (The Algorithms) ---

type NormalDriveStrategy struct{}

func (n *NormalDriveStrategy) Drive() {
    fmt.Println("Driving with NORMAL capabilities (Standard Engine, 2WD)")
}

type SpecialDriveStrategy struct{}

func (s *SpecialDriveStrategy) Drive() {
    fmt.Println("Driving with SPECIAL capabilities (High Power, 4x4, Terrain Modifiers)")
}

// --- 3. The Context (Parent Object) ---
// Vehicle does NOT implement the drive logic itself.
// It holds a reference to the Strategy interface.
type Vehicle struct {
    name          string
    driveStrategy DriveStrategy // Composition!
}

// Drive delegates the action to whatever strategy was injected.
func (v *Vehicle) Drive() {
    fmt.Printf("[%s] is starting... ", v.name)
    v.driveStrategy.Drive()
}

// --- 4. Constructors (Injecting the Strategies) ---

func NewBaseVehicle() *Vehicle {
    return &Vehicle{name: "Generic Base Vehicle", driveStrategy: &NormalDriveStrategy{}}
}

func NewPassengerVehicle() *Vehicle {
    return &Vehicle{name: "Passenger Minivan", driveStrategy: &NormalDriveStrategy{}}
}

func NewOffroadVehicle() *Vehicle {
    return &Vehicle{name: "Off-road Jeep", driveStrategy: &SpecialDriveStrategy{}}
}

// SportsVehicle and OffroadVehicle both reuse SpecialDriveStrategy — zero duplication!
func NewSportsVehicle() *Vehicle {
    return &Vehicle{name: "Sports Car", driveStrategy: &SpecialDriveStrategy{}}
}

// --- 5. main ---
func main() {
    parent    := NewBaseVehicle()
    passenger := NewPassengerVehicle()
    offroad   := NewOffroadVehicle()
    sports    := NewSportsVehicle()

    fmt.Println("--- Testing Vehicle Behaviors ---")
    parent.Drive()
    passenger.Drive()
    offroad.Drive()
    sports.Drive()

    // Runtime Flexibility: swap the strategy mid-execution!
    fmt.Println("\n--- Upgrading Passenger Vehicle at Runtime ---")
    passenger.driveStrategy = &SpecialDriveStrategy{}
    passenger.Drive() // Now it drives like a sports car!
}
```

**Output:**
```
--- Testing Vehicle Behaviors ---
[Generic Base Vehicle] is starting... Driving with NORMAL capabilities (Standard Engine, 2WD)
[Passenger Minivan] is starting...   Driving with NORMAL capabilities (Standard Engine, 2WD)
[Off-road Jeep] is starting...       Driving with SPECIAL capabilities (High Power, 4x4, Terrain Modifiers)
[Sports Car] is starting...          Driving with SPECIAL capabilities (High Power, 4x4, Terrain Modifiers)

--- Upgrading Passenger Vehicle at Runtime ---
[Passenger Minivan] is starting...   Driving with SPECIAL capabilities (High Power, 4x4, Terrain Modifiers)
```

---

### Roadmap Application 1 — In-Memory Cache (Phase 3)

**Scenario**: `LRUCache`, `LFUCache`, and `FIFOCache` are 90% identical. Only the **eviction behavior** differs. Instead of three separate structs, write one `Cache` struct and inject the behavior.

```go
package main

import "fmt"

// 1. Strategy Interface
type EvictionStrategy interface {
    Evict(c *Cache)
}

// 2. Concrete Behaviors
type LRUStrategy struct{}
func (l *LRUStrategy) Evict(c *Cache) { fmt.Println("Evicting least recently used item...") }

type LFUStrategy struct{}
func (l *LFUStrategy) Evict(c *Cache) { fmt.Println("Evicting least frequently used item...") }

// 3. Single Cache Struct — differs only by injected behavior
type Cache struct {
    storage  map[string]string
    capacity int
    evictor  EvictionStrategy // The behavior is injected here!
}

func (c *Cache) Add(key, value string) {
    if len(c.storage) >= c.capacity {
        c.evictor.Evict(c) // Delegate the eviction
    }
    c.storage[key] = value
}

func main() {
    lruCache := &Cache{
        storage:  make(map[string]string),
        capacity: 2,
        evictor:  &LRUStrategy{},
    }

    lruCache.Add("A", "1")
    lruCache.Add("B", "2")
    lruCache.Add("C", "3") // Triggers LRU eviction
}
```

> **Key Insight**: To get an `LFUCache`, you don't create a new struct — you just pass `&LFUStrategy{}` to the same `Cache`.

---

### Roadmap Application 2 — E-commerce Discounts (Phase 5)

#### ❌ The Bad Way — Massive Switch Statement

```go
// Every new discount type forces you to open and modify this function.
// This violates the Open/Closed Principle.
func CalculateTotal(cartTotal float64, discountType string) float64 {
    switch discountType {
    case "VIP":
        fmt.Println("Applying 20% VIP discount")
        return cartTotal * 0.80
    case "SEASONAL":
        fmt.Println("Applying ₹500 Seasonal discount")
        return cartTotal - 500
    case "CLEARANCE":
        fmt.Println("Applying 50% Clearance discount")
        return cartTotal * 0.50
    default:
        return cartTotal
    }
}
```

**Why this is bad**: Every time marketing invents a new discount (e.g., "Black Friday"), you must open the core checkout function, edit the `switch`, and risk breaking the entire payment flow.

#### ✅ The Good Way — Strategy Pattern

```go
// 1. Define the Strategy
type DiscountStrategy interface {
    ApplyDiscount(cartTotal float64) float64
}

// 2. Independent, isolated behaviors
type VIPDiscount struct{}
func (v *VIPDiscount) ApplyDiscount(total float64) float64 { return total * 0.80 }

type SeasonalDiscount struct{}
func (s *SeasonalDiscount) ApplyDiscount(total float64) float64 { return total - 500 }

// To add Black Friday: just create a new struct. Touch NOTHING else.
type BlackFridayDiscount struct{}
func (b *BlackFridayDiscount) ApplyDiscount(total float64) float64 { return total * 0.60 }

// 3. Core Logic — no switch, no if-else!
type CheckoutCart struct {
    Total    float64
    Discount DiscountStrategy
}

func (c *CheckoutCart) CalculateFinalPrice() float64 {
    if c.Discount == nil {
        return c.Total
    }
    return c.Discount.ApplyDiscount(c.Total)
}

func main() {
    cart := &CheckoutCart{
        Total:    2000.0,
        Discount: &VIPDiscount{}, // Plug in any behavior
    }
    fmt.Printf("Final Price: ₹%.2f\n", cart.CalculateFinalPrice())
}
```

> **Takeaway**: Adding a `BlackFridayDiscount` means creating one new struct. `CheckoutCart` and `CalculateFinalPrice` are **never touched**. Core code stays safe, clean, and switch-free.

---

---

## Part 6: The Observer Pattern (Behavioral)

### Definition

> **The Observer Pattern** is a behavioral design pattern where an object (aka the "subject" or "observable" or "publisher") maintains a list of dependents (called "observers") and **automatically notifies them whenever there is a change in its state**. The pattern also allows addition and removal of observers at runtime.

#### Visual Intuition

```
+------------------------------------+        +------------------------------------------+
|  Observable (Publisher/Subject)    |        |  Observer (dependents/subscribers)       |
|                                    |        |  +----------+ +----------+ +----------+  |
|         ( state )                  | notify |  | observer | | observer | | observer |  |
|              |                     |------->|  |    1     | |    2     | |    3     |  |
|         value1 <-- CHANGED         |        |  +----------+ +----------+ +----------+  |
|         value2                     | notify |  +----------+ +----------+ +----------+  |
|         value3                     |------->|  | observer | | observer | | observer |  |
|                                    |        |  |    4     | |    5     | |    6     |  |
+------------------------------------+        |  +----------+ +----------+ +----------+  |
                                             +------------------------------------------+
```

When `value1` (the state) changes inside the Observable, it fires `notify()` and **all 6 registered observers are automatically updated** — no polling required.

---

### Real-life Examples

| Domain | How Observer Works |
|---|---|
| **Weather Applications** | Multiple devices receive updates from a single weather station whenever sensor readings change. |
| **Social Media Feeds** | When you follow someone on Instagram/Facebook/Twitter, you become an observer of their profile. When they post, you're automatically notified. |
| **Subscription Services** | YouTube subscriptions notify viewers of new videos; magazine/newspaper subscriptions push new issues to all subscribers. |
| **Stock Market Trackers** | When the price of a stock (the state/observable) changes, all interested investors (the observers) are sent notifications instantly. |

---

### Core Concepts

#### Why We Need It

- **One-to-Many Dependency**: One main object (the **Observable / Subject**) has multiple dependents (**Observers**). When the subject's state changes, all dependents are automatically notified.
- **Automatic Notification**: No custom polling logic needed. The Observable handles broadcasting.
- **Loose Coupling**: The Observable only knows that an object implements the `Observer` interface — it's unaware of concrete types.

#### When to Use

| Phase | Scenario |
|---|---|
| **Phase 5 E-commerce** | When an `Order` changes state to "Shipped," the Inventory System, Payment System, and Notification System must all react. |
| **Event-Driven UI** | When a user clicks "Submit," multiple UI panels update their state. |
| **Distributed Systems** | A weather station updates sensor data; multiple displays and feeds update simultaneously. |

---

### UML Structure — Class Diagrams

#### Diagram 1: Full Observer Pattern Class Diagram

```
                    +------------------------------+
                    | <<Interface>>                |
                    | Observable                   |
                    +------------------------------+
                    | + add(Observer)              |
                    | + remove(Observer)           |
                    | + notify()                   |
                    | + setData()                  |
                    +------------------------------+
                               △ (realizes)
                               |
          +-------------------------------------+        +--------------------------+
          | ConcreteObservable                  |        | <<Interface>>            |
          +-------------------------------------+        | Observer                 |
          | - observableState                   | has-a  +--------------------------+
          | - observers: Observer[]             |◆──────►| + update(ObservableData) |
          +-------------------------------------+        +--------------------------+
          | + add(Observer)                     |                 △ (realizes)
          | + remove(Observer)                  |                 |
          | + notify()                          |       +---------+-----------+
          | + setData()                         |       |                     |
          +-------------------------------------+  +--------------------+ +--------------------+
                    ▲ (instantiates)              | ConcreteObserverA  | | ConcreteObserverB  |
                    |                             +--------------------+ +--------------------+
               +--------+    observer.update(this)| - observerState    | |                    |
               | Client |   ◄...................   | + update(OData)    | | + update(OData)    |
               +--------+                         +--------------------+ +--------------------+
```

> **The notify() sticky note**: The key logic inside `notify()` must always be:
> ```
> for each observer in observers {
>     observer.update()
> }
> ```

#### Diagram 2: Observer Pattern — Standard Subject/Observer Naming (GoF)

```
+----------------------------+              +------------------------+
| <<interface>>              |              | <<interface>>          |
| Subject                    |◄─────────────| Observer               |
|                            | observes/    |                        |
| +registerObserver(Observer)|  gets state  | +update()              |
| +removeObserver(Observer)  |   from       +------------------------+
| +notifyObservers()         |                         △ (realizes)
+----------------------------+                         |
         △ (realizes)
         |
+----------------------------+  notifies   +------------------------+
| ConcreteSubject            |────────────►| ConcreteObserver       |
+----------------------------+             +------------------------+
| - observersList            |◄────────────| - observerState        |
| - subjectState             |  observes/  | + update()             |
+----------------------------+  gets state +------------------------+
| + getState()               |
| + setState()               |   for each observer in observersList {
| + registerObserver(Obs)    |◄.......  observer.update()
| + removeObserver(Obs)      |          }
| + notifyObservers()        |
+----------------------------+
```

#### Diagram 3: Weather Station — Concrete Structure

```
                  +------------------------+    [Observable Interface]
                  | WeatherPublisher       |
                  +------------------------+
                           △ (implements)
                           |
[Client] ──────►  +------------------------+      [Observer Interface]
                  | WeatherStation         |◄────────────────────────────────+
                  | [Concrete Observable]  |     +----------------------------+
                  +------------------------+     | WeatherObserver            |
                                                 +----------------------------+
                                                          △ (implements)
                                                          |
                             +----------------------------+--------------------+
                             |                                                 |
                  +-------------------------+                +------------------+
                  | CurrentConditionsDisplay|                | ForecastDisplay  |
                  | [Concrete Observer]     |                | [Concrete Observer]
                  +-------------------------+                +------------------+
```

#### UML Element Reference

| UML Element | What It Means |
|---|---|
| `<<Interface>> Observable / Subject` | Contract for the Subject — manages and notifies observers |
| `<<Interface>> Observer` | Contract for listeners — must implement `update()` |
| `observers: Observer[]` ("has-a" / ◆) | The aggregate list inside `ConcreteObservable` |
| `notifyObservers()` / `notify()` | Contains **the crucial loop** that calls `update()` on every registered observer |
| Dotted arrow + △ ("is-a" / realizes) | `ConcreteObserverA/B` implement the `Observer` interface |
| `ConcreteSubject` ← `ConcreteObserver` | Observer pulls state back from Subject via `getState()` |

---

### How to Implement — 4 Steps

| Step | Action |
|---|---|
| **1** | Define the two contracts: `Observable` and `Observer` interfaces |
| **2** | Create `ConcreteObservable`: holds the `observers []Observer` slice and implements `add()`, `remove()`, `notify()`, and a state-change trigger |
| **3** | Create `ConcreteObserver` structs: each implements `update(data string)` with its own custom logic |
| **4** | In `main` (the Client): instantiate subject and observers, wire them via `add()`, then trigger events via the state-change method |

---

### Full Go Implementation

```go
package main

import "fmt"

// ==========================================================
// --- STEP 1: DEFINE THE CONTRACTS (Interfaces) ---
// ==========================================================

// Observable is the contract for the Subject.
// It manages observers and triggers notifications.
type Observable interface {
    add(observer Observer)
    remove(observer Observer)
    notify()
}

// Observer is the contract for all listeners.
type Observer interface {
    update(data string)
}

// ==========================================================
// --- STEP 2: CREATE CONCRETE OBSERVABLE (The Subject) ---
// ==========================================================

type ConcreteObservable struct {
    observers       []Observer // "has-a" aggregation
    observableState string     // The state that drives notifications
}

func (co *ConcreteObservable) add(o Observer) {
    co.observers = append(co.observers, o)
}

func (co *ConcreteObservable) remove(o Observer) {
    fmt.Println("[Subject] Hypothetically removing observer...")
}

// notify — THE KEY LOGIC: loop and call update() on every observer.
func (co *ConcreteObservable) notify() {
    for _, o := range co.observers {
        o.update(co.observableState)
    }
}

// setData is the state-change trigger. It updates state then broadcasts.
func (co *ConcreteObservable) setData(data string) {
    fmt.Printf("\n[Subject] State is changing to: '%s'\n", data)
    co.observableState = data
    co.notify() // Broadcast to all registered observers
}

// ==========================================================
// --- STEP 3: CREATE CONCRETE OBSERVERS ---
// ==========================================================

type ConcreteObserverA struct {
    observerState string
}

func (oa *ConcreteObserverA) update(observableData string) {
    fmt.Printf("\t[ObserverA] Received notification. Updated own state to: '%s'\n", observableData)
    oa.observerState = observableData
}

type ConcreteObserverB struct{}

func (ob *ConcreteObserverB) update(data string) {
    fmt.Printf("\t[ObserverB] Received notification. I just printed a log.\n")
}

// ==========================================================
// --- STEP 4: CONNECT & TRIGGER EVENTS (Client / main) ---
// ==========================================================

func main() {
    // 1. Create instances
    subject := &ConcreteObservable{}
    obsA    := &ConcreteObserverA{}
    obsB    := &ConcreteObserverB{}

    fmt.Println("--- Setting up system ---")

    // 2. Wire observers to the subject
    subject.add(obsA)
    subject.add(obsB)
    fmt.Println("System connected. 2 Observers listening.")

    // 3. Trigger state changes — observers are notified automatically
    fmt.Println("\n--- Triggering event 1 ---")
    subject.setData("ACTIVE")

    fmt.Println("\n--- Triggering event 2 ---")
    subject.setData("PROCESSING")
}
```

**Output:**
```
--- Setting up system ---
System connected. 2 Observers listening.

--- Triggering event 1 ---
[Subject] State is changing to: 'ACTIVE'
    [ObserverA] Received notification. Updated own state to: 'ACTIVE'
    [ObserverB] Received notification. I just printed a log.

--- Triggering event 2 ---
[Subject] State is changing to: 'PROCESSING'
    [ObserverA] Received notification. Updated own state to: 'PROCESSING'
    [ObserverB] Received notification. I just printed a log.
```

---

### Roadmap Application — E-commerce Order Events (Phase 5)

**Scenario**: When an `Order` changes state to "Shipped," three independent systems must react.

```go
// The Subject (Observable)
type Order struct {
    observers []OrderObserver
    status    string
    orderID   string
}

func (o *Order) AddObserver(obs OrderObserver)    { o.observers = append(o.observers, obs) }
func (o *Order) RemoveObserver(obs OrderObserver) { /* filter observers slice */ }
func (o *Order) notifyAll() {
    for _, obs := range o.observers {
        obs.OnOrderUpdate(o.orderID, o.status)
    }
}

func (o *Order) Ship() {
    o.status = "SHIPPED"
    o.notifyAll() // Inventory, Payment, and Notification all react automatically
}

// The Observer Interface
type OrderObserver interface {
    OnOrderUpdate(orderID, status string)
}

// Concrete Observers — each has its own independent reaction
type InventorySystem struct{}
func (i *InventorySystem) OnOrderUpdate(orderID, status string) {
    if status == "SHIPPED" { fmt.Printf("[Inventory] Reducing stock for order %s\n", orderID) }
}

type PaymentSystem struct{}
func (p *PaymentSystem) OnOrderUpdate(orderID, status string) {
    if status == "SHIPPED" { fmt.Printf("[Payment] Finalizing charge for order %s\n", orderID) }
}

type NotificationSystem struct{}
func (n *NotificationSystem) OnOrderUpdate(orderID, status string) {
    fmt.Printf("[Notification] Sending '%s' email to customer for order %s\n", status, orderID)
}
```

> **Key Insight**: The `Order` struct has **zero knowledge** of `InventorySystem`, `PaymentSystem`, or `NotificationSystem`. It only knows they implement `OrderObserver`. Adding a new listener (e.g., `AnalyticsSystem`) requires zero changes to `Order`.

---

---

---

## Part 7: The Command Pattern (Behavioral)

### Definition

The Command pattern turns a **request or an action into a stand-alone object**. This object contains all the information about the request: the method to call, the arguments to pass, and the object that will execute it (the Receiver).

By encapsulating a request as an object you can:
- Pass commands as method arguments
- Delay or queue their execution
- Support **undo/redo** operations

---

### When to Use It

| Scenario | Why Command Helps |
|---|---|
| **Undo/Redo functionality** | Commands store all data to perform — and reverse — an action |
| **Parameterize objects with actions** | Pass a `Command` to a button without hardcoding what it does |
| **Queue or schedule requests** | Command objects can be stored and executed later, even by different threads |
| **Logging or transactions** | A history of commands enables replay on crash or rollback on failure |

---

### ASCII UML Diagram

```
                        +------------------------------+
                        | <<interface>>                |
                        | Command                      |
+--------------------+  +------------------------------+
| Invoker            |  | + Execute()                  |
+--------------------+  | + Undo()                     |
| - undoStack        |  +------------------------------+
| - redoStack        |               ^
| + Execute(cmd)     |               | implements
| + Undo()           |               |
| + Redo()           |------>+------------------------------+    +----------------------+
+--------------------+       | ConcreteCommand              |    | Receiver             |
                             +------------------------------+    +----------------------+
                             | - receiver *Receiver         |    | + ActionA()          |
          +----------+       | - stateBackup                |--->| + ActionB()          |
          | Client   |------>| + Execute()                  |    +----------------------+
          +----------+       | + Undo()                     |
                             +------------------------------+
```

| Role | Responsibility |
|---|---|
| **Client** | Configures the `ConcreteCommand` and links it to the `Receiver` |
| **Invoker** | Asks the command to execute. Tracks command history for undo/redo |
| **Command** | Interface declaring `Execute()` and `Undo()` |
| **ConcreteCommand** | Implements the interface; calls business logic on the `Receiver` |
| **Receiver** | The object that actually performs the underlying work |

---

### How to Implement — 4 Steps

| Step | Action |
|---|---|
| **1** | Create the **Receiver** with the real business logic methods |
| **2** | Define the **`Command` interface** with `Execute()` and `Undo()` |
| **3** | Create **`ConcreteCommand`** structs — each captures a receiver + payload + backup state |
| **4** | Build the **Invoker** with `undoStack` and `redoStack` slices; wire everything in `main` (Client) |

---

### Full Go Implementation — Air Conditioner Remote

**Scenario**: A remote control that can turn an AC on/off and set its temperature — with full undo/redo support.

```go
package main

import "fmt"

// ----------------------------------------------------
// 1. Receiver: The actual object doing the work
// ----------------------------------------------------
type AirConditioner struct {
    isOn        bool
    temperature int
}

func (ac *AirConditioner) TurnOn() {
    ac.isOn = true
    fmt.Println("AC is now ON")
}

func (ac *AirConditioner) TurnOff() {
    ac.isOn = false
    fmt.Println("AC is now OFF")
}

func (ac *AirConditioner) SetTemperature(temp int) {
    ac.temperature = temp
    fmt.Printf("AC temperature set to %d°C\n", ac.temperature)
}

// ----------------------------------------------------
// 2. Command Interface
// ----------------------------------------------------
type Command interface {
    Execute()
    Undo()
}

// ----------------------------------------------------
// 3. Concrete Commands
// ----------------------------------------------------
type PowerCommand struct {
    ac *AirConditioner
}

func (c *PowerCommand) Execute() {
    if c.ac.isOn {
        c.ac.TurnOff()
    } else {
        c.ac.TurnOn()
    }
}

func (c *PowerCommand) Undo() {
    // Revert the power state (same toggle logic)
    if c.ac.isOn {
        c.ac.TurnOff()
    } else {
        c.ac.TurnOn()
    }
}

type SetTempCommand struct {
    ac       *AirConditioner
    prevTemp int // Backup state for Undo
    newTemp  int
}

func (c *SetTempCommand) Execute() {
    c.prevTemp = c.ac.temperature // Save current state before changing
    c.ac.SetTemperature(c.newTemp)
}

func (c *SetTempCommand) Undo() {
    c.ac.SetTemperature(c.prevTemp) // Restore previous state
}

// ----------------------------------------------------
// 4. Invoker: The Remote Control
// ----------------------------------------------------
type RemoteControl struct {
    undoStack []Command
    redoStack []Command
}

func (r *RemoteControl) ExecuteCommand(cmd Command) {
    cmd.Execute()
    r.undoStack = append(r.undoStack, cmd)
    r.redoStack = nil // Clear redo history on any new action
}

func (r *RemoteControl) Undo() {
    if len(r.undoStack) == 0 {
        fmt.Println("Nothing to undo")
        return
    }
    cmd := r.undoStack[len(r.undoStack)-1]
    r.undoStack = r.undoStack[:len(r.undoStack)-1]

    fmt.Print("Undo: ")
    cmd.Undo()
    r.redoStack = append(r.redoStack, cmd)
}

func (r *RemoteControl) Redo() {
    if len(r.redoStack) == 0 {
        fmt.Println("Nothing to redo")
        return
    }
    cmd := r.redoStack[len(r.redoStack)-1]
    r.redoStack = r.redoStack[:len(r.redoStack)-1]

    fmt.Print("Redo: ")
    cmd.Execute()
    r.undoStack = append(r.undoStack, cmd)
}

// ----------------------------------------------------
// 5. Client
// ----------------------------------------------------
func main() {
    ac     := &AirConditioner{isOn: false, temperature: 24}
    remote := &RemoteControl{}

    powerCmd := &PowerCommand{ac: ac}
    tempCmd1 := &SetTempCommand{ac: ac, newTemp: 22}
    tempCmd2 := &SetTempCommand{ac: ac, newTemp: 18}

    fmt.Println("--- Executing Commands ---")
    remote.ExecuteCommand(powerCmd) // Turns ON
    remote.ExecuteCommand(tempCmd1) // Sets to 22°C
    remote.ExecuteCommand(tempCmd2) // Sets to 18°C

    fmt.Println("\n--- Testing Undo ---")
    remote.Undo() // Reverts temp to 22°C
    remote.Undo() // Reverts power (Turns OFF)

    fmt.Println("\n--- Testing Redo ---")
    remote.Redo() // Redoes power (Turns ON)
    remote.Redo() // Redoes temp to 22°C
}
```

**Output:**
```
--- Executing Commands ---
AC is now ON
AC temperature set to 22°C
AC temperature set to 18°C

--- Testing Undo ---
Undo: AC temperature set to 22°C
Undo: AC is now OFF

--- Testing Redo ---
Redo: AC is now ON
Redo: AC temperature set to 22°C
```

---

### General Boilerplate Template

Use this skeleton for any Command Pattern implementation. Replace `Receiver`, `Action`, and state fields with your domain logic.

```go
package main

// --- 1. Receiver ---
// Contains the actual business logic.
type Receiver struct {
    // Add internal state here
}

func (r *Receiver) Action(val string)       { /* Do something */ }
func (r *Receiver) RevertAction(val string) { /* Revert something */ }

// --- 2. Command Interface ---
type Command interface {
    Execute()
    Undo()
}

// --- 3. Concrete Command ---
// Encapsulates the receiver and the arguments needed for the action.
type ConcreteCommand struct {
    receiver    *Receiver
    payload     string // The new data
    backupState string // Backup of old data for undoing
}

func NewConcreteCommand(r *Receiver, data string) *ConcreteCommand {
    return &ConcreteCommand{receiver: r, payload: data}
}

func (c *ConcreteCommand) Execute() {
    // 1. Save current state: c.backupState = c.receiver.currentState
    // 2. Apply new state:    c.receiver.Action(c.payload)
}

func (c *ConcreteCommand) Undo() {
    // Restore previous state: c.receiver.RevertAction(c.backupState)
}

// --- 4. Invoker ---
// Triggers commands and manages history stacks.
type Invoker struct {
    undoHistory []Command
    redoHistory []Command
}

func (i *Invoker) Execute(c Command) {
    c.Execute()
    i.undoHistory = append(i.undoHistory, c)
    i.redoHistory = nil // Clear redo on new action
}

func (i *Invoker) Undo() {
    if len(i.undoHistory) == 0 { return }
    last := i.undoHistory[len(i.undoHistory)-1]
    i.undoHistory = i.undoHistory[:len(i.undoHistory)-1]
    last.Undo()
    i.redoHistory = append(i.redoHistory, last)
}

func (i *Invoker) Redo() {
    if len(i.redoHistory) == 0 { return }
    last := i.redoHistory[len(i.redoHistory)-1]
    i.redoHistory = i.redoHistory[:len(i.redoHistory)-1]
    last.Execute()
    i.undoHistory = append(i.undoHistory, last)
}
```

---

## Pattern Comparison (All Three)

| Aspect | Strategy | Observer | Command |
|---|---|---|---|
| **Type** | Behavioral | Behavioral | Behavioral |
| **Relationship** | 1 context ↔ 1 strategy | 1 subject ↔ N observers | 1 invoker ↔ N commands |
| **Primary Goal** | Swap interchangeable algorithms | Broadcast state changes automatically | Encapsulate requests as objects |
| **Key Mechanic** | Inject interface at construction/runtime | Loop calling `update()` in `notify()` | `Execute()` + `Undo()` with history stacks |
| **Undo/Redo** | ✗ Not a concern | ✗ Not a concern | ✅ Core feature |
| **OCP Benefit** | New algorithms without touching context | New listeners without touching subject | New commands without touching invoker |
| **Runtime Change** | Swap strategy via field assignment | `add()` / `remove()` observers | Queue or schedule commands |
| **Go Mechanism** | Interface field (composition) | `[]Observer` slice | `[]Command` stack slices |

---

---

## Part 8: The State Pattern (Behavioral)

### ASCII UML Diagram

Here is the structural breakdown of the pattern:

```
+------------------------+             +-----------------------------+
| Context                |             | <<interface>>               |
+------------------------+             | State                       |
| - state: State         |------------>+-----------------------------+
| + Request()            |             | + Handle()                  |
| + ChangeState(state)   |             +-----------------------------+
+------------------------+                    ^              ^
                                              |  implements  |
                         +--------------------+              +--------------------+
                         |                                                        |
              +------------------------------+              +------------------------------+
              | ConcreteStateA               |              | ConcreteStateB               |
              +------------------------------+              +------------------------------+
              | - context: *Context          |              | - context: *Context          |
              | + Handle()                   |              | + Handle()                   |
              +------------------------------+              +------------------------------+
```

### UML Role Breakdown

| Role | Responsibility |
|---|---|
| **Context** | The object the client interacts with. Maintains a reference to a `State` instance that represents its **current state**. |
| **State Interface** | Declares the methods that all concrete states must implement (e.g., `Handle()`). |
| **Concrete States** | Implement the specific behaviors associated with a state. They can also **trigger state transitions** by calling `ChangeState()` on the `Context`. |
