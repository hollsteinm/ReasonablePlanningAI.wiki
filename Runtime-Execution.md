Reasonable Planning AI has two modes of Runtime execution. These modes are RPAI native and Behavior Trees. Each of these modes may be present within the same project. The decisions of which system to choose should be determined by the AI designers of the project. Each mode is independent of the other. An agent **cannot** use both systems at the same time without effort invested in supporting two `UBrainComponent` components on a single `APawn`.

## RPAI Brain Component

The RPAI native method of execution is accomplished via the [`URpaiBrainComponent`](https://github.com/hollsteinm/ReasonablePlanningAI/blob/main/Source/ReasonablePlanningAI/Public/Core/RpaiBrainComponent.h) component - hereby known as the RPAI Brain. The RPAI Brain is a child of the Unreal Engine [`UBrainComponent`](https://docs.unrealengine.com/5.3/en-US/API/Runtime/AIModule/UBrainComponent/) class. It hooks into the existing UE AI module and game framework via the `UBrainComponent::StartLogic(...)`, `UBrainComponent::StopLogic(...)`, and `UBrainComponent::PauseLogic(...)` virtual functions. The RPAI Brain is also compatible with the AI Task subsystem built into Unreal Engine. This enables a flexible point of integration with other AI systems such as Smart Objects and Environment Query System (EQS).

```mermaid
---
title: RPAI Brain State Machine
---
flowchart TD
    Spawned(Pawn Spawned) --> BeginPlay
    GameStart(Game Begins) --> BeginPlay
    PauseLogic[[Pause Logic]] --> Paused[/Paused is now True/]
    UnPauseLogic[[UnPause Logic]] --> UnPaused[/Paused is now False/]
    UnPaused --> Tick
    BeginPlay[[Begin Play]] --> StartLogic
    StartLogic[[Start Logic]] --> Tick
    Paused --> Tick
    Tick[[Tick Component]] --> IsPaused
    Skip --> Tick
    IsPaused{Is Logic Paused?} -- Yes --> Skip(Skip One Tick)
    IsPaused -- No --> ReasonGoal
    ReasonGoal[[Reason Next Goal]] --> HasNextGoal
    HasNextGoal{New Goal Determined?} -- Yes --> PlanGoalActions
    HasNextGoal -- No --> Skip
    PlanGoalActions[[Plan Action Set for Goal]] --> HasPlan
    HasPlan{Planner output at least one Action?} -- Yes --> ExecuteNextAction
    HasPlan -- No --> Skip
    ExecuteAction(Tick Current Action) --> AwaitEvent
    AwaitEvent(On Action Event) --> Cancel{Cancelled?}
    AwaitEvent --> Complete{Completed?}
    EndPlay[[End Play]] --> StopLogic[[Stop Logic]]
    StopLogic --> Paused
```

## Behavior Tree Tasks