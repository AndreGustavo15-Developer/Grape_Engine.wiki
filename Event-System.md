# 🔄 Event System

This document describes the **Event System** of the Grape Engine — the communication mechanism that enables interaction between modules, plugins, and core systems in a decoupled and scalable way.

---

## 🧠 Overview

The Event System is responsible for **message-based communication** across the engine.

Instead of direct dependencies between systems, communication is performed through events.

This approach:

* reduces coupling
* improves flexibility
* enables extensibility
* supports modular architecture

---

## 🎯 Goals

The Event System is designed to:

* decouple systems
* enable flexible communication
* support plugins and extensions
* allow dynamic behavior
* centralize message routing

---

## 🧩 Core Concepts

### Event

An **event** is a message that represents something that happened in the system.

Examples:

* input received
* entity created
* collision detected
* resource loaded

---

### Listener

A **listener** is a function or system that reacts to a specific type of event.

---

### Dispatcher

The **Event Dispatcher** is responsible for:

* registering listeners
* dispatching events
* routing messages

---

## 🔄 Event Flow

The typical event flow is:

```text id="z2k1qn"
Emitter → Event Dispatcher → Listeners
```

---

## 🔧 Event Structure

Events follow a generic structure:

```c id="1m7z5n"
typedef struct GrapeEvent {
    const char* type;
    void* data;
} GrapeEvent;
```

### Notes

* `type` identifies the event
* `data` contains event-specific payload

---

## 🔗 Event Subscription

Systems and plugins can subscribe to events.

### Example (conceptual)

```c id="mx7yqp"
subscribe("OnEntityCreated", callback);
```

### Characteristics

* multiple listeners per event
* dynamic registration/unregistration
* supports runtime changes

---

## 📤 Event Emission

Events can be emitted by:

* modules
* plugins
* core systems

### Example

```c id="g4c1lw"
emit(event);
```

---

## ⚙️ Dispatch Modes

The Event System may support different dispatch strategies:

### Synchronous Dispatch

* events are processed immediately
* simple and predictable
* may impact performance

### Asynchronous Dispatch (planned)

* events are queued
* processed later
* improves performance and scalability

---

## 📦 Event Queue (Future)

An event queue may be introduced:

```text id="ycf3m1"
Emit → Queue → Process → Dispatch
```

### Benefits

* decouples event timing
* improves performance
* enables multithreading

---

## 🔁 Event Types

Events can be categorized:

### System Events

* internal engine events
* e.g., lifecycle, resource events

### Gameplay Events

* game logic events
* e.g., entity actions, interactions

### Plugin Events

* extension-driven events

---

## 🔗 Integration with Modules

* modules emit events
* modules listen to events

Example:

* Physics module emits collision event
* Gameplay system listens and reacts

---

## 🔌 Integration with Plugins

Plugins interact exclusively through the Event System:

* subscribe to events
* emit custom events

This ensures:

* safety
* isolation
* extensibility

---

## ⚠️ Constraints

* events must remain lightweight
* excessive event usage should be avoided
* event types should be well-defined
* memory ownership must be clear

---

## 🧠 Design Considerations

* string-based vs ID-based event types (future optimization)
* memory allocation strategy for event data
* thread-safety for async dispatch

---

## 🚀 Future Improvements

Planned enhancements include:

* event type hashing (for performance)
* lock-free event queues
* multithreaded dispatch
* priority-based event handling

---

## 🧭 Next Steps

For deeper understanding, see:

* [[Core System]]
* [[Module System]]
* [[Plugin System]]
* [[Game Loop]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
