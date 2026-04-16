# 🧱 Architecture

This document describes the **core architecture** of the Grape Engine, including its structure, responsibilities, and system interactions.

---

## 🧠 Overview

The Grape Engine is built as a **modular, system-oriented runtime**, centered around a lightweight Core responsible for orchestration.

The architecture emphasizes:

* Modularity
* Low coupling
* Performance
* Extensibility

---

## 🍇 Core Philosophy

The architecture of the Grape Engine is guided by a philosophy of **organic modularity**, inspired by the structure of a grape cluster.

### 🌿 Modular Architecture (Grape Model)

* Each system is an independent **module ("berry")**
* The Core acts as the **connector ("stem")**
* Systems evolve independently without breaking the whole
* New features can be integrated organically

This model defines how the engine grows and evolves over time.

---

### 🧠 Fundamental Principles

#### 1. Modular Architecture

Systems are independent, loosely coupled, and replaceable.

#### 2. Adaptive Pipeline

Execution can adapt based on hardware capabilities and runtime context.

#### 3. Hybrid ECS Model

Combines Component-Based Architecture with ECS for flexibility and performance.

---

These principles guide all architectural and implementation decisions within the engine.

---

## 🧩 High-Level Structure

```text
[ Application Layer ]
        ↓
[ Engine API Layer ]
        ↓
[ Systems Layer ]
(Render, Physics, Audio, Input, Scene)
        ↓
[ Core Layer ]
        ↓
[ Platform Layer (OS / GPU / Hardware) ]
```

---

## 🧱 Core Layer

The **Core** is the central orchestrator of the engine.

### Responsibilities

* Engine initialization and shutdown
* Game loop control
* Module management
* Plugin management
* Event dispatching
* Resource coordination
* Logging and diagnostics

The Core does **not** implement gameplay or domain-specific logic.

---

## 🧩 Systems Layer

The Systems Layer contains the main functional subsystems of the engine.

Examples include:

* Rendering System
* Physics System
* Audio System
* Input System
* Scene System

### Characteristics

* Each system has a **single responsibility**
* Systems are **independent**
* Systems communicate via:

  * Event Dispatcher
  * Public APIs

---

## 🔌 Module Architecture

Modules are the primary building blocks of the engine.

A module:

* encapsulates a system or functionality
* exposes a **public interface**
* is managed by the Core
* may be statically linked or dynamically loaded

---

## 🔗 Module Interface (C ABI)

To ensure compatibility between C and Zig, modules follow a **C ABI contract**.

Example (conceptual):

```c
typedef struct GrapeModuleVTable {
    void (*on_init)(void);
    void (*on_update)(float delta_time);
    void (*on_shutdown)(void);
    const char* (*get_name)(void);
} GrapeModuleVTable;
```

Modules register themselves with the Core through a well-defined entry point.

---

## 🔌 Plugin System

Plugins extend the engine without modifying the Core.

### Characteristics

* Optional and external
* Use public APIs only
* Can subscribe to events
* Can emit events
* May be dynamically loaded (platform-dependent)

Plugins are isolated from internal engine memory and implementation details.

---

## 🔄 Communication Model

The engine uses an **event-driven architecture** for inter-system communication.

### Event Dispatcher

The Event Dispatcher:

* routes events between systems and plugins
* reduces direct dependencies
* enables flexible system interaction

### Communication Methods

* Events (primary)
* Public APIs (secondary)

---

## 🔁 Execution Flow

The engine follows a structured execution pipeline:

```text
Initialization
→ Load Modules
→ Load Plugins
→ Enter Main Loop

Main Loop:
    → Input
    → Update Systems
    → Process Events
    → Render

Shutdown:
→ Unload Plugins
→ Shutdown Modules
→ Release Resources
```

---

## 🧠 Data & Simulation Model

The engine supports a **hybrid model**:

* Component-Based Architecture (general use)
* ECS (Entity Component System) for performance-critical systems

This allows flexibility without sacrificing performance.

---

## 🧱 Scene Organization

The engine uses a **Scene Graph** structure:

* hierarchical object relationships
* parent-child transformations
* logical grouping of entities

---

## 📦 Resource Management

The Core coordinates resource usage across systems.

### Responsibilities

* Asset loading
* Caching
* Lifetime management
* Safe sharing between modules

---

## ⚙️ Platform Layer

The Platform Layer abstracts:

* Operating system
* Windowing
* Input devices
* Graphics APIs

This ensures portability across platforms.

---

## 🎯 Design Goals

The architecture is designed to:

* minimize runtime overhead
* maximize modularity
* support incremental development
* enable safe extensibility
* maintain clear separation of concerns

---

## ⚠️ Current Status

The architecture is **actively evolving**.

* Core systems are being defined
* Initial modules (e.g., logger) validate design decisions
* Major systems (ECS, rendering, physics) are in early stages

---

## 🧭 Next Steps

For deeper understanding, continue with:

* [[Core System]]
* [[Game Loop]]
* [[Module System]]
* [[Event System]]

---

🍇 *Cultivate ideas. Build systems. Craft experiences.*
