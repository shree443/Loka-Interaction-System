# Loka-Interaction-System

Modular Unreal Engine 5 gameplay framework built as a standalone foundation system for future game integration.

---

# Overview

The project simulates a complete “Loka Loop” gameplay flow:

```text
Entry → NPC → Mission → Choice → Outcome → Trial → Exit
```

The system was designed with:
- Modular architecture
- Event-driven communication
- Reusable gameplay systems
- Failure-safe progression
- Integration-ready structure

---

# Core Features

## NPC Interaction System
- Player interaction using `E`
- Structured dialogue flow
- Dispatcher-driven mission start

## Multi-Step Mission System
- Objective progression tracking
- Sequential trigger activation
- Failure-safe mission flow

## Karma Choice System
- Two meaningful player choices
- Runtime state storage
- World-space interaction system

## Outcome Resolver
- Gameplay changes based on player decision
- Dynamic lighting/audio response
- Difficulty variation support

## Trial System
- Enemy wave spawning
- Dynamic difficulty scaling
- Completion tracking

## Exit System
- Locked until trial completion
- Final gameplay state validation
- End-of-loop completion flow

---

# Architecture

The project uses a dispatcher-driven modular architecture.

### Main systems:
- `BP_GameStateManager`
- `BP_MissionController`
- `BP_ChoiceSystem`
- `BP_OutcomeResolver`
- `BP_TrialTrigger`
- `BP_LokaExit`

### Communication:
- Event Dispatchers
- Shared runtime state
- Instance Editable references

No gameplay flow depends on Level Blueprint logic.

---

# Folder Structure

```text
Content/
└── Loka/
    ├── Core/
    ├── NPC/
    ├── Mission/
    ├── Choice/
    ├── Trial/
    ├── Exit/
    ├── UI/
    └── Maps/
```

---

# Gameplay Flow

```text
Player enters loka
    ↓
Talks to NPC
    ↓
Mission starts
    ↓
Completes objectives
    ↓
Chooses karma path
    ↓
Outcome changes
    ↓
Trial begins
    ↓
Exit unlocks
```

---

# Technologies Used

- Unreal Engine 5
- Blueprint System
- Event Dispatchers
- Runtime State Management
- UMG Widgets

---

# Demo Video
https://drive.google.com/file/d/1yc7Npj3e90Jt_XoFmDSa13_4jS54Ais6/view?usp=sharing

```

---

# Documentation

Full technical breakdown available in:

REVIEW_PACKET.md
```

---

# Known Limitations

- Basic placeholder enemy AI
- No persistent save system
- Single Loka implementation
- Prototype combat logic

---

# Author

**Shree Modak**  
Unreal Engine Developer
