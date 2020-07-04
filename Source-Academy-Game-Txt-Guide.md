
A guide to writing the .txt read by the Source Academy game engine.

## Getting Started
Writing your own checkpoint? You've come to the right place!

* Refer to [Source Academy Game Storywriter guide](https://github.com/source-academy/cadet-frontend/wiki/Source-Academy-Game-Storywriter-guide) to know more about tools to write your txt file.

* Refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/sampleChapter.txt) for reference as you read this guide.


## What's in a Checkpoint?

Definition and structure of a checkpoint

As you should already know, checkpoint is a part of chapter played one after another. A checkpoint is made up of (1) set of objectives and (2) a game map.

**Objectives** refers to a set of goals that a player must achieve in order to clear the checkpoint.

It can be a simple list such as 

```
talkToHartin
goToClassRoom
```
Explanation: The story writer defines two **objectiveIds**, `talkToHartin` and `goToClassroom`. As the player interacts in the game, these objectives may be fulfilled through [actions](action-guide). Once both these tasks are fulfilled by the player, they can proceed to the next checkpoint. 

**Map** refers to all the locations in the checkpoint and how each location is configured. Storywriters have great control when it comes to customising locations, such as which other locations it is connected to, what objects are present in it, or even game modes available just to name a few.

## Key Concepts

**Entities**

Entity refers to an element in the game, such as a specific location, object, or dialogue. Refer to [Entity Guide](entity-guide) to learn more about each entity and what they mean in the game.

**Categories**

Category refers to the type or kind of entity whether it's "objects", "dialogues" or "characters". 

**Actions**

Actions are the main driver of a story. They are the storywriters' tool or "Source"😉 to enable the game to progress based on player choices.
* What actions do: Using actions, storywriters can cause new objects and dialogues to be added to the map, move the player to a different location, mark objectives as "complete" and much more.
* When actions happen: Storywriters can attach actions to many entities. For example, attaching action to a location causes the action to be performed when location is visited while attaching actions to objects causes action to be performed when object is clicked.
* Storywriters can specify whether the action occurs just once or many times.
* See [Action Guide](action-guide) for more information.

**Ids**

Each entity such has its own id. Storywriters typically provide these in order to refer to a specific entity.

* Example: `mainDoor1` 
* Typically written in camelCase.
* This guide will refer to them as category name concatenated with "id", such as **locationId**, **objectId**, to let you know what kind of id is needed.
* They are unique throughout the checkpoint and across all entities. You cannot have a character with **characterId** of `car` and an object with **objectId** of `car`.



## Txt Format Guide

Guide on syntax terminologies

### 1. Types of listing

We refer to two types of listing:

#### point-listing
Vertical listing of items

Example:
```
item1
item2
item3
```
#### comma-listing
Horizontal listing of items

Example:
```
item1, item2, item3
```

### 2. Paragraphs

The .txt uses Python-like paragraph format

A paragraph is made up of a **header** and a **body**. 
```
header
    body
    body
    body
```

Storywriters can create paragraph bodies using either 4 spaces or 1 tab indentation.

Example:
```
header1
    line3
    line4
header5
    line6
        line7
        line8
    line9
    line10
        line11
    line12
```

In the above example, there are two main headers, `header1` and `header5`, each containing a body of text underneath.

* `header1`'s body is a point-listing made up of just 2 points: `line3` and `line4`
* `header2`'s body is a point-listing 4 points: `line6`, `line9`, `line10`, and `line12`
* We can also nest further things underneath one point. `line6`'s body is a listing of 2 points: `line7` and `line8`, while `line10`'s body is a listing of 1 points: `line11`.

### 3. Lines

Lines are all non-empty lines in the text file. A line is typically one of the following:
* An id such as `studentRoom`
* A category such as `characters`
* A CSV (see [CSV format](csv-format))
* A configuration line (see [Configuration Line](configuration-line))

### 4. CSV format

This format specifies properties for an entity.

Examples:
```
cheiftain, Chieftain, happy, left
```
Examples:
```
myChair, /objects/chair.png, 100, 100
```

CSV's describes an entity (e.g. character or object)'s properties. The order of properties matters. The proper CSV format must be followed in order to accurately describe an entity.

### 5. Configuration line

This format specifies the value(s) for a certain key

Examples:
```
startingLoc: studentRoom
```
```
modes: talk, move, explore
```

This line describes the value for a particular configuration such as the value of `startingLoc` (starting location) or the list of game modes in a location. The order of values typically don't matter.



## Main Paragraph

The following must be specified in the main outermost paragraph of the .txt

### Configuration lines
|Key|Value(s)| Requirements |
|:--|:--|:--|
|`startingLoc`| The starting location of the player upon entering the chapter | Must be an existing location id |

