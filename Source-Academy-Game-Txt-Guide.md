
A guide to writing the .txt read by the Source Academy game engine.

## Getting Started
Writing your own checkpoint? You've come to the right place.

* Refer to [Source Academy Game Storywriter guide](https://github.com/source-academy/cadet-frontend/wiki/Source-Academy-Game-Storywriter-guide) to know more about tools to write your txt file.

* Refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/sampleChapter.txt) for reference as you read this guide.


## What's in a Checkpoint?

Definition and structure of a checkpoint

As you may already know, checkpoint is a part of chapter, which are played in progression once the previous one has finished.

A checkpoint is made up of (1) set of objectives and (2) a game map.

**Objectives** 📝

Refers to a set of goals that a player must achieve in order to clear the checkpoint.

It can be a simple list such as 

```
talkToHartin
goToClassRoom
```
Explanation: We define two **objectiveIds**, `talkToHartin` and `goToClassroom`. As the player interacts with various entities in the game, these objectives may be fulfilled through [actions](#action-guide). Once both these tasks are fulfilled by the player, the player can proceed to the next checkpoint. 

**Game Map** 🗺️

Refers to all the locations in the checkpoint and how each location is configured. Storywriters have great control when it comes to customising locations, such as which other locations it is connected to, what objects are present in it, or even game modes available, just to name a few customiseable aspects.

## Key Concepts

**Entities**

Entity refers to an element in the game, such as a specific location, object, or dialogue. Refer to [Entity Guide](#entity-guide) to learn more about types of entities and what they mean in the game.

**Actions** 🎬

Actions are the main drivers of a story. They are the storywriters' tool or "Source"😉 to enable the game to progress based on player choices.
* How actions are triggered: Storywriters can attach actions to entities. For example, attaching action to a location causes the action to be performed when location is visited while attaching actions to objects causes action to be performed when object is clicked. Look out for 🎬 to see whether objects can have actions.
* What actions do: Using actions, storywriters can cause new objects and dialogues to be added to the map, move the player to a different location, mark objectives as "complete" and much more.
* Storywriters can specify whether the action occurs just once or many times.
* See [Action Guide](#action-guide) for more information.

**Ids**

Each entity such has its own id. Storywriters typically provide these in order to refer to a specific entity.

* Example: `mainDoor1` could refer to one particular instance of a door image that is located in the center of the screen.
* Typically written in camelCase.
* Ids can have types such as **locationId**, **objectId**
* Warning❗ Ids are unique across the entire checkpoint. Even though id's have different types, you cannot have a character with **characterId** of `car` and an object with **objectId** of `car`.



## Txt Format Guide

A little guide on the unique .txt syntax

### 1. Types of listing

There are two types of listing

#### point-listing
Vertical listing of items separated by newlines

Example:
```
item1
item2
item3
```
#### comma-listing
Horizontal listing of items separated by commas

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

Storywriters can create paragraph bodies by indenting with 4 spaces or 1 tab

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
* `header5`'s body is a point-listing 4 points: `line6`, `line9`, `line10`, and `line12`
* We can also nest further things underneath one point. `line6`'s body is a point-listing of 2 points: `line7` and `line8`, while `line10`'s body is a point-listing of 1 points: `line11`.

### 3. Txt Lines

Lines refer to all non-empty lines in the text file, whichever paragraph they are in. A txt line is typically one of the following:
* An id such as `studentRoom`
* A category such as `characters`
* A CSV (see [CSV format](#csv-format))
* A configuration line (see [Configuration Line](#configuration-line))

### 4. CSV format

This format specifies properties for an entity.

Examples:
```
cheiftain, Chieftain, happy, left
```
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
|Key|Value(s)| Requirements for value |
|:--|:--|:--|
|`startingLoc`| The starting location of the player upon entering the chapter | Must be an existing location id |

### Paragraphs
| <!-- --> |
|:--|
| |
|**Header:`objectives`**|
| **Body**<br>Point-listing of **objectiveIds** that players must accomplish to complete the checkpoint. <br><br>Example:<br> `talkToHartin`<br>`solveThePuzzle` <br><br> Explanation: We define that players must accomplish the tasks `talkToHartin` and `solveThePuzzle` to proceed to next checkpoint.<br> |
|**Header:`locations`**|
| **Body**<br>Point-listing of CSVs to declare locations present in the checkpoint. <br><br> CSV format: `locationId, location asset path, location name` <br><br>**locationId** - declaration of new locationId <br> **location asset path** -  path to an image file to be used in painting the background of the location  <br> **location name** - display for that location when players click on "Move" <br><br> Example: `studentRoom, /locations/room.png, Student Room`<br>Explanation: We create a location with **locationId** `studentRoom` that uses `/locations/room.png` as background and has the display name `Student Room` |
|**Header:`<specific-locationId>`** <br> Use one of the **locationIds**, defined previously, as the header |
| **Body**: Nested paragraph describing a specific location (refer to [Location Guide](#location-guide)) |
|**Header:`dialogues`**|
| **Body**: Point-listing of dialogue (paragraphs) that can be brought up (refer to [Dialogue Guide](#dialogue-guide))


## Location Guide

How to write paragraphs describing a certain location.

Each location paragraph is headed by the `locationId` of the location that you want to describe.

The following must be specified in the body of a location:

### Configuration lines
|Key|Value(s)| Requirements |
|:--|:--|:--|
|`modes`| Comma-listing of the game modes available in the chapter | Every mode must be one of the following: `talk`, `explore`, `move`|
|`actions`| Comma-listing of actions 🎬 that occur when/whenever location is visited. | See [Action Guide](#action-guide) to see how actions are formatted. |
|`talkTopics`| Comma-listing of talk topics available in a location, i.e. dialogues that players can choose from when click on "Talk" | Must be valid **dialogueIds** |
|`nav`| Comma-listing of other locations that this location is connected to. |Must be valid **locationIds** |

### Paragraphs

| <!-- --> |
|:--|
| |
|**Header:`objects`**|
| **Body**<br> Point-listing of CSVs of objects in the location. <br><br> CSV format: `+objectId, object asset path, x, y, width(optional), height(optional)`<br><br>**+** - put a plus sign if you want the object to appear initially when checkpoint begins, drop the plus sign otherwise<br>**objectId** - declaration of new objectId <br> **object asset path** -  path to an image file to be used in rendering the object in the location<br>**x** - x-coordinate of centre of the image <br>**y** - y-coordinate of centre of image <br>**width** - width of the image <br>**height** - height of the image <br>Example: `+mainDoor1, /objects/door.png, 10, 20, 30, 40`<br><br> Explanation: In the location, we display an object with **objectId** `mainDoor1` that uses `/objects/door.png` as its texture and is rendered using the coordinates (10, 20) with size 30 by 40 pixels.<br><br> Note: Each object CSV line may have nested point-listed [actions](#action-guide)🎬 underneath |
|**Header:`boundingBoxes`**|
| **Body**<br> Point-listing of CSVs of bounding boxes in the location. <br><br> CSV format: `+bboxId, x, y, width, height` <br><br>**+** - put a plus sign if you want the bbox to be present initially when checkpoint begins, drop the plus sign otherwise<br>**bboxId** - declaration of new bboxId<br>**x** - x-coordinate of centre of rectangle <br>**y** - y-coordinate of centre of the rectangle <br>**width** - width of the rectangle <br>**height** - height of the rectangle <br>Example: `+bbox1, 10, 20, 30, 40`<br><br> Explanation: In the location, we draw an invisible, possibly clickable rectangle with **bboxId** `bbox1` with coordinates (10, 20) and size 30 by 40 pixels.<br><br> Note: Each object CSV line may have nested point-listed [actions](#action-guide)🎬 underneath|
|**Header:`characters`**|
| **Body**<br> Point-listing of CSVs of characters in the location. <br><br> CSV format: `+characterId and assetPath, characterName, default expression, default position` <br><br>**+** - put a plus sign if you want the character to be present initially when checkpoint begins, drop the plus sign otherwise<br>**characterId and assetPath** - declaration of new characterId. Since characters are unique, the id has to match the asset path (which is the folder name inside `/characters` folder) <br> **characterName** - display name to show in the dialogue speaker box if ever that character has dialogues<br>**default expression** the expression for this character initially. Must match one of the filenames <br>**default position** Position to render the character originally. May be `left`, `right`, or `center` <br><br>Example: `+chieftain, Chieftain, happy, left`<br><br> Explanation: In the location, we display `Chieftain` with **characterId** `chieftain` that uses `/characters/chieftain` folder as source of images, with `happy` being his original expression and is rendered on the left side of the screen. |


## Dialogue Guide

How to craft the perfect dialogue paragraph

### Dialogue Header
The header for a dialogue is a CSV with format: `dialogueId, title(optional)`

Example: `planetXrk, What happened to the planet, Scottie?`

Explanation: We define a dialogue with the **dialogueId** `planetXrk`. It has the title `What happened to the planet, Scottie?`. The title is when the dialogue is a talkTopic under a location. This title will appear under the "Talk" menu.

Note: Although this is a CSV, you can put commas in the title, this is fine.

### Dialogue Body

#### Lines
The simplest body is just a point-listing of lines to be spoken in the dialogue.

Note: Writing `{name}` allows you to interpolate the students' name into the dialogue.

#### Actions 🎬
You may nest point-listed actions underneath any line in the dialogue.

❗ Cannot perform `change_location` during dialogue. The workaround is to use `change_background` and `clear_objects`.

#### Speakers
You can change the speaker by writing a change-speaker line which starts with an `@` symbol

Format: `@characterId, expression(optional), position(optional)`

##### characterId
`characterId` of the speaker

❗ Make sure you have the character somewhere on the map first before making him a speaker, even if he's hidden or in another location.

##### expression
Expression of the speaker. Has to be one of the expressions in the folder. Defaults to speaker's default expression if not specified

##### position
Position of speaker on the map. One of `left`, `right`, `center`. Defaults to speaker's default position if not specified.

Example: `@beat, happy, left`

Explanation: This line changes the speaker to a `beat` as described in any location's `characters` list, whose expression is happy and rendered on the left of the screen.

##### Special speakers

`@you` - will make students' name appear

`@narrator` - will speaker box and speaker avatar disappear

#### Parts

You can specify parts of a dialogue by numbering lines using integers.

Example:

```
9
Welcome to Source Academy
goto 2

1
You will never reach this part.

2
You have reached part two.
```

Explanation: This dialogue has three parts. Part `9`, being listed first, will be played first. After playing `Welcome to Source Academy`, it reaches `goto 2`. This means the dialogue will now play part `2` - `You have reached part two`. That's the end. Part `1` will never be reached.

Currently, there is no good use for it besides segmenting your dialogue into parts. However, this feature is put in place to pave the way for "choices" which can show a different part depending on what response a player clicks on when prompted.

## Action Guide
As we've seen, actions can be performed by various entities, such as locations, objects, bounding boxes, and even during dialogues. 

### Entities that can trigger actions
| Entity | How to attach action | When action is triggered|
|:--|:--|:--|
|Locations | One of the configurations under the location paragraph | When location is visited|
|Objects | Point-listed actions nested under an object CSV line | When object is clicked during Explore mode |
|BoundingBoxes |Point-listed actions nested under a boundingBox CSV line | When boundingBox is clicked during Explore mode |
|Dialogue |Point-listed actions nested under any dialogue line | Right after dialogue line is played |

### List of available actions

| <!-- --> |
|:--|
| |
|**`update_checklist(taskId)`**|
| Marks task with `taskId` in the checklist as accomplished <br><br>Example: `updateChecklist: talkToChieftain` <br> Explanation: When this action is executed, the task `talkToChieftain` in Objectives is marked as completed.|
|**`update_location(locationId)`**|
| Changes students location <br><br>Example: `changeLocation: crashsite`<br>Explanation: When this action is executed, students will be placed in the `crashsite location`|
|**`add_item(locationId, category, itemId)`** <br>**`remove_item(locationId, category, itemId)`**|
| Adds or removes an item with id `itemId` of categiry `category` from a location with id `locationId`<br>|


Categories are


### Repeatability

By default, actions are only performed once the first time they are triggered. Say, you want show_dialogue(hi) to keep happening when an object is clicked. You can use the asterisk symbol to mark them as repeatable `*`

Example: `show_dialogue*(hi)`

Explanation: The action `show_dialogue*(hi)` will be performed every time object is clicked.

### Conditions

Conditions are used to specify under which precondition an action can performed. They can be written right next to the actions.

Example: `show_dialogue(welcome) if checklist.talkToChieftain`

Explanation: The action will be the first time it's triggered and the condition is true.

Example: `show_dialogue*(welcome) if checklist.talkToChieftain`

Explanation: The action will be performed every time it's triggered as long as `talkToChieftain` task has been completed.




| <!-- --> |
|:--|
||
|**`checklist.<objectiveId>`**|
||
|**`userstate.collectibles.<collectibleId>`**|
||



## Entity Guide

What do we mean when we refer to...?

**objective**

One of the tasks the player has to complete to finish the checkpoint

**location**

One of the places players can to navigate to

**modes**

Choices of what activities players can do upon visiting a location.

One of the following: `talk`, `explore`, `move`

**dialogue**

A list of lines containing speaker and sequence of spoken lines. 

**object**

An image that is drawn in a certain location. This may or not be interactive in Explore Mode.

**character**

A character (avatar) present in a certain location. May also be used as speaker in the dialogue.

**boundingBox**

An invisible rectangle that players may possibly be able to interact with in Explore Mode.

**talkTopics**

One of the topics the player can talk about in Talk Mode. Specified using a dialogue.

