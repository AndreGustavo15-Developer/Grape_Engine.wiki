# 🧠 Core System

This document describes the **Core System** of the Grape Engine — the central component responsible for orchestrating the engine lifecycle, managing systems, and coordinating execution.

---

## 🧱 Overview

The **Core** is the central runtime of the engine.

It is responsible for:

* initializing and shutting down the engine
* controlling the game loop
* managing modules and plugins
* coordinating system execution
* handling global events
* managing shared resources

The Core acts as the **"stem"** in the Grape Engine architecture, connecting all modules ("berries") into a cohesive system.

---

## 🎯 Responsibilities

The Core has the following primary responsibilities:

### Lifecycle Management

* Engine startup
* System initialization
* Graceful shutdown

### Execution Control

* Game loop orchestration
* Frame timing and delta time calculation

### System Coordination

* Updating modules
* Maintaining execution order
* Dispatching events

### Resource Coordination

* Central access to shared resources
* Lifetime management

### Diagnostics

* Logging
* Debugging support

---

## 🧩 Core Components

The Core is composed of several internal subsystems:

---

### 🔁 Game Loop

Controls the main execution flow of the engine.

Responsibilities:

* process input
* update systems
* process events
* trigger rendering

Detailed behavior is described in [[Game Loop]].

---

### 📦 Module Manager

Responsible for managing engine modules.

#### Responsibilities

* register modules
* initialize modules
* update modules each frame
* shutdown modules

#### Characteristics

* modules are treated as independent units
* execution order can be defined or configured
* supports both static and dynamic modules

---

### 🔌 Plugin Manager

Manages external extensions (plugins).

#### Responsibilities

* load plugins
* initialize plugin interfaces
* handle plugin lifecycle
* unload plugins safely

#### Characteristics

* plugins depend only on public APIs
* plugins communicate via events
* plugins do not access internal engine state directly

---

### 🔄 Event Dispatcher

Central communication system of the engine.

#### Responsibilities

* register event listeners
* dispatch events
* route messages between systems and plugins

#### Characteristics

* reduces direct dependencies
* supports flexible communication patterns
* can support synchronous and asynchronous events

---

### 📦 Resource Manager

Handles shared assets across the engine.

#### Responsibilities

* load resources
* cache resources
* manage lifetimes
* provide safe access to systems

#### Examples of managed resources

* textures
* models
* shaders
* audio data

---

### 🧾 Logging System

Provides diagnostic and debugging capabilities.

#### Responsibilities

* log messages with different severity levels
* output to console and/or files
* support debugging workflows

The logging system is one of the first implemented subsystems and serves as a validation of architectural decisions.

---

## 🔗 Interaction Between Components

The Core components interact as follows:

```text
Core
 ├── Game Loop
 ├── Module Manager
 │     └── Modules (Render, Physics, etc.)
 ├── Plugin Manager
 │     └── Plugins
 ├── Event Dispatcher
 ├── Resource Manager
 └── Logging System
```

---

## 🔁 Execution Flow

The Core controls the full engine lifecycle:

```text
Initialization
→ Initialize Core Systems
→ Register Modules
→ Load Plugins

Main Loop:
    → Input
    → Update Modules
    → Dispatch Events
    → Render

Shutdown:
→ Unload Plugins
→ Shutdown Modules
→ Release Resources
```

---

## ⚙️ Design Principles

The Core follows these principles:

* **Minimalism** — only essential responsibilities are included
* **Separation of Concerns** — each component has a clear role
* **Low Coupling** — systems communicate via events
* **Extensibility** — new modules and plugins can be added safely

---

## ⚠️ Constraints

* The Core must remain lightweight
* Direct dependencies between modules should be avoided
* Internal data structures must not be exposed to plugins

---

## 🧭 Future Considerations

Planned improvements include:

* multithreaded system execution
* async event processing
* advanced resource streaming
* hot-reload for modules and plugins

---

## 🧭 Next Steps

For deeper understanding, see:

* [[Game Loop]]
* [[Module System]]
* [[Event System]]
* [[Resource System]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
