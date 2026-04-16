# ⚙️ Execution Model & System Scheduling

This document describes the **Execution Model** of the Grape Engine — how systems are scheduled, ordered, and executed during runtime.

---

## 🧠 Overview

The Execution Model defines how:

* systems are executed
* dependencies are resolved
* execution order is maintained
* performance is optimized

It is tightly integrated with the **Game Loop**, **Module System**, and **ECS Model**.

---

## 🎯 Goals

The execution model is designed to:

* ensure deterministic behavior
* maintain correct system ordering
* support modular systems
* enable future parallelism
* avoid runtime conflicts

---

## 🔄 Execution Pipeline

During each frame, systems are executed in a defined order:

```text
Input → Simulation → Events → Rendering
```

---

## 🧩 System Categories

Systems are grouped into execution stages:

### 🎮 Input Stage

* input handling
* device polling

---

### ⚙️ Simulation Stage

* gameplay logic
* ECS systems
* physics
* AI

---

### 🔄 Event Stage

* event dispatch
* message handling

---

### 🎨 Rendering Stage

* rendering submission
* frame presentation

---

## 📌 Execution Order

Each system is assigned a position in the pipeline.

Example:

```text
InputSystem
↓
TransformSystem
↓
PhysicsSystem
↓
AISystem
↓
EventSystem
↓
RenderSystem
```

---

## 🔗 System Dependencies

Systems may depend on others.

### Example

* Physics depends on Transform
* Rendering depends on Transform
* AI depends on Physics

---

### Dependency Rules

* dependencies must be explicitly defined
* circular dependencies are not allowed
* Core resolves execution order automatically

---

## 🧠 Dependency Resolution

The engine may use a **dependency graph**:

```text
Transform → Physics → AI → Render
```

The Core:

* builds dependency graph
* validates dependencies
* determines execution order

---

## 🔄 Scheduling Strategy

### Current Model (Initial)

* single-threaded execution
* deterministic order
* simple and predictable

---

### Future Model

* multi-threaded execution
* job system integration
* parallel system execution

---

## ⚙️ System Registration

Systems register themselves with metadata:

Example:

```c
register_system("PhysicsSystem", {
    .stage = SIMULATION,
    .depends_on = { "TransformSystem" }
});
```

---

## ⏱️ Fixed vs Variable Updates

The scheduler supports different update modes:

### Fixed Update

* consistent timestep
* used for physics

### Variable Update

* frame-based
* used for gameplay and rendering

---

## 🔁 Extended Execution Model

Future execution model:

```text
while (running)
{
    → Input

    → Fixed Update (0..N)
        → Physics
        → Simulation (fixed)

    → Variable Update
        → Gameplay
        → AI

    → Events

    → Rendering
}
```

---

## ⚠️ Constraints

* execution order must be predictable
* systems must not block execution
* dependencies must be valid
* heavy operations should be deferred or async

---

## 🧠 Design Considerations

* static vs dynamic scheduling
* dependency graph complexity
* balancing flexibility vs performance
* debugging execution order

---

## 🚀 Future Improvements

Planned enhancements include:

* job system (task-based execution)
* parallel ECS systems
* priority-based scheduling
* frame graph integration (rendering)

---

## 🔗 Integration with Other Systems

### Game Loop

* drives execution cycle

### Module System

* systems are implemented as modules

### ECS Model

* systems process component data

### Event System

* executed in event stage

---

## 🧭 Next Steps

For deeper understanding, see:

* [[Game Loop]]
* [[Module System]]
* [[ECS Model]]
* [[Event System]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
