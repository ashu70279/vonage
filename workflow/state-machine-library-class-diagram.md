# Embeddable State-Machine Library — Class Diagram

Design prompt: model a business process (an order, or a single node inside a Journey Builder graph) as a state machine with states, allowed transitions, guards, and side-effecting actions. Must be embeddable inside a larger workflow engine, and support persistence of current state plus replay of history to reconstruct state after a crash.

## Class Diagram

```mermaid
classDiagram
    class State {
        <<value object>>
        +Name string
    }

    class Event {
        <<value object>>
        +Name string
    }

    class Guard {
        <<interface>>
        +Evaluate(ctx, data) bool
    }

    class Action {
        <<interface>>
        +Execute(ctx, data) error
    }

    class Transition {
        +From State
        +Event Event
        +To State
        +Guard Guard
        +Action Action
    }

    class StateMachineDefinition {
        +Name string
        +InitialState State
        +Transitions []Transition
        +AddTransition(t Transition)
        +FindTransition(from State, event Event) Transition
    }

    class AppliedEvent {
        <<value object>>
        +SequenceNo int
        +Event Event
        +FromState State
        +ToState State
        +Timestamp time.Time
        +Data map~string,any~
    }

    class MachineInstance {
        +ID string
        +Definition StateMachineDefinition
        +CurrentState State
        +Version int
        +Fire(ctx, event, data) error
        +CurrentHistory() []AppliedEvent
        -applyTransition(t Transition, ev AppliedEvent)
    }

    class EventStore {
        <<interface>>
        +Append(instanceID string, ev AppliedEvent) error
        +LoadHistory(instanceID string) []AppliedEvent
    }

    class SnapshotStore {
        <<interface>>
        +SaveSnapshot(instanceID string, state State, version int) error
        +LoadSnapshot(instanceID string) (State, int, error)
    }

    class MachineRepository {
        +EventStore EventStore
        +SnapshotStore SnapshotStore
        +Load(instanceID string, def StateMachineDefinition) MachineInstance
        +Save(instance MachineInstance) error
        -replay(events List~AppliedEvent~) State
    }

    class JourneyNode {
        <<embeds this library>>
        +NodeID string
        +Machine MachineInstance
    }

    StateMachineDefinition "1" o-- "many" Transition : contains
    Transition --> State : from/to
    Transition --> Event : triggered by
    Transition ..> Guard : uses
    Transition ..> Action : uses
    MachineInstance --> StateMachineDefinition : references
    MachineInstance "1" *-- "many" AppliedEvent : history
    MachineRepository ..> EventStore : uses
    MachineRepository ..> SnapshotStore : uses
    MachineRepository ..> MachineInstance : builds/persists
    JourneyNode *-- MachineInstance : embeds
```

## Why each class exists

- **`StateMachineDefinition`** — the *static* rulebook (states/transitions), shared/reusable across many instances. Per-instance data does not belong here.
- **`MachineInstance`** — the *live*, stateful thing — one per order/journey-node. Holds only `CurrentState` plus a reference to the shared definition, not its own copy of the rules.
- **`Guard`** and **`Action`** are separate interfaces, not one blob, because they answer different questions: "is this transition *allowed* right now" vs. "what happens *because* it fired." Separating them also makes each independently testable/mockable.
- **`AppliedEvent`** — the event-sourcing unit. This is what actually gets persisted, not just a current-state string.
- **`EventStore`** vs **`SnapshotStore`** are split deliberately: `EventStore` is the source of truth (append-only, replayable); `SnapshotStore` is a pure optimization so replay doesn't have to walk the entire history every time (e.g. snapshot every N events, replay only the tail since).
- **`MachineRepository`** owns the *replay* logic (`Load` = snapshot + replay remaining events; `Save` = append new events since the last save). This is the piece that answers "reconstruct state after a crash."
- **`JourneyNode`** — intentionally a thin wrapper that *embeds* a `MachineInstance`, proving the library composes into a bigger graph rather than assuming it owns the whole workflow.

## Open design questions to raise unprompted in an interview

- What happens on a crash **between** running the `Action` (side effect) and persisting the `AppliedEvent`? (Answer direction: make actions idempotent, or use an outbox/two-phase commit between the action's own persistence and the event log.)
- Replay must **not** re-run `Action`s — only reconstruct `CurrentState`. Keep "apply the transition" and "run the side effect" as separate code paths.
- Guards run before actions; actions run before the state is considered changed — if the action fails, the transition must not be committed.
- Concurrent `Fire()` calls on the same `MachineInstance` need an optimistic-concurrency guard (the `Version` field) to avoid lost updates when persisting.
