This is the developer guide for the Source Academy's Game Engine. You can use this to delve deeper to the engine inner workings, or use it for your own reference. If you want to contribute as story writers, please refer to the [Story Writer Guide](https://github.com/source-academy/cadet-frontend/wiki/Game-:-Storywriter-guide) and the [Txt Guide](https://github.com/source-academy/cadet-frontend/wiki/Game-:-Txt-Guide).

Please familiarise with the Game Engine terms, found at the Txt Guide, [Entity](https://github.com/source-academy/cadet-frontend/wiki/Game-:-Txt-Guide#entity-guide) section.

Source Academy Game Engine uses [Phaser 3](https://phaser.io/phaser3) internally, and its documentation can be found [here](https://photonstorm.github.io/phaser3-docs/index.html).

---
## Important Notes to Know

#### Source Code

All the source code of the game engine can be found in `src/features/game` and `src/pages/academy/game` of this repository.

#### Constraints

All the development of the game engine follows **two** main constraints:

- Story writers do not need, at all time, required to set up their own local Source Academy i.e. story writing experience must be doable without touching the game engine itself.
- Exercise good software principles; primarily extensibility and maintainability. This is an open source project; hence all modifications should be done while keeping these in mind.

#### Documentation of Other Scenes

This developer guide focus primarily on the `src/features/game/scenes/gameManager/GameManager.ts`, which is the central scene that players interacts with the most. Other scenes will be discussed if it is relevant. 

---

## Story Processing Pipeline

Below is a diagram of how the Game Engine consumes a text file written by the story writers.

[WIP, show a diagram game engine <- checkpoint object <- parser <- txt file <- story writer]

This workflow allows story writer to only care about the [Txt Syntax](https://github.com/source-academy/cadet-frontend/wiki/Game-:-Txt-Guide), and do not need to interact directly with the game engine. 

The Parser will process the Txt file and output an object that is able to be processed by the game engine.

| Pros | Cons |
|------|------|
| - Obey the main constraint | - Need to create API for game engine's capabilities at parser |
| - Separation of concern between game engine and story writing syntax | |

---

## Architecture Overview

### Game Engine Architecture

For simplicity, we will group managers that is not central to the game into _Other Managers_.
From a bird eye view, the game engine can be seen to consist of the following notable entities:

| Entity | Description |
|--------|-------------|
| Game Manager | Handle in game phase transition, location transition, and checkpoint transition
| Global API | Expose game managers and individual managers' API for easy access
| Action Manager | Handle action execution when it is triggered by player
| User State Manager | Handle all states unrelated to checkpoint (e.g. players' collectibles)
| State Manager | Handle all states related to the checkpoint (e.g. players' triggered interactions and actions)
| Save Manager | Handle saving and loading of player progression
| Other Managers | Individually specialised for their own purpose
| Location | Encapsulate all available interactions and necessary information at the location

Below is a diagram on how these entities interact with one another.



### Location Based Encapsulation

---

## Interactions of Components

#### Interaction between Game Engine, Parser, and Story Simulator

[WIP]

#### Interaction between Game Engine and Source Academy Front-End

[WIP]

#### Interaction between Game Engine and Source Academy Back-End

[WIP]

---

## Workflows

### Assets Loading

### Action Processing & Triggering

### User Progress Loading and Saving

### Chapter and Checkpoint Transition 

### User State and Game State Management

### Game Phase Transition Management

### Location Phase Sequencing

### Global Variables at SourceAcademyGame

---

## Managers Details
