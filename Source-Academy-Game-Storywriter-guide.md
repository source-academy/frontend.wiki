# Source Academy Game Storywriter guide

A guide to writing stories for Source Academy game

* [Getting Started](#getting-started)

* [Story Simulator](#story-simulator)

* [Txt Guide](#txt-guide)

* [Txt Entities Guide](#txt-guide)
  * [Locations](#locations)
  * [Configuration](#configuration)
  * [Objectives](#objectives)
  * [Objects, Bounding boxes, Characters](#objects)
  * [Dialogue](#dialogue)
  * [DialogueLocations](#dialogue-locations)
  * [Actions](#actions)

* [Txt Common Errors](#txt-common-errors)



## Getting Started
Important concepts to know as a story writer

* Source Academy Game - Interactive visual novel representing students' CS1101S journey comprised of [chapters]() released by date

* Chapters - Main division of the Source Academy game released on specified open date (can be specified in [Ground Control](http://sourceacademy.com/academy/groundcontrol)), comprised of several [checkpoints]()

* Checkpoints
  * Within a chapter, checkpoints are played in progression as previous checkpoint is completed.
  * Basic 'programmable' unit of Source Academy story; every checkpoint is specified using a text-based CSV with [txt guide](#txt-guide) below
  * Checkpoints are played in order based filename e.g. `chapter0.0txt` > `chapter0.1txt >` > `chapter0.2txt`
  * Checkpoint is a storywriter's tool to place the student in an entirely new scenario within the course of a single chapter.
  * Enables writers to provide students with different set of objectives and also a new map with a different set of locations/objects/dialogues to interact with.

## Story Simulator
Story Simulator provides a set of tools to help writers generate the .txt file and simulate a single checkpoint, which they can then upload.

#### Checkpoint Simulator
* Loads your .txts in the browser and runs the .txt file using actual game engine

* How to use:
   1. Navigate to [Story Simulator](http://sourceacademy.com/academy/storysimulator)
   1. Click on `upload .txt` button on the side panel
   1. Choose the .txt file that you want to see played by the game engine
   1. In the game screen's Main Menu, click on 'Simulate Checkpoint' and play your story.

Note: Do note that your game state is not saved to backend and txts are not uploaded. You may upload them once you're satisfied using [Asset Upload](asset-upload) (coming soon).

#### Object Placement
* Enables you to rearrange objects, bounding boxes and background in the scene and capture their coordinates and asset paths.

* How to use:
   1. Navigate to [Story Simulator](http://sourceacademy.com/academy/storysimulator)
   1. Click on `Object Placement` in the main menu.

* Tools available

  * At side panel:
    1. **Asset Selection** - The Asset Selection on the side panel is a place to 'shop' and select assets you'd like to place on scene. You can click to open/close folders and click on assets to select it.
    1. **Asset Viewer** - Displays image that you selected with Asset Selection to let you visualise it before placing it on scene.

  * At game screen's Object Placement:
    1. **Background Paint Bucket** - Paints background on scene. To use, select an image from the `/location` folder of the Asset Selection section and click on the paint bucket to see the new background.
    1. **Add Selected Object** - Adds more foreground images to the scene. To use, select an object from any folder of the Asset Selection section and click on the paint bucket to see the new background.
    1. **Bounding box** - Lets you draw bounding boxes. To use, click on the tool and drag to draw rectangles on scene.
    1. **Drag or resize** - Lets you drag things around the scene. To use, click on the tool and start dragging objects and bounding boxes.
    1. **Print coordinates** - Lets you see coordinates on hover and print them out in the console. To use, click and look at console to see the .txt
    1. **Erase all** - Erases everything on scene. Be careful when using this as there is no Undo button.

#### Asset uploading
* Enables you to upload and delete assets (images, sounds, and checkpoint .txts) that you'd like to be included into Source Academy Game.


## Txt Guide
* Guide to write .txt story files
* You may refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/chapter2.txt) for reference.
* Note: Story writers are responsible for testing .txt files on the story simulator to check for compile and runtime error.

### Naming
* The name for .txt files are `chapterX.Y` where X is chapter number and Y is checkpoint number.

### Entities
* The text file is grouped mainly into **entities**.
* Each entity is headed by an entity header, enclosed in `<<>>` symbol (e.g. `<<locations>>`, `<<characters>>`) followed by an entity body.
* There is a unique way of encoding each entity as they have different properties. Each will be described in [Txt Entities Guide](txt-entities-guide).
* You can arrange entities in any order with a few exceptions:
   1. Locations must be defined before most other entities (with exception of Configuration).
   1. Characters must be defined before dialogues 

### Default txt
* By default, all chapters inherit the [defaultChapter.txt](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/defaultChapter.txt) file. That means, any entity (such as locations) written in there exists for all chapters.
* As a tip, you can use that to specify locations and to which locations they are connected. Then, in the respective checkpoint .txts, you can experiment with different modes and starting locations to place student in a different scene. 

## Txt Entities Guide

### Configuration
* Entity header: `configuration`

* Entity body: Main configuration details listed by `key: value` pair,

* The following are the fields you must specify:
   1. **startingLoc** - place where students are first placed in the map when they start the game, specified using location id.

* Example:
```
<<configuration>>

startingLoc: hallway
```
### Locations
* Entity header: `locations`

* Entity body: Comprised of 4 sections divided by `$` symbols.

**1. Location Details** - CSV to specify important info about location


| Format   | `id`, `location asset path`, `location name`   | 
|---|---|
| id |  used to define a specific location |
| location asset path | path to the background image when in the location specified in Object Placement  |
| location name | name that appears to students in the Menu |


Sample line: `crashsite, crashsite-regular.png, Crash Site`

Explanation: This line defines a location with id `crashsite`, and uses the `crashsite-regular.png` background and whose name shows up as `Crash Site`

**2. Location Actions** - Specifies [actions](actions) that occur when arriving on a location


| Format   | `id`, `...actions`   | 
|---|---|
| id |  used to refer to a specific location defined previously |
| actions | comma-separated actions that occur when location is visited. For a list of performable actions, refer to [actions](actions) |

Sample line: `crashsite, bringUpDialogue: dialogue1, updateChecklist: visitCrashsite` 

Explanation: When location `crashsite` is first visited, we bring up `dialogue1` and then mark the task with id `visitCrashsite` as completed

**3. Location Modes** - Defines which modes, aka activities (e.g. Explore, Talk, etc.) students are able to perform in a location

| Format |  `id`, `[mode1 mode2]` |
|---|---|
| id | used to refer to a specific location |
| mode | can be one or more of the following: `talk`, `explore`, `move` |

Sample line: `crashsite, [talk explore]` 

Explanation: In location `crashsite`, students 

**4. Navigation** - Defines which locations one can transport to when moving from one place to another.

| Format | `id`, `[otherLocationId1 otherLocationId2]` |
|---|---|
| id | used to refer to a specific location |
|otherLocationId| - which other locations students can visit from location with id.

Sample line: `crashsite, [classroom spaceship]` 

Explanation: In location `crashsite`, students are able to move to `classroom` and `spaceship`.


### Objectives
* Entity header: `objectives`
* Entity body: Objectives are listed plainly as strings and separated by newlines.

Example:
```
<<objectives>>

talkToMartin
visitEmergency
clickOnCookies
```

Explanation: there are three goals that students have to complete before we play the next checkpoint. Goals can be completed using the updateChecklist(update-checklist) action.


### Objects, Bounding boxes, Characters


### Dialogue 


### DialogueLocations 


### Actions
As we've seen, actions can be performed by various entities, such as locations, objects, bounding boxes, and even during dialogues. Below is a list of actions and their parameters.

1.  `updateChecklist`
2.  `changeLocation`
3.  `addItem`
4.  `removeItem`
5.  `changeBackground`
6.  `bringUpDialogue`
7.  `addLocationMode`
8.  `removeLocationMode`
9.  `addPopup`
10. `yellowGlow`

**Action conditions**


## Txt Common Errors
Important notes you need to know about .txt


