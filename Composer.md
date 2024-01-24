RPAI Composer is a framework built upon RPAI. The purpose of Composer is to expose a method of configuring RPAI Behavior objects in a data driven manner. It enables the configuration of actions and goals. Composer builds upon RPAI Core by adding several new fundamental resources. These resources are called State Query, Distance, Weight, Mutator, and Action Task. All of these are used by a new data object called a Behavior.

```mermaid
---
title: RPAI Composer Extensions
---
erDiagram
    Action ||--|{ Distance : uses
    Action ||--|{ Mutator : uses
    Action ||--|{ "State Query" : uses
    Action ||--|{ "Action Task" : uses
    Goal ||--|{ "Distance" : uses
    Goal ||--|{ "Weight" : uses
    Goal ||--|{ "State Query" : uses
    Behavior ||--|{ Action : has many
    Behavior ||--|{ Goal : has many
    Behavior ||--|| Reasoner : has one
    Behavior ||--|| Planner : has one
    Behavior ||--|| State : defines one type
```

# State Query

A state query is a `UObject` that enables the configuration of query-able operations upon a state. These functions return an enumeration representing a binary result of the query. It exposes a third state if the evaluation is not possible - assisting in the avoidance of exceptional circumstances or misconfiguration. The query can be overridden to answer any question about an inputed state. By default, the Composer tool exposes comparison based state queries. These comparisons are semantically similar to using the comparison operations: `>`, `<`, `<=`, `>=`, `==`, `!=`, as well as aggregate queries such as `any` and `all`.

# Distance

# Weight

# Mutator

# Action Task

# Behavior

# Conclusion