### Paragraphs
| Header | Body |
|:--|:--|
|`objectives`| Point-listing of **objectiveIds** that players must accomplish to complete the checkpoint. <br><br>Example:<br> `talkToHartin`<br>`solveThePuzzle` <br><br> Explanation: We define that players must accomplish the tasks `talkToHartin` and `solveThePuzzle` to proceed to next checkpoint.<br> |
| `locations` | Point-listing of CSVs to declare locations present in the checkpoint. <br><br> CSV format: `locationId, location asset path, location name` <br><br>**locationId** - declaration of new locationId <br> **location asset path** -  path to an image file to be used in painting the background of the location  <br> **location name** - display for that location when players click on "Move" <br><br> Example: `studentRoom, /locations/yourRoom.png, Student Room`<br><br> Explanation: We create a location with **locationId** `studentRoom` that uses `/locations/yourRoom.png` as background and has the display name `Student Room` |
| `<specific-locationId>`<br> Use one of the **locationIds** defined previously, as the header | Nested paragraph describing a specific location (refer to [Location Guide](location-guide)) |
| `dialogues`| Point-listing of dialogue (paragraphs) that can be brought up in the location (refer to [Dialogues Guide](dialogues-guide))


## Location Guide

How to write paragraphs describing a certain location.

Each location paragraph is headed by the `locationId` of the location that you want to describe.

The following must be specified in the body of a location:

### Configuration lines
|Key|Value(s)| Requirements |
|:--|:--|:--|
|`modes`| Comma-listing of the game modes available in the chapter | Every mode must be one of the following: `talk`, `explore`, `move`|
|`actions`| Comma-listing of actions that occur when/whenever location is visited. | See [Action Guide](action-guide) to see how actions are formatted. |
|`talkTopics`| Comma-listing of talk topics available in a location, i.e. dialogues that players can choose from when click on "Talk" | Must be valid **dialogueIds** |
|`nav`| Comma-listing of other locations that this location is connected to. |Must be valid **locationIds** |

### Paragraphs

|Header|Body| |
|:--|:--|:--|
| `objects` | Point-listing of CSVs to objects in the location. <br><br> CSV format: `objectId, object asset path, x, y, width(optional), height(optional)` <br><br>**locationId** - declaration of new locationId <br> **location asset path** -  path to an image file to be used in painting the background of the location  <br> **location name** - display for that location when players click on "Move" <br><br> Example: `studentRoom, /locations/yourRoom.png, Student Room`<br><br> Explanation: We create a location with **locationId** `studentRoom` that uses `/locations/yourRoom.png` as background and has the display name `Student Room` |

| Header: `objects` |
|:--|
| Point-listing of CSVs to objects in the location. <br><br> CSV format: `objectId, object asset path, x, y, width(optional), height(optional)` <br><br>**locationId** - declaration of new locationId <br> **location asset path** -  path to an image file to be used in painting the background of the location  <br> **location name** - display for that location when players click on "Move" <br><br> Example: `studentRoom, /locations/yourRoom.png, Student Room`<br><br> Explanation: We create a location with **locationId** `studentRoom` that uses `/locations/yourRoom.png` as background and has the display name `Student Room`|


## Dialogues Guide


## Action Guide
As we've seen, actions can be performed by various entities, such as locations, objects, bounding boxes, and even during dialogues. 

### Entities that can trigger actions
* Locations - specified as "configuration line" under the location paragraph.

### List of available actions:

**`update_checklist(taskId)`**

* Marks task with `taskId` in the checklist as accomplished
* Example: `updateChecklist: talkToChieftain`
* Explanation: When this action is executed, the task `talkToChieftain` in Objectives is marked as completed.

**`update_location(locationId)`**
* Changes students location
* Example: `changeLocation: crashsite`
* Explanation: When this action is executed, students will be placed in the `crashsite location`

**`add_item(locationId, category, itemId)`**

**`remove_item(locationId, category, itemId)`**

* Adds or removes an item with id `itemId` of (category)[category] `category` from a location with id `locationId`.


Categories are

### Conditions

Conditions are used to specify under which precondition an action can performed. They can be written right next to the actions.

Example:

`show_dialogue(welcome) if checklist.talkToChieftain`

Explanation:

The action will only be performed if the player has completed the `talkToChieftain` task previously.

**`checklist.<objectivesId>`**

**`userstate.collectibles.<collectibleId>`**


## Entities Guide

What do we mean when we refer to...?

**Game Mode**

Choices of what activities players can do upon visiting a location.

One of the following: `talk`, `explore`, `move`

**Dialogue**

A list of lines 

**Object**

An image that is drawn in a certain location. This may or not be interactive in Explore Mode.

**Character**

A character present in a certain location.

**BoundingBox**

An invisible rectangle that players may possibly be able to interact with in Explore Mode.

