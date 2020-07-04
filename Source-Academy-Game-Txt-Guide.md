
# Source Academy Game Txt Guide

A guide to writing the .txt read by the Source Academy game engine.

### Getting Started
* Go to [Source Academy Game Storywriter guide](https://github.com/source-academy/cadet-frontend/wiki/Source-Academy-Game-Storywriter-guide) to know more about tools to write your txt file.

* Refer to the following [sample checkpoint](https://github.com/source-academy/cadet-frontend/blob/game-rewrite/public/assets/sampleChapter.txt) for reference as you read this guide.

* The name for .txt files are `chapterX.Y` where X is chapter number and Y is checkpoint number.

## Format Guide

#### Configuration

```
key: value
```

#### Paragraph

```
line1
    line2
        line3
        line4
    line5
    line6
        line7
```

#### CSV
```
value1, value2, value3
```

## Checkpoint Guide

## Location Guide

## Dialogue Guide


## Action Guide
As we've seen, actions can be performed by various entities, such as locations, objects, bounding boxes, and even during dialogues. 

**`update_checklist(taskId)`**

* Marks task with `taskId` in the checklist as accomplished
* Example: `updateChecklist: talkToChieftain`
* Explanation: When this action is executed, the task `talkToChieftain` in Objectives is marked as completed.

**`update_location(locationId)`**
* Changes students location
* Example: `changeLocation: crashsite`
* Explanation: When this action is executed, students will be placed in the `crashsite location`

**`add_item(locationId, entity, itemId)`**

**`remove_item(locationId, entity, itemId)`**

### Action Conditions

Conditions are used to specify under which precondition an action can performed. 

`show_dialogue(welcome) if checklist.talkToChieftain`

**`checklist.<objectivesId>`**

**`userstate.collectibles.<collectibleId>`**

