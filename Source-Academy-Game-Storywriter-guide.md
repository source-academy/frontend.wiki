# Source Academy Game Storywriter guide

A guide to writing .txt files for the game.

* [Getting Started](#getting-started)
  * [Source Academy Game](#sa-game)
  * [Chapter](#chapter)
  * [Checkpoint](#checkpoint)

* [Story Simulator](#story-simulator)
  * [Checkpoint Simulator](#simulate-checkpoint)
  * [Object Placement Tool](#object-placement)
  * [Asset uploading](#asset-upload)

* [Txt Guide](#txt-guide)
  * [Locations](#locations)
  * [Configuration](#configuration)
  * [Objectives](#objectives)
  * [Objects, Bounding boxes, Characters](#objects)
  * [Dialogue](#dialogue)
  * [DialogueLocations](#dialogue-locations)
  * [Actions](#actions)
  * [Default txt](#default-txt)

## Getting Started
Important concepts to know as a story writer

### Source Academy Game
Interactive visual novel representing students' CS1101S journey comprised of [chapters]() released by date

### Chapters
Main division of the Source Academy story released on specified open date (can be specified in [Ground Control](http://sourceacademy.com/academy/groundcontrol)), comprised of several [checkpoints]()

### Checkpoints
* Within a chapter, checkpoints are played in progression as previous checkpoint is completed.
* We play checkpoints in order based on numbers in the filename e.g. `chapter0.0txt` > `chapter0.1txt >` > `chapter0.2txt`
* Checkpoint is a storywriter's tool to place the student in an entirely new scenario ie give students a different set of objectives and place them in an entirely new map (ie set of locations/objects/dialogues), all within one single chapter
* Basic 'programmable' unit of Source Academy story - every checkpoint is specified using a text-based CSV. The [guide](#txt-guide) for creating this is below

## Story Simulator
Story Simulator provides a set of tools to help writers generate and simulate the .txt file.

### Checkpoint Simulator
Loads your .txts in the browser to see how the game you wrote plays out

How to use:
1. Navigate to (Story Simulator)[http://sourceacademy.com/academy/storysimulator]
1. Click on `upload .txt` button
1. Choose your file
1. In the game screen, choose 'Simulate Checkpoint' and see how your game plays out on new restart.

Note: Do note that state is not saved, txts are not uploaded. You have to manually upload them.

### Object Placement

How to use:
1. Navigate to (Story Simulator)[http://sourceacademy.com/academy/storysimulator]
1. Click on `upload .txt` button
1. Choose your file
1. In the game screen, choose 'Simulate Checkpoint' and see how your game plays out on new restart.


### Asset uploading
Tool to upload, view, edit checkpoint files


## Txt Guide
* The text file is grouped mainly into entities.
* You may refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/chapter2.txt) for reference.

### Entities
*  Each entity is headed by an entity header, enclosed in `<<>>` symbol, eg `<<locations>>`, `<<characters>>`, followed by an entity body.
* As each entity is unique, there is a unique way of encoding each entity, and each entity also manifests in the game in a different way.
* You can arrange entities in any order with a few exceptions:
   1. Locations must be defined first
   1. Characters must be defined before dialogues 


Note: that id's must be unique across various entities within the checkpoint


### Locations
Entity header: `<<locations>>`

Entity body: Divided into 4 sections by 3 dollar symbols:

#### 1. Location Details
CSV defining each location

Format: `id`, `location asset path`, `location name`
**id** - used to define a specific location

**location asset path** - path to the background image when in the location specified in Object Placement

**location name** - name that appears to students in the Menu

#### 2. Location Actions
Defines actions that occur when arriving on a location

Format: `id`, `...actions`

**id** - used to refer to a specific location

**actions** - actions that occur when location is visited. refer to [actions]() for more information on actions that are performable.

#### 3. Location Modes
Defines which modes, aka activities (e.g. Explore, Talk, etc.) students are able to perform in a location

Format: `id`, `[mode1 mode2]`

**id** - used to refer to a specific location

**mode** - can be one or more of the following: `Talk`, `Explore`, `Move`


#### 4. Navigation
Defines which locations one can transport to when moving from one place to another.

Format: `id`: `otherId anotherId`

**id** - used to refer to a specific location

**otherId** - which other locations students can visit from the first location


### Configuration
Entity header: `configuration`

Entity body: Config details listed by key-value pairs

Example:
```
<<configuration>>

startingLoc: hallway
```
The following are the key-value pairs one can specify so far:
1. **startingLoc** - place where students are first placed in the map when they start the game


### Objectives
Entity header: objectives
Entity body: Objectives are listed plainly as strings and separated by newlines.

Example:
```
<<objectives>>

talkToMartin
visitEmergency
clickOnCookies
```
This means, there are three things that students have to complete before we play the next checkpoint. They can be completed using [actions](actions)




### Objects, Bounding boxes, Characters


### Dialogue 


### DialogueLocations 


### Actions


### Default txt

