# REVIEW_PACKET.md

# Loka Interaction System — Modular Interaction System Foundation
### Shree Modak | Pre-Integration Test 1

---

# TABLE OF CONTENTS

1. Entry Point  
2. Core Execution Flow  
3. Live Flow  
4. What Was Built  
5. Failure Cases  
6. Known Limitations  
7. Architecture Decisions  
8. System Architecture  
9. Integration Instructions  

---

# ENTRY POINT

**File:** `Content/Loka/Core/BP_LokaEntry.uasset`  
**Map:** `Content/Loka/Maps/LokaTestMap.umap`

The system activates the moment the player walks into the `BP_LokaEntry` Box Collision zone placed at the start of the level.

This fires the `OnLokaEntered` Event Dispatcher, resets `BP_GameStateManager` to clean state, and starts the entire gameplay loop.

Nothing in the system runs before this trigger fires.

------------------------------------------------------------------------------------------------------------------------------------------

# CORE EXECUTION FLOW (3 files)

## 1. BP_GameStateManager

Single source of truth for all runtime state.

### Variables:
- `MissionStep`
- `KarmaChoice`
- `MissionComplete`
- `TrialDifficulty`
- `LokaComplete`

Other systems subscribe through Event Dispatchers instead of direct hard references.

---

## 2. BP_MissionController

Orchestrates the mission loop.

### Responsibilities:
- Activates `BP_StepTrigger` actors in sequence
- Tracks `CurrentStep`
- Tracks `TotalSteps`
- Fires `OnMissionComplete`

---

## 3. BP_ChoiceSystem

Handles karma decisions and stores player choice into `BP_GameStateManager`.

### Responsibilities:
- Activates choice actors
- Stores final karma
- Fires `OnChoiceMade(FinalKarma)`

---------------------------------------------------------------------------------------------------------------------------------------

# LIVE FLOW

```text
Player walks into BP_LokaEntry
    ↓ OnLokaEntered dispatcher fires

BP_GameStateManager.ResetAll()
    ↓

BP_LokaNPC activates (bound on BeginPlay)
Player presses E × 3 → dialogue advances
    ↓ OnDialogueEnd dispatcher fires

BP_MissionController.StartMission()
    → StepTrigger[0] activates
    → Player overlaps → AdvanceStep()

    → StepTrigger[1] activates
    → Player overlaps → AdvanceStep()

    ↓ OnMissionComplete dispatcher fires

BP_ChoiceSystem.Activate()
    → Two choice cubes appear
    → Player selects one

    → GSM.KarmaChoice = Help OR Ignore

    ↓ OnChoiceMade dispatcher fires

BP_OutcomeResolver.Resolve()
    → Help = Easy Trial
    → Ignore = Hard Trial

    → BP_TrialTrigger.Arm()

BP_TrialTrigger.StartTrial()
    → Easy = 1 enemy
    → Hard = 3 enemies

    → All enemies die

    ↓ OnTrialComplete fires

BP_LokaExit.Unlock()
    → Player walks through
    → GSM.LokaComplete = true

=== LOKA COMPLETE ===
```

---------------------------------------------------------------------------------------------------------------------------------

# WHAT WAS BUILT

| Blueprint               | Location     | Purpose |
|---                      |---           |---       
| BP_GameStateManager     | Core/        | Single state source — all vars, all setters 
| BP_TriggerBase          | Core/        | Reusable parent for all trigger actors 
| BP_LokaEntry            | Core/        | Player arrival detection, state reset 
| BP_LokaNPC              | NPC/         | Dialogue system, mission start signal 
| WBP_DialogueBox         | NPC/         | In-world dialogue display widget 
| BP_MissionController    | Mission/     | Multi-step objective tracker 
| BP_StepTrigger          | Mission/     | Physical objective marker, child of TriggerBase 
| WBP_MissionHUD          | Mission/     | Objective + step count display  
| BP_ChoiceActor          | Choice/      | Interactable world object for karma decision 
| BP_ChoiceSystem         | Choice/      | Karma manager, ChoiceMade gate, dispatcher 
| WBP_ChoicePrompt        | Choice/      | World-space label above each choice actor 
| BP_OutcomeResolver      | Trial/       | Reads karma, sets difficulty, plays effects 
| BP_TrialTrigger         | Trial/       | Spawns enemy wave, tracks deaths, fires completion 
| BP_EnemyBase            | Trial/       | Placeholder enemy — moves to player, dies on touch 
| WBP_TrialHUD            | Trial/       | Enemy count + trial status display 
| BP_LokaExit             | Exit/        | Locked gate, unlocks on trial complete, saves state 

---

## Enums Created

- `EKarmaChoice`
- `ETrialDifficulty`
- `EMissionState`

------------------------------------------------------------------------------------------------------------------------------

