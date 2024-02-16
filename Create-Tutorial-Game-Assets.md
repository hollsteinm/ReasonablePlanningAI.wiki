The following section describes the game assets used throughout the tutorial. Further on are instructions on how to setup each of the defined objects in Blueprints. Blueprints is chosen so that these instructions are compatible across all project types.

# Define Tutorial Game Assets

The following game assets will be created to support the new RPAI system created.

- ATutorialAIController
- ATutorialAICharacter
- UStrengthRestoreDamageType
- UEnergyRestoreDamageType

A detailed explanation of the purpose of each is below:

## ATutorialAIController

This is the primary AI Controller used to control the AI Character.

## ATutorialAICharacter

This is the base character used as an agent within the game world. It will perform actions and interact with the game world. It will have two attributes used within the game: rest and strength.

## UStrengthRestoreDamageType

This is used as an "Inverse" damage type for some game logic. This is used to adapt a Pain Causing Volume to a "Healing" Volume. It is specific to restoring the strength attribute of a game character.

## UEnergyRestoreDamageType

This is used as an "Inverse" damage type for some game logic. This is used to adapt a Pain Causing Volume to a "Healing" Volume. It is specific to restoring the rest attribute of a game character.