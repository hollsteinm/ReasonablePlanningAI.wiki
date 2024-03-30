The following section describes the game assets used throughout the tutorial. Further on are instructions on how to setup each of the defined objects in Blueprints. Blueprints is chosen so that these instructions are compatible across all project types.

# Define Tutorial Game Assets

The following game assets will be created to support the new RPAI system created.

- Tutorial AI Controller
- Tutorial AI Character
- Strength Restore Damage Type
- Energy Restore Damage Type

All of these resources will be created in Blueprints.

## Tutorial AI Controller

This is the primary AI Controller used to control the AI Character.

In your project, create a new Blueprint class from the base Character class. Name it "TutorialAIController".

Open your new AIController and add an `RpaiComposerBrain` Component. This will now be the default brain component for your AI controller.

![CreateController_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/75fb6337-c3af-4d4c-b06d-b51b94d2c218)

> Because there is now a Brain Component type on this AI controller, Behavior Trees will no longer work with any AI using this Controller!

## Tutorial AI Character

This is the base character used as an agent within the game world. It will perform actions and interact with the game world. It will have two attributes used within the game: energy and strength.

In your project, create a new Blueprint class from the base Character class. Name it "TutorialAICharacter".

![CreateCharacter_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/6e5f543f-758c-4465-a5b0-60e6b81f6d0c)

Open the new TutorialAICharacter and add two (2) new variables. Each of the variables will be of type _float_ and named `Strength` and `Energy` respectively. Set the default values for each of these new variables to **100.0**.

![CreateCharacter_Variables_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/29ad5cd3-76f3-436a-ad67-04d1f453fdac)

Select the `Mesh` component. Set the `Anim Class` property to whatever value works for your project. For the purpose of the tutorial we will use Starter Content packages. Use the **ABP_Quinn** value.

For `Skeletal Mesh Asset` select whatever value works for your project. For the purpose of the tutorial we will use Start Content packages. Use the **SKM_Quinn** option.

Most likely you will set the `Mesh` component `Location::Z` component to **-90.0** an the `Rotation::Z` component to **-90.0** to align with the root component properly.

![CreateCharacter_Redux_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/f583c966-f6b3-4926-b50a-4e6f67899f75)

In the details panel, replace the `AI Controller Class` class with **TutorialAIController**

![TutorialEdits_CharacterRedux](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/60918f18-18c4-4b9e-a1f1-c670e59bf2e5)

Now add some functionality related to the Tutorial "Game" logic. Such as environment awareness, strength decay, and resting.

First update the properties that will store the data. Try to match the images below.

![MOVEME_TutorialAICharacterMyBlueprint](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/e60c0807-d5b8-4117-b834-29f12223ec04)

![MOVEME_TutorialAICharacterStrengthVolumeDetails](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/b6f83dae-9bd3-4f5c-809e-c3a6625c1344)

![MOVEME_TutorialAICharacterEnergyVolumeDetails](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/44d431c8-0a1f-4c91-a487-f43ad3b92868)

Add the environment awareness to the "Begin Play" event.

> For a full game, it is advised to use a system such as [EQS](https://dev.epicgames.com/documentation/en-us/unreal-engine/environment-query-system-quick-start-in-unreal-engine?application_version=5.3) for environment awareness. The below is just a simple example for Tutorial purposes only.

![MOVEME_TutorialAICharacterBeginPlay](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/928bbed9-49d1-4930-9bd0-7761692e5e2b)

Add the logic to decrease strength as time passes and increase energy a little bit as time passes in the "Tick" event.

![MOVEME_TutorialAICharacterTick](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/b006f8a2-e7dd-4437-9ac1-f88252e99188)


## Strength Restore Damage Type

This is used as an "Inverse" damage type for some game logic. This is used to adapt a Pain Causing Volume to a "Healing" Volume. It is specific to restoring the strength attribute of a game character.

Create a new Blueprint Class with a parent class of `DamageType`. Name it "Strength Restore Damage Type"

![DamageType_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/b00b21a0-d94b-4049-96c0-4f400f89bd3d)

## Energy Restore Damage Type

This is used as an "Inverse" damage type for some game logic. This is used to adapt a Pain Causing Volume to a "Healing" Volume. It is specific to restoring the rest attribute of a game character.

Create a new Blueprint Class with a parent class of `DamageType`. Name it "Energy Restore Damage Type"

# Interaction Logic

All of the core Tutorials will use built in interaction systems. The Damage Types were defined so they can be assigned to Pain Causing Volumes. Then the Character will handle the damage differently. The rest of the logic is defined in the `TutorialAICharacter` Blueprint.

Open the `TutorialAICharacter` Blueprint you created earlier.

## Take Damage

Select the **Override** option in the **Functions** section of the **My Blueprint** Panel. Override the **Any Damage** function. This will appear as a new event on the Event Graph. Configure as seen in the picture below:

![Character_TakeAnyDamage_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/298bfc35-cd84-4d63-b3ac-6bb7f2d50bee)

This will cause the damage type to dictate how the damage is applied to the character. In this instance, the different damage types are applied to the Blueprint variables.

## Level Setup

If you followed along with the tutorials specifically, you ought to have a **ThirdPersonMap** level. Open that level. If using a different project or template, open the world you would like to test the AI within.

### Pain Causing Volume

Add two Pain Causing Volumes within the world. Place them anywhere the AI can navigate and a reasonable distance from each other. Using the values within the tutorial it would be best to set the volumes about 900.0 units apart.

![World_PainVolumes_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/83ed8794-6b40-4b29-a790-0a255b525831)

Rename the first pain volume **Energy Restore Volume**. Set the `Damage Type` to **EnergyRestoreDamageType**. Set `Damage Per Sec` to **2.0** and `Entry Pain` to **false** (unchecked).

![World_EnergyRestoreVolume_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/907b843d-2096-4b19-9bcf-539e91ddb7dd)

Rename the first pain volume **Strength Restore Volume**. Set the `Damage Type` to **StrengthRestoreDamageType**. Set `Damage Per Sec` to **2.0** and `Entry Pain` to **false** (unchecked).

![World_StrengthRestoreVolume_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/c4829e82-4fd5-4586-82f5-56ff5d410fac)

### AI Character

Place an instance of the TutorialAICharacter within the level. Ensure the character is at least 900 units away from each of the newly added volumes.

![World_AICharacter_Edited](https://github.com/hollsteinm/ReasonablePlanningAI/assets/6885891/b22dc39d-3317-4030-ad83-61e1725b47e4)
