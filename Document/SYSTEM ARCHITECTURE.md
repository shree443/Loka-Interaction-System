# SYSTEM ARCHITECTURE

## System Overview

The Loka Interaction System is a modular, event-driven gameplay loop built in Unreal Engine 5 using Blueprint. :contentReference[oaicite:0]{index=0}

It simulates a complete "living loka" experience:

```text
Entry → NPC → Mission (multi-step) → Karma Choice → Outcome → Trial → Exit
```

Every system is decoupled.

No Blueprint holds a direct reference to another — all communication flows through Event Dispatchers and a single shared `GameStateManager`. :contentReference[oaicite:1]{index=1}

---

# Full System Flow

```text
[Player overlaps entry zone]
                ↓
[BP_LokaEntry fires OnLokaEntered]
                ↓
[BP_GameStateManager.ResetAll()]
                ↓
[BP_LokaNPC activates — dialogue plays]
                ↓
[OnDialogueEnd fires]
                ↓
[BP_MissionController.StartMission()]
                ↓
[Step 0 active — trigger zone waits]
        ↓ (player completes step 0)

[Step 1 active — trigger zone waits]
        ↓ (player completes step 1)

[OnMissionComplete fires]
                ↓
[BP_ChoiceSystem activates two world objects]
                ↓
      [Player picks A]          [Player picks B]
              ↓                         ↓

      KarmaChoice = Help       KarmaChoice = Ignore
              ↓                         ↓

      [Good outcome effects]   [Bad outcome effects]
      [TrialDifficulty = Easy] [TrialDifficulty = Hard]
                ↓                         ↓
                         ↓

              [BP_TrialTrigger.StartTrial()]
              Reads TrialDifficulty from GSM
              Spawns Easy or Hard wave
                         ↓

                  [All enemies dead]
                         ↓

                [BP_LokaExit.Unlock()]
                         ↓

              [Player exits — Loka complete]
```

---

# Communication Map (Event Dispatcher Chain)

```text
BP_LokaEntry         fires OnLokaEntered      → BP_LokaNPC.Activate()
BP_LokaNPC           fires OnDialogueEnd      → BP_MissionController.StartMission()
BP_MissionController fires OnMissionComplete  → BP_ChoiceSystem.Activate()
BP_ChoiceSystem      fires OnChoiceMade       → BP_OutcomeResolver.Resolve()
BP_OutcomeResolver   fires OnResolved         → BP_TrialTrigger.Arm()
BP_TrialTrigger      fires OnTrialComplete    → BP_LokaExit.Unlock()
```

All systems read shared state from:
`BP_GameStateManager` (via GetAllActorsOfClass, cached on Begin Play). :contentReference[oaicite:2]{index=2}

---

# Core Systems

## 1. BP_GameStateManager

### Type
Actor (place one in level)

### Purpose
Single source of truth for all state

| Variable | Type | Description |
|---|---|---|
| MissionStep | Integer | Current mission step (0,1,2) |
| KarmaChoice | Enum (EKarmaChoice) | Help or Ignore |
| MissionComplete | Boolean | True when all steps done |
| TrialDifficulty | Enum (ETrialDifficulty) | Easy or Hard |
| LokaComplete | Boolean | True after exit |

### Functions
- `ResetAll()` — clears every variable to default
- `SetKarma(EKarmaChoice)` — stores player's moral choice
- `AdvanceMission()` — increments MissionStep
- `SetTrialDifficulty(ETrialDifficulty)` — set by OutcomeResolver
- `GetState()` — read-only getter for other Blueprints

### Design Rule
Every other Blueprint reads from this.

No circular writes.

Only the system that owns a piece of data writes it.

---

## 2. BP_LokaEntry

### Type
Actor with Box Collision

### Purpose
Detects player arrival, resets state, kicks off the loop

### Components
- Box Collision
- Event Dispatcher (`OnLokaEntered`)

### Logic

1. OnComponentBeginOverlap → check if overlapping actor is Player
2. Get BP_GameStateManager ref (`GetAllActorsOfClass`)
3. Call `ResetAll()`
4. Broadcast `OnLokaEntered`
5. Set collision to `NoCollision` (prevent re-trigger)

### Fires
`OnLokaEntered` → received by `BP_LokaNPC`

### Design Rule
BP_LokaEntry knows nothing about NPCs or missions.

It only announces arrival.

---

## 3. BP_LokaNPC

### Type
Actor with Sphere Collision + Static Mesh

### Purpose
Delivers dialogue, signals mission start

### Variables
- `DialogueLines` — Array of Text (configurable in editor)
- `CurrentLine` — Integer
- `IsActive` — Boolean
- `InteractRange` — Float

### Functions
- `Activate()` — enables interaction, called when OnLokaEntered fires
- `Interact()` — called by player input, advances dialogue
- `NextLine()` — increments CurrentLine, displays text
- `OnDialogueEnd()` — fires when array exhausted

### Fires
`OnDialogueEnd` → received by `BP_MissionController`

### Design Rule
DialogueLines is a data array, not hardcoded strings.

Designer changes content without touching logic.

---

## 4. BP_MissionController

### Type
Actor (invisible manager)

### Purpose
Tracks multi-step objective progression

### Variables
- `CurrentStep` — Integer
- `TotalSteps` — Integer (= 2, configurable)
- `StepTriggers` — Array of Actor references (placed in level)
- `IsStuck` — Boolean (for failure detection)
- `StuckTimer` — Float

### Functions
- `StartMission()` — activates StepTriggers[0], sets CurrentStep = 0
- `AdvanceStep()` — CurrentStep++, calls CheckComplete(), activates next trigger
- `CheckComplete()` — if CurrentStep == TotalSteps → broadcast OnMissionComplete
- `CheckFailure()` — runs on Tick, if StuckTimer > threshold → show hint widget