# FAILURE CASES
| Scenario                                      | How it's handled 
|---                                            |--                
| Player skips NPC                              | MissionController never fires StartMission — StepTriggers stay inactive and invisible 
| Player skips mission                          | ChoiceSystem never activates — choice cubes never appear 
| Player tries to exit early                    | BP_LokaExit TriggerBox is No Collision until Unlock() fires 
| Player presses E twice on choice              | ChoiceMade boolean gate ignores second input 
| Player re-enters LokaEntry                    | OneShot bool disables second overlap 
| Player walks into trial zone early            | IsArmed check prevents spawning 
| Player gets lost during mission               | HUD hint refreshes after 30 seconds 
| MissionController step out of bounds          | Bounds check logs safely 
| TrialTriggerRef not assigned                  | IsValid checks prevent crashes 


#Proof
# Demo Video
https://drive.google.com/file/d/1yc7Npj3e90Jt_XoFmDSa13_4jS54Ais6/view?usp=sharing

---------------------------------------------------------------------------------------------------------------------------------

# KNOWN LIMITATIONS

| Limitation                                | Notes 
|---                                        |---    
| Enemy AI is basic                         | Enemies move toward player and die on contact — placeholder for real combat 
| No persistent save between sessions       | GSM is runtime only — resets on Play stop 
| Level transition is a stub                | SaveAndComplete() prints completion but does not load a new level 
| VFX are light-based                       | Uses Point Light color change instead of particle systems 
| Single Loka only                          | Architecture supports multiple Lokas but only one is implemented 

---------------------------------------------------------------------------------------------------------------------------------

# ARCHITECTURE DECISIONS

## Why Event Dispatchers
Systems communicate without direct hard references.
This allows any Blueprint to be swapped or modified without rewriting dependent systems.

## Why Single GameStateManager
All runtime state lives in one centralized system.
This prevents:
- duplicated state
- circular writes
- debugging confusion

## Why No UI For Karma Choice
The task required:
> “No UI dependency (logic first)”
The player physically walks to a world-space choice object instead of clicking a menu.

## Why TriggerBase Parent Class
All trigger actors share:
- overlap detection
- OneShot logic
- activation gating
This removes duplicate code across the system.

---------------------------------------------------------------------------------------------------------------------------------

# SYSTEM ARCHITECTURE

The Loka Interaction System is built using a dispatcher-driven modular architecture designed for future integration into a larger game framework.

Each gameplay system has a single responsibility and communicates through:
- Event Dispatchers
- Shared runtime state
- Instance Editable references

instead of hardcoded execution chains or Level Blueprint dependencies.

---

## CORE FLOW

```text
Player
    ↓
BP_LokaEntry
    ↓
BP_GameStateManager
    ↓
BP_LokaNPC
    ↓
BP_MissionController
    ↓
BP_ChoiceSystem
    ↓
BP_OutcomeResolver
    ↓
BP_TrialTrigger
    ↓
BP_LokaExit
```

---

## SYSTEM RESPONSIBILITIES

| System | Responsibility |
|---|---|
| BP_GameStateManager | Central runtime state storage |
| BP_LokaNPC | Dialogue and mission start |
| BP_MissionController | Mission progression |
| BP_ChoiceSystem | Karma decision handling |
| BP_OutcomeResolver | Outcome resolution |
| BP_TrialTrigger | Enemy trial spawning |
| BP_LokaExit | Final completion gate |

---

## STATE MANAGEMENT

All gameplay state is stored inside `BP_GameStateManager`.
### Stored values:
- MissionStep
- KarmaChoice
- TrialDifficulty
- MissionComplete
- LokaComplete
Only the owning system writes to its variables while other systems read from them.

---

## MODULAR DESIGN

The system was designed around:
- Single responsibility per Blueprint
- Reusable trigger systems
- Data-driven setup
- Failure-safe gameplay flow
- No Level Blueprint dependency
This allows systems to be expanded, replaced, or reused without rewriting the full gameplay loop.

---------------------------------------------------------------------------------------------------------------------------------

# INTEGRATION INSTRUCTIONS

To plug this system into the actual game:

1. Copy `Content/Loka/` folder into the target project

2. Place manager actors in the level:
   - `BP_GameStateManager`
   - `BP_MissionController`
   - `BP_ChoiceSystem`
   - `BP_OutcomeResolver`

3. Place:
   - `BP_LokaEntry` at entrance
   - `BP_LokaExit` at exit

4. Place `BP_StepTrigger` actors and assign them to:
   - `MissionController.StepTriggers`

5. Place 2 `BP_ChoiceActor` instances and assign them to:
   - `ChoiceActorA`
   - `ChoiceActorB`

6. Place `BP_TrialTrigger` and assign references:
   - `OutcomeResolver.TrialTriggerRef`
   - `LokaExit.TrialTriggerRef`

7. Fill `DialogueLines` array on `BP_LokaNPC`

8. Set `ObjectiveLabel` on each `BP_StepTrigger`

9. Set:
   - `ChoiceDescription`
   - `ChoiceID`

10. Press Play — dispatcher chain handles the rest automatically

---

No code changes required.

Every system is data-driven through Instance Editable variables.
