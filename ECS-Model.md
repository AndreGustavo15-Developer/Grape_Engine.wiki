# 🧠 ECS Model

This document describes the **Entity Component System (ECS)** model used in the Grape Engine — a data-oriented architecture designed for performance, scalability, and flexibility.

---

## 🧠 Overview

The ECS model separates data and behavior into three core elements:

* **Entities** — identifiers
* **Components** — data
* **Systems** — logic

This design enables:

* cache-friendly memory access
* parallel execution
* high scalability

---

## 🎯 Goals

The ECS model is designed to:

* maximize performance
* reduce memory fragmentation
* enable data-oriented design
* support large numbers of entities
* allow flexible composition of behavior

---

## 🧩 Core Concepts

### 🧱 Entity

An entity is a **unique identifier**.

* contains no logic
* contains no data directly
* represents an object in the world

Example:

```text id="gq8h2v"
EntityID = 1024
```

---

### 📦 Component

A component is a **pure data structure**.

* no logic
* small and focused
* attached to entities

Examples:

```c id="i4m9zp"
typedef struct {
    float x, y, z;
} Transform;

typedef struct {
    float vx, vy, vz;
} Velocity;
```

---

### ⚙️ System

A system contains **logic that operates on components**.

* processes entities with specific component sets
* runs every frame (or when needed)

Example:

```c id="w8x7nm"
void movement_system(float dt) {
    for each entity with (Transform, Velocity):
        transform += velocity * dt;
}
```

---

## 🔄 Data-Oriented Design

The ECS model follows a **data-oriented approach**:

* data is stored contiguously in memory
* systems iterate over arrays of components
* minimizes cache misses

---

## 📦 Storage Model

The engine may use an **archetype-based storage** (planned):

### Archetype

An archetype represents a unique combination of components.

Example:

```text id="n2x1qp"
[Transform, Velocity]
[Transform, Renderable]
[Transform, Velocity, Physics]
```

Entities are grouped by archetype for efficient iteration.

---

## 🔁 Execution Model

Systems are executed during the Game Loop:

```text id="w5z3kt"
for each system:
    system.update(delta_time)
```

### Characteristics

* systems are independent
* execution order can be controlled
* supports future parallelism

---

## ⚙️ System Scheduling

The engine may include a scheduler:

### Responsibilities

* define execution order
* manage dependencies
* enable parallel execution (future)

---

## 🔗 Component Access

Systems access components in batches:

```c id="x3p2vm"
for (int i = 0; i < count; i++) {
    transforms[i].x += velocities[i].vx * dt;
}
```

### Benefits

* cache-friendly
* SIMD-friendly (future)
* high performance

---

## 🔄 Hybrid Model

The Grape Engine uses a **hybrid approach**:

* ECS for performance-critical systems
* traditional component-based design where flexibility is needed

### Why Hybrid?

* ECS is powerful but complex
* not all systems require ECS
* allows balance between performance and simplicity

---

## 🔗 Integration with Other Systems

### Game Loop

* executes ECS systems during update phase

### Module System

* ECS can be implemented as a module

### Event System

* systems can emit and react to events

### Resource System

* components may reference assets

---

## ⚠️ Constraints

* components must remain simple data
* avoid logic inside components
* system dependencies must be controlled
* excessive component fragmentation should be avoided

---

## 🧠 Design Considerations

* archetype vs sparse-set storage
* memory layout optimization
* system scheduling strategies
* debugging complexity

---

## 🚀 Future Improvements

Planned enhancements include:

* multithreaded system execution
* job system integration
* SIMD optimizations
* entity queries optimization
* editor/debug visualization tools

---

## 🧭 Next Steps

For deeper understanding, see:

* [[Game Loop]]
* [[Module System]]
* [[Event System]]
* [[Scene System]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