### Fires
`OnMissionComplete` → received by `BP_ChoiceSystem`

### Design Rule
StepTriggers is an editor-assigned array.

The controller activates them in order.

It never knows what the triggers do — they are black boxes.

---

## 5. BP_StepTrigger (child of BP_TriggerBase)

### Type
Actor with Box Collision

### Purpose
One per mission step, calls AdvanceStep on overlap

### Logic
1. OnOverlap → call `BP_MissionController.AdvanceStep()`
2. Deactivate self (one-shot)
3. Play completion sound/VFX

### Design Rule
Each StepTrigger is a dumb one-shot.

All logic lives in MissionController.

---

## 6. BP_ChoiceSystem

### Type
Actor (manager)

### Purpose
Presents karma choice via world objects, stores decision

### Variables
- `ChoiceActorA` — Actor ref (represents Help/Patience)
- `ChoiceActorB` — Actor ref (represents Ignore/Impatience)
- `ChoiceMade` — Boolean (gate — only one choice registers)

### Functions
- `Activate()` — enables both choice actors, highlights them
- `OnChoiceA()` — if !ChoiceMade → SetKarma(Help), LockChoice()
- `OnChoiceB()` — if !ChoiceMade → SetKarma(Ignore), LockChoice()
- `LockChoice()` — ChoiceMade = true, disables both actors, broadcasts OnChoiceMade

### Fires
`OnChoiceMade` → received by `BP_OutcomeResolver`

### Design Rule
No UI widgets.

Two physical interactable meshes in the world.

ChoiceMade boolean is an absolute gate — double-selection is impossible.

---

## 7. BP_OutcomeResolver

### Type
Actor

### Purpose
Reads karma, sets trial difficulty, triggers world effects

### Logic on Resolve()

1. Read KarmaChoice from GameStateManager
2. If Help → SetTrialDifficulty(Easy), spawn blessing actor, play good audio
3. If Ignore → SetTrialDifficulty(Hard), play dark VFX, play bad audio
4. Broadcast `OnResolved`

### Fires
`OnResolved` → received by `BP_TrialTrigger`

### Design Rule
Single responsibility.

OutcomeResolver only sets state and triggers effects.

It does not spawn enemies — that belongs to TrialTrigger.

---

## 8. BP_TrialTrigger

### Type
Actor with Box Collision + spawn points

### Purpose
Arms trial, spawns correct difficulty, tracks completion

### Variables
- `EasySpawns` — Array of Actor Classes
- `HardSpawns` — Array of Actor Classes
- `TrialActive` — Boolean
- `EnemiesRemaining` — Integer
- `IsArmed` — Boolean

### Functions
- `Arm()` — IsArmed = true (called by OutcomeResolver via event)
- `StartTrial()` — OnOverlap if armed → read TrialDifficulty, call SpawnWave()
- `SpawnWave()` — spawns from EasySpawns or HardSpawns based on enum
- `OnEnemyDead()` — decrement EnemiesRemaining
- `CheckTrialDone()` — if EnemiesRemaining == 0 → broadcast OnTrialComplete

### Fires
`OnTrialComplete` → received by `BP_LokaExit`

### Design Rule
EasySpawns and HardSpawns are editor-assigned arrays.

Zero hardcoding.

Designer changes wave composition without touching Blueprint.

---

## 9. BP_LokaExit

### Type
Actor with Box Collision

### Purpose
Unlocks on trial complete, handles exit and state save

### Variables
- `IsUnlocked` — Boolean (starts false)

### Functions
- `Unlock()` — IsUnlocked = true, enable collision, play unlock VFX
- `OnPlayerExit()` — OnOverlap if unlocked → SaveResult(), TriggerTransition()
- `SaveResult()` — write LokaComplete = true to GameStateManager
- `TriggerTransition()` — open next level or fire completion event

### Design Rule
Exit is physically locked until Unlock() is called.

No player can exit early under any circumstance.

---

# Custom Enums Required

## EKarmaChoice
- Help
- Ignore

## ETrialDifficulty
- Easy
- Hard

## EMissionState
- NotStarted
- InProgress
- Complete

---

# GitHub Repository Structure

```text
LokaInteractionSystem/
│
├── Blueprints/
│   ├── Core/
│   │   ├── BP_GameStateManager.uasset
│   │   └── BP_TriggerBase.uasset
│   │
│   ├── NPC/
│   │   └── BP_LokaNPC.uasset
│   │
│   ├── Mission/
│   │   ├── BP_MissionController.uasset
│   │   └── BP_StepTrigger.uasset
│   │
│   ├── Choice/
│   │   ├── BP_ChoiceSystem.uasset
│   │   └── BP_ChoiceActor.uasset
│   │
│   ├── Outcome/
│   │   └── BP_OutcomeResolver.uasset
│   │
│   ├── Trial/
│   │   └── BP_TrialTrigger.uasset
│   │
│   └── Exit/
│       └── BP_LokaExit.uasset
│
├── Enums/
│   ├── EKarmaChoice.uasset
│   ├── ETrialDifficulty.uasset
│   └── EMissionState.uasset
│
├── Maps/
│   └── LokaTestMap.umap
│
├── REVIEW_PACKET.md
└── README.md
```

---

# Modular Design Principles Applied

1. **No hardcoding** — All content (dialogue, spawns, step count) is editor-configurable data

2. **Event Dispatchers** — Systems never hold direct references to each other

3. **Single responsibility** — Each Blueprint does exactly one job

4. **Single state source** — BP_GameStateManager is the only place state lives

5. **Failure safety** — Every flow has a fallback (StuckTimer hints, locked exit, ChoiceMade gate)

6. **Replaceability** — Any Blueprint can be swapped without modifying others