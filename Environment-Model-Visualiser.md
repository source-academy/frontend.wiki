## Overview

This tool generates drawings of the environment model of a program at a particular point in its execution. The model aims to follow as closely as possible the structure [defined in the official module textbook](https://source-academy.github.io/sicp/chapters/3.2.html).

To generate the model, select a breakpoint in the gutter on the left, then run the program. Click the "Env Visualizer" button to switch to the environment model tab and view the model. 

Function objects can be hovered over to view their associated parameters and function body. 
Data structures such as arrays and pairs are visualised using the box-and-pointer-notation. Each compound object is shown as a pointer to a box. 
The box for a pair has two parts, the left containing the head and the right containing the tail.
The box for an array comprises multiple parts, each representing the corresponding index in the array. 
Arrows linking different data structures can be hovered over to see clearer where they point to.

## Technical Details

The visualiser works closely with JS Slang. Whenever the interpreter meets a breakpoint, the current program context is sent to both the debugger and the visualiser. The visualizer receives the context in the form of an `EnvTree`, which represents all of the frames created in the program's execution. Each node in the tree represents a frame, which in turn is a table of bindings (as defined in the textbook). The parent pointer of each node is hence a pointer to its enclosing environment. The tree is rooted at the node representing the global function bindings.

The visualizer depends on [`KonvaJS`](https://konvajs.org/) and its corresponding `React` bindings from [`react-konva`](https://konvajs.org/docs/react/index.html). The feature resides under `src/features/envVisualizer` and is exposed via [`EnvVisualizer.tsx`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/EnvVisualizer.tsx) in that directory.

We make use of Typescript and try to follow OOP concepts with JS ES6 classes. Drawing logic and dimension calculations etc pertaining to a certain type of value (array, for example) are encapsulated within their own class files. Overall, this has led to better correctness, extensibility, maintainability, and collaboration (its predecessor was a single file with ~3K LoC).

For a rough outline, we have a `Layout` class which encapsulates the canvas and calculations. The [`Layout`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/EnvVisualizerLayout.tsx) contains an array of [`Level`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/components/Level.tsx)s, where the `Level`s each contain an array of [`Frame`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/components/Frame.tsx)s. A `Frame` has [`Binding`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/components/Binding.tsx)s, which consists of a key (string) and the associated data. The data can be of any type: functions, arrays, pairs, etc. Hence, we have [wrapper classes](https://github.com/source-academy/cadet-frontend/tree/master/src/features/envVisualizer/components/values) for each of these types, encapsulating the logic for dimension calculations and drawing for that specific type.

These calculations (how wide and high, what coordinates to place) are done mostly in the constructor. Hence, the order of initialising the objects is important, as there are dependencies such as "I want to place myself slightly to the right of my left sibling" and "my height is determined by the sum of heights of my children" etc.

After the objects are initialised and the dimensions/coordinates are calculated, `Layout.draw()` is invoked, which in turns triggers a cascade of `draw()` invocations in its children and their children etc.

## Limitations

- WIP -

## Testing

Proper test cases should be introduced in the future. In the interim, below are some reference test cases for manual testing.

**Code Sample 1** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAZmGBeGAKAlMgfDARAGVwG4AoUSWAD2RgG0BGAGhgAcBDASwCdUNsYmaTEhwAmdMwA2HaKkHtuqUcwDMEofzXM%2BIvABUAEgEkAyrmYBWZgDYAuqXLQYATxrTZlBreafR3mFCckqie9LbqgRzBvuHMCOikJLgARlwApmwA1iwgHGCwABZp6cRAA))

![Sample Result 1](https://i.imgur.com/TRAhnXA.png)

**Code Sample 2** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAZmGBeGAKAlMgfDAjAbgChRJYAPZGAbVwBoYAHAQwEsAnVZ91OmAJnT0AzIJgAWALpES0GABtKcltB71CSlRqir%2Bw%2BgkFkaEmPRr0uHOgP1h6Y%2BgFYJ9wYQzYYATnpl0RQgAiACM2AFMmAGsGEBYwWAALMPDA-CA))

![Sample Result 2](https://i.imgur.com/NHVLuCR.png)

**Code Sample 3** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAHgRhgXhgGwJbQBQIDQwBMAlANwBQokschK6WU2AzAQCxnnkQCmUA%2BgAseAQwAm2KCIxpstYgUSdeAqTMnTZSxSQrkARACMATqIDWABxAYwsYaf2kgA))

![Sample Result 3](https://i.imgur.com/bZLCuUG.png)

**Code Sample 4** ([link](https://share.sourceacademy.nus.edu.sg/cuuww))

![Sample Result 4](https://i.imgur.com/7C51Kxg.png)

**Code Sample 5** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=GYVwdgxgLglg9mABMATACgJSIN4ChEGIQIDOUiAhmHFABYCmATogLyIDaAjADSIq8BmALoBufIQBEAI0b0KAawAOcGGHINZEsYUSyoIRkio0NYgL65coSLASIANggDmwMJjw779cgA9WydAxtQi9yJDYfYIJiMDJEKHo4tnsYMjQfXn5EAV4AFkRuAFYg8QJraHgjd1KdIlJyVQTDCntCUamMBatGp0YuLB6AHcUpIdUqDRC3gA2XgB2EtrJGTklFTVEDXoe5YI9AyQADijECx0Dw0pMc0tHMBc3IKA))

![Sample Result 5 Part 1](https://i.imgur.com/MsRO70A.png)
![Sample Result 5 Part 2](https://i.imgur.com/LRXQz8y.png)

## Future Improvements
* Solve the limitation of not being able to show all historically created frames as mentioned above (will need changes to `js-slang`)
* Visualisation of arrays
* Representation of functions belonging to the global frame (e.g. const x = pair) should be implemented
* Improve text formatting in data structures (eliminate the problem of long text being cut off)
* Allow arrows to be hovered over individually instead of all at once (this involves coding each arrow as its own object with its own properties)