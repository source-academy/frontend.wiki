
# Source Academy Game Txt Entities Guide

A guide to writing the .txt that powers the Source Academy game engine.

* [Introduction](#introduction)
* [Configuration](#configuration)
* [Locations](#locations)
* [Objectives](#objectives)
* [Objects, Bounding boxes, Characters](#objects)
* [Dialogue](#dialogue)
* [Talk Topics](#talk-topics)
* [Actions](#actions)
* [Action Conditions](#action-conditions)
* [Txt Notes](#notes)

## Introduction
* Please go to [Source Academy Game Storywriter guide](https://github.com/source-academy/cadet-frontend/wiki/Source-Academy-Game-Storywriter-guide) to know more about tools to write your txt file and to learn about what entities are.

* You may refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/chapter2.txt) for reference as you read this guide.


## Configuration
Entity header: `configuration`

Entity body: Main configuration details listed by `key: value` pair,

The following are the fields you must specify:
1. **startingLoc** - place where students are first placed in the map when they start the game, specified using location id.

Example:
```
<<configuration>>

startingLoc: hallway
```
## Locations
Entity header: `locations`

Entity body: Comprised of 4 sections divided by `$` symbols.

### Location Details

CSV to specify important info about location

Format: `id`, `location asset path`, `location name`

| Property  |  Description  | 
|:---|:---|
| id |  used to define a specific location |
| location asset path | path to the background image when in the location specified in Object Placement  |
| location name | name that appears to students in the Menu |


Sample line: `crashsite, crashsite-regular.png, Crash Site`

Explanation: This line defines a location with id `crashsite`, and uses the `crashsite-regular.png` background and whose name shows up as `Crash Site`

### Location Modes

Defines which modes, aka activities (e.g. Explore, Talk, etc.) students are able to perform in a location

Format: `id: mode1, mode2`

| Property | Meaning  |
|:---|:---|
| id | used to refer to a specific location |
| mode | can be one or more of the following: `talk`, `explore`, `move` |

Sample line: `crashsite: talk, explore` 

Explanation: In location `crashsite`, students can do two activities which are Talk (have dialogues with characters) or Explore (click around for interactive objects).

### Navigation

Defines which locations one can transport to when moving from one place to another.

Format: `id: otherLocationId1, otherLocationId2`

| Property | Meaning |
|:---|:---|
| id | used to refer to a specific location |
|otherLocationId| which other locations students can visit from location with id.

Sample line: `crashsite: classroom, spaceship` 

Explanation: In location `crashsite`, students are able to move to `classroom` and `spaceship`.


### Location Actions

Specifies [actions](actions) that are performed when arriving on a location

Format: `id`, `...actions`

|  Property | Meaning   | 
|:---|:---|
| id |  used to refer to a specific location defined previously |
| actions | comma-separated actions that occur when location is visited. For a list of performable actions, refer to [actions](actions) |

Sample line: `crashsite, bringUpDialogue: dialogue1, updateChecklist: visitCrashsite` 

Explanation: When location `crashsite` is first visited, we bring up `dialogue1` and then mark the task with id `visitCrashsite` as completed


## Objectives
Entity header: `objectives`
Entity body: Objectives are listed plainly as string ids and separated by newlines.

Example:
```
<<objectives>>

talkToMartin
visitEmergency
clickOnCookies
```

Explanation: there are three goals that students have to complete in this checkpoint. Goals can be completed using the [updateChecklist](update-checklist) action.

Once all goals are completed, we transition to the next checkpoint. Due to Phaser limitations, we check for goal completion every time there is a change in mode.

## Objects, Bounding boxes, Characters


## Dialogue 


## Talk Topics

Defines which dialogues are the talk topics in certain locations.
Format: `locationId: dialogueId1, dialogueId2`

| Property | Meaning |
|:---|:---|
| locationId | used to refer to a specific location |
| dialogueId | what talk topics are present in that location |

Sample line: `crashsite: +dialogue1, +dialogue2` 

Explanation: In location `crashsite`, students are able to talk about `dialogue1` and `dialogue2`.

Note: Putting a plus sign in front of the dialogue id


## Actions
As we've seen, actions can be performed by various entities, such as locations, objects, bounding boxes, and even during dialogues. 

### Format

Generally actions are formatted as follows: `id, ...actions`
Id refers to the location or object which performs the action.

This is with the exception of actions in dialogues.
As actions can be performed during any dialogue line, and dialogue lines do not have ids, then an action is specified using the octothorpe or hashtag `#` symbol.


### Execution
Actions can only be performed (i.e. when location is first visited or objects are first clicked)

### Condition

### Action catalogue
Below is a list of actions and their parameters.


#### `updateChecklist` 
* Marks a task in the checklist as accomplished
* Parameters: `taskId`
* Example: `updateChecklist: talkToChieftain`
* Explanation: When this action is executed, the task `talkToChieftain` in Objectives is marked as completed.

#### `changeLocation`
* Changes students location
* Parameters: `locationId`
* Example: `changeLocation: crashsite`
* Explanation: When this action is executed, students will be placed in the `crashsite location`

#### `addItem`

#### `removeItem`
#### `changeBackground`
#### `bringUpDialogue`
#### `addLocationMode`
#### `removeLocationMode`
#### `addPopup`
#### `yellowGlow`

## Action Conditions

Conditions are used to specify under which precondition an action can performed. 

Format: `bringUpDialogue: dialogue1 if checklist.talkToChieftain`

#### `checklist.`
#### `userstate.collectibles.`

## Txt Notes
Important notes you need to know about .txt

1. ids must be unique across all entities. In other words, if you have an object with id of `car`, do not name a character `car`.

