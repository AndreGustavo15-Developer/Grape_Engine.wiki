# 🔁 Game Loop

This document describes the **Game Loop** of the Grape Engine — the continuous execution cycle responsible for updating and rendering the application.

---

## 🧠 Overview

The Game Loop is the central execution cycle of the engine.

It is responsible for:

* processing input
* updating systems
* handling events
* rendering frames

This loop runs continuously while the engine is active.

---

## 🎯 Responsibilities

The Game Loop ensures:

* consistent frame updates
* synchronization between systems
* predictable execution order
* time-based simulation

---

## 🔄 Execution Flow

The Grape Engine follows a structured update cycle:

```text id="c0jv6r"
while (running)
{
    → Process Input
    → Update Systems
    → Dispatch Events
    → Render Frame
}
```

---

## 🧩 Detailed Stages

### 🎮 Input Phase

Handles user and system input.

#### Responsibilities

* read keyboard, mouse, controller input
* update input state
* prepare input data for systems

---

### ⚙️ Update Phase

Updates all active modules and systems.

#### Responsibilities

* update gameplay logic
* update ECS systems
* process physics simulation
* update animations

#### Notes

* systems are updated in a defined order
* may support parallel execution (future)

---

### 🔄 Event Phase

Processes events generated during the update phase.

#### Responsibilities

* dispatch events to listeners
* handle inter-system communication
* trigger reactions in modules and plugins

---

### 🎨 Render Phase

Generates the final frame output.

#### Responsibilities

* submit render commands
* execute rendering pipeline
* present frame to the screen

---

## ⏱️ Time Management

The Game Loop uses **delta time** to ensure consistent simulation across different hardware.

### Delta Time

* represents the time elapsed between frames
* passed to systems during update

Example:

```c id="q4d2rh"
void update(float delta_time);
```

---

### Fixed vs Variable Timestep

The engine may support two update models:

#### Variable Timestep

* updates based on frame time
* simpler implementation
* may cause instability in simulations

#### Fixed Timestep (planned)

* updates at a fixed interval
* ensures deterministic simulation
* ideal for physics systems

---

## 🔁 Extended Loop (Future Model)

A more advanced loop structure may include:

```text id="m8m6xg"
while (running)
{
    → Process Input
    → Fixed Update (0..N times)
    → Variable Update
    → Dispatch Events
    → Render Frame
}
```

---

## 🔗 Integration with Core

The Game Loop is controlled by the Core.

* Core initializes the loop
* Core provides timing data
* Core triggers module updates
* Core handles shutdown conditions

---

## ⚙️ Execution Order

The order of system updates is critical.

Typical order:

1. Input
2. Gameplay / ECS
3. Physics
4. Animation
5. Events
6. Rendering

This order may be configurable depending on the engine design.

---

## ⚠️ Constraints

* The loop must remain efficient
* Blocking operations should be avoided
* Long tasks should be handled asynchronously (future)

---

## 🚀 Future Improvements

Planned enhancements include:

* multithreaded update execution
* job system integration
* async resource loading
* frame pacing and synchronization improvements

---

## 🧭 Next Steps

For deeper understanding, see:

* [[Core System]]
* [[Module System]]
* [[Event System]]
* [[Rendering System]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
