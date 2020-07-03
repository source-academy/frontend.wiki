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

Format: `id`, `location asset path`, `location name`

| Property  |  Description  | 
|:---|:---|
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

Format `id`, `[otherLocationId1 otherLocationId2]`

| Property | Meaning |
|:---|:---|
| id | used to refer to a specific location |
|otherLocationId| which other locations students can visit from location with id.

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

