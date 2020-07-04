
A guide to writing the .txt read by the Source Academy game engine.

## Getting Started
Writing your own checkpoint? You've come to the right place. 

* Refer to [Source Academy Game Storywriter guide](https://github.com/source-academy/cadet-frontend/wiki/Source-Academy-Game-Storywriter-guide) to know more about tools to write your txt file.

* Refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/sampleChapter.txt) for reference as you read this guide.


## Checkpoint Structure

Read this to know the definition and structure of a checkpoint.

A checkpoint is made up of (1) set of objectives and (2) a game map.

**Objectives** refers to a set of goals that a player must achieve in order to clear the checkpoint.

It can be a simple list such as 

```
talkToHartin
goToClassRoom
```
Explanation: The story writer defines two **objectiveIds**, `talkToHartin` and `goToClassroom`. As the player interacts with objects and dialogues, these objectives can be fulfilled through [actions](action-guide). Once both these tasks are fulfilled by the player, they can proceed to the next checkpoint. 

**Map** refers to all the locations in the checkpoint and how each location is configured. Storywriters have great control when it comes to customising a location, such as which other locations it is connected to, what objects are present in it, or even game modes available just to name a few.

## Key Concepts

**Entities**

Entity refers to elements in the game, such as locations, objects, dialogues. Refer to [Entity Guide](entity-guide) to learn more about each entity and how they manifest in the game.

**Ids**

Each entity such as a location, an object, an objective, a dialogue has its own id. Storywriters typically provide these in order to refer to these specific entities. 

**Actions**

Actions are the main driver of a story. They the storywriters' tool or "Source"😉 to enable the game progress based on player choices. Using actions, storywriters can cause new objects and dialogues to be added to the map, move the player to a different location, mark objectives as "complete" and much more.



## Format Guide

The paragraph is a format we adopted to specify hierarchy of information to promote readability and simplicity.

Storywriters can indent and create paragraph bodies using either 4 spaces or 1 tab.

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

* `header1`'s body is a **listing** made up of just 2 points: `line3` and `line4`
* `header2`'s body is a **listing** 4 points: `line6`, `line9`, `line10`, and `line12`
* We can also nest further things underneath one point, i.e. As `line6` and `line10` have nested lines, they are considered headers of their respective paragraphs as well.

A line is typically one of the following:
* An id such as `studentRoom`
* A category such as `objects`
* A CSV (see [CSV format](csv-format))
* A configuration line (see [Configuration Line](configuration-line))

#### CSV format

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

#### Configuration line

This format specifies the value(s) for a certain key

Examples:
```
startingLoc: studentRoom
```
```
modes: talk, move, explore
```

This line describes the value for a particular configuration such as the value of `startingLoc` (starting location) or the list of game modes in a location. The order of values typically don't matter.



## Checkpoint Txt

The following must be specified in the .txt

### Configuration lines
|Key|Value(s)| Requirements |
|:--|:--|:--|
|startingLoc| The starting location of the player upon entering the chapter. | Must be an existing location id. |

### Paragraphs

|Header|Body|
|:--|:--|
|objectives| Listing of **objectiveIds** students must complete, |
| locations | Listing of CSV for location details |
| **`locationId`** (use a locationId defined in `locations` paragraph above) as the header | a full paragraph describing a specific location (refer to [Location Guide](location-guide)) |
| dialogues| Listing of dialogue paragraphs that can be brought up throughout the checkpoint (refer to [Dialogues Guide](dialogues-guide))
  
 
## Location Guide

Each location paragraph is headed by the a `locationId`.

The following must be specified in the body of a location:

### Configuration lines
|Key|Value(s)| Requirements |
|:--|:--|:--|
|startingLoc| The starting location of the player upon entering the chapter | Must be an existing location id |

### Paragraphs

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

**Dialogue**

A story can't be complete without a dialogues. Story writers can create their own dialogues with different speakers. These dialogues can be brought up when a story along different points in the game.

**Object**
An image that is present in a certain location. You may or may not be able to interact with it.

**Character**


