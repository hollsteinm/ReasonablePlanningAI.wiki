# Create Project

Open the unreal engine launcher and create a new C++ Project. You may use any project template type if you are daring. However, we will use the Third Person project template for the tutorial, so select that project type. Once the project is completed, follow the [installing Reasonable Planning AI](https://github.com/hollsteinm/ReasonablePlanningAI/wiki/Install) instructions.

# RPAI Composer Behavior

The next step of the project is to create and configure the RPAI Composer Behavior data asset. This asset is the primary method of defining new AI in a data driven manner.

## Create the Asset

Open the Content Browser. Once open, right click to open the context menu to create a new asset. Select **Miscellaneous**, select **Data Asset**, in the menu select **RPAI Composer Behavior**

> *TIP* In the Data Asset picker, you can type in the search bar "RPAI" to find the asset quickly.

## Setup the Behavior

Configuring the behavior requires setting five properties. These properties are the state type, the reasoner, the planner, the goals, and the actions.

### Configure the State Type

The state type is used as the data bridge between the game world and the AI's reasoner and planner. It is also used as a method of passing information to action tasks for execution.

For the `ConstructedStateType` property, click the dropdown and select `RpaiState_Map`. This type of state is a generic container great for beginners. It allows setting of mapped data for all the properties needed for the AI. It is by far the most flexible type of state, if possibly the least efficient for larger projects.

### Configure the Reasoner

The reasoner will select from all of the configured goals and select the most valuable goal to pursue.

For the `Reasoner` property select `Rpai Reasoner Dual Utility`. By default there are two different Reasoners installed in the RPAI plugin. They are `Rpai Reasoner Absolute` and `Rpai Reasoner Dual Utility`. Both are viable options. The difference between each is subtle. The absolute reasoner will *always* select the highest scoring - most valuable - goal. The dual utility reasoner applies some extra logic by grouping by goal category and randomly selected a subset of the highest scoring goals.

Leave all settings of the reasoner as the default settings.

### Configure the Planner

Given a goal and a list of the configured actions, the planner will output a set of actions to perform to accomplish the desired goal.

For the `Planner` select `Rpai Planner AStar`. By default there are two different Planners installed in the RPAI plugin. They are `Rpai Planner AStar` and `Rpai Planner HUG`. The former is a traditional Goal Oriented Action Planning type of planner. It will find a path to accomplish the given goal with given actions. The latter is a modified A-Star that uses an embedded reasoner to "short-circuit" a the final plan if enough of a goal divergence occurs.

Leave all settings of the planner as the default settings.

### Configure Goals

The goals are the abstract concepts of something the AI can accomplish.

### Configure Actions

The actions are all of the granular *things* an AI can do in the game world.
